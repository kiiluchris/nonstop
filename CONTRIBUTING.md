# Contributing

Hands is in design and experimental prototyping. Changes should clarify or test delivery semantics rather than prematurely introduce a distributed architecture.

## Local checks

```bash
cargo fmt --all --check
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo test --workspace --all-features
```

Do not add required Geff or FauxPass dependencies to the data plane.
