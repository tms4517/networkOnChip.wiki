## RTL

### Module Hierarchy

- **[noc.sv](rtl/noc.sv):** Top-level module that instantiates the mesh

- **[mesh.sv](rtl/mesh.sv):** Interconnects routers in a 2D grid, handling all router-to-router connections and edge router boundary conditions
![mesh](docs/mesh_topology.svg)

- **[router.sv](rtl/router.sv):** Individual router implementing XY routing logic with 10 ports (I/O from 4 neighbors + 2 local NI).
![mesh](docs/router.svg)

- **[pa_noc.sv](rtl/pa_noc.sv):** Package containing parameter definitions and packet format constants.

