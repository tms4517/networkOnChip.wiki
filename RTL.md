# RTL

## Module Hierarchy

The RTL is split into a package plus three folders: `rtl/fabric/` (mesh,
routers and CDC primitives), `rtl/ni/` (network interfaces) and `rtl/bridge/`
(target-side protocol conversion). `rtl/noc.f` lists the package, fabric and
NI sources; bridge files are added separately when a mixed-protocol mesh needs
them.

**Package**

- **[pa_noc.sv](https://github.com/tms4517/networkOnChip/blob/main/rtl/pa_noc.sv):** Package containing shared NoC parameters, type definitions, and packet-field constants used across the RTL.

**Fabric (`rtl/fabric/`)**

- **[noc.sv](https://github.com/tms4517/networkOnChip/blob/main/rtl/fabric/noc.sv):** Top-level NoC wrapper that instantiates and configures the mesh fabric and external interfaces.

- **[mesh.sv](https://github.com/tms4517/networkOnChip/blob/main/rtl/fabric/mesh.sv):** Builds the 2D router array and wires router-to-router links (North/South/East/West).

- **[router.sv](https://github.com/tms4517/networkOnChip/blob/main/rtl/fabric/router.sv):** Per-node router datapath with 5 ingress channels (NI + 4 neighbors), 5 egress channels, per-input XY routing decode, one arbiter per output (5x5 crossbar), and registered handshake-based outputs that each forward one packet per cycle.

- **[arbiter.sv](https://github.com/tms4517/networkOnChip/blob/main/rtl/fabric/arbiter.sv):** Arbiter for one router output. Grants one of the input FIFOs requesting that output, multiplexes its packet, and pops the granted FIFO when the packet is loaded into the output register. A router instantiates five.

- **[roundRobinArbiter.sv](https://github.com/tms4517/networkOnChip/blob/main/rtl/fabric/roundRobinArbiter.sv):** Fair grant generator used by `arbiter.sv`; rotates priority after acknowledged loads and holds grant stable until acknowledged.

- **[synchronousFifo.sv](https://github.com/tms4517/networkOnChip/blob/main/rtl/fabric/synchronousFifo.sv):** Parameterized single-clock FIFO used at router inputs for buffering and backpressure, with pointer-based full/empty detection.

- **[asyncFifo.sv](https://github.com/tms4517/networkOnChip/blob/main/rtl/fabric/asyncFifo.sv):** Dual-clock first-word-fall-through FIFO (Gray-coded pointers, two-flop synchronisers) used for clock-domain crossing.

- **[cdcNiBridge.sv](https://github.com/tms4517/networkOnChip/blob/main/rtl/fabric/cdcNiBridge.sv):** Two `asyncFifo`s (NI→fabric and fabric→NI) that let an NI run on a clock unrelated to the fabric clock.

**Network interfaces (`rtl/ni/`)**

- **[niApbInitiator.sv](https://github.com/tms4517/networkOnChip/blob/main/rtl/ni/niApbInitiator.sv):** APB-master-side network interface. Accepts APB transactions, performs address-map lookup to determine destination coordinates, packs the APB fields into a NoC packet with embedded source coordinates (`SRC_ROW`/`SRC_COL`), and drives the packet into the mesh. It then waits for the response packet (PRDATA/PSLVERR for reads, PSLVERR for writes — writes are non-posted).

- **[niApbTarget.sv](https://github.com/tms4517/networkOnChip/blob/main/rtl/ni/niApbTarget.sv):** APB-slave-side network interface. Receives request packets from the mesh, extracts source coordinates and APB fields, drives APB transactions to the local slave, and assembles a response packet (reads and writes) routed back to the original initiator using the extracted source coordinates. Parameterized with `MY_ROW`/`MY_COL` to identify its own position for the response packet's source field.

- **[niAxiLiteInitiator.sv](https://github.com/tms4517/networkOnChip/blob/main/rtl/ni/niAxiLiteInitiator.sv):** AXI4-Lite counterpart of `niApbInitiator`. Presents an AXI4-Lite subordinate interface to a local manager and returns `B`/`R` only after the response packet arrives.

- **[niAxiLiteTarget.sv](https://github.com/tms4517/networkOnChip/blob/main/rtl/ni/niAxiLiteTarget.sv):** AXI4-Lite counterpart of `niApbTarget`. Drives a local AXI4-Lite subordinate and returns a response packet for both reads and writes.

- **[niAhbInitiator.sv](https://github.com/tms4517/networkOnChip/blob/main/rtl/ni/niAhbInitiator.sv):** AHB-Lite counterpart of `niApbInitiator`. Writes are non-posted; reads and writes stall the data phase until the response packet returns.

- **[niAhbTarget.sv](https://github.com/tms4517/networkOnChip/blob/main/rtl/ni/niAhbTarget.sv):** AHB-Lite counterpart of `niApbTarget`. Drives a local AHB-Lite subordinate; returns a response packet for reads and writes.

- **[niRouterPort.sv](https://github.com/tms4517/networkOnChip/blob/main/rtl/ni/niRouterPort.sv):** Shared-port multiplexer that lets up to `MAX_NI_PER_ROUTER` local network interfaces (any mix of initiators/targets) share a router's single NI port. Ingress (NI→router) uses a round-robin arbiter; egress (router→NI) demultiplexes each incoming packet to one local NI by its destination `NI_ID` field. Degenerates to a transparent pass-through when `MAX_NI_PER_ROUTER == 1`.

**Protocol bridges (`rtl/bridge/`)**

- **[apbTargetBridge.sv](https://github.com/tms4517/networkOnChip/blob/main/rtl/bridge/apbTargetBridge.sv), [ahbTargetBridge.sv](https://github.com/tms4517/networkOnChip/blob/main/rtl/bridge/ahbTargetBridge.sv), [axiTargetBridge.sv](https://github.com/tms4517/networkOnChip/blob/main/rtl/bridge/axiTargetBridge.sv):** Target wrappers for an APB, AHB-Lite or AXI4-Lite peripheral in a mixed-protocol mesh. Each decodes the packet's protocol opcode, steers it to the matching target NI and bridge, and muxes the result onto the single peripheral bus.

- **[axiLiteToApbBridge.sv](https://github.com/tms4517/networkOnChip/blob/main/rtl/bridge/axiLiteToApbBridge.sv), [ahbToApbBridge.sv](https://github.com/tms4517/networkOnChip/blob/main/rtl/bridge/ahbToApbBridge.sv), [axiLiteToAhbBridge.sv](https://github.com/tms4517/networkOnChip/blob/main/rtl/bridge/axiLiteToAhbBridge.sv), [apbToAhbBridge.sv](https://github.com/tms4517/networkOnChip/blob/main/rtl/bridge/apbToAhbBridge.sv), [ahbToAxiLiteBridge.sv](https://github.com/tms4517/networkOnChip/blob/main/rtl/bridge/ahbToAxiLiteBridge.sv), [apbToAxiLiteBridge.sv](https://github.com/tms4517/networkOnChip/blob/main/rtl/bridge/apbToAxiLiteBridge.sv):** Single-beat bus-to-bus converters used inside the target wrappers (see [Protocol bridges](https://github.com/tms4517/networkOnChip/wiki/Architecture#protocol-bridges)).

## Mesh

![mesh_topology](docs/mesh_topology.svg)

The mesh is a parameterized 2D grid of routers with dimensions
`GRID_WIDTH x GRID_WIDTH` (default `4 x 4`)

Each router has local Network Interface (NI) ingress/egress (not shown in diagram above) plus four neighbour
ports (`North`, `South`, `East`, `West`) that use ready/valid handshakes:

- Data and `valid` propagate in the direction of travel.
- `ready` propagates in the opposite direction to provide backpressure.

Internal links are wired between adjacent routers in both dimensions:

- North-South channels connect row `r` with `r-1`/`r+1`.
- East-West channels connect column `c` with `c-1`/`c+1`.

Boundary routers are explicitly tied off (no wraparound links):

- Top row has no North input.
- Bottom row has no South input.
- Left column has no West input.
- Right column has no East input.

## Routers

![router](docs/router_per_output_arb.svg)

Each router has 5 ingress channels and 5 egress channels:
`NI`, `North`, `South`, `East`, and `West`.

Each ingress source is associated with 3 I/O signals:

1. `i_<>`: packet data bus entering the router from NI or a neighboring router.
2. `i_<>Valid`: asserted by the sender when `i_<>` holds a valid packet.
3. `o_<>Ready`: asserted by this router when it can accept a packet on that
	ingress (i.e input FIFO is not full).

Each egress destination is associated with 3 I/O signals:

1. `o_<>`: packet data bus leaving the router toward NI or a neighboring router.
2. `o_<>Valid`: asserted by this router when `o_<>` carries a valid packet.
3. `i_<>Ready`: asserted by the receiver when it is ready to consume the
	outgoing packet.

A transfer occurs only when `Valid` and `Ready` are both high in the same
cycle. This handshake allows backpressure to propagate through the mesh without
losing packets.

### Ingress Buffering

Each of the 5 ingress ports feeds its own independent `synchronousFifo`. In the
diagram above, the five FIFOs are drawn as one stack (`N = 5`) and buses carry
one entry per port (`[5]`). The flow of packets to the FIFOs is as follows:

1. **Ingress → FIFO write:**
   - Each ingress port (e.g., `i_ni`, `i_north`, etc.) delivers a packet
     (`i_<>`) plus a valid signal (`i_<>Valid`).
   - The router asserts `o_<>Ready = !fifoFull` to indicate it can accept data.
   - When `i_<>Valid && o_<>Ready` are both high, the packet is written into
     the corresponding FIFO at the rising clock edge.

2. **FIFO output → XY route decode:**
   - Each FIFO outputs:
     - `fifoReadData`: the head-of-line (oldest) packet.
     - `fifoHasPacket`: asserted when FIFO is non-empty.
   - The destination row/column of every head packet is compared with
     `ROUTER_ROW`/`ROUTER_COL`, giving a request for exactly one output.
   - The requests are regrouped per output (`requestToOutput[output][input]`)
     so each output's arbiter sees the input FIFOs that want it.

### Arbitration

**One arbiter per output:**
   - Each output (`NI`, `North`, `South`, `East`, `West`) has its own
     `arbiter`. The five arbiters work in parallel, so packets heading to
     different outputs are forwarded in the same cycle.
   - Each arbiter uses a round-robin policy (via `roundRobinArbiter`) to grant
     one of the input FIFOs requesting its output, ensuring fairness between
     inputs that compete for the same output.
   - The granted FIFO head is multiplexed onto `o_packet`, and
     `o_packetIsValid` is asserted while the granted FIFO still requests this
     output.
   - While the output is stalled, the grant is held (not rotated), so the same
     packet stays selected.

**Output register and FIFO pop:**
   - `outputLoad = outputPacketIsValid && (!o_<>Valid || i_<>Ready)`: the
     granted packet is loaded into the output register when the register is
     empty, or is being emptied by a handshake in the same cycle.
   - `outputLoad` acknowledges the arbiter (`i_load`), which rotates the
     round-robin priority and pops the granted FIFO (`o_fifoReadEn`). Each FIFO
     is popped by at most one output, because its head requests one output.
   - The packet then waits in the output register until
     `o_<>Valid && i_<>Ready`. Because a new packet is loaded in the same cycle
     the register empties, each output forwards one packet per cycle.

**Arbitration timeline (conceptual), per output:**
1. One or more FIFO heads request the output.
2. Round-robin chooses one requester as `grant`.
3. The selected FIFO head appears on `o_packet`, and `o_packetIsValid=1`.
4. If the output register is full and not being emptied, `outputLoad=0`: grant
   is held and no FIFO is popped.
5. Otherwise `outputLoad=1`: the packet moves into the output register, the
   granted FIFO pops, and round-robin advances.

**Example: Ingress Valid to Egress Handshake**

The timing below shows one packet entering from NI (`i_niValid`) and being
routed to the East port. It includes one cycle of downstream backpressure
(`i_eastReady=0`) to show the packet waiting in the East output register.

![ingress_flow](docs/ingressToEgress.svg)

<!-- ```wavedrom
{ "signal": [
  {"name":"clk",                        "wave":"p......."},
  {"name":"i_niValid",                  "wave":"010....."},
  {"name":"o_niReady",                  "wave":"1......."},
  {"name":"niFifoWriteEn",              "wave":"010....."},
  {"name":"niFifoHasPacket",            "wave":"0.1.0..."},
  {"name":"requestToOutput[EAST][NI]",  "wave":"0.1.0..."},
  {"name":"outputPacketIsValid[EAST]",  "wave":"0..10..."},
  {"name":"outputLoad[EAST]",           "wave":"0..10..."},
  {"name":"fifoReadEn[NI]",             "wave":"0..10..."},
  {"name":"o_eastValid",                "wave":"0...1.0."},
  {"name":"i_eastReady",                "wave":"0....10."}
],
  "head": {"tick": 0}
}
``` -->

Cycle-by-cycle explanation:

1. **Cycle 1 (ingress handshake):** `i_niValid=1` and `o_niReady=1`, so
  `niFifoWriteEn=1` and the packet is written into NI FIFO at the clock edge.
2. **Cycle 2 (route decode):** `niFifoHasPacket=1`; the head packet's
  destination is east of this router, so it requests the East output
  (`requestToOutput[EAST][NI]=1`).
3. **Cycle 3 (grant and load):** the East arbiter grants NI, so
  `outputPacketIsValid[EAST]=1`. The East output register is empty, so
  `outputLoad[EAST]=1`: the packet is loaded into the register and the NI FIFO
  is popped (`fifoReadEn[NI]=1`) at the edge.
4. **Cycle 4 (egress valid, stalled):** `o_eastValid=1`, but `i_eastReady=0`;
  the packet waits in the output register.
5. **Cycle 5 (accepted transfer):** `o_eastValid=1` and `i_eastReady=1` in the
  same cycle; the packet is transferred. Had another packet been waiting for
  East, it would have been loaded in this same cycle.

Notes:

- `niFifoWriteEn` is not a top-level port; it is the internal write-enable
  condition (`i_niValid && o_niReady`) shown for clarity.
- The FIFO is popped when the packet moves into the output register, not on
  the egress handshake; the output register holds the packet during
  backpressure, so no packet is lost.
- While East is stalled, the other four outputs keep forwarding.
