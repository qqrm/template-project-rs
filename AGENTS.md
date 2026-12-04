# Repository Agent Instructions

## Core Principles
- Keep crates small and composable.
- Prefer stable APIs and explicit errors.
- Keep CI strict and reproducible.

## Validation Loop
- `cargo fmt --all -- --check`
- `cargo check --tests --benches --locked`
- `cargo clippy --all-targets --all-features --locked -- -D warnings`
- `cargo nextest run`
- `cargo audit` / `cargo deny --check all` / `cargo machete`

## Workflow Rules
- Protect `main` with required CI checks.
- Never merge code with failing lint or tests.
- Keep third-party GitHub actions pinned to commit SHAs; zizmor and actionlint must stay green.
- New dependencies must pass `deny.toml` license and registry policy.
