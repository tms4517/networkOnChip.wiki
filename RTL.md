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

- **[router.sv](https://github.com/tms4517/networkOnChip/blob/main/rtl/fabric/router.sv):** Per-node router datapath with 5 ingress channels (NI + 4 neighbors), 5 egress channels, deterministic XY routing decode, and handshake-based forwarding.

- **[arbiter.sv](https://github.com/tms4517/networkOnChip/blob/main/rtl/fabric/arbiter.sv):** Selects one non-empty input FIFO per cycle, multiplexes its packet, and generates FIFO pop enables only after downstream acceptance.

- **[roundRobinArbiter.sv](https://github.com/tms4517/networkOnChip/blob/main/rtl/fabric/roundRobinArbiter.sv):** Fair grant generator used by `arbiter.sv`; rotates priority after acknowledged transfers and holds grant stable until acknowledged.

- **[synchronousFifo.sv](https://github.com/tms4517/networkOnChip/blob/main/rtl/fabric/synchronousFifo.sv):** Parameterized single-clock FIFO used at router inputs for buffering and backpressure, with pointer-based full/empty detection.

- **[asyncFifo.sv](https://github.com/tms4517/networkOnChip/blob/main/rtl/fabric/asyncFifo.sv):** Dual-clock first-word-fall-through FIFO (Gray-coded pointers, two-flop synchronisers) used for clock-domain crossing.

- **[cdcNiBridge.sv](https://github.com/tms4517/networkOnChip/blob/main/rtl/fabric/cdcNiBridge.sv):** Two `asyncFifo`s (NI→fabric and fabric→NI) that let an NI run on a clock unrelated to the fabric clock.

**Network interfaces (`rtl/ni/`)**

- **[niApbInitiator.sv](https://github.com/tms4517/networkOnChip/blob/main/rtl/ni/niApbInitiator.sv):** APB-master-side network interface. Accepts APB transactions, performs address-map lookup to determine destination coordinates, packs the APB fields into a NoC packet with embedded source coordinates (`SRC_ROW`/`SRC_COL`), and drives the packet into the mesh. For reads, it waits for a response packet carrying PRDATA.

- **[niApbTarget.sv](https://github.com/tms4517/networkOnChip/blob/main/rtl/ni/niApbTarget.sv):** APB-slave-side network interface. Receives request packets from the mesh, extracts source coordinates and APB fields, drives APB transactions to the local slave, and for reads assembles a response packet routed back to the original initiator using the extracted source coordinates. Parameterized with `MY_ROW`/`MY_COL` to identify its own position for the response packet's source field.

- **[niAxiLiteInitiator.sv](https://github.com/tms4517/networkOnChip/blob/main/rtl/ni/niAxiLiteInitiator.sv):** AXI4-Lite counterpart of `niApbInitiator`. Presents an AXI4-Lite subordinate interface to a local manager and returns `B`/`R` only after the response packet arrives.

- **[niAxiLiteTarget.sv](https://github.com/tms4517/networkOnChip/blob/main/rtl/ni/niAxiLiteTarget.sv):** AXI4-Lite counterpart of `niApbTarget`. Drives a local AXI4-Lite subordinate and returns a response packet for both reads and writes.

- **[niAhbInitiator.sv](https://github.com/tms4517/networkOnChip/blob/main/rtl/ni/niAhbInitiator.sv):** AHB-Lite counterpart of `niApbInitiator`. Writes are posted; reads stall the data phase until the response packet returns.

- **[niAhbTarget.sv](https://github.com/tms4517/networkOnChip/blob/main/rtl/ni/niAhbTarget.sv):** AHB-Lite counterpart of `niApbTarget`. Drives a local AHB-Lite subordinate; returns a response packet for reads only.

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

![ingress_flow](docs/ingress_flow.svg)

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
diagram above, only a single ingress source and FIFO has been shown. The flow of packets to the FIFOs is as follows:

1. **Ingress → FIFO write:**
   - Each ingress port (e.g., `i_ni`, `i_north`, etc.) delivers a packet
     (`i_<>`) plus a valid signal (`i_<>Valid`).
   - The router asserts `o_<>Ready = !fifoFull` to indicate it can accept data.
   - When `i_<>Valid && o_<>Ready` are both high, the packet is written into
     the corresponding FIFO at the rising clock edge.

2. **FIFO output → Arbiter inputs:**
   - Each FIFO outputs:
     - `fifoReadData`: the head-of-line (oldest) packet.
     - `fifoHasPacket`: asserted when FIFO is non-empty.
   - All five `fifoHasPacket` signals are collected and presented to a single
     `arbiter` module as a request vector.
   - All five `fifoReadData` buses are also multiplexed to the arbiter.

### Arbitration

**Arbiter selection:**
   - The arbiter uses a round-robin policy to select one input FIFO per cycle
     (via `roundRobinArbiter`), ensuring fairness across all five ingress
     sources.
   - A grant identifies exactly one FIFO whose head-of-line packet is presented
     on the shared `packet` bus.
   - While downstream is stalled, the grant is held (not rotated), so the same
     packet remains selected and visible.
   - The grant rotates only after an acknowledged transfer (`Valid && Ready`),
     which prevents skipping over blocked traffic and preserves fairness.
   - For the granted FIFO, the arbiter:
     - Multiplexes its `fifoReadData` onto the output `packet` bus.
     - Asserts `o_packetIsValid` (only if the granted FIFO is non-empty).
     - Asserts one-hot `fifoReadEn` only when `i_arbiterReady` is high.
   - Because `fifoReadEn` is gated by `i_arbiterReady`, a FIFO entry is popped
     only when the packet is actually accepted by an output interface, avoiding
     premature pops during backpressure.

**Arbitration timeline (conceptual):**
1. One or more FIFOs have `fifoHasPacket=1`.
2. Round-robin chooses one requester as `grant`.
3. The selected FIFO head appears on `packet`, and `o_packetIsValid=1`.
4. If no egress handshake occurs, `i_arbiterReady=0`: grant is held and no FIFO
   is popped.
5. When an egress handshake occurs, `i_arbiterReady=1`: the granted FIFO pops,
   and round-robin advances for the next arbitration.

Only the selected egress asserts its `o_<>Valid`; all other egress valids remain
deasserted for that packet, so one packet targets one output port at a time.

**Example: Ingress Valid to Egress Handshake**

The timing below shows one packet entering from NI (`i_niValid`) and being
routed to the East port. It includes one cycle of downstream backpressure
(`i_eastReady=0`) to show how the arbiter holds grant and delays FIFO pop until
an actual transfer.

![ingress_flow](docs/ingressToEgress.svg)

<!-- ```wavedrom
{ "signal": [
  {"name":"clk",             "wave":"p......"},
  {"name":"i_niValid",        "wave":"01....."},
  {"name":"o_niReady",        "wave":"1......"},
  {"name":"niFifoWriteEn",    "wave":"01....."},
  {"name":"niFifoHasPacket",  "wave":"0.1...."},
  {"name":"grant[NI]",        "wave":"0..1..."},
  {"name":"packetIsValid",    "wave":"0..1..."},
  {"name":"o_eastValid",      "wave":"0...11."},
  {"name":"i_eastReady",      "wave":"0...01."},
  {"name":"packetForwarded",  "wave":"0....10"},
  {"name":"fifoReadEn[NI]",   "wave":"0....10"}
],
  "head": {"text":"C0   C1   C2   C3   C4   C5   C6"}
}
``` -->

Cycle-by-cycle explanation:

1. **C1 (ingress handshake):** `i_niValid=1` and `o_niReady=1`, so
  `niFifoWriteEn=1` and the packet is written into NI FIFO at the clock edge.
2. **C2 (packet becomes requestable):** `niFifoHasPacket=1`; the arbiter can
  now select NI.
3. **C3 (arbiter selects NI):** `grant[NI]=1` and `packetIsValid=1`, so the
  selected packet is now presented to routing logic.
4. **C4 (egress valid, still stalled):** East is the selected direction, so
  `o_eastValid=1`, but `i_eastReady=0`; no transfer completes yet.
5. **C5 (accepted transfer):** `o_eastValid=1` and `i_eastReady=1` in the same
  cycle; router asserts `packetForwarded=1`.
6. **C5 consequence for arbiter/FIFO:** `packetForwarded` drives arbiter
  ready/ack, so `fifoReadEn[NI]=1` in this accepted-transfer cycle and the NI
  FIFO is popped at the edge.
7. **C6 onward (next arbitration):** after the acknowledged transfer, the
  round-robin arbiter can rotate to the next requester.

Notes:

- `niFifoWriteEn` is not a top-level port; it is the internal write-enable
  condition (`i_niValid && o_niReady`) shown for clarity.
- In this specific waveform, `i_niValid` remains high after C1 (`01.....`),
  so additional ingress writes could occur while `o_niReady` stays high.
- `packetForwarded` and `fifoReadEn[NI]` pulse only on the real egress
  ready/valid handshake, which is why blocked egress does not pop FIFO data.
