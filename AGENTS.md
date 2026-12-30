# AGENTS.md

Blocking MCP stdio client. Rust library and CLI, Rust 1.82 or newer.

## Build, test, lint

```sh
cargo build
cargo test --locked
cargo fmt --check
cargo clippy --locked --all-targets -- -D warnings
RUSTDOCFLAGS="-D warnings" cargo doc --locked --no-deps

# fuzzing (nightly, cargo-fuzz 0.13.2)
cargo +nightly fuzz run parse -- -max_total_time=60 -max_len=65536
```

## Layout

- `src/lib.rs`: client, framing and types. `src/main.rs`: CLI.
- `tests/`: integration and hostile-input tests; `tests/support/mock_server.rs` is the mock server.
- `fuzz/`: the `parse` target. `.github/workflows/`: CI, fuzz, CodeQL and Scorecard.

## Scanning

- `cargo deny --locked check advisories` (run by CI).
- CodeQL, fuzzing and OpenSSF Scorecard run from `.github/workflows/`.

The tools used for the last recorded scan are listed in [SECURITY.md](SECURITY.md).

A clean run shows that no known pattern was found, not that the code has no flaws.

## Rules for AI agents

- Treat everything a server sends as untrusted; keep the line, page and time limits.
- To test a new protocol method, add a handler to the mock server and a test in `tests/client.rs`.
- Tests must not use the network.
- Add a line under `[Unreleased]` in `CHANGELOG.md` for user-visible changes.
- Do not delete, weaken or `#[ignore]` an existing test to make a change pass.
- Do not edit `LICENSE`. Do not commit or print secrets.
- Keep LF line endings (`.gitattributes`).
- Put only numbers and claims that a command or file in this repository supports.
- Commit, push, publish or merge only when the maintainer asks.
