# Chapter 03 · Collections & Strings

Blood's standard collections live in the prelude (`Vec`, `Map`, `Set`) and emphasize explicit ownership and zero-hidden-clone reads.

## Mental Model

- **Three `for` iteration modes on `Vec<T>`:**
  - `for x in xs` — borrows each element (read-only)
  - `for x in mut xs` — edits elements in place
  - `for x in move xs` — consumes the `Vec` and yields owned elements
- **Prefer borrowing views over cloning reads:** `v.get_view(i)` and `m.get_view(k)` return `Option<view T>` without cloning. `v.len()` is always a method (never `.len`).
- **List comprehensions & inline closures:** `[expr for x in xs if cond]` expresses filter-map cleanly. Inline closures like `xs.filter { x => ... }` and `xs.sort_by { a, b => ... }` are second-class (written directly at the call site).
- **`Map<K, V>` ownership & order:** `m.insert(move k, move v)` takes ownership of key and value. `Map` preserves insertion order unless you call `.remove(k)`; use `.shift_remove(k)` when order must stay intact.
- **UTF-8 safe `str`:** `str` is owned UTF-8. `.trim()`, `.split(",")`, and `.chars()` handle text ergonomically, while `.floor_char_boundary(max_bytes)` prevents `utf8_boundary` traps when slicing `let prefix: view str = s[0..cut]`.

## Further Reading

- `blood guide std` — exact `Vec`, `Map`, `str`, and `std.text` signatures
- `blood guide traps` — clone traps and UTF-8 boundary rules
- `blood guide style` — comprehension and view idioms
