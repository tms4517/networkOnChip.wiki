# Verification

**Building and Running**

All tests are built and run from the repo root with:

```bash
cd /proj/meru_c2c_fe_1/users/tsanghav/networkOnChip
make directedTb TEST=<1|2|3> [options]
```

**Options common to all tests:**

| Variable | Default | Description |
|----------|---------|-------------|
| `GRID_WIDTH` | `4` | Side length of the router mesh. A value of `N` creates an `N×N` grid of routers. Changing this recompiles both RTL and testbench. |
| `MAX_SIM_TIME` | `1000` | Maximum number of simulation half-edges (clock toggles) before the sim is forcibly terminated. One full clock cycle = 2 half-edges, so the default allows 500 clock cycles. |

**Test 2 only (`tb_noc_single_packet.cpp`):**

| Variable | Default | Description |
|----------|---------|-------------|
| `SRC_ROW` | `0` | Row coordinate of the source router that injects the packet. |
| `SRC_COL` | `0` | Column coordinate of the source router. |
| `DST_ROW` | `3` | Row coordinate of the destination router where the packet must arrive. |
| `DST_COL` | `2` | Column coordinate of the destination router. |
| `TEST_PAYLOAD` | `0x123456789ABCDEF0ULL` | 64-bit payload value written into the packet. The testbench checks that this exact value is extracted at the destination NI. |
| `TIMEOUT_CYCLES` | `256` | Number of posedges to wait after the packet is accepted by the source router before declaring a delivery timeout failure. |

**Test 3 only (`tb_noc_multi_to_one.cpp`):**

| Variable | Default | Description |
|----------|---------|-------------|
| `DST_ROW` | `1` | Row coordinate of the shared destination router that all four corner senders target. |
| `DST_COL` | `1` | Column coordinate of the shared destination router. |
| `TIMEOUT_CYCLES` | `512` | Number of posedges to wait per sender after its packet is accepted before declaring a timeout. Set higher than Test 2 to accommodate the additional contention latency. |

---

## Directed Tests

### Test 1 — Random Traffic (`tb_noc.cpp`)

**What it tests:**

Sequential random-traffic routing across the full 4×4 mesh. After reset, the
testbench injects one packet every 10 posedges from a randomly-chosen source
router to a randomly-chosen destination router. A new packet is only queued once
the previous one has been received and a 6-cycle quiet window has elapsed. Each
packet carries a 64-bit random payload. The test checks payload integrity at the
exact destination NI and fails immediately if the packet arrives at the wrong
router. The simulation runs for up to `MAX_SIM_TIME` clock half-edges (default
1000), giving several dozen injections across the simulation window.

**What it covers:**
- XY routing correctness across arbitrary source/destination pairs.
- Payload integrity end-to-end.
- Sequential no-contention forwarding through the mesh.

**Example:**

```
Time: 41, Posedge Cnt: 21  — Sent    (3,1) → (0,3)  payload: 0x43f4da4204af9284
Time: 75, Posedge Cnt: 38  — Received (0,3)         payload: 0x43f4da4204af9284
```

Router indices (row × GRID_WIDTH + col):
- Source (3,1): index **13** → `i_niToRouterValid[13]`, `o_niToRouterReady[13]`
- Destination (0,3): index **3** → `o_routerToNiValid[3]`

Column first: src_col=1 < dst_col=3 → move East.
Then row: src_row=3 > dst_row=0 → move North.

```
(3,1) →East→ (3,2) → East → (3,3) → North → (2,3) → North → (1,3) → North → (0,3)
```

![test1](docs/test1.png)

### Test 2 — Single Deterministic Packet (`tb_noc_single_packet.cpp`)

**What it tests:**

A single packet with a fixed, known payload (`0x123456789ABCDEF0` by default) is
sent from router (SRC_ROW, SRC_COL) — default (0,0) — to router (DST_ROW,
DST_COL) — default (3,2). The testbench drives `i_niValid` and keeps it high
until the source router's `o_niToRouterReady` is seen. It then monitors
`o_routerToNiValid` for the destination bit and checks the extracted payload
exactly. A timeout of `TIMEOUT_CYCLES` (default 256) posedges is enforced.
Unlike Test 1 there is no randomness: source, destination, and payload are all
compile-time constants, making this test fully deterministic and repeatable.

The default route for (0,0) → (3,2) follows XY routing:
1. **East:** col 0 → 1 → 2 (3 hops)
2. **South:** row 0 → 1 → 2 → 3 (3 hops)
Total: 6 router hops, expected delivery within ~8–10 posedges after acceptance.

**What it covers:**
- Deterministic multi-hop XY routing.
- Payload integrity for a known value.
- Correct NI handshake (valid/ready) at source and destination.
- Single in-flight packet correctness; no contention.

**VCD file:** `tb/waveform_single.vcd`

**Signals to view in GTKWave:**

| Signal | Why |
|--------|-----|
| `noc.clk` | Clock reference |
| `noc.i_arst_n` | Verify reset is released before traffic |
| `noc.i_niToRouterValid[0]` | Bit 0 = router (0,0) NI valid; shows injection cycle |
| `noc.o_niToRouterReady[0]` | Router (0,0) accepted the packet |
| `noc.o_routerToNiValid[14]` | Bit 14 = router (3,2) (index = 3×4+2 = 14); goes high on delivery |
| `noc.o_routerToNi[*]` | Packet bus at router (3,2) to verify `0x123456789ABCDEF0` |

**Suggested screenshot window:**

From reset release (`i_arst_n` rising edge) to the cycle where
`o_routerToNiValid[14]` goes high. This is typically **t=10 to t=30** in
`waveform_single.vcd` half-edge units. Annotate the posedge where
`o_niToRouterReady[0]` first goes high (packet accepted) and the posedge where
`o_routerToNiValid[14]` first goes high (packet delivered).

---

### Test 3 — Multi-Source Contention (`tb_noc_multi_to_one.cpp` → `waveform_multi_to_one.vcd`)

**What it tests:**

Four corner routers — (0,0), (0,3), (3,0), (3,3) — simultaneously inject
packets destined for the same target router; default (1,1). Each sender carries
a unique payload:

| Sender | Source | Payload |
|--------|--------|---------|
| 0 | (0,0) | `0xAAA0000000000001` |
| 1 | (0,3) | `0xAAA0000000000002` |
| 2 | (3,0) | `0xAAA0000000000003` |
| 3 | (3,3) | `0xAAA0000000000004` |

All four NI valid bits are driven simultaneously after reset. The testbench
tracks each sender independently — marking it accepted when the source router's
ready handshake occurs and marking it received when its payload appears at
destination (1,1). PASS is printed only when all four payloads have been
delivered. Any unexpected payload at the destination causes an immediate FAIL.

The key stress this exercises is arbiter fairness and contention at intermediate
routers. Multiple packets share East/West links toward column 1 and North/South
links toward row 1, so the round-robin arbiter inside each hop router must
resolve collisions without dropping or duplicating any packet.

**What it covers:**
- Simultaneous multi-source injection.
- Round-robin fairness under contention.
- No packet loss or duplication when multiple paths converge on one destination.
- Correct identification of which payload belongs to which sender.

**VCD file:** `tb/waveform_multi_to_one.vcd`

**Signals to view in GTKWave:**

| Signal | Why |
|--------|-----|
| `noc.clk` | Clock reference |
| `noc.i_arst_n` | Reset boundary |
| `noc.i_niToRouterValid` | All four corner bits go high simultaneously after reset |
| `noc.o_niToRouterReady` | Watch all four source bits; they may be accepted in different cycles |
| `noc.o_routerToNiValid[5]` | Bit 5 = router (1,1) (index = 1×4+1 = 5); pulses once per delivered packet |
| `noc.o_routerToNi[*]` | Packet payload at (1,1) NI; each pulse carries a different sender payload |

**Suggested screenshot window:**

From reset release to the last `o_routerToNiValid[5]` pulse (all four payloads
delivered). This is typically **t=12 to t=80** in `waveform_multi_to_one.vcd`
half-edge units. The four pulses of `o_routerToNiValid[5]` are the key events;
annotate each pulse with the corresponding sender payload from the `o_routerToNi`
bus to confirm all four unique payloads arrive without loss.
