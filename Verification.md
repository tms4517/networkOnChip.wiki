## Verification

### Overview

[tb_noc.cpp](tb/tb_noc.cpp) is a Verilator-based C++ testbench that verifies the NoC functionality by sending random packets between routers and checking they arrive correctly at their destinations.

### Key Components

**Functions:**

1. **`writePacketToRandomRouter()`**: Injects test packets into the NoC
   - Constructs 73-bit packets with destination coordinates and payload
   - Maps packets to Verilator's 32-bit array representation (`i_niToRouter`)
   - Each router's packet spans ~2.3 array elements (73 bits across 32-bit boundaries)
   - Handles bit-level manipulation to correctly position packets in the input array
   - Logs transmitted packets with source, destination, and payload

2. **`readPacketFromDestinationRouter()`**: Validates received packets
   - Extracts packets from the output array (`o_routerToNi`)
   - Reconstructs 73-bit packets from 32-bit array elements
   - Strips routing information and verifies payload matches expected value
   - Reports verification success or failure with detailed error messages

### Test Sequence

The main simulation loop implements the following test pattern:

1. **Initialization** (cycles 0-5):
   - Apply reset for initial cycles
   - Release reset to allow NoC operation

2. **Random Traffic Generation** (after cycle 5):
   - Every 10 clock cycles: inject a packet with random source/destination
   - Source and destination routers chosen uniformly from the 4x4 grid
   - 64-bit random payload generated for each packet

3. **Packet Verification**:
   - Wait `GRID_WIDTH * 2` cycles after transmission (8 cycles for 4x4 mesh)
   - Read packet from destination router
   - Compare received payload with expected value
   - Trigger re-reset to flush the design between transactions

Example:
```
Time: 819 Sent packet from router (0,0) to router (1,3) with payload: 0x08a281053b69b74a
Time: 835 Received expected packet at router (1,3) with payload: 0x08a281053b69b74a
```

At time 819, the testbench writes to `i_niToRouter` such that router (0,0)'s `i_apbPacket` port receives a 73-bit packet:
- **Destination row [3:2]:** `0b01` (row 1)
- **Destination column [1:0]:** `0b11` (column 3)
- **Payload [72:4]:** `0x08a281053b69b74a`

The packet traverses the mesh via XY routing:
1. **East:** (0,0) → (0,1) → (0,2) → (0,3)
2. **South** (1,3)

At time 835 (16 cycles later), the packet arrives at router (1,3) and is verified at the `o_routerToNi` output. This is shown in the waveforms below:
![waves](docs/waves.png)

### Limitations

As of tag v1.0.0, the purpose of the TB was to test whether the mesh structure
is functionally correct and packets can be routed.

- **Sequential Testing**: Only one packet in-flight at a time.
- **No Concurrent Traffic**: Cannot verify simultaneous multi-hop routing or network congestion scenarios.
- **Fixed Latency Assumption**: Assumes worst-case latency of `GRID_WIDTH * 2` cycles for all paths.
- **Limited Coverage**: Does not test backpressure, flow control, or contention handling.

Future RTL improvements should include FIFO-based buffering to enable realistic multi-packet scenarios.

### Building and Running

**Variables:**
- `MAX_SIM_TIME`: Total simulation duration (default 1000 clock edges)

```bash
cd tb
make all MAX_SIM_TIME=500
```
