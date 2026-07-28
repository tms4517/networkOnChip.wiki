# Preliminary

Here is a compilation of resources that helped me gain a better understanding
of NOCs.

**Lectures:**
1. [Lec 93 - Network-on-chip basics ](https://youtu.be/7-KJ3BnFsr8?si=_OVRzOOJtf1CBOBV)
2. [Lec 94 - NoC - topologies and metrics](https://youtu.be/ocyE11htZTk?si=3FIPpv9kX1Cwj1gj)
3. [Lec 95 - NoC - routing](https://youtu.be/wmqrgNKJrro?si=NOxIGlCZCNCAop3I)
4. [Lec 96 - NoC - switching and flow control ](https://youtu.be/Qq6C0DkklgU?si=7plMJajoXen2zAl9)

**Papers:**
1. W. J. Dally and B. Towles, "Route packets, not wires: on-chip interconnection networks," Proceedings of the 38th Design Automation Conference (IEEE Cat. No.01CH37232), Las Vegas, NV, USA, 2001, pp. 684-689.
[Route Packets, Not Wires_ On-Chip Interconnection Networks.pdf](https://github.com/user-attachments/files/26646840/Route.Packets.Not.Wires_.On-Chip.Interconnection.Networks.pdf)

2. Network-On-Chip Design by Haseeb Bokhari and Sri Parameswaran.
[Ch15_NoC_Design.pdf](https://github.com/user-attachments/files/26646844/Ch15_NoC_Design.pdf)

## Terminology

This section describes and explains common NoC terminology.

### Packet hierarchy

Data in a NoC is transmitted using a layered breakdown, from largest to
smallest unit:

- **Message** — the complete logical transfer a source wants to deliver to a
  destination (e.g. a full AXI read response).
- **Packet** — a message split into one or more independently routable units.
  Each packet carries enough information (a header) to be routed on its own.
- **Flit** — a packet divided into smaller pieces. The flit is the smallest
  unit on which *flow control* (buffer allocation and backpressure) operates.
- **Phit** — the *physical* unit: the number of bits physically transferred
  across a link in a single clock cycle. Often one flit equals one phit, but a
  flit can span multiple phits on a narrow link.

```
Message  ⊇  Packet  ⊇  Flit  ⊇  Phit
```

### Routing algorithms

The **routing algorithm** decides, for each packet, the sequence of output
ports (hops) that carries it from source to destination. The choice affects
hardware complexity, which topologies are supported, and whether the network is
deadlock-free. Algorithms are broadly either **deterministic** (a given
source/destination pair always takes the same route) or **adaptive/dynamic**
(the route can change at runtime based on congestion or faults). Adaptive
routing can perform better under load but is more complex and can reintroduce
deadlock, so many NoCs stay deterministic. Three common deterministic schemes:

- **Dimension-ordered routing (DOR)** — the general name for **XY** (or YX)
  routing. A packet is routed fully in one dimension (e.g. X) before the other
  (Y). Each router only needs its own coordinates and the destination
  coordinates to pick a port. DOR is simple and **deadlock-free by construction**
  on a 2D mesh, because always completing X before Y forbids the turn patterns
  that would form a cyclic dependency. Its limitation is that it is tied to
  regular mesh-like topologies.

- **Source-based routing** — the *source* computes the whole route up front and
  encodes it in the packet header as an ordered list of output ports. Each
  router simply consumes (shifts off) the next port and forwards accordingly, so
  routers need no routing logic or knowledge of the topology. This supports
  **arbitrary topologies** and lets routes be optimised (e.g. to avoid
  congestion), but the header grows with the network **diameter** (max hop
  count), and the routes must be chosen carefully to remain deadlock-free.

- **Table-based routing** — each router holds a **table** (or an address-range
  decoder) mapping a destination to an output port. The routing decision is made
  locally by table lookup. Like source routing it works for arbitrary
  topologies and can be optimised, but the tables grow with the number of
  destinations and must be populated correctly (and kept deadlock-free).

### Flit

A **flit** (*flow control unit*) is the fundamental unit of flow control and
buffering in a NoC. Router buffers are sized in flits, not whole packets, which
keeps router storage small while still allowing backpressure — a downstream
router can assert "not ready" and the flit simply waits.

A packet is composed of an ordered sequence of flits:

- **Head flit** — arrives first and carries routing/control information
  (destination address, packet type, virtual channel ID). It sets up the route
  through each router.
- **Body flit(s)** — carry the payload data. Zero or more per packet.
- **Tail flit** — the last flit; it releases the resources (buffers, route)
  reserved by the head flit as it passes through each router.

A very short packet may collapse into a single flit that is simultaneously head
and tail.

A flit is usually a fixed width (e.g. 32, 64, or 128 bits) plus a few sideband
signals:

| Field              | Purpose                                        |
| ------------------ | ---------------------------------------------- |
| Type bits          | Head / body / tail marker                      |
| Virtual channel ID | Which VC the flit belongs to                   |
| Route / destination| (Head flit) where the packet is going          |
| Payload            | Data bits                                       |
| Valid / ready      | Handshake for flow control                     |

Flits are what make **wormhole routing** possible: only the head flit carries
the route, and the body/tail flits follow it "worm-like" through the network.
This lets a packet span several routers at once and dramatically reduces
buffering compared to store-and-forward switching, which must buffer an entire
packet at every hop. Flits are also the unit tagged and interleaved across
**virtual channels** to avoid head-of-line blocking and deadlock.

#### How the body and tail flits are routed (path reservation)

If only the head flit carries routing information, how does a router forward the
body and tail flits that follow it? The answer is that **each router remembers
the route the head flit took and reuses it until the tail passes.**

- **Head flit:** the router performs the routing decision and picks an output
  port — then *locks it in*, recording "for this input, all following flits go
  out this port." Think of the head flit as carving a tunnel and leaving the
  switch thrown behind it.
- **Body flits:** carry no routing information at all. The router doesn't
  re-decode anything; it just looks up the port it reserved for this packet and
  forwards them there.
- **Tail flit:** follows the same reserved port, and as it passes it *releases*
  the reservation, freeing the port for a different packet.

| Flit | What the router does                                   |
| ---- | ------------------------------------------------------ |
| Head | Route decode → **allocate** output port to this packet |
| Body | Use the allocated port (no decode)                     |
| Tail | Use the allocated port, then **deallocate** it         |

Because every router independently holds its own reservation, the head flit can
be several hops ahead — already in router C with C's port locked — while the
tail is still back in router A with A's port still locked. Router A forwards the
tail correctly not because the tail contains an address, but because A still
*remembers* the head's decision. The chain of reservations A→B→C is the "worm's"
body, and it collapses hop-by-hop as the tail sweeps through releasing locks.

That reserved chain of ports is also why wormhole routing can **deadlock** (two
packets each holding a port the other needs), which is one of the problems
**virtual channels** are introduced to solve.

### Virtual channels

Virtual channels (VCs) address a weakness of the wormhole scheme described
above. In basic wormhole routing each physical link has a **single** buffer, and
when a packet's head flit reserves an output port that port stays locked to that
one packet until its tail passes. If the packet then stalls somewhere
downstream, it keeps holding the buffer — and any other packet queued behind it
is stuck too, even if *its* desired output port is completely free.

This is called **head-of-line (HOL) blocking**: the packet at the front of the
queue blocks everyone behind it, so one stalled packet can throttle a whole
link.

```
Buffer:  [ Packet B (wants EAST, EAST free) ][ Packet A (blocked, wants NORTH) ]
         → B cannot pass even though its path is open
```

A virtual channel splits that single physical link into several **independent
logical lanes** that share the same wires but each have their **own separate
flit buffer and reservation state**. The wires are time-multiplexed cycle by
cycle, but the buffers are distinct:

```
                 ┌── VC0 buffer ──┐
Physical link ───┤── VC1 buffer ──┤──►  (one set of wires, multiplexed)
                 └── VC2 buffer ──┘
```

Now if Packet A stalls in VC0, Packet B can sit in VC1 and keep moving across the
*same* physical link, because VC1's buffer and reservation are entirely
separate. This is why each flit carries a **virtual channel ID** (see the flit
table above): routers allocate a **(port, VC)** pair per packet rather than just
a port.

Virtual channels buy two things:

- **Higher throughput** — a stalled packet only blocks its own VC, not the whole
  link, mitigating head-of-line blocking.
- **Deadlock avoidance** — by restricting which VC a packet may use as it
  progresses (e.g. an "escape" VC, or dimension-ordered VC assignment), at least
  one lane is kept free of cyclic dependencies, so the network can always drain.

The cost is extra buffering and control: each VC needs its own buffer and state,
and the router needs an added **VC allocation** step plus a multiplexer to decide
which VC drives the physical link each cycle. Virtual channels therefore trade
area and control complexity for throughput and deadlock freedom.

### Control and status registers (CSRs)

The terms above (flits, wormhole, virtual channels) all belong to the NoC's
**transport layer** — how data physically moves through the mesh. A CSR belongs
to a different, orthogonal layer: the **management layer**, the software-visible
surface used to *configure and observe* the NoC rather than to carry traffic.

A CSR is a small memory-mapped **control/status register** exposed by the NoC
(typically per router, through a bus interface such as AXI). A CPU reads and
writes these registers to interact with the NoC as a **programmable
peripheral**. Typical uses include:

- **Identity / configuration** — read-only registers reporting a router's
  coordinates, the hardware version, or fixed build parameters, so a generic
  driver can discover which node it is talking to.
- **Interrupt control** — registers that select *when* the NoC should raise an
  interrupt to the local CPU (e.g. when a packet arrives, when a buffer crosses
  an occupancy threshold), mask which sources matter, report which source fired,
  and acknowledge the interrupt. This lets software be *notified* of packet
  arrival instead of polling.
- **Status / flow-control visibility** — read-only registers reporting things
  like "write buffer full" or the size/occupancy of each per-VC receive buffer,
  so software knows whether it can inject another packet or how much data is
  waiting to be read.

A NoC needs CSRs only when **software is in the loop** — when cores explicitly
push and pull packets and want interrupt-driven, runtime-configurable behaviour.
A NoC that acts as a purely *transparent* interconnect (where an ordinary bus
transaction is silently translated into a packet and back) has nothing for a
management layer to configure or observe, and therefore needs no CSRs. CSRs thus
trade extra area and complexity for runtime programmability and software
visibility.

### Flow control: valid/ready vs. credit-based

**Flow control** governs *when* a sender may move a flit onto a link — i.e. how
the network applies backpressure so that a buffer is never overrun. Two common
schemes:

- **Valid/ready handshaking** — the sender asserts `valid` when it has data and
  the receiver asserts `ready` when it has space; a transfer happens only on the
  cycle both are high. It is simple and needs no bookkeeping, but because the
  sender must *see* `ready` before sending, the round-trip signalling can limit
  throughput across a long or pipelined link (the sender may stall waiting for
  `ready` to propagate back).

- **Credit-based flow control** — the sender keeps a **credit count** of the
  free buffer slots at the receiver. It may send a flit whenever it holds a
  credit, decrementing the count; as the receiver drains its buffer it returns
  **credits** upstream, incrementing the count again. Because the sender knows in
  advance how much space exists, it can keep a pipelined link **fully utilised**
  without waiting for a per-flit acknowledgement — at the cost of extra credit
  counters and return wires. This is why buffers are often sized to cover the
  **round-trip credit latency**: enough slots to keep sending while credits make
  the round trip back.


