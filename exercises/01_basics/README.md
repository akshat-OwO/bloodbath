# Chapter 01 · Basics & Control Flow

Blood looks familiar at a glance, but its defaults are intentionally explicit and safe.

## Mental Model

- **Mutable-by-default `let`:** Local bindings are mutable without a keyword — there is **no `let mut`**. Mutability is controlled at function boundaries (`mut x: T`), not on local declarations.
- **Unambiguous numeric literals:** Blood does not guess `i32` for bare integers. When context doesn't fix the type, give one type cue: `let n: u64 = 0` or `0u64`.
- **Checked arithmetic & explicit conversions:** `+`, `-`, and `*` trap on `integer_overflow` by default. Opt in to wrapping with `@overflow(wrap)`. There is no `as` cast; use `.to_u64()`, `.to_i64()`, `.to_u8()`, etc.
- **Expressions & contracts:** Functions return their final expression without `;`, `if`/`else` is an expression, and `requires` / `ensures` attach executable contracts right to function headers.
- **Structured loops:** `for i in 0..n` is exclusive, `for i in 1..=n` is inclusive, and stateful `loop (a: u64 = 0, b: u64 = 1)` threads loop variables explicitly through `continue(...)` and exits with `break value`.

## Further Reading

- `blood guide language` — bindings, expressions, functions, contracts, loops
- `blood guide traps` — `untyped_literal`, `integer_overflow`, loop arity rules
