# Chapter 00 · Getting Started

Welcome to **bloodbath**, an interactive tour of the **Blood** programming language.

## Blood's Mental Model (First 60 Seconds)

- **Namespaces, no imports:** Every `.blood` file begins with `namespace ...` (here, `namespace lesson`). Standard library items are either in the prelude (`Vec`, `Map`, `Option`, `Result`, `Set`) or reached via dot paths like `std.text.join(...)` — never `::`.
- **Clean punctuation:** Omit semicolons `;`. Comments are `//` (line) and `///` (doc) only — Blood does **not** have C-style `/* ... */` block comments.
- **Built-in tests:** `test "descriptive title" { ... }` blocks live right alongside code and use `assert <cond>` to verify behavior.

## Working Through Exercises

1. Edit the exercise file shown in `bloodbath`.
2. Save — `bloodbath` runs `blood check`, `blood test`, and `blood lint` automatically.
3. Press `h` for hints or `n` to advance once an exercise passes.

## Further Reading

- Run `blood guide overview` for the 5 core laws of Blood.
- Run `blood guide traps` for common syntax and runtime gotchas.
