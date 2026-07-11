# Verification

**Building and Running**

All tests are built and run from the repo root.

---

## nocStructure

```bash
make nocStructureTb TEST=<1|2|3> [options]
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

### Directed Tests

#### Test 1 — Random Traffic (`tb_noc.cpp`)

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

#### Test 2 — Single Deterministic Packet (`tb_noc_single_packet.cpp`)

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

#### Test 3 — Multi-Source Contention (`tb_noc_multi_to_one.cpp`)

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

---

## niApbInitiator

```bash
make niApbInitiatorTb [options]
```

**Options:**

| Variable | Default | Description |
|----------|---------|-------------|
| `GRID_WIDTH` | `4` | Side length of the router mesh. |
| `MAX_SIM_TIME` | `5000` | Maximum number of simulation half-edges before forced termination. |
| `TIMEOUT_CYCLES` | `512` | Number of posedges to wait for PREADY or packet delivery before declaring a timeout failure. |

### APB Initiator NI Test (`tb_niApbInitiator.cpp`)

**What it tests:**

Drives a sequence of APB write transactions through the `niApbInitiator` network
interface at router (0,0) and verifies that packets arrive at the correct
destination router NI output with the expected payload fields intact. The
testbench uses an address map with four entries to route transactions to
different destination routers based on the APB address.

Four back-to-back APB writes are issued:

| Test | Address | Write Data | Destination |
|------|---------|------------|-------------|
| 0 | `0x00001000` | `0xDEADBEEF` | (0,1) |
| 1 | `0x10000004` | `0xCAFEBABE` | (1,0) |
| 2 | `0x20000008` | `0x12345678` | (1,1) |
| 3 | `0x3000000C` | `0xA5A5A5A5` | (3,3) |

For each transaction the testbench:
1. Drives the APB setup and access phases.
2. Waits for `PREADY` from the NI (timeout = `TIMEOUT_CYCLES`).
3. After acceptance, monitors the destination router's NI output for a valid packet.
4. Decodes the arriving packet and checks `PADDR`, `PWDATA`, `PWRITE`, and `PSTRB` against expected values.

**What it covers:**
- APB-to-packet serialisation correctness in `niApbInitiator`.
- Address-map lookup and destination coordinate encoding.
- End-to-end packet delivery through the mesh for multiple destinations.
- APB handshake protocol (PSEL/PENABLE/PREADY) compliance.
- Payload integrity across varying hop distances.

**Timing diagram:**

![niApbInitiator waveform](docs/niApbInitiator_waveform.png)

The waveform shows the four APB write transactions executing sequentially:

- **Reset phase (0–~8ps):** `i_arst_n` is held low for 5 cycles, all APB signals idle.
- **Test 0 (~10ps):** `i_paddr = 0x00001000`, `i_pwdata = 0xDEADBEEF`, `i_pstrb = 0xF`. The APB two-phase handshake occurs (PSEL→PENABLE) and `o_pready` pulses once the NI accepts the packet. The first `isDestination` signal pulses shortly after — the packet arrived at router (0,1).
- **Test 1 (~25ps):** `i_paddr = 0x10000004`, `i_pwdata = 0xCAFEBABE`. Same handshake pattern. The second `isDestination` pulses — packet delivered to (1,0).
- **Test 2 (~40ps):** `i_paddr = 0x20000008`, `i_pwdata = 0x12345678`. Third `isDestination` pulses — packet delivered to (1,1).
- **Test 3 (~60ps):** `i_paddr = 0x3000000C`, `i_pwdata = 0xA5A5A5A5`. This is the longest route (to (3,3)), so there is more latency between `o_pready` and the fourth `isDestination` pulse.

Key observations:
- Each transaction completes fully (PREADY asserted, packet received at destination) before the next APB write begins — the testbench is sequential.
- `o_pslverr` stays low throughout — no address-map lookup errors.
- The `isDestination` signals fire at staggered times matching hop distance: (0,1) is 1 hop, (1,0) is 1 hop, (1,1) is 2 hops, (3,3) is 6 hops — visible as increasing delay between acceptance and arrival for Test 3.
- `o_prdata` remains zero since these are write-only transactions.

---

## niApbTarget

```bash
make niApbTargetTb [options]
```

**Options:**

| Variable | Default | Description |
|----------|---------|-------------|
| `GRID_WIDTH` | `4` | Side length of the router mesh. |
| `MAX_SIM_TIME` | `10000` | Maximum number of simulation half-edges before forced termination. |
| `TIMEOUT_CYCLES` | `512` | Number of posedges to wait for packet acceptance, APB completion, or read response before declaring a timeout failure. |

### APB Target NI Test (`tb_niApbTarget.cpp`)

**What it tests:**

Injects NoC request packets at a source router (0,0) destined for an
`niApbTarget` connected at router (1,1). The target NI unpacks each packet,
drives a full APB transaction (setup + access phase) to a simple 4-register
slave model, and — for read transactions — sends a response packet carrying
`PRDATA` back through the mesh to the source router.

The testbench exercises both write and read paths in sequence:

| Test | Type | Address | Write Data | Expected Read Data |
|------|------|---------|------------|--------------------|
| 0 | Write | `0x00000000` | `0xDEADBEEF` | — |
| 1 | Write | `0x00000004` | `0xCAFEBABE` | — |
| 2 | Read  | `0x00000000` | — | `0xDEADBEEF` |
| 3 | Read  | `0x00000004` | — | `0xCAFEBABE` |
| 4 | Read  | `0x00000008` | — | `0xCCCC2222` |
| 5 | Read  | `0x0000000C` | — | `0xDDDD3333` |

Tests 0–1 write known values into slave registers 0 and 1. Tests 2–3 read them
back and verify the response packet carries the correct data. Tests 4–5 read
unmodified registers (initialised to `0xCCCC2222` and `0xDDDD3333` at reset) to
confirm the slave model and read path work independently of the write path.

For each test the C++ driver:
1. Packs the APB fields (PADDR, PWDATA, PWRITE, PSTRB) into a NoC packet with source coordinates (0,0) and destination coordinates (1,1).
2. Drives the packet on the source router's NI input and waits for ready handshake.
3. For writes: waits for the APB `PSEL` monitor to deassert (transaction complete).
4. For reads: waits for a response packet at the source router's NI output, then extracts `PRDATA` from the PWDATA field position and compares against the expected value. The response is dynamically routed back using the source coordinates from the original request.

**What it covers:**
- Packet-to-APB deserialisation correctness in `niApbTarget`.
- Full APB protocol generation (PSEL → PENABLE → PREADY handshake).
- Write path: payload fields correctly driven to slave.
- Read path: round-trip through the mesh — request packet in, APB read, response packet back.
- Response packet routing: source coordinates extracted from the incoming request are used as the response destination, enabling dynamic return routing.
- No stale data: each read returns the correct register value, not a leftover from a previous transaction.

**APB slave model (in `tb_niApbTarget_top.sv`):**

The testbench wrapper includes a zero-wait-state APB slave with 4 word-aligned
32-bit registers. It asserts `PREADY` in the same cycle as `PENABLE` (no wait
states) and never asserts `PSLVERR`. Register select uses `PADDR[3:2]`. Reset
values:

| Register | Address | Reset Value |
|----------|---------|-------------|
| 0 | `0x0` | `0xAAAA0000` |
| 1 | `0x4` | `0xBBBB1111` |
| 2 | `0x8` | `0xCCCC2222` |
| 3 | `0xC` | `0xDDDD3333` |

After Test 0 writes `0xDEADBEEF` to register 0 and Test 1 writes `0xCAFEBABE`
to register 1, the read tests confirm these new values are returned while
registers 2–3 retain their reset values.

---

## nocApbIntegration1

```bash
make nocApbIntegration1Tb [options]
```

**Options:**

| Variable | Default | Description |
|----------|---------|-------------|
| `GRID_WIDTH` | `4` | Side length of the router mesh. |
| `MAX_SIM_TIME` | `20000` | Maximum number of simulation half-edges before forced termination. |
| `TIMEOUT_CYCLES` | `1024` | Number of posedges to wait for `PREADY` on either initiator before declaring a timeout failure. |

### Full-System APB Integration Test (`tb_nocApbIntegration1.cpp`)

**What it tests:**

The first full-system integration test. It wires the real `noc` mesh to **two
`niApbInitiator` masters on different routers** and **two `niApbTarget` slaves
on different routers**, and drives concurrent APB traffic so that each initiator
communicates with each target. Unlike the `niApbInitiator` / `niApbTarget` unit
tests — which inject or observe raw NoC packets on one side — this test performs
complete APB request→response round trips through instantiated NI modules on
both ends, proving the NoC works with multiple initiators and multiple targets
simultaneously.

Node placement (default 4×4 grid, `MAX_NI_PER_ROUTER = 1`, one NI per router):

| Node | Router | Role |
|------|--------|------|
| Initiator 0 | (0,0) | APB master (driven by C++) |
| Initiator 1 | (3,3) | APB master (driven by C++) |
| Target A | (0,3) | APB slave (4 registers) |
| Target B | (3,0) | APB slave (4 registers) |

Both initiators share one address map that can reach either target:

| Address range | Destination |
|---------------|-------------|
| `0x0000_0000 – 0x0FFF_FFFF` | Target A (0,3) |
| `0x1000_0000 – 0x1FFF_FFFF` | Target B (3,0) |

Each target is backed by a zero-wait-state APB slave with four word-aligned
registers (select = `PADDR[3:2]`) preset at reset to distinct, per-target
values so responses can be attributed to the correct target:

| Register | Target A reset | Target B reset |
|----------|----------------|----------------|
| 0 | `0xA000_0000` | `0xB000_0000` |
| 1 | `0xA111_1111` | `0xB111_1111` |
| 2 | `0xA222_2222` | `0xB222_2222` |
| 3 | `0xA333_3333` | `0xB333_3333` |

**Concurrent stimulus:**

Each initiator runs its own independent APB driver state machine, so requests
from both initiators are in flight at the same time. To avoid write conflicts on
shared registers, register 0 is used only for read-only baseline checks,
Initiator 0 writes/reads register 1, and Initiator 1 writes/reads register 2.

Initiator 0 transactions:

| # | Type | Address | Data | Expected |
|---|------|---------|------|----------|
| 0 | Read  | `0x0000_0000` | — | `0xA000_0000` (Target A reg0) |
| 1 | Read  | `0x1000_0000` | — | `0xB000_0000` (Target B reg0) |
| 2 | Write | `0x0000_0004` | `0x0000_0001` | Target A reg1 |
| 3 | Read  | `0x0000_0004` | — | `0x0000_0001` |
| 4 | Write | `0x1000_0004` | `0x0000_0002` | Target B reg1 |
| 5 | Read  | `0x1000_0004` | — | `0x0000_0002` |

Initiator 1 transactions:

| # | Type | Address | Data | Expected |
|---|------|---------|------|----------|
| 0 | Read  | `0x0000_0000` | — | `0xA000_0000` (Target A reg0) |
| 1 | Read  | `0x1000_0000` | — | `0xB000_0000` (Target B reg0) |
| 2 | Write | `0x0000_0008` | `0x0000_00AA` | Target A reg2 |
| 3 | Read  | `0x0000_0008` | — | `0x0000_00AA` |
| 4 | Write | `0x1000_0008` | `0x0000_00BB` | Target B reg2 |
| 5 | Read  | `0x1000_0008` | — | `0x0000_00BB` |

For every transaction the driver runs the APB two-phase handshake
(PSEL → PENABLE), waits for `PREADY`, checks `PSLVERR` is low, and for reads
compares `PRDATA` against the expected value. The test passes only when all
12 transactions (6 per initiator) complete successfully.

**What it covers:**
- Multi-initiator operation: two APB masters injecting concurrently into the mesh.
- Multi-target operation: two APB slaves servicing requests from both initiators.
- Full APB request→response round trips through instantiated `niApbInitiator` and `niApbTarget` modules (not raw packet injection).
- Dynamic source-based response routing: each read reply is steered back to the originating initiator using the source coordinates carried in the request packet.
- Arbitration and no cross-talk: concurrent traffic is delivered without payloads being misrouted between the two initiators or two targets.
