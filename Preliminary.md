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

Flits are what make **wormhole routing** possible: only the head flit carries
the route, and the body/tail flits follow it "worm-like" through the network.
This lets a packet span several routers at once and dramatically reduces
buffering compared to store-and-forward switching, which must buffer an entire
packet at every hop. Flits are also the unit tagged and interleaved across
**virtual channels** to avoid head-of-line blocking and deadlock.

A flit is usually a fixed width (e.g. 32, 64, or 128 bits) plus a few sideband
signals:

| Field              | Purpose                                        |
| ------------------ | ---------------------------------------------- |
| Type bits          | Head / body / tail marker                      |
| Virtual channel ID | Which VC the flit belongs to                   |
| Route / destination| (Head flit) where the packet is going          |
| Payload            | Data bits                                       |
| Valid / ready      | Handshake for flow control                     |


