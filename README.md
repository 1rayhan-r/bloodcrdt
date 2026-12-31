# bloodcrdt

[![Written in Blood](https://raw.githubusercontent.com/build-on-blood/brand-kit/main/bob-brand-kit/badges/written-in-blood.svg)](https://github.com/build-on-blood/awesome-blood)

Conflict-free replicated data types for Blood. No dependencies, no capabilities, no FFI —
pure Blood with a property-tested join.

## Demo

<video src="media/bloodcrdt-demo.mp4" controls muted width="540"></video>

## What's here

| Type | Notes |
|---|---|
| `GCounter` | grow-only counter, per-replica max on merge |
| `PnCounter` | positive/negative counter over two GCounter halves |
| `Lww` | last-writer-wins register; higher timestamp wins, replica id breaks ties |
| `GSet` | grow-only set (union) |
| `TwoPhaseSet` | add/remove via tombstone set (remove-wins) |
| `OrSet` | observed-remove, add-wins; unique tag per add, tombstones per tag |

Every join (`merged`) is tested as a semilattice over pseudo-random replica states:
commutative (`a ⊔ b == b ⊔ a`), associative (`(a ⊔ b) ⊔ c == a ⊔ (b ⊔ c)`) and
idempotent (`a ⊔ a == a`). 120 random states for counters, 80 for the OR-set.

```sh
blood check
blood test --engine vm
```

Both run without Clang. `blood run` needs Clang (nothing in the library does).

## Layout

- `gcounter.blood`, `pncounter.blood`, `lww.blood`, `sets.blood` — the CRDTs
- `property_tests.blood` — deterministic xorshift-generated law tests + behaviour tests
- `main.blood` — tiny demo (merge two counters, print the total)

## Roadmap

- RGA / LSEQ text sequences (collaborative editing)
- delta-state variants (emit only the changed part)
- JSON encoding for wire transfer
- benchmark: merge throughput vs. state size

## License

MIT
