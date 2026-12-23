# Chapter 04 — Ownership, Views & Linearity

Blood gives you single-writer / multi-reader memory safety **without lifetime annotations or hidden reference counting**.

## Mental Model

1. **Read-borrows by default**: A plain parameter `x: T` is a read-only borrow. You cannot mutate it (`cannot_mutate_immutable_borrow`) or move fields out of it (`moved_read_param`). Use `.clone()` when you need an owned duplicate for a sink like `Vec.push`.
2. **Call-site `mut` and `move`**:
   - `mut x: T` takes an exclusive mutable borrow — and callers must repeat `mut` at the call site (`bump(mut counter, 1)`), making mutations obvious when reading code. Only dot-receiver method calls (`counter.bump(1)`) infer `mut`.
   - `move x: T` transfers ownership — callers must repeat `move` (`ship(move parcel)`). Reading a moved binding fails with `use_after_move`. Use `std.mem.take(mut x)` to move out of a `mut` place and leave a default empty value behind.
3. **Lexical views, zero lifetime syntax**:
   - Views (`let first = xs[0]`, `view str`, `[T]`) borrow storage without copying and automatically end at their **last use**.
   - Mutating a lender while a view into it is still used later triggers `live_view`. End the view's last use before mutating!
   - Functions returning a view declare an origin ceiling with `from { a, b }` (e.g. `fn longer(a: str, b: str) -> view str from { a, b }`).
4. **Linear types (`linear struct`)**:
   - Ordinary structs are affine (may be dropped implicitly). A `linear struct` **must be consumed exactly once** on every control-flow path (`linear_not_consumed`).
   - Store linear values in `Option<T>` (consumed with `match move opt`) or `Vec.new_linear<T>()` (`push_linear`, `pop_linear`, `Vec.drain_with`).

Run `blood guide ownership` anytime for the full reference.
