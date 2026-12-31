# STATUS

Last verified: 2026-12-31, Blood 0.0.28, `blood test --engine vm` → 11/11 passed, `blood check` clean.

## Verified
- GCounter, PnCounter, Lww, GSet, TwoPhaseSet, OrSet implemented in pure Blood (`caps: []`-style, no FFI).
- Join-law property tests pass: commutativity, associativity, idempotence over random states.
- OrSet add-wins concurrency test passes; TwoPhaseSet remove-wins test passes.

## RGA text (added)
- `RgaText.new/fork/insert/delete/text/len/order/merged/same_text`.
- Tests: insert at start/middle/end; tombstone survives a stale replica; concurrent inserts on two branches converge in both merge orders; 40 randomized two-replica insert sessions converge, idempotent merge.

## Not done yet
- Delta-state variants, JSON encoding, benchmarks, UTF-8 multi-byte characters (RGA is byte-level today).

## Pitfalls found
- `u64` seed arithmetic overflows and traps: use `.wrapping_mul(x).wrapping_add(y)` in both steps.
- Assignment `x ^= x << 13` on a local works; shifts of u64 by constants are fine.
- `Map.lookup(k)` returns Option (use `?? 0`), `Map.get(k)` fails with NotFound.
- Mutating a second field while `for a in s.adds` iterates the same struct can trip the checker; collect tags into a Vec first.
