# Chapter 06 — Services, Layers & Effects

In Blood, side effects (I/O, clocks, randomness, custom dependencies) are **capabilities declared in `needs { ... }`** and supplied lexically via **`provide { ... } { ... }`**. No hidden globals, no mock frameworks, and no dependency-injection boilerplate.

## Mental Model

1. **Services and Layers**:
   - A `service` declares an interface of capability operations: `pub service Greeter { fn prefix() -> str }`.
   - A `layer` implements a service: `pub layer FormalGreeter: Greeter { ... }`.
   - Any function calling an op on `Greeter` must declare `needs { Greeter }` in its signature (after the return type, before `fails`). Missing it causes `service_wiring`.
2. **Wrapping layers and provider wiring**:
   - A layer can depend on other services — or wrap the *same* service as middleware: `pub layer DiscountPricing(pct: u64): Pricing needs { Pricing }`.
   - Supply providers in a single `provide { BasePricing, DiscountPricing(20) } { ... }` block. If a layer's `needs` isn't satisfied, the compiler reports `missing_provider`.
3. **Pure, deterministic testing (`MemFs` + `Clock.Fixed` / `Clock.Test`)**:
   - Real programs run against `std.sys.Fs` and `std.sys.Clock`.
   - Tests swap in `provide { std.sys.MemFs, std.sys.Clock.Fixed }` (zero clock) or `std.sys.Clock.Test` (controllable clock) — zero real disk I/O, zero flakiness, 100% deterministic!
4. **Real host CLIs (`std.sys.Host`)**:
   - Root entrypoints (`pub fn main() -> u8`) wire real OS capabilities with `provide { std.sys.Host } { ... }`, which supplies `std.sys.Fs`, `std.sys.Stdio`, `std.sys.Env`, `std.sys.Clock`, and `std.sys.Process`.

Run `blood guide effects` anytime for the full reference.
