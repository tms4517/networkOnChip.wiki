# Known Limitations

This page lists the known limitations of the current design and the gaps in its
verification.

## Architecture

### Requests and responses share one network

Requests and responses travel on the same physical channels, with no virtual
channels and no separate response network. A target NI (and each target bridge)
stops accepting new requests until the mesh has accepted its response packet
(`ST_RESP`). If the fabric fills with requests that are waiting on targets whose
responses cannot enter the mesh, the system can deadlock (message-dependent, or
protocol, deadlock). XY routing prevents routing deadlock only; it does not
prevent this.

The risk is reduced, but not removed, because every initiator NI holds at most
one transaction in flight and all writes are non-posted.

### One outstanding transaction per NI, and no timeout

- Each initiator NI issues one transaction and waits for its response before
  accepting the next, so per-initiator throughput is bounded by the round-trip
  latency through the mesh.
- No NI has a timeout. A subordinate that never completes its handshake parks
  its target NI, which then holds its router port and leaves the requesting
  initiator waiting indefinitely. There is no recovery short of reset.

### Reads take priority over writes in `niAxiLiteInitiator`

When a read and a write are both pending, the read always wins. A manager that
issues reads back-to-back can starve its own writes indefinitely.

### Ordering across targets

Each initiator completes a transaction only after its response returns, so a
completed write is visible at its target. There is no ordering guarantee between
different initiators, and no read-modify-write atomicity across managers; any
such requirement must be handled above the NoC.

## Address decode

- Each initiator NI decodes the address with a linear first-match search over
  `NUM_ADDR_MAP_ENTRIES` entries (default `GRID_WIDTH * GRID_WIDTH`), using two
  32-bit comparators per entry. Area and decode delay grow with the size of the
  map.
- Overlapping entries are resolved by priority (the lowest index wins) without a
  warning. [Auto-Configuration](Auto-Configuration) rejects overlapping ranges,
  but a hand-written `ADDR_MAP` is not checked.

## Verification gaps

- **No mesh-level deadlock or liveness proof.** Formal verification covers a
  single router with unconstrained downstream ready signals, so it cannot detect
  deadlock that involves several routers or the request/response dependency
  described above.
- **No saturation testing.** Directed tests check functionality but not
  behaviour under load: there are no throughput or latency measurements and no
  long random stress runs with every endpoint injecting.
- **No coverage.** Neither code nor functional coverage is collected, so the
  completeness of the directed tests is not measured.
- **Limited third-party compliance testing.** Protocol checks run against the
  project's own subordinate models. There is no testing against a third-party AXI, AHB or APB verification IP.
