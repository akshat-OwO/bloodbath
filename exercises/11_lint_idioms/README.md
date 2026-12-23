# Chapter 11 — Lints & Idiomatic Blood

Passing `blood check` and `blood test` guarantees type, memory, and effect safety, but **`blood lint`** catches subtle correctness, effect-row, and performance bugs before they ship:

- **Correctness lints**:
  - `empty_catch_swallow`: a `catch` arm returning `()` silently discards a failure. Return an explicit fallback value, propagate with `?`, or handle the error meaningfully.
  - `unused_local`: dead bindings obscure intent; remove them or prefix intentionally ignored values with `_`.
- **Effect-row hygiene**:
  - `unused_fails`: remove failure types from `fails { ... }` that the function can never raise.
  - `unused_needs`: drop capabilities from `needs { ... }` that the function never uses so callers do not have to provide them.
- **Ownership & `Copy` performance lints**:
  - `unmarked_copy`: structs and enums whose fields are all `Copy` should declare `@derive(Copy)` so reads copy instead of moving.
  - `redundant_self_copy`: never call `.clone()` on a `Copy` value (`u64`, `bool`, `@derive(Copy)` structs) — reads already copy for free.
  - `needless_clone`: do not `.clone()` an owned value (`str`, `Vec<T>`) at its last use — move it directly with zero allocation.

## Further Reading

Run `blood guide style` and `blood guide ownership` for everyday Blood idioms, and run `blood lint` as the final step of every edit.
