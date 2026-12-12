# Rust style guide

Follow the upstream Rust Style Guide. Run `cargo fmt --all` from the workspace root and use `cargo fmt --all --check` to verify formatting. [Rust Style Guide](https://doc.rust-lang.org/style-guide/)

## Write for the caller

- Lead with the public type or function. Put constructors and public methods before private helpers, so readers can follow a call from its entry point.
- Give IDs distinct types at API boundaries. A function taking `ProjectId` and `UserId` lets the compiler catch swapped arguments. Parse each ID once when the request enters the service.
- Return `Result` for failures a caller can encounter. Give library callers a typed error when they need to distinguish cases. Add context at the application boundary, such as which file failed to open.
- Keep HTTP parsing and response mapping in handlers. Put shared database queries in the data-access crate so workers and handlers can call the same function.
- Run Clippy and the affected crate's tests before review. For a parser change, exercise both a valid input and the malformed input that motivated the change.

## Preferred crates

| Task | Default | Avoid for new work |
| --- | --- | --- |
| HTTP services | [axum](https://docs.rs/axum/) or [actix-web](https://docs.rs/actix-web) | `iron`, `rocket` |
| Dates, times and time zones | [jiff](https://docs.rs/jiff/) | `chrono` |
| Native desktop UI | [GPUI](https://www.gpui.rs/) | `egui` |

Use these defaults when choosing a dependency for new work. Within an existing service, use its established stack so the feature fits the surrounding code.
