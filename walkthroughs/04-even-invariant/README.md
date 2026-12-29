# 04 — `Even` with a ghost invariant

Chapters: [03 — Contracts](../../docs/03-contracts.md), [05 — Linearity](../../docs/05-linearity.md).

## The code (verbatim from the upstream GUIDE)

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

## What makes this interesting

A type that **enforces an invariant in the type system**. Every `Even` value has its `n` field constrained to be even; the compiler proves it every time one is constructed or modified, and callers who receive an `Even` can assume it.

## Reading each piece

### `ghost even: { n % 2 ≡ 0 }`

A **ghost field**. It doesn't exist at runtime. It exists as a fact the type system carries: for any `Even`, `n % 2 ≡ 0` is known. Code that constructs an `Even` has to prove it. Code that has one can use it in further proofs.

Rust doesn't have this. The nearest equivalent is making the field private and exposing only operations that preserve the invariant — a *convention* enforced by the module system, not the type system. Rattle enforces it formally.

### `impl Model for Even`

A **model**: how contracts see this type.

- `ghost Value = { ℕ }` — contracts treat `Even` as a natural number.
- `ghost Even = { λ n. n }` — the natural number *is* `n` (the integer field).

This is why `new`'s ensures can simply say `result ≡ 0` — the `0` is `ℕ`, and the model tells the compiler how to connect that back to the struct.

### `#[derive(Drop)]`

Without this, `Even` would be linear (chapter 05). With it, letting an `Even` go out of scope is fine.

### `pub fn new() -> Even ensures { result ≡ 0 }`

The constructor guarantees the return value is the natural number 0. The body `Even { n: 0 }` has to meet two obligations:

1. The invariant: `0 % 2 ≡ 0`. True.
2. The `ensures`: the model of this struct equals 0. True by `Model`'s definition.

From the GUIDE: *this example leaves two goals, which the default tactic in the next section proves*.

## Compared to Rust and C++

| Concern | Rust | C++ | Rattle |
|---|---|---|---|
| Can a type's invariant be checked by the compiler? | No, only encapsulation | No | **Yes** (ghost fields) |
| How you'd write this in idiomatic terms | `pub struct Even(u8);` + private constructor + runtime assert | Same + `assert` or `static_assert` for constants | `Even` with a ghost invariant |
| What prevents `Even(3)` from ever existing? | Visibility — hope nobody in your crate violates it | Same | The compiler — nobody can prove `3 % 2 ≡ 0` |

## When to reach for this pattern

- A numeric type with a range constraint (`Percent: {n ≤ 100}`, `Priority: {n ≥ 1 ∧ n ≤ 7}`).
- A state machine where some states are supposed to be unreachable.
- A sorted collection that proves its order invariant.
- Any wrapper type whose existence is a theorem.

## Files in this walkthrough

| File | Content |
|---|---|
| [`src/lib.rt`](src/lib.rt) | The `Even` type + `Model` impl + `new` / `inc2` / `value` methods |

> **Status:** unverified against a running Rattle toolchain. See [`LESSONS.md`](../../LESSONS.md) for context.

## What you've learned once this is clear

- A `ghost` field is a type-level fact, not a runtime one.
- `Model` tells contracts how to talk about your type in math.
- Rattle types can carry invariants the type system enforces — not just conventions you hope callers respect.
