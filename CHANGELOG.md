# Changelog

All notable changes to this project will be documented in this file.

This project adheres to [Semantic Versioning](https://semver.org).

Releases may yanked if there is a security bug, a soundness bug, or a regression.

<!--
Note: In this file, do not use the hard wrap in the middle of a sentence for compatibility with GitHub comment style markdown rendering.
-->

## [Unreleased]

## [0.1.6] - 2026-12-01

- Improve LLVM version detection with non-rustup toolchain. ([3c46782](https://github.com/taiki-e/build-context/commit/3c46782a1a2a39ff702ba91b996c649930334d83))

## [0.1.5] - 2026-11-24

- Add `RUSTC_MINOR_VERSION`, `RUSTC_NIGHTLY`, and `LLVM_MAJOR_VERSION`.

## [0.1.4] - 2026-02-27

- Enable [release immutability](https://docs.github.com/en/code-security/supply-chain-security/understanding-your-software-supply-chain/immutable-releases).

## [0.1.3] - 2024-09-13

- Support `CARGO_CFG_TARGET_ABI`, `CARGO_CFG_TARGET_FEATURE`, and `CARGO_CFG_TARGET_HAS_ATOMIC`.

- Improve Windows host support by workaround [rustc limitation](https://github.com/rust-lang/rust/issues/75075).

## [0.1.2] - 2024-04-13

- Relax the minimum supported Rust version from Rust 1.45 to Rust 1.31.

## [0.1.1] - 2023-05-05

- Support `CARGO_CFG_PANIC`.

## [0.1.0] - 2023-05-01

Initial release

[Unreleased]: https://github.com/taiki-e/build-context/compare/v0.1.6...HEAD
[0.1.6]: https://github.com/taiki-e/build-context/compare/v0.1.5...v0.1.6
[0.1.5]: https://github.com/taiki-e/build-context/compare/v0.1.4...v0.1.5
[0.1.4]: https://github.com/taiki-e/build-context/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/taiki-e/build-context/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/taiki-e/build-context/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/taiki-e/build-context/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/taiki-e/build-context/releases/tag/v0.1.0
