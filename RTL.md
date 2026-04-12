# RTL

## Module Hierarchy

- **[pa_noc.sv](https://github.com/tms4517/networkOnChip/blob/main/rtl/pa_noc.sv):** Package containing shared NoC parameters, type definitions, and packet-field constants used across the RTL.

- **[noc.sv](https://github.com/tms4517/networkOnChip/blob/main/rtl/noc.sv):** Top-level NoC wrapper that instantiates and configures the mesh fabric and external interfaces.

- **[mesh.sv](https://github.com/tms4517/networkOnChip/blob/main/rtl/mesh.sv):** Builds the 2D router array and wires router-to-router links (North/South/East/West), including edge boundary connectivity.

- **[router.sv](https://github.com/tms4517/networkOnChip/blob/main/rtl/router.sv):** Per-node router datapath with 5 ingress channels (NI + 4 neighbors), 5 egress channels, deterministic XY routing decode, and handshake-based forwarding.

- **[arbiter.sv](https://github.com/tms4517/networkOnChip/blob/main/rtl/arbiter.sv):** Selects one non-empty input FIFO per cycle, multiplexes its packet, and generates FIFO pop enables only after downstream acceptance.

- **[roundRobinArbiter.sv](https://github.com/tms4517/networkOnChip/blob/main/rtl/roundRobinArbiter.sv):** Fair grant generator used by `arbiter.sv`; rotates priority after acknowledged transfers and holds grant stable until acknowledged.

- **[synchronousFifo.sv](https://github.com/tms4517/networkOnChip/blob/main/rtl/synchronousFifo.sv):** Parameterized single-clock FIFO used at router inputs for buffering and backpressure, with pointer-based full/empty detection.

## Mesh

[mesh_topology.drawio](docs/mesh_topology.drawio)


