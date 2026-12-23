# Chapter 08 — Generics, Traits & Closures

Blood's abstraction layer stays explicit and zero-overhead:

- **`@derive(...)`** generates trait implementations automatically:
  - `@derive(Copy, std.Eq, std.Hash)` turns a small value struct into a `Copy` `Map`/`Set` key.
  - `@derive(std.Json)` enables `std.json.encode<T>` and `std.json.decode<T>`, honoring struct field defaults when optional keys are absent.
  - Never derive or `impl` structural traits (`std.Clone`, `std.Copy`, `Discard`); `.clone()` is built in.
- **Custom traits and generic bounds**: declare `trait Name { fn method(x: Self) -> R }`, implement with `impl Name for Type { ... }`, and bound generic type parameters with `<T: Name>`.
- **Linear generics (`?Discard`)**: plain `<T>` on `fn`/`impl`/`trait` requires `Discard` (types that may be dropped at scope exit). Add `: ?Discard` — e.g. `fn swap_pair<A: ?Discard, B: ?Discard>(...)` — so a generic helper accepts `linear` values too.
- **Second-class closures**: closures in Blood are passed inline at the call site (`A -> B`, `(u64, u64) -> u64`), never stored in local variables or returned (`second_class_closure`).

Run `blood guide language` and `blood guide ownership` for details.
