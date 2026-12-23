# Chapter 02 · Structs, Enums & Types

Blood models domain invariants directly in types rather than leaving them to runtime discipline.

## Mental Model

- **Structs & methods:** Fields may have default values (`qty: u64 = 1`). Construct with field shorthand (`Item { sku, unit_cents }`) and copy/update syntax (`Item { qty: 3, ..base }`). Any function named `Type.method(self_arg: Type, ...)` is an associated method callable with `item.method(...)`.
- **Enums & exhaustive `match`:** Variants can be unit (`.Open`), positional (`.Snoozed(u64)`), or named-field (`.Closed { reason: str }`). Leading-dot `.Variant` works wherever the enum type is known. `match` must cover every variant; use `if x is .Open` or `x is .A | .B` for targeted checks.
- **No bare `Some`/`None`:** `Option<T>` uses `.Some(v)` and `.None`. Unwrap with fallback `opt ?? default`, early exit `let .Some(v) = opt else { return ... }`, or transform with `.map { move v => ... }`.
- **Refinement types:** `type Percent = u64 where self <= 100` enforces a predicate at the type level. Direct construction traps if the invariant is broken; `Percent.check(n)` safely returns `Option<Percent>`.

## Further Reading

- `blood guide language` — structs, enums, patterns, refinements
- `blood guide std` — `Option<T>` helpers
- `blood guide style` — making illegal states unrepresentable
