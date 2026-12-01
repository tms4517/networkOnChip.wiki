Read

Read

Read memory

Read , lines 1 to 300

Read

Read

Read

Read , lines 300 to 466

Read

Read

Read , lines 1 to 400

Searched for regex `o_routerToNiReady\s*=|posted|POSTED|timeout` (`networkOnChip` · `rtl/**`), 27 results

Read , lines 1 to 60

Read , lines 1 to 370

Searched for regex `SEQ|BUSY|NONSEQ|i_hready|hsize` (`networkOnChip` · `rtl/ni/niAhbInitiator.sv`), 12 results

Read

Searched for regex `FIFO_ADDRESS_W|MAX_NI_PER_ROUTER|PROTOCOL_WIDTH|ty_ADDR_MAP_ENTRY` (`networkOnChip` · `rtl/pa_noc.sv`), 7 results

No matches found. Your search pattern might be excluded completely by either the search.exclude settings or .*ignore files.
If you believe that it should have results, you can check into the .*ignore files and the exclude setting (here are some excluded patterns for reference:[**/node_modules,**/bower_components,**/*.code-search]).
Then if you want to include those files you can call the tool again by setting "includeIgnoredFiles" to true.

Searched for regex `state_d = i_awready \? ST_W|posted: a request packet|o_eastValid <= eastValid|packetForwarded = \||readReq = i_arvalid|ADDR_W-2:0` (`networkOnChip` · `rtl/**`), 8 results

# Critical review: `networkOnChip`

I looked at the router, the round-robin arbiter, the sync and async FIFOs, `cdcNiBridge`, the AXI-Lite initiator and target NIs, and how the AHB initiator handles writes. I didn't run any simulations, so the deadlock and throughput points below come from reading the code. The style is clean and consistent, and the bottom-up testbenches and router formal work are better than most hobby NoCs. The serious problems are in the architecture and in protocol compliance, not in style.

## High severity

**1. AXI4-Lite manager breaks the AXI handshake rule and can hang.**
`niAxiLiteTarget.sv:261`, `ahbToAxiLiteBridge.sv:151` and `apbToAxiLiteBridge.sv:137` only raise `WVALID` after `AWREADY` has been seen (ST_AW → ST_W). AMBA AXI §A3.3.1 says a manager must not wait for `AWREADY` before asserting `WVALID`. Many common AXI-Lite subordinates, including the Xilinx/AMD IP template, only raise `AWREADY` once both `AWVALID` and `WVALID` are high. Against those, the NI waits forever. Your benches pass because your own slave models accept AW without W. The comment that presents "never presents AW and W simultaneously" as a feature describes this bug.

**2. Each router handles at most one packet every two cycles, shared by all outputs.**
- `router.sv` has one arbiter feeding all five outputs, not one arbiter per output with a crossbar. Two packets going to different, free outputs still take turns.
- The registered output valid clears itself after the handshake (`router.sv:356`), and the arbiter only re-arbitrates on that registered handshake (`router.sv:455`). The next packet can't load until the following cycle.
- `grant_q` is also registered, so each hop takes about 3 cycles.

A standard 5-port router can move up to 5 packets per cycle; this one manages 0.5. The README calls the project a "deployable IP", which these numbers don't support.

**3. The shared output stage probably removes XY routing's deadlock freedom.**
XY routing is only deadlock-free when each output channel is an independent resource. Here, a granted packet holds the router's single output stage until its next hop accepts it. A likely cycle between neighbours A and B:
- A holds a packet bound east, waiting for space in B's west-input FIFO.
- That FIFO only drains through B's output stage.
- B's output stage holds a packet bound west, waiting for space in A's east-input FIFO.
- That FIFO only drains through A's output stage.

Heavy two-way traffic can fill both FIFOs. The single-router formal proof can't catch this because it assumes downstream ready signals are unconstrained.

**4. Requests and responses share one network with no separation.**
Target NIs stop accepting new requests until their response has been accepted by the mesh (ST_RESP in the AXI target; similar in the bridges). Requests and responses use the same physical channels, with no virtual channels and no separate response network. That is the classic setup for message-dependent (protocol) deadlock. Posted AHB/APB writes are not limited per initiator, so they can fill the fabric.

## Medium severity

5. **Write semantics are inconsistent across protocols.** AXI-Lite writes wait for the response; AHB and APB writes are posted. The comment at `niAhbInitiator.sv:13` says posting matches "the APB/AXI NI behaviour", which is wrong for AXI. Posted writes always return OKAY, so `PSLVERR`/`HRESP` errors from the target are lost. Ordering between writes and later reads to *different* targets is not guaranteed and is not documented as a system-level hazard.
6. **Only one transaction can be outstanding per NI, and nothing times out.** Throughput per initiator is limited by round-trip latency. One subordinate that never responds hangs its initiator and blocks its router port for good; this is documented in comments but there is no recovery.
7. **Reads always win over writes.** In `niAxiLiteInitiator.sv:95`, a manager that keeps issuing reads can starve its own writes indefinitely.
8. **Clock-domain crossing and reset are not ready for real use.**
   - There are no reset synchronizers anywhere, so each domain's async reset is released without synchronization.
   - There are no SDC or CDC constraints (`create_clock`, `set_max_delay` / skew limits on the Gray-coded pointers) and no `ASYNC_REG`-style attributes on the synchronizer flops.
   - Yosys generic synthesis gives no timing at all, so the project has no Fmax or timing closure data.
9. **`asyncFifo` breaks for `ADDR_W < 2`.** The `[ADDR_W-2:0]` slice at `asyncFifo.sv:77` fails there, and nothing checks the parameter. With depth 4 and two-flop synchronizers, the pointer round trip will also slow the CDC down under sustained traffic.
10. **Address decode is costly.** Each initiator does a linear first-match search over `GRID_WIDTH²` entries with two 32-bit comparators each. Overlapping address-map entries are silently resolved by priority instead of being rejected (the generator may check this; I didn't look).

## Lower severity / hygiene

11. **Wasted area and power on wide datapaths.** Wide packet registers have resets and are zero-muxed (`valid ? packet : '0`), and the arbiter is AND-OR muxed. Gating on valid would suffice.
12. **Hard-coded port count.** `roundRobinArbiter` and `arbiter` assume exactly 5 clients, while the surrounding code is otherwise parameterized.
13. **`PROTOCOL_WIDTH = 2` leaves room for one more protocol.** Each new protocol also needs bridges to and from every existing one, so the bridge count grows as N². A canonical internal transaction format (one converter per protocol) would grow as N.
14. **README overclaims.**
    - "deployable IP" (see items 1–4).
    - "every input port gets a fair share of its output": it's fair access to one shared output stage.
    - The contribution section points to a `supportWishbone` PR that doesn't exist.

## Verification gaps

- Formal covers a single router. There's no mesh-level check of deadlock or forward progress (even a 2×1 or 2×2 mesh with bounded traffic would find item 3).
- Directed tests exercise functionality but not saturation. There are no throughput or latency measurements and no long random stress runs with all endpoints injecting.
- There's no code or functional coverage, so "verified" can't be measured.
- The AXI checker didn't flag item 1 because it checks your NI against your own permissive slave models. Testing against a third-party AXI-Lite subordinate (or AXI VIP) would expose it.

## Suggested priority

1. Fix the AW/W dependency in all three AXI manager FSMs (drive AW and W together; track each handshake separately).
2. Rework the router into per-output arbitration with a 5×5 crossbar and output registers that accept back-to-back packets. That fixes throughput and the shared-stage deadlock.
3. Separate requests from responses (two physical networks or virtual channels).
4. Add reset synchronizers, CDC constraints and a real SDC; report Fmax.
5. Add a mesh-level saturation stress test, and a formal liveness check on a small mesh.
