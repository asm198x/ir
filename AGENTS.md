# asm198x-ir

> Read [`PRINCIPLES.md`](PRINCIPLES.md) first. [`MANIFESTO.md`](MANIFESTO.md) is why the project exists.

The contract between Asm198x's dialect front ends and its assembler back end.
See [`../AGENTS.md`](../AGENTS.md) for the Asm198x org container and
[`../../AGENTS.md`](../../AGENTS.md) for umbrella context and cross-project
rules.

## What this is

One published crate, `asm198x-ir`, in `crates/asm198x-ir/`. Front ends lower
source to its statements; the `asm198x` engine consumes them. Nothing here
assembles: passes, symbol resolution, layout, linking and artifacts stay in
`asm198x`.

User-facing overview is in [`README.md`](README.md).

## Why it lives here

Under [`../../decisions/assembly-source-layer-moves-to-lang198x.md`](../../decisions/assembly-source-layer-moves-to-lang198x.md),
the IR is Asm198x's, in its own repository, with its own version and changelog.
Lang198x front ends depend on it through published versions, never `git` and
`rev` pins. It moved here from the asm198x workspace on 2026-11-30
(asm198x/asm198x#939), with its history, and restarted at 0.1.0 under
[`../../decisions/formats-graduate-to-their-own-projects.md`](../../decisions/formats-graduate-to-their-own-projects.md).

**The test of the split:** most front-end fixes should ship with no change here.
If they don't, the IR is in the wrong place, and the decision says to reassess.

## Changing the contract

A change here is a change to at least three repositories: the two Lang198x
front ends that produce statements and the engine that consumes them. Two
copies of this crate in one build cannot meet in a trait, so every consumer has
to move to the same version together.

- State what an old consumer does with the new contract before changing it.
- Release here first, then the front ends, then Asm198x.
- In 0.x, a breaking change is a minor version bump.

## Naming

`asm198x-ir`, org-prefixed like every published crate in the family. See
[`../../decisions/crate-naming.md`](../../decisions/crate-naming.md).
