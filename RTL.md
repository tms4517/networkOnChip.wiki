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
