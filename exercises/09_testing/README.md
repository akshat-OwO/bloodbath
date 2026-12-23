# Chapter 09 — Testing & Properties

Testing is built straight into the Blood language and compiler:

- **Inline `test "description" { ... }` blocks** use `assert` and `?` directly. Write tests that probe **boundaries** (exact thresholds, empty inputs, off-by-one edges) — not just happy-path interior values.
- **Seeded property tests (`std.Tape`)**: declare `test "name" (seed: u64, mut t: std.Tape)` and draw bounded or arbitrary inputs (`t.draw<T>()`, `t.uint_span(lo, hi)`, `t.int_span(lo, hi)`). Run with `blood test --seeds 0:16` to sweep reproducible deterministic trials across 16 seeds.
- **Isolated effect harnesses**: swap live OS services for in-memory test layers inside `provide { ... }`:
  - `std.sys.MemFs` — in-memory filesystem (never touches your real disk).
  - `std.sys.Clock.Test` — controllable deterministic clock (`Clock.Test.advance(std.time.millis(...))`).
  - `std.sys.Stdio.Capture` — in-memory stdin/stdout/stderr capture (`Stdio.Capture.stdout_text()?`).

Run `blood guide testing` for the full reference.
