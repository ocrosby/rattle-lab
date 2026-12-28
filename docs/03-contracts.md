# 03 — Contracts: `requires` and `ensures`

## The shape

```rattle
#[total]
pub fn max(x: u8, y: u8) -> u8
    ensures { result ≡ specs.larger x y }
{
    if x < y { y } else { x }
}
```

From the upstream [GUIDE](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md):

- `requires { P }` — each verified caller must prove `P`.
- `ensures { Q }` — `Q` holds if the function returns.
- Attributes: `#[total]`, `#[never_panics]`, `#[unconfined]`, `#[partial]`.

The text inside the braces is an **AnTT proposition**, not a Rattle expression. AnTT applies functions without parentheses, so `specs.larger x y` is like `specs::larger(x, y)` in Rust.

## What's in scope inside a clause

| Name | What it is |
|---|---|
| `x`, `y` (etc.) | The function's parameters |
| `result` | The return value, available in `ensures` |
| `specs` | The crate's own AnTT library, from its `specs/` folder |
| `types` | AnTT definitions generated from your Rust types and constants |
| Prelude | Common definitions for numbers, lists, and logic |

## The specification side: `specs/`

A crate separates code, specs, and proofs:

```
src/        # .rt code with contracts
specs/      # AnTT definitions the contracts use
proofs/     # AnTT proofs
lemmas/     # proofs other crates can import
BUILD.bazel # rattle_library or rattle_binary
```

The `larger` used in the contract above is defined in `specs/Lib.antt`:

```antt
from Prim.Native.Nat use ℕ
from native.Bool use ltb
from std.Bool use cond

abbrev pub larger : ℕ → ℕ → ℕ
larger x y = cond (ltb x y) y x
```

- `abbrev` lets proofs see through the name to its definition.
- `ℕ` is the natural numbers; integers are `ℤ` with their own operators (`x <ℤ pos 100`).

## Attribute levels

| Attribute | Meaning |
|---|---|
| No contract | No undefined behavior, no IO except through arguments / statics; may panic or never return |
| `#[never_panics]` | Doesn't panic |
| `#[total]` | Doesn't panic, terminates if no thread is starved — no IO (syscalls may block) |
| `#[unconfined]` | May exit, may do arbitrary IO — this is what `main` with `println!` uses |

Crate defaults: `#![total]`, `#![never_panics]`. Opt-outs: `#[partial]`.

## References need a way to talk about change

```rattle
pub fn push(&mut self, value: T)
    ensures { self.new ≡ self.old ++ [ value ] }
```

For a `&`, `x.now` is what it points to. For a `&mut`, `x.old` is the value when the borrow started and `x.new` is the value when it ends. `++` is list concatenation in the prelude.

## Invariants and models on types

```rattle
use std::marker::Model;

#[derive(Drop)]
pub struct Even {
    n: u8,
    ghost even: { n % 2 ≡ 0 },
}

impl Model for Even {
    ghost Value = { ℕ };
    ghost Even = { λ n. n };
}

impl Even {
    #[total]
    pub fn new() -> Even
        ensures { result ≡ 0 }
    {
        Even { n: 0 }
    }
}
```

- `even` is a **ghost field** — only exists in proofs.
- Code that creates or modifies an `Even` has to prove the invariant; code that has an `Even` can assume it.
- The `Model` impl lets contracts treat an `Even` as a `ℕ` (`Value = { ℕ }`), computed by `λ n. n`.

## Compared to Rust

| Concern | Rust | Rattle |
|---|---|---|
| Specification for a function | Doc comment + tests | `requires` / `ensures` in AnTT, checked |
| Specification language | English | AnTT (dependent type theory) |
| What `max`'s correctness means | "tested on these cases" | "proven equal to `specs.larger`" |
| Type invariants | Encapsulation + `assert!` | `ghost` fields + `Model` |
| Representing mutation in a spec | — | `self.old`, `self.new` |
| Terminates | — | `#[total]` |

## Compared to Dafny / Liquid Haskell

Dafny has `requires` / `ensures` as language features. Liquid Haskell has refinement types. Both prove over their own IRs. **Rattle's distinguishing move is proving all the way to x86**, via the verified backend — the contract's meaning survives translation to the binary.

## See also

- Upstream [GUIDE § Contracts](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md).
- Upstream [REFERENCE.md § Contracts](https://github.com/anthropics/rattle/blob/main/rattle/docs/REFERENCE.md).
- Walkthrough [`01-max-u8`](../walkthroughs/01-max-u8/) — this chapter's example end-to-end.
- Walkthrough [`04-even-invariant`](../walkthroughs/04-even-invariant/) — the `Even` type worked through.
