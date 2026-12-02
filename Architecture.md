# Architecture

The implementation consists of a **2D mesh Network-on-Chip (NoC)** with the following key components:

## Topology: 2D Mesh

The NoC uses a 2D mesh topology where routers are arranged in a grid pattern. Each router connects to:
- **Four neighboring routers** (North, South, East, West) - except edge routers which have fewer connections
- **One local Network Interface (NI) port**: an ingress/egress pair that
connects the router to a network interface. An initiator NI converts an IP
block's bus protocol into packets that can be routed; a target NI converts
packets back into a bus protocol the IP block understands. Several NIs can
share the port through `niRouterPort` (see
[Sharing a router port](#sharing-a-router-port-multiple-nis-per-router)).

## Packet Format

The top level module : `noc.sv` contains the following parameters:
1. `GRID_WIDTH`: Sets the number of routers along the x and y axis to create an
   N x N mesh. Default = 4.
2. `PAYLOAD_WIDTH`: Sets the width of the payload to be routed.
   Default = `APB_PAYLOAD_WIDTH` = 69.
3. `FIFO_ADDRESS_WIDTH`: Sets the depth of each router input FIFO.
   Default = `FIFO_ADDRESS_W` = 2.
4. `MAX_NI_PER_ROUTER`: Maximum number of NIs (initiators or targets) that can
   share a single router port. Default = 1.

The following derived (localparam) widths define the packet layout:
- `COORD_WIDTH = $clog2(GRID_WIDTH)` — bits per row/column coordinate.
- `NI_ID_WIDTH = (MAX_NI_PER_ROUTER > 1) ? $clog2(MAX_NI_PER_ROUTER) : 0` — bits
  per NI ID field (0 when a router hosts a single NI, so there is no overhead).
- `PACKET_WIDTH = PAYLOAD_WIDTH + (2 * NI_ID_WIDTH) + (COORD_WIDTH * 4)`.

### APB Payload

The payload carries a single APB access phase:

```text
-------------------------------------------------------------------------------
|68            37|36             5|4      |3               0|
|PADDR (32 bits) |PWDATA (32 bits)|PWRITE |PSTRB (4 bits)   |
-------------------------------------------------------------------------------
```

The fields are defined in `pa_noc` as the packed struct `ty_APB_PAYLOAD`. On a
read response `PWDATA` carries `PRDATA` and `PSTRB[0]` carries `PSLVERR`.

### Default packet (`MAX_NI_PER_ROUTER = 1`)

With a single NI per router, `NI_ID_WIDTH = 0` and no ID fields are present.
For the default 4x4 grid (`COORD_WIDTH = 2`), the packet width is:

```text
69 (APB payload) + 2 (Src Row) + 2 (Src Col) + 2 (Dst Row) + 2 (Dst Col) = 77 bits
```

The full packet layout (MSB-first):

```text
---------------------------------------------------------------------------------
|76            8|7    6|5    4|3              2|1              0|
|Payload (69b)  |SrcRow|SrcCol|Dst Row (2 bits)|Dst Col (2 bits)|
---------------------------------------------------------------------------------
```

### Packet with NI IDs (`MAX_NI_PER_ROUTER > 1`)

When more than one NI shares a router port, `NI_ID_WIDTH` becomes non-zero and a
source and destination NI ID field are inserted into the packet:
- **Source NI ID:** identifies the requesting initiator, echoed back in the
  response so the target NI can route the reply to the correct initiator.
- **Destination NI ID:** selects which target NI at the destination router
  should receive the packet.

The full packet layout (MSB-first) becomes:

```text
------------------------------------------------------------------------------------
|Payload|SrcNiId|SrcRow|SrcCol|DstNiId|DstRow|DstCol|
------------------------------------------------------------------------------------
```

The router itself never inspects the NI ID fields — they are carried
transparently alongside the source coordinates and consumed by the destination
NI.

## Routing Algorithm: XY Routing

Each router implements deterministic **XY routing**:
1. **X-dimension first:** Packets move horizontally (East/West) until reaching the destination column
2. **Y-dimension second:** Once aligned column-wise, packets move vertically (North/South) to the destination row
3. **Local delivery:** When router coordinates match the destination, the packet is forwarded to the local NI

This simple address-based routing eliminates the need for routing tables.

**Deadlock freedom without virtual channels.** This NoC has no
[virtual channels](Preliminary#virtual-channels) — each link/FIFO carries whole
packets one at a time, so a stalled packet does hold its buffer and head-of-line
blocking is possible. Deadlock freedom instead comes from the deterministic XY
scheme itself: by always routing in the X dimension before the Y dimension it
forbids the turn patterns that would create a cyclic dependency between routers,
which is provably deadlock-free on a mesh. The argument relies on every router
output being an independent resource, which is why each output has its own
arbiter and output register (see [Router](#router)): a packet waiting for one
output never holds up a packet heading to another. Virtual channels would be
the tool to reach for only if the routing were made adaptive, or to reduce
head-of-line blocking for higher throughput.

## Router

![router](docs/router_per_output_arb.svg)

The router datapath in `router.sv` is organized as a small pipeline with four
main stages:

1. **Input buffering (5 independent FIFOs):**
    One FIFO is instantiated per ingress port: `NI`, `North`, `South`, `East`,
    and `West`. The FIFO depth can be configured by setting the top-level
    parameter `FIFO_ADDRESS_WIDTH`.
    Each FIFO accepts data on a ready/valid handshake
    (`i_<port>Valid && o_<port>Ready`) and exposes:
    - `fifoHasPacket` to indicate non-empty status
    - `fifoReadData` as the head packet
    - `fifoReadEn` from the output that forwards the head packet

2. **Decode + XY route selection (per input FIFO):**
    The destination of every FIFO head packet is decoded from the low bits:
    - `destinationCol = packet[COORD_WIDTH-1:0]`
    - `destinationRow = packet[2*COORD_WIDTH-1:COORD_WIDTH]`

    Source coordinates (and, when `MAX_NI_PER_ROUTER > 1`, the NI ID fields)
    sit above these bits (`packet[4*COORD_WIDTH-1:2*COORD_WIDTH]` when there
    are no NI IDs) but are not inspected by the router — they are carried transparently for use by
    the destination NI.

    Routing policy is deterministic XY, so each head packet requests exactly
    one output (`requestToOutput`):
    - If `destinationCol > ROUTER_COL`: send **East**
    - If `destinationCol < ROUTER_COL`: send **West**
    - If `destinationCol == ROUTER_COL` and `destinationRow > ROUTER_ROW`: send
       **South**
    - If `destinationCol == ROUTER_COL` and `destinationRow < ROUTER_ROW`: send
       **North**
    - If row and column both match local coordinates: send to local **NI**

3. **Arbitration (one arbiter per output):**
    Each of the five outputs has its own `arbiter`. It grants one of the input
    FIFOs requesting that output in round-robin order and muxes the granted
    head packet onto the output (together the five arbiters form a 5x5
    crossbar). The outputs arbitrate in parallel, so packets heading to
    different outputs are forwarded in the same cycle.

4. **Output register (per output):**
    The granted packet is loaded into the output register (`outputLoad`)
    whenever the register is empty or is being emptied by a handshake in the
    same cycle. A load pops the granted FIFO.

### Router Interface Behavior

- **Ingress flow control:** each input has backpressure from FIFO-full state,
   so `o_<in>Ready = !fifoFull`.
- **Egress signaling:** outputs (`o_east`, `o_west`, `o_north`, `o_south`,
   `o_ni`) and their valid signals are registered, giving stable cycle-based
   handshake behavior.
- **Throughput:** every output forwards one packet per cycle while its
   downstream keeps accepting, and all five outputs can forward in the same
   cycle (up to 5 packets per cycle per router).
- **Backpressure:** a stalled output keeps its packet and its grant; only the
   input FIFOs waiting for that output are blocked. A FIFO is popped only when
   its head packet moves into an output register, so no packet is dropped.
   Head-of-line blocking still exists within a FIFO: packets behind a blocked
   head packet wait even if their own output is free.

## Switching and Flow Control

### Switching granularity: whole packets, no flits

In the general NoC terminology (see [Preliminary](Preliminary#terminology)) a
packet is often split into smaller **flits** (flow control units) that are
buffered and forwarded one at a time. **This NoC does not use flits.** Each
packet is transmitted as a single, indivisible unit:

- The entire packet (source/destination coordinates, optional NI IDs, and the
  full payload) is carried in parallel on one `PACKET_WIDTH`-bit bus.
- It moves between routers with a **single valid/ready handshake per packet** —
  there is no head/body/tail sequencing, no per-flit flow control, and no
  virtual channels.
- In flit terminology this is equivalent to a **single-flit packet**, where one
  flit (and one phit) *is* the whole packet.

As a result the switching scheme is **store-and-forward at packet granularity**:
each router buffers a complete packet in an input FIFO (the `synchronousFifo`
instances described in the [Router](#router) section) before arbitrating and
forwarding it, and a packet occupies exactly one FIFO slot per hop. This keeps
the router logic simple at the cost of the larger per-hop buffering and latency
that flit-based wormhole routing would avoid.

### Trade-off: buffer size vs. flit-based flow control

Each `synchronousFifo` is `PACKET_WIDTH` bits wide and `2^FIFO_ADDRESS_WIDTH`
entries deep, so its storage is `depth × PACKET_WIDTH` bits. Splitting packets
into flits and using wormhole flow control would, in general, shrink this in two
ways: each FIFO entry would only need to hold one narrow **flit** (≈ link width)
instead of a full packet, and a router would no longer have to buffer an entire
packet before forwarding it.

The second point is the key one. In this design's **store-and-forward** scheme a
router must receive a complete packet into its FIFO before it can forward it, so
each buffer has to be at least one whole packet deep. With **wormhole** flow
control the router forwards the head flit as soon as it arrives and the
remaining flits just stream through, so a packet is spread across several routers
at once and no router ever stores it in full. The buffer then only needs to be
deep enough to absorb the flits still "in flight" while backpressure propagates
back upstream — i.e. the **round-trip credit latency**, typically just a few
flits regardless of how long the packet is:

$$\text{buffer depth} \geq \text{round-trip credit latency (in flits)}$$

In other words, wormhole decouples buffer size from packet size — it depends on
link timing, not on how big the packet is.

For **this** design the win would be small, because the packets are already
tiny: a packet is one payload (69 bits for APB, 71 for AXI-Lite/AHB-Lite) plus a
few bits of routing/NI-ID overhead — 77 bits in the default APB 4x4 case — and
always carries just a single-beat, 32-bit access. There is no multi-beat/burst
data to stream, so a packet spans only a couple of flits and must still be
absorbed in full. The modest width reduction would be traded against added
control (head/body/tail markers, per-flit valid, reassembly, and typically
virtual channels) and higher per-packet **serialization latency** (a packet now
takes several cycles to cross each link).

Flit-based flow control would clearly pay off only once packets grow large
relative to the link — for example if the NoC were extended to carry AXI bursts
or wider multi-beat payloads — where buffering a whole packet at every hop
becomes expensive.

## Network Interface (NI)

The NoC provides network interface modules that bridge between the mesh packet
transport and a local bus protocol. Three protocol families are supported, each
with an **initiator** NI (presents a subordinate/slave interface to a local
manager and forwards its accesses into the mesh) and a **target** NI (drives a
local subordinate/slave as manager on behalf of a remote initiator):

| Protocol | Initiator NI | Target NI | Payload width |
|----------|--------------|-----------|---------------|
| APB | `niApbInitiator` | `niApbTarget` | `APB_PAYLOAD_WIDTH = 69` |
| AXI4-Lite | `niAxiLiteInitiator` | `niAxiLiteTarget` | `$bits(ty_AXI_LITE_PAYLOAD) = 71` |
| AHB-Lite | `niAhbInitiator` | `niAhbTarget` | `$bits(ty_AHB_PAYLOAD) = 71` |

#### Supported protocol variants

Each NI implements a deliberately minimal, **single-beat, 32-bit address /
32-bit data** subset of its protocol. The exact variant and the signals
carried vs. omitted are:

| Protocol | Variant implemented | Data-carrying signals | Notably **not** supported |
|----------|--------------------|-----------------------|---------------------------|
| **APB** | AMBA 3 APB (APB3) with the AMBA 4 (APB4) `PSTRB` write strobe | `PADDR`, `PWDATA`, `PRDATA`, `PWRITE`, `PSTRB`, `PSEL`, `PENABLE`, `PREADY`, `PSLVERR` | `PPROT`, `PWAKEUP`, and other APB4/APB5 signals |
| **AXI4-Lite** | AMBA 4 AXI4-Lite (`AXI4-Lite`) | `AWADDR`/`ARADDR`, `WDATA`/`RDATA`, `WSTRB`, `BRESP`/`RRESP` (`OKAY`/`SLVERR`/`DECERR`) | `AWPROT`/`ARPROT`, bursts, `AxSIZE`/`AxLEN`, IDs, `AxLOCK`/`AxCACHE`, exclusive access, full AXI4/AXI5 |
| **AHB-Lite** | AMBA 3 AHB-Lite | `HADDR`, `HWDATA`/`HRDATA`, `HWRITE`, `HSIZE`, `HTRANS` (`IDLE`/`NONSEQ` only), `HSEL`, `HREADY`/`HREADYOUT`, `HRESP` (1-bit `OKAY`/`ERROR`, two-cycle) | bursts (`HBURST`, `SEQ`/`BUSY`), `HPROT`, `HMASTLOCK`, `HNONSEC`, and all AHB5 extensions (`HEXCL`, user signals) |

Common characteristics across all three:

- **One 32-bit access at a time** — no bursts and no pipelined/multi-outstanding
  transactions (each initiator NI holds a single access in flight).
- **All writes are non-posted** (APB, AHB-Lite and AXI4-Lite alike): the
  target returns a response packet once the local subordinate has completed the
  write, and the initiator completes the bus write (`PREADY`, `HREADYOUT` or
  `B`) only after that response arrives. Write errors (`PSLVERR`, `HRESP`,
  `BRESP`) are therefore reported back to the manager.
- **Reads round-trip** a response packet through the mesh for all three.
- **No timeout** — correctness relies on the NoC returning exactly one response
  per request.

All NIs share the same mesh packet format, source-based response routing, and
single-outstanding-transaction discipline; they differ only in the local bus
protocol they speak and the payload field encoding. A given mesh instance
carries one payload encoding at a time, selected by the top-level
`PAYLOAD_WIDTH` parameter.

Every module is parameterized with `MAX_NI_PER_ROUTER` and a per-instance
`NI_ID`. When `MAX_NI_PER_ROUTER > 1` they add source/destination NI ID fields
to the packet (see [Packet Format](#packet-format)); when it is 1 the NI ID
fields collapse to zero width and add no overhead.

### niApbInitiator

Sits between an APB master and a router NI port. On every APB access phase it:
1. Decodes the address against a configurable address map (`ADDR_MAP`) to
   determine the destination router coordinates, and — when
   `MAX_NI_PER_ROUTER > 1` — the destination NI ID (`dstNiId`). All initiator
   NIs reject an `ADDR_MAP` at elaboration if two ranges overlap, a range is
   empty (`baseAddr > endAddr`), or a destination lies outside the mesh
   (`dstRow`/`dstCol >= GRID_WIDTH`) or port (`dstNiId >= MAX_NI_PER_ROUTER`).
2. Packs the APB fields (PADDR, PWDATA, PWRITE, PSTRB) into the payload.
3. Assembles the full packet with source coordinates (`SRC_ROW`/`SRC_COL`
   parameters), the decoded destination coordinates, and — when NI IDs are
   enabled — its own `NI_ID` as source NI ID plus the decoded destination NI ID.
4. Drives the packet into the mesh and stalls the APB bus until accepted.
5. Waits for the response packet from the target and completes the APB access
   on its arrival: `PRDATA` for reads, and `PSLVERR` for both reads and writes
   (writes are non-posted).
6. If the address misses the map (`!addrHit`), the APB transaction completes
   immediately with a `SLVERR` response and no packet is sent.

A small FSM (`ST_IDLE` → `ST_RESP`) tracks the outstanding request so it is not
re-sent while the initiator waits for its response.

### niApbTarget

Sits between a router NI port and an APB slave (this module is the APB master).
On receiving a request packet:
1. When `MAX_NI_PER_ROUTER > 1`, only accepts the packet if its destination NI
   ID matches this instance's `NI_ID`; otherwise the packet is left for another
   target on the same router port.
2. Extracts and latches the source coordinates (and source NI ID) from the
   incoming packet for response routing.
3. Unpacks the APB payload fields and latches them so they remain stable across
   APB phases.
4. Drives a full APB transaction through its FSM
   (`ST_IDLE` → `ST_APB_SETUP` → `ST_APB_ACCESS` → `ST_RESP`) to the local
   slave.
5. Assembles a response packet (reads and writes) with its own position as
   source (`MY_ROW`/`MY_COL`) and the original requester's coordinates as
   destination, carrying `PRDATA` (reads), the echoed `PWRITE`, and `PSLVERR`.
   When NI IDs are enabled it also echoes its own `NI_ID` as the response source
   NI ID and the requester's source NI ID as the response destination NI ID, so
   the reply is demuxed back to the correct initiator.

This dynamic source-based response routing allows multiple initiators — and
multiple NIs per router port — to coexist on the mesh without requiring
hardcoded return-path parameters.

### niAxiLiteInitiator

Sits between a local **AXI4-Lite manager** and a router NI port. It presents an
AXI4-Lite **subordinate** interface to the manager and forwards each read/write
transaction into the mesh as a request packet, then translates the returning
response packet back into an AXI4-Lite B or R response. It is the AXI4-Lite
counterpart of `niApbInitiator`.

#### What it does

- **Write (AW + W):** decodes `AWADDR` against the configurable address map
  (`ADDR_MAP`) to select the destination router (and, when
  `MAX_NI_PER_ROUTER > 1`, the destination NI ID), packs the AXI fields into the
  payload, forwards the request packet, waits for the write-completion packet,
  and then drives the `B` channel with the returned `BRESP`.
- **Read (AR):** forwards a request packet with the `WRITE` field cleared; when
  the response packet returns it drives the `R` channel with the captured
  `RDATA`/`RRESP`.
- **Decode miss:** if the address matches no map entry (`!addrHit`), the
  transaction still completes but returns a `DECERR` response and **no packet is
  injected** into the mesh (handled locally).

#### AXI-Lite payload

The AXI-Lite payload (`pa_noc::ty_AXI_LITE_PAYLOAD`) is 71 bits, encoded (MSB-first)
as:

```text
-------------------------------------------------------------------------------
|70            39|38             7|6      3|2      |1        0|
|ADDR (32 bits)  |DATA (32 bits)  |WSTRB   |WRITE  |RESP (2b) |
-------------------------------------------------------------------------------
```

`RESP` is zero on a request; on a response it carries the AXI response code
(`OKAY`/`SLVERR`/`DECERR`). On a read response `DATA` carries `RDATA`.

#### How it works (FSM)

A single FSM sequences each transaction so an AXI response is **never** asserted
before the transaction has actually completed at the far end:

```text
ST_IDLE
  ├─ write, hit  → ST_WR_SEND → ST_WR_WAIT → ST_WR_B → ST_IDLE
  ├─ write, miss → ST_WR_B (DECERR) → ST_IDLE
  ├─ read,  hit  → ST_RD_SEND → ST_RD_WAIT → ST_RD_R → ST_IDLE
  └─ read,  miss → ST_RD_R (DECERR) → ST_IDLE
```

- New work is accepted **only in `ST_IDLE`**, and only for one transaction at a
  time. A read is accepted on `ARVALID`; a write requires both `AWVALID` and
  `WVALID`; reads take priority over writes. The `*READY` outputs are gated by
  `ST_IDLE`, so a manager attempting a second access while one is in flight is
  back-pressured until the FSM returns to `ST_IDLE`. The NI therefore holds at
  most **one outstanding transaction**.
- `ST_WR_WAIT` / `ST_RD_WAIT` block until `i_routerToNiValid` — i.e. until the
  response packet returns. The `B`/`R` response is driven only from
  `ST_WR_B` / `ST_RD_R`, which are reachable only after that response has been
  observed, so response assertion is never speculative.
- There is **no timeout**: correctness relies on the NoC guaranteeing that every
  request packet eventually produces exactly one response packet.

#### Why requests can't be mixed up

Even when several managers at different routers target the **same** subordinate,
transactions and their responses stay cleanly separated by construction:

1. **Serialized at the target.** `niAxiLiteTarget` asserts ready only in its own
   `ST_IDLE`, so it consumes exactly one request packet at a time and completes
   its full AXI transaction (and response) before accepting another. Competing
   request packets are held in the mesh by router/FIFO back-pressure until the
   target is free.
2. **Arbitrated in the mesh.** Where two packets contend for the same router
   output link, that output's round-robin arbiter grants one and back-pressures
   the other — packets are serialized hop-by-hop rather than colliding.
3. **Source-routed responses.** Each request carries its originator's
   coordinates (`SrcRow`/`SrcCol`) and, when enabled, `srcNiId`. The target
   copies these into the response packet's destination fields, so each reply is
   routed back to exactly the initiator that issued it and demuxed to the
   correct NI via `dstNiId`.
4. **One outstanding transaction per initiator.** Because each initiator NI
   accepts new work only in `ST_IDLE` and waits in `ST_WR_WAIT`/`ST_RD_WAIT`
   for its own response, it can never confuse another initiator's reply with its
   own.

Note this guarantees **isolation**, not cross-manager ordering or atomicity:
arbitration order is not deterministic, and read-modify-write atomicity across
managers (if required) must be provided at a higher level.

### niAxiLiteTarget

Sits between a router NI port and a local **AXI4-Lite subordinate**. It receives
request packets from a remote initiator NI, unpacks the AXI4-Lite fields, and
drives a full AXI4-Lite transaction as the **manager** towards the subordinate,
then packs the result into a response packet routed back to the requester. It is
the AXI4-Lite counterpart of `niApbTarget`.

#### What it does

1. When `MAX_NI_PER_ROUTER > 1`, only accepts a request packet whose destination
   NI ID matches this instance's `NI_ID`; otherwise the packet is left for
   another target sharing the router port.
2. Extracts and latches the source coordinates (and source NI ID) from the
   incoming packet for response routing, and unpacks/latches the AXI payload
   (`ADDR`, `DATA`, `WSTRB`, `WRITE`) so the fields stay stable across all AXI
   phases.
3. **Write:** drives `AWADDR` and `WDATA`/`WSTRB` together, then captures
   `BRESP`.
4. **Read:** drives `ARADDR`, then captures `RDATA`/`RRESP`.
5. Assembles a response packet using its own position (`MY_ROW`/`MY_COL`) as the
   source and the original requester's coordinates as the destination, echoing
   `RDATA`/`RESP` (see the [AXI-Lite payload](#axi-lite-payload)). When NI IDs
   are enabled it also echoes its own `NI_ID` as response source NI ID and the
   requester's source NI ID as the response destination NI ID, so the reply is
   demuxed back to the correct initiator.

#### How it works (FSM)

A single FSM handles exactly one request at a time:

```text
ST_IDLE
  ├─ write → ST_WRITE → ST_B ───┐
  └─ read  → ST_AR → ST_R ──────┴→ ST_RESP → ST_IDLE
```

- New work is accepted **only in `ST_IDLE`**, gated by a completed router-to-NI
  handshake (`reqAccept = i_routerToNiValid && o_routerToNiReady`), and
  `o_routerToNiReady` is asserted only in `ST_IDLE`. A new request therefore
  cannot be consumed until the current one has driven its AXI transaction and
  pushed its response packet back into the mesh — this is the
  **single-outstanding** property that keeps concurrent transactions to a shared
  subordinate cleanly serialized.
- `ST_WRITE` presents `AW` and `W` together, as AXI requires: a manager must
  not wait for `AWREADY` before asserting `WVALID`, because a subordinate may
  wait for both valids before asserting `AWREADY` (e.g. the Xilinx AXI4-Lite
  template). Each valid drops once its own handshake completes, and the FSM
  moves to `ST_B` when both have completed.
- Both paths converge on `ST_RESP`, which blocks until `i_niToRouterReady`
  accepts the response packet. The response is emitted only after the local
  subordinate has actually completed the access, so it is never premature.
- There is **no timeout**: a subordinate that never completes a handshake parks
  the FSM and holds the shared router port busy.

This dynamic source-based response routing (shared with `niApbTarget`) lets
multiple initiators and multiple NIs per router port coexist on the mesh without
hardcoded return-path parameters.

### niAhbInitiator

Sits between a local **AHB-Lite manager** and a router NI port. It presents an
AHB-Lite **subordinate** interface to the manager and forwards each read/write
transaction into the mesh as a request packet, then translates the returning
response packet into the AHB-Lite data-phase response. It is the AHB-Lite
counterpart of `niApbInitiator`.

The NI models a minimal single-beat **AHB-Lite** (AMBA 3) subset: `HTRANS` is
used only as `IDLE`/`NONSEQ` (no bursts, `SEQ`/`BUSY` are not generated), the
1-bit `HRESP` (`OKAY`/`ERROR`) is used, and `HPROT`/`HMASTLOCK`/`HBURST` are
omitted. Because AHB-Lite is pipelined, the control information
(`HADDR`/`HTRANS`/`HWRITE`/`HSIZE`) is sampled in the address phase and `HWDATA`
one cycle later in the data phase.

#### What it does

- **Write:** non-posted. Decodes `HADDR` against the configurable address map
  (`ADDR_MAP`) to select the destination router (and, when
  `MAX_NI_PER_ROUTER > 1`, the destination NI ID), packs the AHB fields into the
  payload, forwards the request packet, and stalls the data phase until the
  write response packet returns; `HRESP` reflects the remote write status
  (same as the APB and AXI4-Lite NIs).
- **Read:** forwards a request packet with `HWRITE` cleared and stalls the data
  phase (`HREADYOUT` low) until the response packet returns with `HRDATA` and
  the response status.
- **Decode miss:** if the address matches no map entry (`!addrHit`), the access
  completes with a two-cycle AHB `ERROR` response and **no packet is injected**
  into the mesh (handled locally).

#### AHB-Lite payload

The AHB-Lite payload is `71` bits, encoded (MSB-first) as:

```text
-------------------------------------------------------------------------------
|70            39|38             7|6      5|4      2|1      |0        |
|HADDR (32 bits) |HDATA (32 bits) |HTRANS  |HSIZE   |HWRITE |HRESP    |
-------------------------------------------------------------------------------
```

`HDATA` carries `HWDATA` on a write request and `HRDATA` on a read response;
`HRESP` is zero on a request and carries the AHB-Lite response (`0 = OKAY`,
`1 = ERROR`) on a response. The fields are defined in
`pa_noc` as the packed struct `ty_AHB_PAYLOAD`.

#### How it works (FSM)

```text
ST_IDLE → ST_SETUP
  ├─ miss → ST_ERR1 → ST_ERR2 → ST_IDLE / ST_SETUP
  └─ hit  → ST_SEND → ST_WAIT → ST_OKAY / ST_ERR1 → ST_IDLE / ST_SETUP
```

- The address phase (`HSEL && HREADY && HTRANS[1]`) is sampled whenever
  `HREADYOUT` is high: in `ST_IDLE`, and in the completion cycle of the
  previous transfer (`ST_OKAY`/`ST_ERR2`), where a pipelined manager presents
  its next address. Either way the FSM enters the data phase; `ST_SETUP`
  captures `HWDATA` and routes to send or error.
- `ST_SEND` holds until the mesh accepts the request; reads and writes then
  wait in `ST_WAIT` for the response packet.
- Error responses use the AHB-Lite two-cycle sequence (`ST_ERR1`/`ST_ERR2`:
  `HREADYOUT=0,HRESP=1` then `HREADYOUT=1,HRESP=1`).
- The NI holds at most **one outstanding transaction** (non-pipelined) and has
  **no timeout**, relying on the NoC to return exactly one response per
  request.

### niAhbTarget

Sits between a router NI port and a local **AHB-Lite subordinate**. It receives
request packets from a remote initiator NI, unpacks the AHB-Lite fields, and
drives a full AHB-Lite transaction as the **manager** towards the subordinate,
then packs the result into a response packet routed back to the requester. It
is the AHB-Lite counterpart of `niApbTarget`.

#### What it does

1. When `MAX_NI_PER_ROUTER > 1`, only accepts a request packet whose destination
   NI ID matches this instance's `NI_ID`; otherwise the packet is left for
   another target sharing the router port.
2. Extracts and latches the source coordinates (and source NI ID) from the
   incoming packet for response routing, and unpacks/latches the AHB payload
   (`HADDR`, `HDATA`, `HWRITE`, `HSIZE`).
3. Drives the AHB address phase (`HTRANS = NONSEQ`, `HSEL`, `HADDR`, `HWRITE`,
   `HSIZE`) then the data phase (`HWDATA` for writes), capturing `HRDATA`/`HRESP`
   when the slave completes.
4. Assembles a response packet (reads and writes) using its own position
   (`MY_ROW`/`MY_COL`) as the source and the requester's coordinates as the
   destination, echoing `HRDATA`, `HWRITE` and `HRESP` in the payload. When NI
   IDs are enabled it also echoes its own `NI_ID` as response source NI ID and
   the requester's source NI ID as the response destination NI ID.

#### How it works (FSM)

```text
ST_IDLE → ST_ADDR → ST_DATA → ST_RESP → ST_IDLE
```

- New work is accepted **only in `ST_IDLE`** (gated by
  `reqAccept = i_routerToNiValid && o_routerToNiReady`), giving the same
  **single-outstanding** serialization as the APB/AXI targets.
- `ST_ADDR` drives the address phase and `ST_DATA` the data phase, each advancing
  on the slave's `HREADY`; the response is then sent in `ST_RESP`.
- There is **no timeout**: a subordinate that never asserts `HREADY` parks the
  FSM and holds the shared router port busy.

The concurrency/isolation guarantees described for the AXI-Lite NIs (serialized
at the target, arbitrated in the mesh, source-routed responses, one outstanding
transaction per initiator) apply identically to the AHB-Lite NIs.

## Design Notes

### No control/status registers (CSRs)

It is worth being explicit about what this NoC deliberately leaves out, since
other NoCs (e.g. [RaveNoC](https://github.com/aignacio/ravenoc)) expose a bank
of memory-mapped **control/status registers** per router. This design has **no
CSRs**. The reason is a difference in how the NoC is presented to the rest of
the system — it is useful to separate two layers:

- **Transport layer** — how data physically moves through the mesh (packets,
  XY routing, arbitration, FIFO flow control). Both this NoC and CSR-based NoCs
  have one.
- **Management layer** — a software-visible surface for *configuring and
  observing* the NoC (identity, interrupt policy, buffer/occupancy status).
  CSRs live here.

A NoC needs a management layer only when software is *in the loop* — i.e. when
the NoC is presented as a **programmable peripheral** that a CPU explicitly
drives. RaveNoC works this way: each router's NI is itself an AXI4 slave, and
software sends a packet by writing flits to a buffer address and receives one by
reading another. That model requires registers for everything that is not packet
data: router identity (version, X/Y coordinates), **interrupt control** (when to
raise an IRQ on packet arrival, masking, acknowledge), and **status** (write
buffer full, per-VC packet size to read). Multi-flit packets and virtual
channels make that per-VC status genuinely necessary.

This NoC is instead a **transparent interconnect**. Its NIs (`niApbInitiator`,
`niApbTarget`, and the AXI-Lite / AHB-Lite variants) translate an ordinary bus
transaction directly into a packet and back, so a local APB/AXI-Lite/AHB-Lite
manager simply sees a remote subordinate at a mapped address. There is no
software configuration step, no interrupt-driven packet delivery, and — with
single-beat packets and no virtual channels — no per-VC occupancy to report.
With nothing for a management layer to configure or observe, CSRs would add cost
without purpose, so they are intentionally omitted. The trade-off is that this
NoC cannot be *reprogrammed* at runtime (routing, addressing and topology are
fixed by parameters at elaboration time); a CSR-based NoC accepts extra area and
complexity in exchange for that runtime flexibility.

## Sharing a router port: multiple NIs per router

The mesh exposes exactly **one NI port per router**. To attach more than one bus
agent (APB, AXI-Lite or AHB-Lite, in any mix) to a single router, the design
keeps three concerns strictly decoupled:

| Layer | Concern | Owned by | Mechanism |
|-------|---------|----------|-----------|
| Routing | "for this address, which router + endpoint?" | **Initiator only** | `ADDR_MAP` (`baseAddr/endAddr → dstRow/dstCol/dstNiId`) |
| Endpoint select | "which NI on a shared router port?" | **Network** | `NI_ID` field (`srcNiId`/`dstNiId`) in the packet |
| Local decode | "which local slave behind a target?" | **Target only** | a *separate* local address decoder |

A key invariant follows: **initiators and targets never share an address map.**
The routing address map lives exclusively inside the initiator NI (e.g.
`niApbInitiator`); a target NI (e.g. `niApbTarget`) only knows its own identity
(`MY_ROW`/`MY_COL`/`NI_ID`) and never consults a map. This holds for all three
protocol families.

### niRouterPort

`niRouterPort` connects up to `MAX_NI_PER_ROUTER` local NIs (any mix of
initiators and targets, each with a unique `NI_ID`) to a router's single NI
port:

- **Ingress (NI → router):** a round-robin arbiter grants one local NI per
  cycle and advances priority after each accepted transfer, so no NI is starved.
- **Egress (router → NI):** the incoming packet is demultiplexed to exactly one
  local NI using its destination `NI_ID` field
  (bits `[2*COORD_WIDTH +: NI_ID_WIDTH]`).

`NI_ID` is **per-router-port-local**: `srcNiId` identifies the endpoint within
the source router and `dstNiId` within the destination router. Responses route
back purely by the echoed `NI_ID`, so no address map is needed on the return
path. When `MAX_NI_PER_ROUTER == 1` the module is a transparent pass-through
with no arbitration or demux overhead.

## Mixed protocols: target-side protocol conversion

The base NI matrix requires an initiator and its target to speak the **same**
bus protocol (an APB master reaches an APB slave, AXI reaches AXI, etc.). To let
a manager of one protocol reach a subordinate of a **different** protocol —
e.g. an AXI4-Lite CPU, an AHB-Lite DMA and an APB IO block all sharing a single
APB peripheral — the design adds a thin **protocol-conversion layer at the
target**, leaving the initiators, the fabric, and the base NIs untouched.

The approach has three parts: initiators keep sending their **native** payload,
each packet is tagged with a small **protocol opcode**, and the destination node
decodes that opcode and converts to the peripheral's protocol with a
**per-protocol target NI + bridge** chain.

### Protocol opcode

A 2-bit opcode identifies the initiator's protocol, defined in `pa_noc`:

```systemverilog
localparam int unsigned PROTOCOL_WIDTH = 2;
typedef enum logic [PROTOCOL_WIDTH-1:0]
{ PROTO_AXI_LITE = 2'd0
, PROTO_AHB      = 2'd1
, PROTO_APB      = 2'd2
} ty_PROTOCOL;
```

The opcode is **prepended above the payload** (it occupies the top
`PROTOCOL_WIDTH` bits of the packet). Because the routing fields — source and
destination coordinates — stay in the LSBs, the router never sees the opcode and
XY routing is completely unaffected: the opcode simply rides along as extra
payload. Carrying it costs `PROTOCOL_WIDTH` extra bits, applied by widening the
fabric `PAYLOAD_WIDTH` at the top level:

$$\text{fabric PAYLOAD\_WIDTH} = \text{(padded native payload)} + \text{PROTOCOL\_WIDTH}$$

At an initiator node the opcode is concatenated onto the native NI packet
(`{PROTO_x, ni_niToRouter}`); at the target node it is stripped back off before
the packet is handed to a base target NI, and re-attached on the response so the
reply routes home in the same encoding.

### Future-proof payload padding

Native payloads differ in width (APB = 69 bits, AXI-Lite / AHB-Lite = 71 bits),
and a mixed-protocol mesh must carry whichever is present on one common bus. To
support this — and to leave headroom for a future wider protocol — every NI's
`PAYLOAD_WIDTH` is now a **parameter** (defaulting to its native width) rather
than a hard localparam. When it is overridden to a larger fabric width, the NI
**zero-pads** its native fields into the LSBs and leaves the upper bits zero; the
pack uses an explicit `PAYLOAD_WIDTH'({…})` cast so widening is lint-clean (no
`WIDTHEXPAND`). A given mesh still carries exactly one payload width, chosen at
elaboration — the padding just decouples that width from any single protocol's
native size.

### Target wrapper

Each peripheral protocol has a **target wrapper** that presents the fabric NI
port on one side and the local peripheral bus on the other:

| Wrapper | Peripheral bus | Instantiates (per initiator protocol) |
|---------|----------------|----------------------------------------|
| `apbTargetBridge` | APB | `niAxiLiteTarget`+`axiLiteToApbBridge`, `niAhbTarget`+`ahbToApbBridge`, `niApbTarget` (direct) |
| `ahbTargetBridge` | AHB-Lite | `niAxiLiteTarget`+`axiLiteToAhbBridge`, `niApbTarget`+`apbToAhbBridge`, `niAhbTarget` (direct) |
| `axiTargetBridge` | AXI4-Lite | `niAhbTarget`+`ahbToAxiLiteBridge`, `niApbTarget`+`apbToAxiLiteBridge`, `niAxiLiteTarget` (direct) |

Inside a wrapper:
1. **Decode** the opcode from the top `PROTOCOL_WIDTH` bits of the incoming
   fabric packet, and present the remaining low bits (the base NI packet) to all
   three per-protocol target NIs.
2. **Demux** the request to the target NI matching the opcode (the other two see
   no valid request), which unpacks the native payload and drives its native bus.
3. **Convert** that native bus to the peripheral's protocol through the matching
   bridge — except the initiator whose protocol already equals the peripheral's,
   which connects **directly** with no bridge.
4. **Mux** the active source onto the single peripheral bus, and re-tag the
   response packet with the active protocol's opcode so it routes back to the
   originating initiator in its own encoding.

The wrapper serves **one transaction at a time**: a `busy` flag latches the
active protocol on accept, holds `o_routerToNiReady` low so no further packet is
taken while busy, and clears when the active target NI returns to idle (after it
has driven the peripheral bus and emitted its response). Only the
active target NI's response-ready is forwarded, so exactly one source drives the
shared peripheral bus and response channel.

Each wrapper takes `MAX_NI_PER_ROUTER` and `NI_ID` and forwards them to its
three target NIs, so its packet carries the NI-ID fields below the opcode and a
wrapper can share a router with other NIs behind
[`niRouterPort`](#sharing-a-router-port-multiple-nis-per-router).

### Protocol bridges

Six single-beat, single-outstanding bridge modules do the actual bus-to-bus
translation. Each presents a **subordinate** interface on the initiator-protocol
side (driven by the corresponding base target NI acting as manager) and a
**manager** interface on the peripheral side:

| Bridge | From (subordinate) | To (manager) | Notable mapping |
|--------|--------------------|--------------|-----------------|
| `axiLiteToApbBridge` | AXI4-Lite | APB | `WSTRB`→`PSTRB`, `PSLVERR`→`BRESP`/`RRESP` |
| `ahbToApbBridge` | AHB-Lite | APB | `HSIZE`→`PSTRB`, `PSLVERR`→`HRESP` |
| `axiLiteToAhbBridge` | AXI4-Lite | AHB-Lite | `WSTRB`→`HSIZE`/`HADDR[1:0]`, `HRESP`→`BRESP`/`RRESP` |
| `apbToAhbBridge` | APB | AHB-Lite | `PSTRB`→`HSIZE`/`HADDR[1:0]`, `HRESP`→`PSLVERR` |
| `ahbToAxiLiteBridge` | AHB-Lite | AXI4-Lite | `HSIZE`→`WSTRB`, `BRESP`/`RRESP`→`HRESP` |
| `apbToAxiLiteBridge` | APB | AXI4-Lite | `PSTRB`→`WSTRB`, `BRESP`/`RRESP`→`PSLVERR` |

Each bridge is a small FSM that accepts one access, runs the destination
protocol's phase sequence (e.g. APB `SETUP`→`ACCESS`, or the AXI
`AW`/`W`/`B` and `AR`/`R` channels), and returns the response — stalling the
subordinate side (e.g. AHB `HREADYOUT` low, or APB `PREADY` low) until the
manager side completes. Sub-word sizing is reconstructed from whichever field
the source protocol provides (`HSIZE`, `WSTRB`, or `PSTRB`), since each protocol
encodes "which byte lanes are live" differently.

Together the three wrappers and six bridges give the full **3×3 initiator ×
peripheral** interoperability matrix (any of AXI-Lite / AHB-Lite / APB reaching
any of AXI-Lite / AHB-Lite / APB), while the mesh, routing, and base NIs remain
protocol-agnostic.

## Multiple clock domains: asynchronous NI clocking

By default the whole design shares one `i_clk`. To let initiators and targets
run at frequencies unrelated to each other and to the fabric, the clock-domain
crossing (CDC) is placed at the **NI boundary** while the mesh stays a single
(fabric) clock domain. Each network interface is decoupled from its router port
by a `cdcNiBridge`, so only the two packet streams on that leg cross clocks — the
routers, arbiters, and base NIs are untouched.

### `asyncFifo`

A dual-clock FIFO in the style of Clifford Cummings' *"Simulation and Synthesis
Techniques for Asynchronous FIFO Design"* (SNUG 2002). Data is written in the
`i_writeClk` domain and read in the `i_readClk` domain; Gray-coded read/write pointers
cross between the domains through two-flop synchronisers, and the extra pointer
MSB disambiguates full from empty. The read side is **first-word-fall-through**:
whenever `o_empty` is low, `o_readData` already holds the head entry, so the FIFO
plugs straight into a ready/valid handshake (`i_readEn` advances the head only on
an accepted transfer). Parameters are `DATA_W` and `ADDR_W` (depth `2**ADDR_W`).

### `cdcNiBridge`

One CDC bridge sits on a single NI leg and instantiates two `asyncFifo`s:

- **ingress** (NI → fabric): written in the NI domain, read in the fabric domain.
- **egress** (fabric → NI): written in the fabric domain, read in the NI domain.

The ready/valid handshake maps directly onto the FIFO flags — `ready` is the
negation of the destination-side `full`, `valid` is the negation of the
source-side `empty` — so no extra control logic is needed. The bridge takes both
clock/reset pairs (`i_niClk`/`i_niArst_n`, `i_fabClk`/`i_fabArst_n`) and exposes
an NI-side ready/valid group and a fabric-side (`*Fab`) ready/valid group.

### Multiple NIs per router

When several NIs share one router through
[`niRouterPort`](Architecture#sharing-a-router-port-multiple-nis-per-router), the
arbiter and NI-ID demux inside `niRouterPort` are themselves fabric-clocked, so
the CDC must sit **per NI, in front of `niRouterPort`** — one `cdcNiBridge` on
each of its local-NI-side ports. Every NI sharing the router then keeps an
independent frequency, while `niRouterPort` and the router remain entirely in the
fabric clock domain. A single async FIFO placed between `niRouterPort` and the
router would instead force all shared NIs onto one common clock, so it is avoided.

