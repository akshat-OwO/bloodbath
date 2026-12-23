# Chapter 07 — Bytes, Slices & Binary

Blood separates **owned buffers** from **borrowed byte views**, with zero hidden reference counting:

- `[u8]` is a borrowed byte slice. `Bytes`, `Vec<u8>`, `str`, and `[u8; N]` all **auto-borrow** directly into `[u8]` parameters — no `.view_of()` ceremony needed.
- `std.bytes.Bytes` is a growable byte buffer ideal for assembling text or binary payloads (`Bytes.with_capacity`, `push_str`, `push_u64`, `push_bytes`).
  - `b.to_str()?` validates UTF-8 and **copies** an owned `str` while leaving `b` usable.
  - `std.bytes.Bytes.into_str(move b)?` validates UTF-8 and **transfers storage with zero copy**, consuming `b`.
- Scanning functions in `std.bytes` (`next_line`, `find_byte`, `trim_ascii`, `count_byte`) operate on `[u8]` with zero allocations.
  - Annotate string slices with `: view str` (e.g. `let val: view str = line[i..line.len()]`) to guarantee a zero-copy borrow instead of an owned copy.
- For binary protocols, `std.bytes.Writer` encodes big- and little-endian integers and byte payloads, while `std.bytes.Reader` is a zero-alloc, `Copy` cursor — saving `let mark = r` gives you an instant rollback bookmark on corrupt or truncated frames.

Run `blood guide bytes` for the full reference and `blood map --sig std/bytes.blood` to browse signatures.
