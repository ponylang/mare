# Mare

A WebSocket server library for Pony.

<!-- contributor-only -->
## Contributing with an AI assistant

Load the `pony-skills` skill when you start work on this project (see [ponylang/llm-skills](https://github.com/ponylang/llm-skills) to install or update it). Use the Pony skills it identifies for your task.

Read [CONTRIBUTING.md](CONTRIBUTING.md).
<!-- /contributor-only -->

## Linting

Run `make lint` before considering any work done. Fix all issues it reports. `make lint` runs pony-lint, which checks for style and correctness problems in Pony source files. A clean lint run is part of "done" — don't open a PR or report completion with lint issues outstanding.

## Building and testing

```bash
make test ssl=3.0.x                 # build + run tests + build examples
make unit-tests ssl=3.0.x           # tests only
make test-one t=TestName ssl=3.0.x  # run a single test by name
make examples ssl=3.0.x             # examples only
```

`ssl=` is required because mare uses `crypto` for the SHA-1 that computes the WebSocket handshake accept key. Set it to your installed TLS library: `4.0.x`, `3.0.x`, `1.1.x`, or `libressl`.

## Connection states

`WebSocketServer` — a class the handler actor owns — tracks the connection through four states. Every state handles every event, so the state machine shows which handler runs in each phase; the behavior itself lives in `WebSocketServer`.

```text
_Handshaking → _Open → _Closing → _Closed
     │           │                   ↑
     └───────────┴───────────────────┘
        (handshake failure, error, or abnormal close)
```

A close-handshake timeout looks like a job for net's idle timeout, but that resets on any TCP receive, so it cannot bound a close; the OS TCP timeout covers the degenerate case instead.

## Conventions

- Prefer qualified imports (`use crypto = "crypto"` and so on) when the package defines types that could clash with imported names.
- New test classes go in `_test_*.pony` files, registered in `_test.pony`.
