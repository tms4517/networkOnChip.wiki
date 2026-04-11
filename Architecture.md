# Architecture

The implementation consists of a **2D mesh Network-on-Chip (NoC)** with the following key components:

### Topology: 2D Mesh

The NoC uses a 2D mesh topology where routers are arranged in a grid pattern. Each router connects to:
- **Four neighboring routers** (North, South, East, West) - except edge routers which have fewer connections
- **Two local Network Interface (NI)**: one converts packets from the router to
a communication protocol that an IP block can understand; the other converts
a communication protocol from IP blocks to packets that can be routed.

### Packet Format

The top level module : `noc.sv` contains the following parameters:
1. `GRID_WIDTH`: Sets the number of routers along the x and y axis to create an
   N x N mesh. Default = 4.
2. `PAYLOAD_WIDTH`: Sets the width of the payload to be routed.
   Default = APB_PAYLOAD_WIDTH = 69.

```text
// -------------------------------------------------------------------------------
// |68            37|36             5|4      |3                0|
// |PADDR (32 bits) |PWDATA (32 bits)|PWRITE |PSTRB (4 bits)   |
// -------------------------------------------------------------------------------
```

So the APB payload width is:

```text
32 (PADDR) + 32 (PWDATA) + 1 (PWRITE) + 4 (PSTRB) = 69 bits
```

And the full default NoC packet width is:

```text
69 (APB payload) + 2 (Dst Row) + 2 (Dst Col) = 73 bits
```

### Routing Algorithm: XY Routing

Each router implements deterministic **XY routing**:
1. **X-dimension first:** Packets move horizontally (East/West) until reaching the destination column
2. **Y-dimension second:** Once aligned column-wise, packets move vertically (North/South) to the destination row
3. **Local delivery:** When router coordinates match the destination, the packet is forwarded to the local NI

This simple address-based routing eliminates the need for routing tables.

**NOTE: (for tag: v1.0.0)**
- The `GRID_WIDTH` parameter is fixed to 4. In a future release, the destination
row and column bit width will be parameterisable to support any mesh
configuration.
