# VerBose-Lang Wiki

Welcome to the **VerBose-Lang** (`v0.11.0`) Wiki — documentation and quick-start guides for developers and AI agents.

## Start Here

- **Tutorial** — Minimal, complete guide to VerBose-Lang. Sections:
  - [1. Hello World & CLI](Tutorial#1-hello-world--cli)
  - [2. Types, Variables & Operators](Tutorial#2-types-variables--operators) (incl. 64-bit/scientific literals, IEEE-754 float `<>`)
  - [3. Strings & Interpolation](Tutorial#3-strings--interpolation)
  - [4. Control Flow & Pattern Matching](Tutorial#4-control-flow--pattern-matching)
  - [5. Deterministic `Defer`](Tutorial#5-deterministic-defer-v0100)
  - [6. Functions, Subs & `ByRef`](Tutorial#6-functions-subs--byref) (incl. typed `FuncPtr`/`SubPtr`)
  - [7. Structures, Enums & `With`](Tutorial#7-structures-enums--with)
  - [8. Tagged Unions / Sum Types](Tutorial#8-tagged-unions--sum-types-v090) (incl. `Match` exhaustiveness)
  - [9. Generics](Tutorial#9-generics-v080) (`Of T`)
  - [10. Arrays & Slices](Tutorial#10-arrays--slices) (incl. `std/span.vb`)
  - [11. Memory Management](Tutorial#11-memory-management-arena-heap-raw-pointers--mmio) (`Arena`, `Heap`, raw pointers & MMIO)
  - [12. Modules & C FFI](Tutorial#12-modules--c-ffi)
  - [13. Structured Concurrency](Tutorial#13-structured-concurrency-async--await) (`Async`/`Await`)
  - [14. Hardware Atomics & `std/sync`](Tutorial#14-hardware-atomics--stdsync-v0110)
  - [15. Built-in Testing](Tutorial#15-built-in-testing-test--assert) (`Test`/`Assert`)
  - [16. Standard Library](Tutorial#16-standard-library-std) (`std/`)
  - [17. Quick Gotchas Checklist](Tutorial#17-quick-gotchas-checklist-for-devs--agents)
  - [18. Lesson Learned](Tutorial#18-lesson-learned)

## Repository Docs

- [README.md](https://github.com/thetrung/verbose-lang/blob/main/README.md) — Overview, quick taste, installation, and ecosystem links
- [LESSON.md](https://github.com/thetrung/verbose-lang/blob/main/LESSON.md) — Lessons learned from building & dogfooding the ecosystem repos
- [CACHE.md](https://github.com/thetrung/verbose-lang/blob/main/CACHE.md) — Quick summary & exposed compiler/stdlib function reference
- [FEATURES.md](https://github.com/thetrung/verbose-lang/blob/main/FEATURES.md) — Complete implemented feature catalog
- [FLAGS.md](https://github.com/thetrung/verbose-lang/blob/main/FLAGS.md) — Compiler CLI flags & cross-compilation targets
- [TEST.md](https://github.com/thetrung/verbose-lang/blob/main/TEST.md) — Built-in `verbose test` runner & C-linking guide
- [LAYOUT.md](https://github.com/thetrung/verbose-lang/blob/main/LAYOUT.md) — Compiler, stdlib, and repository layout
- [STATE.md](https://github.com/thetrung/verbose-lang/blob/main/STATE.md) — Architecture and verification status
