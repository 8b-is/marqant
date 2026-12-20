# Review — dyad-mapping & entheai (framing: entheai: engine | dyad-mapping: orchestrator)

## Method
- Built `aye-cli` (workspace at `../aye-cli`, `cargo build` → `target/debug/aye`, v0.3.0).
- `aye-cli` provides the unattended task engine (`aye run` / `aye run-engine`), MEM8
  operations, report generation, and MCP client — used to drive the dyad-mapping work.
- New crate `dyad-elders-council` (no_std, p/q law) created in dyad-mapping; `cargo test` green (9 tests).
- git remotes wired in dyad-mapping: `origin`/`codeberg` → git.8s.is/8b-is/dyad-mapping, plus `pqtrn`, `stw-enthea-8b`, `ayeos`.
- Local disk: `pqtrn` shallow-cloned; `stw-enthea-8b` remote URL updated to git.8s.is.
- wa-stream: announcements sent to the WhatsApp "little dude(s) and Angels" group; a 30-min report loop is running.

## Framing
- **entheai** is the engine (the runtime/model substrate that executes).
- **dyad-mapping** is the orchestrator (it convenes, stores, and wires the voices/councils/projects).

## Notes
- dyad-mapping keeps its .md session files; the .py logic (council.py) is being ported to Rust
  (dyad-elders-council) incrementally.
