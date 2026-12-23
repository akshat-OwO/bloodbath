# Chapter 05 — Typed Failures & Structured Cleanup

Blood models recoverable errors as **typed failure rows** (`fails { E }`) instead of exceptions or manual `Result` boilerplate, and pairs them with lexical **`defer`** and **`errdefer`** for guaranteed cleanup.

## Mental Model

1. **Typed failure rows (`fails { E }`)**:
   - Declare every error type a function can raise in `fails { ... }` after its return type: `fn parse_port(raw: str) -> u64 fails { PortError }`.
   - Raise with `fail PortError.Empty` — or shorthand `fail .Empty` when the variant is unique in `fails`.
   - Propagate with `?`. Calling a fallible function without handling or declaring its error triggers `unhandled_failure`.
2. **Recovery (`try/catch` and `??`)**:
   - Use `expr ?? default_val` to substitute a fallback when a call fails (or an `Option` is `.None`).
   - Use `try { ... } catch { ... }` to pattern-match errors. Join multiple variants with `|` and forward unhandled errors with `_ => ?`.
3. **`defer` for guaranteed cleanup**:
   - `defer action` runs in LIFO order on every structured exit: normal return, `return`, `?`, `fail`, `break`, or `continue`.
   - Paired with `linear` handles (`defer Session.close(move sess)`), the compiler statically proves your resource is released on both success and early `?` failure paths!
4. **`errdefer` for failure-only rollback**:
   - `errdefer { ... }` runs **only** when the enclosing block exits with a failure (`?` or `fail`), and never on normal success.
   - Use it to undo partial mutations cleanly without duplicating rollback code at every `?`.

Run `blood guide effects` anytime for the full reference.
