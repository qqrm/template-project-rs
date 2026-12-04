# Rust Project Template

Template repository for general-purpose Rust projects.

## Included

- CI workflow (`.github/workflows/ci.yml`):
  - `fmt`, `check`, `clippy -D warnings`, `cargo nextest`, `cargo doc`, `cargo publish --dry-run`
  - dependency security: `cargo audit` (advisories), `cargo deny` (licenses/bans/sources via `deny.toml`), `cargo machete` (unused dependencies)
  - workflow hardening: `zizmor` + `actionlint`
  - all third-party actions pinned to commit SHAs
- Multi-platform release workflow (`.github/workflows/release.yml`) for version tags:
  builds Linux / Windows / macOS artifacts with SHA-256 checksums and creates a GitHub release via `gh`.
- `deny.toml` — license allow-list and registry policy for `cargo deny`.
- Dependabot — weekly grouped updates for GitHub Actions and Cargo (`.github/dependabot.yml`).
- Dependabot auto-merge workflow for safe minor/patch updates (`.github/workflows/dependabot-automerge.yml`).
- `rust-toolchain.toml` — stable toolchain with `rustfmt` + `clippy`.
- `Cargo.lock` is tracked so CI can build `--locked` reproducibly (remove if you build a library).

## Usage

1. Create a repository from this template.
2. Replace crate name and metadata in `Cargo.toml`.
3. Implement project code in `src/`.
4. Push a tag like `v0.1.0` to trigger the release workflow.

## Local Commands

```bash
cargo fmt --all -- --check
cargo check --tests --benches --locked
cargo clippy --all-targets --all-features --locked -- -D warnings
cargo nextest run
cargo audit
cargo deny --check all
cargo machete
```

## License

MIT OR Apache-2.0, at your option.
