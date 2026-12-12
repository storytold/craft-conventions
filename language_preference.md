# Repository and language choices

## Which language?

- Build new web services in Rust. Prefer Rust for native code where the platform supports it. Keep any required C or C++ interop behind a small Rust interface.
- Prefer TypeScript for web UI and tooling that runs in a JavaScript environment. Give API requests and responses explicit types at the client boundary.
- Extend existing components in their established language. A feature request alone is rarely a reason to port a working component.
