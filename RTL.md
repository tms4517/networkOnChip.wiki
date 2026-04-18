# RTL

## Module Hierarchy

- **[pa_noc.sv](https://github.com/tms4517/networkOnChip/blob/main/rtl/pa_noc.sv):** Package containing shared NoC parameters, type definitions, and packet-field constants used across the RTL.

- **[noc.sv](https://github.com/tms4517/networkOnChip/blob/main/rtl/noc.sv):** Top-level NoC wrapper that instantiates and configures the mesh fabric and external interfaces.

- **[mesh.sv](https://github.com/tms4517/networkOnChip/blob/main/rtl/mesh.sv):** Builds the 2D router array and wires router-to-router links (North/South/East/West).

- **[router.sv](https://github.com/tms4517/networkOnChip/blob/main/rtl/router.sv):** Per-node router datapath with 5 ingress channels (NI + 4 neighbors), 5 egress channels, deterministic XY routing decode, and handshake-based forwarding.

- **[arbiter.sv](https://github.com/tms4517/networkOnChip/blob/main/rtl/arbiter.sv):** Selects one non-empty input FIFO per cycle, multiplexes its packet, and generates FIFO pop enables only after downstream acceptance.

- **[roundRobinArbiter.sv](https://github.com/tms4517/networkOnChip/blob/main/rtl/roundRobinArbiter.sv):** Fair grant generator used by `arbiter.sv`; rotates priority after acknowledged transfers and holds grant stable until acknowledged.

- **[synchronousFifo.sv](https://github.com/tms4517/networkOnChip/blob/main/rtl/synchronousFifo.sv):** Parameterized single-clock FIFO used at router inputs for buffering and backpressure, with pointer-based full/empty detection.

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
	ingress (for example, input FIFO is not full).

Each egress destination is associated with 3 I/O signals:

1. `o_<>`: packet data bus leaving the router toward NI or a neighboring router.
2. `o_<>Valid`: asserted by this router when `o_<>` carries a valid packet.
3. `i_<>Ready`: asserted by the receiver when it is ready to consume the
	outgoing packet.

A transfer occurs only when `Valid` and `Ready` are both high in the same
cycle. This handshake allows backpressure to propagate through the mesh without
losing packets.

### Ingress Buffering

Each of the 5 ingress ports feeds its own independent `synchronousFifo`. The
flow of packets to the FIFOs is as follows:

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

TODO:
### Arbitration

**Arbiter selection:**
   - The arbiter uses a round-robin policy to select one input FIFO per cycle
     (via `roundRobinArbiter`), ensuring fairness across all five ports.
   - When a FIFO is granted, the arbiter:
     - Multiplexes its `fifoReadData` onto the output `packet` bus.
     - Asserts `o_packetIsValid` (only if the granted FIFO is non-empty).
     - Generates a one-hot `fifoReadEn` signal that pops the selected FIFO.
   - The `fifoReadEn` is held stable until the downstream routing stage
     acknowledges the packet transfer via `packetForwarded`, preventing
     premature FIFO pops when egress is blocked.

Net effect: Five independent ingress sources are buffered in FIFOs and
arbitrated fairly to drive a single shared router datapath toward the routing
and forwarding logic.

For a visual example of this flow, see the


