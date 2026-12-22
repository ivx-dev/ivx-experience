# ivx-experience
IVX L8 experience policy and deterministic host simulation

> **Moved.** This code now lives in
> [ivx-hmi `experience/attention`](https://github.com/ivx-dev/ivx-hmi/tree/main/experience/attention)
> (ivx-hmi `cb8b186`), where all of L8 is kept (IVX-IMP §2). The reducer, its
> tests and `simulator/replay.py` moved without a behaviour change: the eight M0
> traces replay byte-identically. The ivx integration workspace stopped pinning
> this repository in `db9c46e`. Nothing here is maintained; make changes in ivx-hmi.

## M0 host policy

Run `scripts/ci host` on Linux with CMake 3.16+, Ninja and a C++17 compiler.
Use `scripts/ci stress` with Clang and its sanitizer and libFuzzer runtimes.
Both commands build out of tree. The nightly job runs the same bounded stress suite.

The initial reducer implements the preference step of IVX-EXP §5.1. Input is a
frozen cut of up to 64 current claims. This is a host fixture bound. The caller
has already reconciled source sessions, removed old generations and evaluated
eligibility. Expiration uses the injected clock. Rank, incumbent, source and claim
ID determine the winner independent of delivery order. IDs here are unsigned
numeric keys. Invalid or duplicate entries reject the cut. No result grants
capture, vehicle access or permission to dispatch an operation.

## Integration traces

Use the [integration workspace](https://github.com/ivx-dev/ivx) to run the pinned
`scripts/bootstrap` and `scripts/run-host-tests` pair. The Python host adapter
loads the local reducer and consumes the IVX-API oracle and descriptors generated
from the locked Artheia package. Scenarios, input fixtures and expected traces
live with the integration revision. The Python event names and C ABI are private
test controls. They define no production message format.

The current host model covers attention selection, rotary cutover, temporary
binding loss, admission and confirmation. Audio grants, manual intent, freshness
and restart notifications are injected doubles. Full L8 lifecycle, distributed
authority, a physical dial, Nina runtime and board behavior remain unqualified.
