# 09 — Proofs in AnTT

## What the compiler leaves you

From the upstream [GUIDE](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md):

> For most safe code, the compiler handles the reasoning about memory and leaves you a list of goals, which are the facts that it needs you to prove. The build prints each open goal along with what is known at that point in the code.

For the `max` function from [chapter 03](03-contracts.md), the compiler leaves one goal (that the return value meets the `ensures`), and here is [its proof](https://github.com/anthropics/rattle/blob/main/rattle/tests/programs/separate/a/proofs/Lib.antt):

```antt
from RattleGenerated.Prelude use ThisTarget
mod proofs ⦃this_target : ThisTarget⦄ where

use Rattle.a.crate.needs as needs
from std.Logic use inl, inr

pub max {𝓁} : needs.max-needs {𝓁}
max = record { returns = λ known. elim known.if-x-y.branch [ inl way ↦ grind_qf | inr way ↦ grind_qf ] }
```

## Reading this

- **`needs.max-needs`** — a record type the compiler generated, one field per open goal. A proof of the function is a value of this type. Proving a function is like filling in a struct.
- **`λ known. ..`** — a closure whose argument holds the facts you can use. `known.if-x-y.branch` is a tag saying which arm of the `if` was taken.
- **`elim`** — like `match`, with one arm per branch.
- **`grind_qf`** — a tactic that searches for a proof using equalities and arithmetic. It closes both branches here.

## Writing proofs iteratively: `?` and defaults

> You can write `?` for any part of a proof that you haven't finished, and the build will print what it needs there.

This is the workflow: write `?`, run the build, read what the compiler says is missing, fill it in.

You can also set a **default tactic** in `proofs/Lib.antt` that tries every unfinished goal:

```antt
pub from Rattle.core.specs.Lemmas.Auto use auto as default_tactic
```

In practice: let the auto tactic close everything mechanical; write explicit proofs only where needed.

## `prove!` for intermediate facts

If several goals need the same fact, state it once inside the function body:

```rattle
let (left, right) = (a / 2, b / 2);
prove! { left + right < 256 };
left + right
```

This creates a goal called `prove`, available to later goals as `known.prove`. It never runs; it's not part of the function's contract.

## Loop invariants and termination measures

To prove something about a loop, you give it:

- An **invariant** — a fact that holds on every iteration.
- A **measure** — a number that decreases every iteration, used to prove termination.

Both live in `proofs/Invariants.antt`. The upstream reference has a full example.

## Where handwritten proofs are needed

> Code that uses raw pointers needs [a handwritten proof](BY_HAND.md) in separation logic, which is much more work. For now, this is also true of [some safe code](https://github.com/anthropics/rattle/blob/main/rattle/compiler/proving/derivation/README.md#when-you-prove-by-hand).

In other words: the automation isn't total. Hot paths and `unsafe` primitives have hand-written proofs because `grind_qf` can't reach them. This is where the AI-skill files come in — see [chapter 11](11-agent-skills.md).

## Axioms

An axiom is a fact assumed without proof. By default, proofs cannot use any axioms. Classical mathematics (law of excluded middle, axiom of choice) are available by opt-in in the Bazel file:

```
rattle_library(name = "shapes", axioms = ["Prim.Axiom.lem", "Prim.Axiom.ac"])
```

Every crate that depends on `shapes` has to list the same axioms. Verifying a program prints each axiom's name and type — the threat model treats axioms as additions to the trusted base.

## Compared to Rust and Go

Rust has no proof language — if you want to prove something about a Rust program, you bolt on an external tool (Prusti, Creusot, Kani) that targets a different IR. Go has nothing comparable.

The signature move in Rattle: **the proof language is first-class**, bundled with the compiler, and the discharged obligations are checked by the same build that builds the binary.

## See also

- Upstream [GUIDE § Proofs](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md).
- Upstream [BY_HAND.md](https://github.com/anthropics/rattle/blob/main/rattle/docs/BY_HAND.md) — separation-logic proofs by hand.
- Upstream [AnTT primer](https://github.com/anthropics/rattle/blob/main/antt/docs/primer.md).
