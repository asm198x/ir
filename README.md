# asm198x-ir

[![CI](https://github.com/asm198x/ir/actions/workflows/ci.yml/badge.svg)](https://github.com/asm198x/ir/actions/workflows/ci.yml)
[![crates.io](https://img.shields.io/crates/v/asm198x-ir.svg)](https://crates.io/crates/asm198x-ir)

The contract between Asm198x's dialect front ends and its assembler back end.

A front end reads assembly source and lowers it to what this crate defines: a
source-preserving syntax tree, the statement stream it lowers to, the
expressions inside those statements, and the spans, source loading and
diagnostics both sides report through. The [Asm198x](https://github.com/asm198x/asm198x)
engine takes that stream and does the rest: passes, symbol resolution, layout,
linking and output files. Nothing in this crate assembles.

```toml
[dependencies]
asm198x-ir = "0.1"
```

## Who uses it

| | |
|---|---|
| **Front ends** (produce statements) | [Lang198x](https://github.com/lang198x): the `z80-asm` and `ca65` parsers, behind their `ir` feature |
| **Back end** (consumes them) | [Asm198x](https://github.com/asm198x/asm198x) |

The dependency runs one way: both sides depend on this crate, and it depends on
neither. Its only dependencies are `serde` and the
[`isa198x`](https://github.com/isa198x/isa198x) instruction-set specs.

## Versions

Until 2026-11-30 the crate lived in the asm198x workspace and was published in
lockstep with it, up to 0.0.78. It now has its own version, starting at 0.1.0,
with an unchanged contract. See the [changelog](crates/asm198x-ir/CHANGELOG.md).

## Licence

GPL-2.0-or-later. See [`LICENSE`](LICENSE).
