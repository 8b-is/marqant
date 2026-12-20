# dyad-elders-council

The seated elders of the vének tanácsa (VENEK TANACSA), embedded from
[essences.md](../../essences.md) as consts, in a no_std Rust crate.

- `council::ELDERS` — the 59 (name, key) pairs, in essences.md order.
- `council::count()` / `council::elders()`.
- `pq::Pq` — p/q law rational arithmetic (num/den), no floats.
- Tests: `cargo test` in this directory.

Ported (in no_std) from council.py's `load_elders`; the .md session files stay.
