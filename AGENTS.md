# Development

`flake.nix` defines the dev shell with the Rust toolchain and every repository
tool; `scripts/session-start` builds it and installs the pre-commit hook.
Run `scripts/quality` before committing; Lefthook and GitHub Actions run the same
command. Use native Git and GitHub CLI for branches and pull requests.

The library is `crates/burgertocow-lib` (package `burgertocow-lib`, imported as
`burgertocow`); the CLI is `crates/burgertocow-cli` (package and binary
`burgertocow`). Add release notes to the `Unreleased` section of
`CHANGELOG.md`; the release commit dates that section. Releases run through
`.github/workflows/release.yml`, which only calls the scripts in
`scripts/release/`. Keep release behavior in those scripts.

Keep changes in isolated checkouts. Open draft pull requests with a short
`## Context` section describing the change and its verification. A human
approves merges into `main` unless they explicitly authorize the operation.

Review behavioral defects: wrong results, lost errors, unsafe file or process
handling, races, and violations of documented behavior. Formatting belongs to the
configured linters.
