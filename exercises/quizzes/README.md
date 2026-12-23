# Quizzes — Synthesis Checkpoints

Quizzes combine concepts from multiple chapters into realistic end-to-end tasks without walking you line-by-line through a single feature:

- **Quiz 1**: Core syntax, control flow, structs/enums, and ownership fundamentals.
- **Quiz 2**: Error handling (`fails`, `try`/`catch`, `?`), collections, traits, and generics.
- **Quiz 3 (Final Capstone)**: Binary framing (`std.bytes.Writer` / `std.bytes.Reader`), typed `fails { std.Malformed }`, `@derive(std.Json)`, deterministic structured concurrency (`std.tasks.Tasks.Deterministic`, `scope` + `fork`), and a seeded `std.Tape` property test — all verified with zero `blood lint` warnings.

Use `blood guide <topic>` (`bytes`, `effects`, `concurrency`, `testing`, `style`) whenever you want a quick syntax or stdlib refresher.
