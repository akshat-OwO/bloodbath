# Chapter 10 — Concurrency & Parallelism

Blood's concurrency is **structured**, **capability-driven**, and **linear-checked** at compile time:

- **Effect row**: Concurrent code declares `needs { std.tasks.Tasks }`. Callers supply either `std.tasks.PoolTasks` (OS thread pool) or `std.tasks.Tasks.Deterministic` (deterministic single-threaded fibers — ideal for fast, reproducible tests).
- **Scoped tasks**: `scope { ... }` bounds every `fork { ... }` spawned inside it and joins all children before exiting. Every `fork { ... }` returns a linear `std.tasks.Task<T, E>` handle that **must** be consumed with `Task.join_ok(move t)`, `Task.join(move t)`, or `Task.cancel(move t)`.
- **Combinators**: `let (a, b) = all { expr1, expr2 }` runs branches concurrently; if one fails, siblings are cancelled and joined before the failure propagates.
- **Linear channels**: `std.sync.Channel<T>` and `std.sync.Sink<T>` are linear MPMC FIFOs. Producers send via a `Sink` and close it (`Sink.close(tx)` or `Sink.release(move tx)` on the last sink) so `ch.recv()` finishes with `std.sync.ChannelClosed`. Both `Sink` and `Channel` must be explicitly released (`Sink.release(move tx)`, `Channel.release(move ch)`).
- **Shared state & data parallelism**:
  - `std.sync.Mutex<T>` is an inline, zero-heap linear lock (`Mutex.new(v)`, `m.with { mut v => ... }`, `Mutex.into_inner(move m)`). Because closures are second-class in Blood, move `m.with { ... }` into a small helper `fn` when calling it from inside a `fork { ... }` block.
  - `std.tasks.par_map(items, |x| ...)` transforms a slice concurrently while preserving input order.

## Further Reading

Run `blood guide concurrency` for the full reference, or `blood map --sig std.tasks` and `blood map --sig std.sync` to inspect exact signatures.
