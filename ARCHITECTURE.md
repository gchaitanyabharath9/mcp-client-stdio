# Architecture

| File | Role |
| :--- | :--- |
| `src/lib.rs` | `Client`, `ClientOptions`, framing, parsing, typed results and errors |
| `src/main.rs` | CLI subcommands over the library |
| `tests/support/mock_server.rs` | test-only server, built as the `mock-mcp-server` binary |

## Session

1. `Client::spawn` starts the server with piped stdin and stdout; stderr is inherited.
2. A reader thread reads lines and sends them over a channel; there is no async runtime.
3. `initialize` offers MCP `2025-06-18` and accepts `2025-06-18`, `2025-03-26` or `2024-11-05`.
4. One request is in flight at a time; responses are matched by id, with a timeout.
5. `shutdown` or `Drop` closes stdin, waits, then kills the server.

## Trust boundary

`spawn` runs the program you give it, with your rights. Its output is bounded (1 MiB per line
by default, 100 list pages) but its content is not checked for meaning. Only stdio is
supported.
