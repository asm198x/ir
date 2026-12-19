# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Until 2026-11-30 this crate lived in the
[asm198x workspace](https://github.com/asm198x/asm198x) and was published in
lockstep with `asm198x`, reaching 0.0.78. Those versions record Asm198x
releases, not changes to this contract. Its git history came with it. Released
history restarts at 0.1.0 here, under its own version.

## [Unreleased]

## [0.1.1](https://github.com/asm198x/ir/compare/asm198x-ir-v0.1.0...asm198x-ir-v0.1.1) - 2026-12-19

### Added

- let a native statement keep its label on its line

## [0.1.0](https://github.com/asm198x/ir/releases/tag/asm198x-ir-v0.1.0) - 2026-11-30

### Changed

- `asm198x-ir` has its own repository, `asm198x/ir`, and its own version. The
  contract is unchanged from 0.0.78: the same statements, spans, diagnostics
  and source loader. Front ends that capped their requirement below 0.1 can
  move to `0.1` with no code change.
