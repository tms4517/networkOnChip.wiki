# Performance Testing

This standalone testbench measures packet performance through the NoC mesh
using the router network-interface ready/valid handshakes. It bypasses CPU
instruction traffic, protocol NI state machines, bridges, CDC FIFOs, and target
wait states so the results isolate the mesh.

## Run

From the NOC repository root, use the main Makefile target:

```sh
make performanceTestingTb
```

The target builds and runs the test in `logs/performanceTestingTb/`. The
simulation transcript is saved as `sim.log`, and generated Verilator files
remain under that log directory. Defaults are a 2x2 mesh and 256 packets per
source. Override these parameters to test a larger mesh or longer stream:

```sh
make performanceTestingTb GRID_WIDTH=4 PACKETS_PER_SOURCE=1024
```

The simulation runs two traffic cases:

- A saturated stream from router (0,0) to the opposite corner.
- Three corner sources simultaneously sending to the opposite corner.

Each payload includes a source ID and monotonically increasing packet index.
The test checks packet ordering, that packets are received only after their
source acceptance handshake, and that every expected packet arrives.

## Metrics

- **Latency:** fabric cycles from source `valid && ready` acceptance to
  destination `valid && ready` delivery. The report gives average and maximum.
- **Injection throughput:** accepted packets divided by total test cycles.
- **Delivery throughput:** delivered packets divided by total test cycles.
- **Delivery-window throughput:** delivered packets divided by cycles from the
  first delivered packet through the last, inclusive. This excludes pipeline
  fill and final drain from the sustained delivery rate.

Throughput is in packets per fabric cycle. Multiply by the fabric clock rate to
convert to packets per second. The destination is always ready, so this
benchmark does not include downstream backpressure.

Simulation requires Verilator 5 and a C++20 compiler for Verilator's timing
runtime. The Makefile defaults to the workspace GCC 15 toolchain; set `CXX` to
another compatible compiler if needed.

## Baseline Results

Measured with Verilator 5.054, `GRID_WIDTH=2`, and
`PACKETS_PER_SOURCE=256`:

| Case | Cycles | Packets | Average latency | Maximum latency | Delivery-window throughput |
|---|---:|---:|---:|---:|---:|
| Single source, corner to corner | 265 | 256 | 9.00 cycles | 9 cycles | 1.0000 packets/cycle |
| Three sources to one corner | 774 | 768 | 22.45 cycles | 44 cycles | 1.0000 packets/cycle |

Both runs delivered every packet and reported `PERFORMANCE TESTS PASSED`.
The single destination's sustained delivery rate reaches one packet per cycle;
contention increases per-packet latency while the destination is saturated.

These are mesh-only microbenchmark results, not full-system application
throughput. To assess end-to-end performance, include the actual NI protocol,
clock-domain configuration, bridges, and target response behavior in a separate
system-level test.

