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
links toward row 1, so the round-robin arbiter of each contended output in
each hop router must resolve collisions without dropping or duplicating any
packet.

**What it covers:**
- Simultaneous multi-source injection.
- Round-robin fairness under contention.
- No packet loss or duplication when multiple paths converge on one destination.
- Correct identification of which payload belongs to which sender.

---

## niRouterPort

```bash
make niRouterPortTb [options]
```

**Options:**

| Variable | Default | Description |
|----------|---------|-------------|
| `GRID_WIDTH` | `4` | Grid width used to size the coordinate fields in the packet header. |
| `MAX_NI_PER_ROUTER` | `3` | Number of NIs sharing the single router port (sets the NI-ID width and arbiter/demux fan-in). |
| `MAX_SIM_TIME` | `4000` | Maximum number of simulation half-edges before forced termination. |

### Shared Router-Port Unit Test (`tb_niRouterPort.cpp`)

**What it tests:**

A standalone unit test of the `niRouterPort` module — the multiplexer that lets
multiple NIs share a single router port. No mesh is instantiated. The port has
two jobs, both exercised here with `NUM_NI = 3`:

- **Egress demux:** steer router→NI packets to the correct NI based on the
  `dstNiId` field (bits `[5:4]` of the packet).
- **Ingress arbiter:** round-robin arbitration among the NIs competing for the
  single router ingress port.

**Test 1 — Egress demux:** For each `k ∈ {0,1,2}` a packet with `dstNiId = k`
(payload `0xBEEF0 + k`) is presented on the router→NI input. The test checks that
only NI *k* sees a valid output and that the selected NI's `ready` is reflected
back to the router.

**Test 2 — Round-robin, all three NIs requesting:** All three NI ingress valids
are driven high simultaneously (NI0/NI1/NI2 carry marker payloads `0xA0`/`0xA1`/
`0xA2`) for 13 cycles. Over the steady-state window each NI must receive exactly
one third of the grants, confirming fair `0→1→2→0…` rotation.

**Test 3 — Round-robin, one NI idle:** NI0's valid is held low while NI1 and NI2
keep requesting. The test confirms NI0 is never granted and NI1/NI2 alternate
fairly with no starvation.

**What it covers:**
- Egress demux correctness: destination NI-ID steering with `dstNiId` header integrity preserved.
- Ingress round-robin fairness with all NIs contending.
- Ingress fairness with a subset of NIs active (no starvation, no wasted slots).
- Correct `ready` propagation between the selected NI and the router interface.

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
2. While in the access phase, monitors the destination router's NI output for
   the request packet and checks `PADDR`, `PWDATA`, `PWRITE`, and `PSTRB`
   against expected values.
3. Waits for `PREADY` from the NI (timeout = `TIMEOUT_CYCLES`) and fails if it
   arrives before the request has reached its destination (writes are
   non-posted).

Every node other than the initiator's is a minimal echo target in
`tb_niApbInitiator_top.sv`: it captures each request packet and sends it back
to the requester with the source/destination header halves swapped and
`PSLVERR` cleared, which completes the write.

**What it covers:**
- APB-to-packet serialisation correctness in `niApbInitiator`.
- Address-map lookup and destination coordinate encoding.
- End-to-end packet delivery through the mesh for multiple destinations.
- APB handshake protocol (PSEL/PENABLE/PREADY) compliance.
- Non-posted write completion: `PREADY` only after the write response returns.
- Payload integrity across varying hop distances.

**Timing diagram:**

![niApbInitiator waveform](docs/niApbInitiator_waveform.png)

> The waveform was captured before writes became non-posted; `o_pready` now
> pulses after the destination's `isDestination` pulse and the echoed response
> have returned, not when the router accepts the request.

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
| `TIMEOUT_CYCLES` | `512` | Number of posedges to wait for packet acceptance or the (read or write) response packet before declaring a timeout failure. |

### APB Target NI Test (`tb_niApbTarget.cpp`)

**What it tests:**

Injects NoC request packets at a source router (0,0) destined for an
`niApbTarget` connected at router (1,1). The target NI unpacks each packet,
drives a full APB transaction (setup + access phase) to a simple 4-register
slave model, and sends a response packet back through the mesh to the source
router — carrying `PRDATA` for reads, and `PWRITE`/`PSLVERR` for writes.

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
3. For writes: waits for the write response packet at the source router's NI output and checks `PWRITE` is echoed and `PSLVERR` is low.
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

---

## nocApbIntegration2

```bash
make nocApbIntegration2Tb [options]
```

**Options:**

| Variable | Default | Description |
|----------|---------|-------------|
| `GRID_WIDTH` | `4` | Side length of the router mesh. |
| `MAX_SIM_TIME` | `20000` | Maximum number of simulation half-edges before forced termination. |
| `TIMEOUT_CYCLES` | `1024` | Number of posedges to wait for `PREADY` before declaring a timeout failure. |

### Shared-Port APB Integration Test (`tb_nocApbIntegration2.cpp`)

**What it tests:**

Like `nocApbIntegration1`, but both initiators share one router port and both
targets share one router port via `niRouterPort` (`MAX_NI_PER_ROUTER = 2`). This
exercises the NI-ID demux/arbiter in a full-system APB context.

Node placement (default 4×4 grid):

| Node | Router | NI-ID | Role |
|------|--------|-------|------|
| Initiator 0 | (0,0) | 0 | APB master |
| Initiator 1 | (0,0) | 1 | APB master (shares the port with Init 0) |
| Target A | (3,3) | 0 | APB slave |
| Target B | (3,3) | 1 | APB slave (shares the port with Target A) |

Shared address map (address range selects the target NI-ID at router (3,3)):

| Address range | Destination |
|---------------|-------------|
| `0x0000_0000 – 0x0FFF_FFFF` | Target A (NI-ID 0) |
| `0x1000_0000 – 0x1FFF_FFFF` | Target B (NI-ID 1) |

Target register reset values (select = `PADDR[3:2]`):

| Register | Target A reset | Target B reset |
|----------|----------------|----------------|
| 0 | `0xA000_0000` | `0xB000_0000` |
| 1 | `0xA111_1111` | `0xB111_1111` |
| 2 | `0xA222_2222` | `0xB222_2222` |
| 3 | `0xA333_3333` | `0xB333_3333` |

Initiator 0 transactions:

| # | Type | Address | Data | Expected |
|---|------|---------|------|----------|
| 0 | Read  | `0x0000_0000` | — | `0xA000_0000` |
| 1 | Read  | `0x1000_0000` | — | `0xB000_0000` |
| 2 | Write | `0x0000_0004` | `0x0000_0001` | Target A reg1 |
| 3 | Read  | `0x0000_0004` | — | `0x0000_0001` |
| 4 | Write | `0x1000_0004` | `0x0000_0002` | Target B reg1 |
| 5 | Read  | `0x1000_0004` | — | `0x0000_0002` |

Initiator 1 transactions:

| # | Type | Address | Data | Expected |
|---|------|---------|------|----------|
| 0 | Read  | `0x0000_0000` | — | `0xA000_0000` |
| 1 | Read  | `0x1000_0000` | — | `0xB000_0000` |
| 2 | Write | `0x0000_0008` | `0x0000_00AA` | Target A reg2 |
| 3 | Read  | `0x0000_0008` | — | `0x0000_00AA` |
| 4 | Write | `0x1000_0008` | `0x0000_00BB` | Target B reg2 |
| 5 | Read  | `0x1000_0008` | — | `0x0000_00BB` |

**What it covers:**
- Two initiators sharing one NoC ingress port (round-robin arbitration in `niRouterPort`).
- Two targets sharing one NoC egress port (NI-ID demux in `niRouterPort`).
- NI-ID routing in both directions: requests carry the source NI-ID, responses are demuxed back to the originating initiator.
- Address-range → target-NI-ID mapping at a single shared router.
- Concurrent APB transactions with register read-back verification and no cross-talk.

---

## niAhbInitiator

```bash
make niAhbInitiatorTb [options]
```

**Options:**

| Variable | Default | Description |
|----------|---------|-------------|
| `GRID_WIDTH` | `4` | Side length of the router mesh. |
| `MAX_SIM_TIME` | `5000` | Maximum number of simulation half-edges before forced termination. |
| `TIMEOUT_CYCLES` | `512` | Number of posedges to wait for `HREADYOUT` or packet delivery before declaring a timeout failure. |

### AHB Initiator NI Test (`tb_niAhbInitiator.cpp`)

**What it tests:**

Drives a sequence of AHB write transactions through the `niAhbInitiator` at
router (0,0) and verifies that packets arrive at the correct destination router
NI output with the expected payload fields intact. A four-entry address map
routes each transaction to a different destination router based on the AHB
address.

Eight AHB writes are issued (all `HSIZE = 2`, 32-bit, `HTRANS = NONSEQ`). Tests
0–3 return the bus to IDLE between transfers; tests 4–7 repeat the four
destinations (data `0x11111111`..`0x44444444`) back-to-back, driving each
address phase in the cycle the previous data phase completes, as a pipelined
AHB manager does:

| Test | Address | Write Data | Destination |
|------|---------|------------|-------------|
| 0 | `0x00001000` | `0xDEADBEEF` | (0,1) |
| 1 | `0x10000004` | `0xCAFEBABE` | (1,0) |
| 2 | `0x20000008` | `0x12345678` | (1,1) |
| 3 | `0x3000000C` | `0xA5A5A5A5` | (3,3) |

For each transaction the testbench drives the AHB address and data phases
(`HSEL`, `HADDR`, `HWDATA`, `HWRITE`, `HSIZE`, `HTRANS`), monitors the
destination router's NI output for the request packet and decodes it to check
`HADDR`, `HWDATA`, `HWRITE` and `HSIZE`, then waits for the NI to complete via
`HREADYOUT` with `HRESP = OKAY`. Completion before the request has reached its
destination is a failure (writes are non-posted). As in the APB initiator test,
every other node of `tb_niAhbInitiator_top.sv` is an echo target that returns
each request to its sender with `HRESP` cleared.

**Address map (in `tb_niAhbInitiator_top.sv`):**

| Address range | Destination |
|---------------|-------------|
| `0x0000_0000 – 0x0FFF_FFFF` | (0,1) |
| `0x1000_0000 – 0x1FFF_FFFF` | (1,0) |
| `0x2000_0000 – 0x2FFF_FFFF` | (1,1) |
| `0x3000_0000 – 0x3FFF_FFFF` | (GRID_WIDTH−1, GRID_WIDTH−1) → (3,3) |

**What it covers:**
- AHB-to-packet serialisation correctness in `niAhbInitiator`.
- Address-map lookup and destination coordinate encoding.
- Correct AHB two-phase handshake (address phase → data phase → `HREADYOUT`).
- End-to-end packet delivery to four different destinations across varying hop distances.
- Payload integrity of all AHB control/data fields through packet formation.

---

## niAhbTarget

```bash
make niAhbTargetTb [options]
```

**Options:**

| Variable | Default | Description |
|----------|---------|-------------|
| `GRID_WIDTH` | `4` | Side length of the router mesh. |
| `MAX_SIM_TIME` | `10000` | Maximum number of simulation half-edges before forced termination. |
| `TIMEOUT_CYCLES` | `512` | Number of posedges to wait for packet acceptance or the (read or write) response packet before declaring a timeout failure. |

### AHB Target NI Test (`tb_niAhbTarget.cpp`)

**What it tests:**

Injects NoC request packets at a source router (0,0) destined for an
`niAhbTarget` connected at router (1,1). The target NI unpacks each packet,
drives a full AHB transaction to a zero-wait-state 4-register slave model, and
sends a response packet back through the mesh to the source router — carrying
`HRDATA` for reads, and `HWRITE`/`HRESP` for writes (checked as `OKAY`).

| Test | Type | Address | Write Data | Expected Read Data |
|------|------|---------|------------|--------------------|
| 0 | Write | `0x00000000` | `0xDEADBEEF` | — |
| 1 | Write | `0x00000004` | `0xCAFEBABE` | — |
| 2 | Read  | `0x00000000` | — | `0xDEADBEEF` |
| 3 | Read  | `0x00000004` | — | `0xCAFEBABE` |
| 4 | Read  | `0x00000008` | — | `0xCCCC2222` |
| 5 | Read  | `0x0000000C` | — | `0xDDDD3333` |

Tests 0–1 write known values into slave registers 0 and 1. Tests 2–3 read them
back; tests 4–5 read unmodified registers to confirm the read path is
independent of the write path. Register select uses `HADDR[3:2]`.

**AHB slave model (in `tb_niAhbTarget_top.sv`):**

A zero-wait-state AHB slave with four word-aligned 32-bit registers. `HREADY` is
tied high and `HRESP` is tied to `OKAY`; writes latch on the data phase and reads
return the register selected by the latched address-phase index. Reset values:

| Register | Address | Reset Value |
|----------|---------|-------------|
| 0 | `0x0` | `0xAAAA0000` |
| 1 | `0x4` | `0xBBBB1111` |
| 2 | `0x8` | `0xCCCC2222` |
| 3 | `0xC` | `0xDDDD3333` |

**What it covers:**
- Packet-to-AHB deserialisation correctness in `niAhbTarget`.
- Full zero-wait-state AHB protocol generation (address phase → data phase, `HREADY` always high).
- Write path: fields correctly driven to the slave; register persistence across transactions.
- Read path round-trip: request packet in, AHB read, response packet back to the source with source/destination coordinates swapped.
- Reads return updated values (regs 0–1) and reset values (regs 2–3) with no stale data.

---

## nocAhbIntegration1

```bash
make nocAhbIntegration1Tb [options]
```

**Options:**

| Variable | Default | Description |
|----------|---------|-------------|
| `GRID_WIDTH` | `4` | Side length of the router mesh. |
| `MAX_SIM_TIME` | `20000` | Maximum number of simulation half-edges before forced termination. |
| `TIMEOUT_CYCLES` | `1024` | Number of posedges to wait for `HREADYOUT` before declaring a timeout failure. |

### Full-System AHB Integration Test (`tb_nocAhbIntegration1.cpp`)

**What it tests:**

Wires the real `noc` mesh to two `niAhbInitiator` masters and two `niAhbTarget`
slaves on four distinct routers (one NI per router), driving concurrent AHB
traffic so each master reaches each slave through full request→response round
trips.

Node placement (default 4×4 grid):

| Node | Router | Role |
|------|--------|------|
| Initiator 0 | (0,0) | AHB master |
| Initiator 1 | (3,3) | AHB master |
| Slave A | (0,3) | AHB slave (4 registers) |
| Slave B | (3,0) | AHB slave (4 registers) |

Shared address map:

| Address range | Destination |
|---------------|-------------|
| `0x0000_0000 – 0x0FFF_FFFF` | Slave A (0,3) |
| `0x1000_0000 – 0x1FFF_FFFF` | Slave B (3,0) |

Slave register reset values (select = `HADDR[3:2]`):

| Register | Slave A reset | Slave B reset |
|----------|---------------|---------------|
| 0 | `0xA000_0000` | `0xB000_0000` |
| 1 | `0xA111_1111` | `0xB111_1111` |
| 2 | `0xA222_2222` | `0xB222_2222` |
| 3 | `0xA333_3333` | `0xB333_3333` |

Initiator 0 transactions (all `HSIZE = WORD`, `HTRANS = NONSEQ`):

| # | Type | Address | Data | Expected |
|---|------|---------|------|----------|
| 0 | Read  | `0x0000_0000` | — | `0xA000_0000` |
| 1 | Read  | `0x1000_0000` | — | `0xB000_0000` |
| 2 | Write | `0x0000_0004` | `0x0000_0001` | Slave A reg1 |
| 3 | Read  | `0x0000_0004` | — | `0x0000_0001` |
| 4 | Write | `0x1000_0004` | `0x0000_0002` | Slave B reg1 |
| 5 | Read  | `0x1000_0004` | — | `0x0000_0002` |

Initiator 1 transactions:

| # | Type | Address | Data | Expected |
|---|------|---------|------|----------|
| 0 | Read  | `0x0000_0000` | — | `0xA000_0000` |
| 1 | Read  | `0x1000_0000` | — | `0xB000_0000` |
| 2 | Write | `0x0000_0008` | `0x0000_00AA` | Slave A reg2 |
| 3 | Read  | `0x0000_0008` | — | `0x0000_00AA` |
| 4 | Write | `0x1000_0008` | `0x0000_00BB` | Slave B reg2 |
| 5 | Read  | `0x1000_0008` | — | `0x0000_00BB` |

**What it covers:**
- Two AHB masters on different routers reaching two slaves on different routers.
- Full AHB request→response round trips through instantiated `niAhbInitiator` and `niAhbTarget` modules.
- Address routing and source-based response routing back to the requesting master.
- Write-then-read data consistency plus default-value reads.
- Concurrent multi-master traffic against zero-wait-state slaves with no cross-talk.

---

## nocAhbIntegration2

```bash
make nocAhbIntegration2Tb [options]
```

**Options:**

| Variable | Default | Description |
|----------|---------|-------------|
| `GRID_WIDTH` | `4` | Side length of the router mesh. |
| `MAX_SIM_TIME` | `20000` | Maximum number of simulation half-edges before forced termination. |
| `TIMEOUT_CYCLES` | `1024` | Number of posedges to wait for `HREADYOUT` before declaring a timeout failure. |

### Shared-Port AHB Integration Test (`tb_nocAhbIntegration2.cpp`)

**What it tests:**

Like `nocAhbIntegration1`, but both initiators share one router port and both
targets share one router port via `niRouterPort` (`MAX_NI_PER_ROUTER = 2`),
exercising the NI-ID demux/arbiter in a full-system AHB context.

Node placement (default 4×4 grid):

| Node | Router | NI-ID | Role |
|------|--------|-------|------|
| Initiator 0 | (0,0) | 0 | AHB master |
| Initiator 1 | (0,0) | 1 | AHB master (shares port) |
| Target A | (3,3) | 0 | AHB slave |
| Target B | (3,3) | 1 | AHB slave (shares port) |

Shared address map (address range selects target NI-ID at router (3,3)):

| Address range | Destination |
|---------------|-------------|
| `0x0000_0000 – 0x0FFF_FFFF` | Target A (NI-ID 0) |
| `0x1000_0000 – 0x1FFF_FFFF` | Target B (NI-ID 1) |

Target register reset values follow the same per-target `0xAn…`/`0xBn…` pattern
as `nocAhbIntegration1` (select = `HADDR[3:2]`).

Initiator 0 transactions (all `HSIZE = WORD`, `HTRANS = NONSEQ`):

| # | Type | Address | Data | Expected |
|---|------|---------|------|----------|
| 0 | Read  | `0x0000_0000` | — | `0xA000_0000` |
| 1 | Read  | `0x1000_0000` | — | `0xB000_0000` |
| 2 | Write | `0x0000_0004` | `0x0000_0001` | Target A reg1 |
| 3 | Read  | `0x0000_0004` | — | `0x0000_0001` |
| 4 | Write | `0x1000_0004` | `0x0000_0002` | Target B reg1 |
| 5 | Read  | `0x1000_0004` | — | `0x0000_0002` |

Initiator 1 transactions:

| # | Type | Address | Data | Expected |
|---|------|---------|------|----------|
| 0 | Read  | `0x0000_0000` | — | `0xA000_0000` |
| 1 | Read  | `0x1000_0000` | — | `0xB000_0000` |
| 2 | Write | `0x0000_0008` | `0x0000_00AA` | Target A reg2 |
| 3 | Read  | `0x0000_0008` | — | `0x0000_00AA` |
| 4 | Write | `0x1000_0008` | `0x0000_00BB` | Target B reg2 |
| 5 | Read  | `0x1000_0008` | — | `0x0000_00BB` |

**What it covers:**
- Two AHB masters sharing one NoC ingress port (round-robin arbitration in `niRouterPort`).
- Two AHB slaves sharing one NoC egress port (NI-ID demux in `niRouterPort`).
- NI-ID routing in both request and response paths.
- Concurrent AHB transactions with register read-back verification and no cross-talk.
- AHB protocol compliance under NI-ID multiplexing stress.

---

## Protocol Assertions

The AXI-Lite testbenches bind a reusable SystemVerilog protocol checker,
`axil_checker.sv` (in `tb/directedTb/assertions/`), to every AXI4-Lite port. It is compiled
into the simulation with Verilator's `--assert` flag; any violation fires a
`$error` tagged with the instance's `LABEL`, and coverage points confirm every
channel actually handshakes. The checker was adapted from the
[verilaxi](https://github.com/nelsoncsc/verilaxi) project by Nelson Campos.

**`axil_checker` — parameters and rules**

Parameterised by `ADDR_WIDTH` (default 32), `DATA_WIDTH` (default 32), and a
`LABEL` string used in error messages. It taps the five AXI4-Lite channels
(AW, W, B, AR, R) and continuously checks, on every `posedge clk` (disabled
while `rst_n` is low):

| Rule | Description |
|------|-------------|
| 1 — VALID stability | `*VALID` must not deassert before its `*READY` handshake completes (checked on AW/W/B/AR/R). |
| 2 — Payload stability | `AWADDR`, `ARADDR`, `WDATA`/`WSTRB`, and `RDATA`/`RRESP` must stay stable while `VALID` is high and `READY` is low. |
| 3 — No X on VALID | Every `*VALID` must be a known value after reset. |
| 4 — No X on RDATA | `RDATA` must not contain X/Z while `RVALID` is high. |
| 5 — Legal responses | `BRESP` and `RRESP` must be `OKAY`; an error response (`SLVERR`/`DECERR`) is flagged. |

**Coverage:** five `cover property` points confirm that each channel
(`AW`, `W`, `B`, `AR`, `R`) is exercised with at least one `VALID && READY`
handshake.

**Where it is instanced:**

| Testbench | Checker instances (`LABEL`) | Port monitored |
|-----------|-----------------------------|----------------|
| `niAxiLiteInitiator` | `AXIL_INITIATOR` | DUT's AXI-Lite subordinate port (C++ drives AW/W/AR, DUT drives B/R). |
| `niAxiLiteTarget` | `AXIL_TARGET` | DUT's AXI-Lite manager port toward the subordinate model. |
| `nocAxiIntegration1` | `AXIL_INIT0`, `AXIL_INIT1`, `AXIL_TGTA`, `AXIL_TGTB` | One checker per manager port and per target subordinate port. |
| `nocAxiIntegration2` | `AXIL_INIT0`, `AXIL_INIT1`, `AXIL_TGTA`, `AXIL_TGTB` | Same four ports, with both initiators and both targets sharing router ports. |

The APB and AHB testbenches do not bind a formal protocol checker; their
handshakes are validated procedurally inside the C++ drivers and by the
end-to-end payload/response checks described in each test's section.

---

## niAxiLiteInitiator

```bash
make niAxiLiteInitiatorTb [options]
```

**Options:**

| Variable | Default | Description |
|----------|---------|-------------|
| `GRID_WIDTH` | `4` | Side length of the router mesh. |
| `MAX_SIM_TIME` | `20000` | Maximum number of simulation half-edges before forced termination. |
| `TIMEOUT_CYCLES` | `512` | Number of posedges to wait for a handshake or response packet before declaring a timeout failure. |

### AXI-Lite Initiator NI Test (`tb_niAxiLiteInitiator.cpp`)

**What it tests:**

Drives AXI4-Lite write and read transactions into the `niAxiLiteInitiator` at
router (0,0) and verifies that the NI serialises them into correctly-formed NoC
request packets. The testbench itself plays the role of the remote responder at
router (RSP_ROW, RSP_COL) — default (3,3) — decoding each request packet and
injecting a scripted response packet (B for writes, R for reads) back into the
mesh. A single-entry address map routes the whole `0x0000_0000 – 0x7FFF_FFFF`
range to the responder.

Four transactions are issued:

| # | Type | Address | Write Data | WSTRB | Expected Read Data | Response |
|---|------|---------|------------|-------|--------------------|----------|
| 0 | Write | `0x00001000` | `0xDEADBEEF` | `0xF` | — | OKAY |
| 1 | Read  | `0x00002004` | — | — | `0xCAFEBABE` | OKAY |
| 2 | Write | `0x00003008` | `0x12345678` | `0x3` | — | OKAY |
| 3 | Read  | `0x0000400C` | — | — | `0xA5A5A5A5` | OKAY |

For each transaction the testbench:
1. Drives the AXI-Lite channels (AW/W for writes, AR for reads) from the C++ driver.
2. Waits for the NI to emit a request packet on the mesh, then decodes and checks the address, write data, WSTRB, and write flag fields.
3. Injects a response packet with the source/destination coordinates swapped so it routes back to (0,0).
4. Completes the AXI-Lite response handshake (B channel for writes, R channel for reads) and — for reads — checks the returned `RDATA` and `RRESP`.

**What it covers:**
- AXI-Lite-to-packet serialisation for both write (AW/W) and read (AR) commands.
- Correct encoding of address, write data, WSTRB, and the write/read flag into the NoC packet.
- Response-packet deserialisation: `BRESP` for writes, `RDATA`/`RRESP` for reads.
- Full valid/ready handshaking on all five AXI-Lite channels (AW, W, B, AR, R).
- Protocol compliance is continuously checked by the bound `axil_checker` (verilaxi) assertion module.

---

## niAxiLiteTarget

```bash
make niAxiLiteTargetTb [options]
```

**Options:**

| Variable | Default | Description |
|----------|---------|-------------|
| `GRID_WIDTH` | `4` | Side length of the router mesh. |
| `MAX_SIM_TIME` | `20000` | Maximum number of simulation half-edges before forced termination. |
| `TIMEOUT_CYCLES` | `512` | Number of posedges to wait for packet acceptance, AXI completion, or read response before declaring a timeout failure. |

### AXI-Lite Target NI Test (`tb_niAxiLiteTarget.cpp`)

**What it tests:**

Injects NoC request packets at a source router (0,0) destined for an
`niAxiLiteTarget` connected at router (1,1). The target NI unpacks each packet,
drives a full AXI4-Lite transaction to a simple 4-register subordinate model,
and — for reads — sends a response packet carrying `RDATA` back through the mesh
to the source router.

| # | Type | Address | Write Data | Expected Read Data |
|---|------|---------|------------|--------------------|
| 0 | Write | `0x00000000` | `0xDEADBEEF` | — |
| 1 | Write | `0x00000004` | `0xCAFEBABE` | — |
| 2 | Read  | `0x00000000` | — | `0xDEADBEEF` |
| 3 | Read  | `0x00000004` | — | `0xCAFEBABE` |
| 4 | Read  | `0x00000008` | — | `0xCCCC2222` |
| 5 | Read  | `0x0000000C` | — | `0xDDDD3333` |

Tests 0–1 write known values into subordinate registers 0 and 1. Tests 2–3 read
them back; tests 4–5 read unmodified registers (reset values) to confirm the read
path works independently of the write path. Register select uses `addr[3:2]`.

**AXI-Lite subordinate model (in `tb_niAxiLiteTarget_top.sv`):**

A zero-wait-state AXI4-Lite subordinate with four word-aligned 32-bit registers.
Like the common Xilinx AXI4-Lite template, it asserts `AWREADY`/`WREADY` only
when `AWVALID` and `WVALID` are both high, so a manager that waits for
`AWREADY` before asserting `WVALID` would deadlock. It holds `ARREADY` high,
latches writes on `WVALID && WREADY`, and always returns `BRESP = OKAY` /
`RRESP = OKAY`. Reset values:

| Register | Address | Reset Value |
|----------|---------|-------------|
| 0 | `0x0` | `0xAAAA0000` |
| 1 | `0x4` | `0xBBBB1111` |
| 2 | `0x8` | `0xCCCC2222` |
| 3 | `0xC` | `0xDDDD3333` |

**What it covers:**
- Packet-to-AXI-Lite deserialisation in `niAxiLiteTarget`.
- Full AXI4-Lite manager generation toward the subordinate (AW/W/B and AR/R handshakes).
- Write path: payload fields correctly driven to the subordinate; reads return updated then reset values.
- Read path round-trip: request packet in, AXI read, response packet back to the source using coordinates extracted from the request.
- Continuous protocol checking via the bound `axil_checker` (verilaxi) assertion module.

---

## nocAxiIntegration1

```bash
make nocAxiIntegration1Tb [options]
```

**Options:**

| Variable | Default | Description |
|----------|---------|-------------|
| `GRID_WIDTH` | `4` | Side length of the router mesh. |
| `MAX_SIM_TIME` | `20000` | Maximum number of simulation half-edges before forced termination. |
| `TIMEOUT_CYCLES` | `512` | Number of posedges to wait for an AXI response before declaring a timeout failure. |

### Full-System AXI-Lite Integration Test (`tb_nocAxiIntegration1.cpp`)

**What it tests:**

Wires the real `noc` mesh to two `niAxiLiteInitiator` managers and two
`niAxiLiteTarget` subordinates on four distinct routers (one NI per router), and
drives concurrent AXI4-Lite traffic so each manager reaches each target through
full request→response round trips.

Node placement (default 4×4 grid):

| Node | Router | Role |
|------|--------|------|
| Manager 0 | (0,0) | AXI-Lite master |
| Manager 1 | (3,3) | AXI-Lite master |
| Target A | (0,3) | AXI-Lite subordinate (4 registers) |
| Target B | (3,0) | AXI-Lite subordinate (4 registers) |

Shared address map:

| Address range | Destination |
|---------------|-------------|
| `0x0000_0000 – 0x0FFF_FFFF` | Target A (0,3) |
| `0x1000_0000 – 0x1FFF_FFFF` | Target B (3,0) |

Target register reset values (select = `addr[3:2]`):

| Register | Target A reset | Target B reset |
|----------|----------------|----------------|
| 0 | `0xA000_0000` | `0xB000_0000` |
| 1 | `0xA111_1111` | `0xB111_1111` |
| 2 | `0xA222_2222` | `0xB222_2222` |
| 3 | `0xA333_3333` | `0xB333_3333` |

Transactions (diagonal cross-traffic):

| Manager | # | Type | Address | Data | Expected |
|---------|---|------|---------|------|----------|
| M0 | 0 | Write | `0x0000_0000` | `0x1111_0000` | Target A reg0, BRESP OKAY |
| M0 | 1 | Read  | `0x0000_0000` | — | `0x1111_0000` |
| M0 | 2 | Read  | `0x1000_0008` | — | `0xB222_2222` (Target B reg2, default) |
| M1 | 0 | Write | `0x1000_0004` | `0x2222_0004` | Target B reg1, BRESP OKAY |
| M1 | 1 | Read  | `0x1000_0004` | — | `0x2222_0004` |
| M1 | 2 | Read  | `0x0000_000C` | — | `0xA333_3333` (Target A reg3, default) |

**What it covers:**
- Two AXI-Lite managers on different routers reaching two subordinates on different routers.
- Full AXI4-Lite request→response round trips (AW/W/B and AR/R) through instantiated NI modules.
- Address routing and source-based response routing back to the requesting manager.
- Write-then-read data consistency plus default-value reads.
- Diagonal cross-traffic with concurrent multi-manager load.
- Continuous protocol checking via the bound `axil_checker` (verilaxi) assertion module.

---

## nocAxiIntegration2

```bash
make nocAxiIntegration2Tb [options]
```

**Options:**

| Variable | Default | Description |
|----------|---------|-------------|
| `GRID_WIDTH` | `4` | Side length of the router mesh. |
| `MAX_SIM_TIME` | `20000` | Maximum number of simulation half-edges before forced termination. |
| `TIMEOUT_CYCLES` | `512` | Number of posedges to wait for an AXI response before declaring a timeout failure. |

### Shared-Port AXI-Lite Integration Test (`tb_nocAxiIntegration2.cpp`)

**What it tests:**

Like `nocAxiIntegration1`, but both managers share one router port and both
subordinates share one router port via `niRouterPort` (`MAX_NI_PER_ROUTER = 2`),
stressing the NI-ID demux/arbiter under sustained AXI-Lite load.

Node placement (default 4×4 grid):

| Node | Router | NI-ID | Role |
|------|--------|-------|------|
| Manager 0 | (0,0) | 0 | AXI-Lite master |
| Manager 1 | (0,0) | 1 | AXI-Lite master (shares port) |
| Target A | (3,3) | 0 | AXI-Lite subordinate |
| Target B | (3,3) | 1 | AXI-Lite subordinate (shares port) |

Shared address map (address range selects target NI-ID at router (3,3)):

| Address range | Destination |
|---------------|-------------|
| `0x0000_0000 – 0x0FFF_FFFF` | Target A (NI-ID 0) |
| `0x1000_0000 – 0x1FFF_FFFF` | Target B (NI-ID 1) |

Target register reset values are the same per-target `0xAn…`/`0xBn…` pattern as
`nocAxiIntegration1` (select = `addr[3:2]`). Each manager runs an eight-access
sequence mixing default-value reads, writes, and write-verify reads:

Manager 0 (NI-ID 0):

| # | Type | Address | Data | Expected |
|---|------|---------|------|----------|
| 0 | Read  | `0x0000_0000` | — | `0xA000_0000` |
| 1 | Read  | `0x1000_0000` | — | `0xB000_0000` |
| 2 | Write | `0x0000_0004` | `0x0000_0001` | Target A reg1 |
| 3 | Read  | `0x0000_0004` | — | `0x0000_0001` |
| 4 | Write | `0x1000_0004` | `0x0000_0002` | Target B reg1 |
| 5 | Read  | `0x1000_0004` | — | `0x0000_0002` |
| 6 | Read  | `0x1000_0008` | — | `0xB222_2222` (default) |
| 7 | Read  | `0x0000_000C` | — | `0xA333_3333` (default) |

Manager 1 (NI-ID 1):

| # | Type | Address | Data | Expected |
|---|------|---------|------|----------|
| 0 | Read  | `0x0000_0000` | — | `0xA000_0000` |
| 1 | Read  | `0x1000_0000` | — | `0xB000_0000` |
| 2 | Write | `0x0000_0008` | `0x0000_00AA` | Target A reg2 |
| 3 | Read  | `0x0000_0008` | — | `0x0000_00AA` |
| 4 | Write | `0x1000_0008` | `0x0000_00BB` | Target B reg2 |
| 5 | Read  | `0x1000_0008` | — | `0x0000_00BB` |
| 6 | Read  | `0x1000_0004` | — | `0xB111_1111` (default) |
| 7 | Read  | `0x0000_000C` | — | `0xA333_3333` (default) |

**What it covers:**
- Two AXI-Lite managers sharing one NoC ingress port (round-robin arbitration).
- Two subordinates sharing one NoC egress port (NI-ID demux).
- NI-ID routing in both request and response paths.
- Concurrent AXI-Lite traffic with write coherency and default-value reads, no cross-talk.
- Continuous protocol checking via the bound `axil_checker` (verilaxi) assertion module.

---

## Cross-Protocol Bridge Integration

These three full-system tests exercise the
[target-side protocol-conversion layer](Architecture#mixed-protocols-target-side-protocol-conversion):
an **AXI4-Lite CPU**, an **AHB-Lite DMA** and an **APB IO** block all access a
**single peripheral** through the mesh, with the peripheral node decoding each
packet's protocol opcode and converting to its local bus via the appropriate
target NI + bridge. The three tests differ only in the peripheral's protocol
(and therefore which target wrapper and bridges are exercised):

| Test | Peripheral | Target wrapper | Bridged initiators | Native (no bridge) |
|------|-----------|----------------|--------------------|--------------------|
| `nocBridgeIntegration1` | APB | `apbTargetBridge` | AXI-Lite, AHB-Lite | APB |
| `nocBridgeIntegration2` | AHB-Lite | `ahbTargetBridge` | AXI-Lite, APB | AHB-Lite |
| `nocBridgeIntegration3` | AXI4-Lite | `axiTargetBridge` | AHB-Lite, APB | AXI4-Lite |

**Shared setup (all three tests):**

Node placement (default 4×4 grid, one NI per router):

| Node | Router | Protocol | Role |
|------|--------|----------|------|
| CPU | (0,0) | AXI4-Lite | master (driven by C++) |
| DMA | (3,3) | AHB-Lite | master (driven by C++) |
| IO | (3,0) | APB | master (driven by C++) |
| Peripheral | (0,3) | test-specific | target wrapper + slave |

All three initiators share a single-entry address map
(`0x0000_0000 – 0x0FFF_FFFF → peripheral (0,3)`) and the fabric payload is
widened to `FAB_PAYLOAD = 96` bits, so the native AXI/AHB payloads (71 bits)
and APB payload (69 bits) are all zero-padded up to a common width — deliberately
larger than any native payload to exercise the
[padding path](Architecture#future-proof-payload-padding). The fabric packet
carries an additional `PROTOCOL_WIDTH`-bit opcode above the payload.

The peripheral is a zero-wait-state 4-register slave (select = `addr[3:2]`) with
distinct reset values so responses can be attributed to the right register:

| Register | Reset value |
|----------|-------------|
| 0 | `0xC000_0000` |
| 1 | `0xC111_1111` |
| 2 | `0xC222_2222` |
| 3 | `0xC333_3333` |

**Stimulus (identical 12-check sequence in each test):**

Each of the three masters drives the peripheral, and every master reads back
values written by the others to prove cross-protocol sharing of one endpoint:

| # | Initiator | Type | Address | Data | Expected |
|---|-----------|------|---------|------|----------|
| 0 | CPU (AXI) | Read | `0x0` | — | `0xC000_0000` (reg0 baseline) |
| 1 | CPU (AXI) | Write | `0x4` | `0xAAAA_1111` | reg1 |
| 2 | CPU (AXI) | Read | `0x4` | — | `0xAAAA_1111` |
| 3 | DMA (AHB) | Read | `0x8` | — | `0xC222_2222` (reg2 baseline) |
| 4 | DMA (AHB) | Write | `0xC` | `0xBBBB_3333` | reg3 |
| 5 | DMA (AHB) | Read | `0xC` | — | `0xBBBB_3333` |
| 6 | DMA (AHB) | Read | `0x4` | — | `0xAAAA_1111` (CPU-written) |
| 7 | CPU (AXI) | Read | `0xC` | — | `0xBBBB_3333` (DMA-written) |
| 8 | IO (APB) | Read | `0x4` | — | `0xAAAA_1111` (CPU-written) |
| 9 | IO (APB) | Write | `0x8` | `0xDDDD_2222` | reg2 |
| 10 | IO (APB) | Read | `0x8` | — | `0xDDDD_2222` |
| 11 | CPU (AXI) | Read | `0x8` | — | `0xDDDD_2222` (IO-written) |

Each test passes only when all **12** checks succeed.

Two tests add checks on top of the shared sequence:

- **`nocBridgeIntegration1` (13 checks):** the APB slave flags any read that
  arrives with a non-zero `PSTRB`; APB4 requires `PSTRB` low on reads. The IO
  master deliberately drives `PSTRB = 0xF` on its reads.
- **`nocBridgeIntegration2` (20 checks):** the AHB slave writes only the byte
  lanes selected by `HSIZE`/`HADDR[1:0]`. A CPU byte write (`WSTRB = 0010`) and
  an IO halfword write (`PSTRB = 1100`) must leave the other bytes intact, and
  strobes AHB cannot express (`WSTRB = 0101`, `PSTRB = 0000`) must return
  `SLVERR`/`PSLVERR` without changing the register.

**What they cover:**
- Opcode tagging at the initiator node and opcode decode/demux at the target wrapper.
- All six protocol bridges plus the three "native, no-bridge" direct paths across the three tests (the full 3×3 initiator × peripheral matrix).
- Payload padding: native 69/71-bit payloads carried over a 96-bit fabric payload.
- Cross-protocol sharing of a single endpoint — each master correctly reads data written by the other two protocols.
- Write/read data consistency and baseline (reset-value) reads through the conversion chain.
- Single-outstanding serialisation at the target wrapper (one transaction driven onto the peripheral bus at a time) with responses re-tagged and routed back to the originating initiator.

### nocBridgeIntegration4: mixed protocols, two NIs per router

Two initiators of different protocols share one router and two target wrappers
of different peripheral protocols share another, each through `niRouterPort`
(`MAX_NI_PER_ROUTER = 2`, fabric payload = native AXI width 71 + opcode).

| Router | NI_ID 0 | NI_ID 1 |
|--------|---------|---------|
| (0,0) | CPU, AXI4-Lite initiator | DMA, AHB-Lite initiator |
| (3,3) | `apbTargetBridge` + APB slave (`0x0000_0000`) | `ahbTargetBridge` + AHB slave (`0x1000_0000`) |

The APB slave resets to `0xA000_0000`..`0xA333_3333` and the AHB slave to
`0xB000_0000`..`0xB333_3333`. 19 checks:

- CPU and DMA each read baselines, write and read back both peripherals, and
  read values written by the other initiator (13 checks).
- Three concurrent read pairs (CPU and DMA issue in the same cycle): to
  different targets, to different targets crossed over, and to the same target
  (6 checks).

This covers the NI-ID fields through the bridge wrappers, `niRouterPort`
ingress arbitration and egress demux on both routers, and response return to the
correct initiator on a shared router.

## Clock-Domain-Crossing Tests

These benches verify the asynchronous NI clocking layer
([`asyncFifo` / `cdcNiBridge`](Architecture#multiple-clock-domains-asynchronous-ni-clocking)).
Each runs its clocks at deliberately unequal, coprime half-periods so the domains
drift through every phase relationship.

### `asyncFifo` Unit Test (`tb_asyncFifo.cpp`)

Streams 256 payloads through the dual-clock FIFO with the write clock faster than
the read clock (half-periods 2 and 3), which exercises the full/empty backpressure
on both sides. A software reference model checks every value read out matches the
value written in, **in order**, with no loss or duplication. Passes when all
256/256 items are checked with zero errors.

### `cdcNiBridge` Unit Test (`tb_cdcNiBridge.cpp`)

Wires the bridge's fabric side as a combinational loopback so each packet pushed
into the NI ingress must return on the NI egress after crossing **both** clock
boundaries. 256 packets are driven with the NI and fabric clocks at different
frequencies (half-periods 3 and 2); the checker confirms in-order, unchanged
return of every packet. Passes at 256/256.

### Async Full-System Integration Test (`tb_nocAsyncIntegration1.cpp`)

Reuses the two-initiator / two-target APB topology of
[`nocApbIntegration1`](Verification#nocapbintegration1) but places each region in
its own clock domain:

| Domain | Clock | Contents |
|--------|-------|----------|
| Initiator | `i_initClk` (half-period 3) | both `niApbInitiator` masters |
| Fabric | `i_clk` (half-period 2) | the `noc` mesh |
| Target | `i_tgtClk` (half-period 5) | both `niApbTarget` slaves + peripherals |

Every NI is wrapped in a `cdcNiBridge`, so all request/response traffic crosses
two clock boundaries per direction. The two APB master FSMs run concurrently off
the initiator clock and issue the same 12 read/write transactions as the
synchronous bench (baseline reads, writes, read-backs, and cross-initiator
sharing of both targets). Passes when all **12/12** transactions complete with
correct data, demonstrating initiators and targets operating at frequencies
unrelated to each other and to the fabric.

## Formal Verification

### router

The `router` (with its five per-output `arbiter`s, their `roundRobinArbiter`s
and five
`synchronousFifo`s) is proven with JasperGold FPV. Unlike the directed tests,
the proof holds for **every** possible input sequence: all input packets,
valids and downstream readys are left unconstrained.

```bash
setenv GRID '<your bsub/LSF prefix>'   # optional, empty runs locally
make formalRouterTb
```

Logs (`jg.log`, property summary and coverage report) are written to
`logs/formalRouterTb/`.

| File | Purpose |
|------|---------|
| [routerTb.sv](https://github.com/tms4517/networkOnChip/blob/main/tb/formal/router/routerTb.sv) | Instantiates the DUT and checker; leaves every input free. |
| [routerAssertions.sv](https://github.com/tms4517/networkOnChip/blob/main/tb/formal/router/routerAssertions.sv) | Reference models, assumptions, assertions and covers. |
| [jg/jg.tcl](https://github.com/tms4517/networkOnChip/blob/main/tb/formal/router/jg/jg.tcl) | Analyze, prove and coverage script. |

What is proven, in summary: valid/ready output behaviour, XY routing on every
output, no packet loss/duplication/corruption (via a symbolic tracked packet),
per-output round-robin fairness and work-conserving forward progress at one
packet per cycle per output. Covers show all five outputs forwarding in the
same cycle and each output forwarding on consecutive cycles.

The full list of assumptions, assertions, covers and results is in the
[router formal verification plan](https://github.com/tms4517/networkOnChip/blob/main/tb/formal/router/router_fv_plan.md).

> [!NOTE]
> For a formal verification environment using the open source tool SymbiYosys
> instead of Jasper, checkout branch `useSbyInsteadOfJasper`.
