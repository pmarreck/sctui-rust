# CI coverage checkpoint

Verified on 2026-12-02 against GitHub, the committed manifest, the inherited workflow, and the Mechatron result ledger.

The inherited `CI` workflow (335168959, `.github/workflows/ci.yml`) remains `disabled_manually`. Its YAML is preserved. Disabling it is reversible and does not establish replacement coverage.

The manifest selects only `checks.x86_64-linux.default`. Commit `bba1c7554d6ef081ea8934a6d7e98260e3b6a57d` has a successful terminal result for that target, completed 2026-09-14. No project jobs were queued or running at inspection. This is a historical exact-commit baseline, not a new build or proof of other platforms.

## Remaining coverage

- Clippy checks, including the inherited annotation/reporting behavior.
- Nightly `cargo doc --no-deps --all-features` with `RUSTDOCFLAGS=--cfg docsrs`.
- Native macOS and Windows `cargo test --locked --all-features --all-targets`.
- Pull-request and `develop` trigger behavior outside the current signed-push contract.
- The inherited job named `fmt` installs rustfmt but never runs it; decide and implement a real formatting check rather than treating setup as coverage.

Owner: the project agent owns reproducible check definitions; the CI infrastructure owner owns runner availability and event admission. Next action: obtain the supported native-runner and PR-check contracts, then define and verify exact Nix targets. Do not enable workflows, activate hosts, restart services, or launch duplicate build jobs as part of this documentation checkpoint.

Operational migration and rollback receipts remain in the infrastructure owner's private ledger, not in this public repository. The old plan's missing-webhook and first-build blockers were superseded by September's verified signed delivery and successful builds.
