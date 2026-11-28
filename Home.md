# VerBose-Lang Wiki

Welcome to the **VerBose-Lang** (`v0.11.0`) Wiki — documentation and quick-start guides for developers and AI agents.

## Start Here

- **[Tutorial](Tutorial)** — Minimal, complete guide to VerBose-Lang. Sections:
  - 1. Hello World & CLI
  - 2. Types, Variables & Operators (incl. 64-bit/scientific literals, IEEE-754 float `<>`)
  - 3. Strings & Interpolation
  - 4. Control Flow & Pattern Matching
  - 5. Deterministic `Defer`
  - 6. Functions, Subs & `ByRef` (incl. typed `FuncPtr`/`SubPtr`)
  - 7. Structures, Enums & `With`
  - 8. Tagged Unions / Sum Types (incl. `Match` exhaustiveness)
  - 9. Generics (`Of T`)
  - 10. Arrays & Slices (incl. `std/span.vb`)
  - 11. Memory Management (`Arena`, `Heap`, raw pointers & MMIO)
  - 12. Modules & C FFI
  - 13. Structured Concurrency (`Async`/`Await`)
  - 14. Hardware Atomics & `std/sync`
  - 15. Built-in Testing (`Test`/`Assert`)
  - 16. Standard Library (`std/`)
  - 17. Quick Gotchas Checklist

## Repository Docs

- [README.md](https://github.com/thetrung/verbose-lang/blob/main/README.md) — Overview, quick taste, installation, and ecosystem links
- [CACHE.md](https://github.com/thetrung/verbose-lang/blob/main/CACHE.md) — Quick summary & exposed compiler/stdlib function reference
- [FEATURES.md](https://github.com/thetrung/verbose-lang/blob/main/FEATURES.md) — Complete implemented feature catalog
- [FLAGS.md](https://github.com/thetrung/verbose-lang/blob/main/FLAGS.md) — Compiler CLI flags & cross-compilation targets
- [TEST.md](https://github.com/thetrung/verbose-lang/blob/main/TEST.md) — Built-in `verbose test` runner & C-linking guide
- [LAYOUT.md](https://github.com/thetrung/verbose-lang/blob/main/LAYOUT.md) — Compiler, stdlib, and repository layout
- [STATE.md](https://github.com/thetrung/verbose-lang/blob/main/STATE.md) — Architecture and verification status
