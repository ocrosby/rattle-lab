# 01 — `max` on `u8`

Chapter: [03 — Contracts: `requires` and `ensures`](../../docs/03-contracts.md).

## The code (verbatim from upstream)

From [`rattle/tests/programs/separate/a/src/Lib.rt`](https://github.com/anthropics/rattle/blob/main/rattle/tests/programs/separate/a/src/Lib.rt), via the [GUIDE](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md):

```rattle
#[total]
pub fn max(x: u8, y: u8) -> u8
    ensures { result ≡ specs.larger x y }
{
    if x < y { y } else { x }
}
```

## The spec it references

From [`rattle/tests/programs/separate/a/specs/Lib.antt`](https://github.com/anthropics/rattle/blob/main/rattle/tests/programs/separate/a/specs/Lib.antt):

```antt
from Prim.Native.Nat use ℕ
from native.Bool use ltb
from std.Bool use cond

abbrev pub larger : ℕ → ℕ → ℕ
larger x y = cond (ltb x y) y x
```

## Reading it piece by piece

### `#[total]`

The function doesn't panic and terminates (if no thread is starved). Since it doesn't do any IO, this is the strongest totality attribute available.

### `ensures { result ≡ specs.larger x y }`

- `result` is the return value.
- `specs.larger` is the function from the spec file above.
- `≡` is AnTT's equality.

So the contract reads: *the return value equals the larger of `x` and `y`*. No English — a formal claim.

### Why `specs.larger` is in AnTT, not Rattle

Contracts can't call Rattle functions. The specification vocabulary — the functions that *describe* what the implementation should do — lives in AnTT. This separation forces you to state the spec in a terminating, pure language before writing code that tries to meet it.

## The proof

The compiler leaves one goal: *the returned value meets the `ensures`*. The proof is in [`rattle/tests/programs/separate/a/proofs/Lib.antt`](https://github.com/anthropics/rattle/blob/main/rattle/tests/programs/separate/a/proofs/Lib.antt):

```antt
pub max {𝓁} : needs.max-needs {𝓁}
max = record { returns = λ known. elim known.if-x-y.branch [ inl way ↦ grind_qf | inr way ↦ grind_qf ] }
```

See [chapter 09](../../docs/09-proofs.md) for how to read this.

## The Rust equivalent

```rust
/// Returns the larger of x and y.
pub fn max(x: u8, y: u8) -> u8 {
    if x < y { y } else { x }
}

#[cfg(test)]
mod tests {
    use super::*;
    #[test]
    fn small() { assert_eq!(max(1, 2), 2); }
    #[test]
    fn eq()    { assert_eq!(max(5, 5), 5); }
    // ... hope you covered the cases that matter
}
```

The Rust version documents the intent in English, hopes the tests cover everything, and is fine for a function this small. The Rattle version carries the full specification in the signature — the contract is machine-checked, not sampled.

## Files in this walkthrough

| File | Content |
|---|---|
| [`src/Lib.rt`](src/Lib.rt) | The `max` function with its `ensures` clause |
| [`src/Lib.antt`](src/Lib.antt) | The `larger` specification in AnTT |
| [`proofs/Lib.antt`](proofs/Lib.antt) | The one-line proof (two `grind_qf` branches) |
| [`BUILD.bazel`](BUILD.bazel) | A plausible Bazel rule layout (illustrative — see the GUIDE for the real one) |

> **Status:** unverified against a running Rattle toolchain. Rattle requires Linux x86-64 + AVX2; this lab was written on Darwin arm64. See [`LESSONS.md`](../../LESSONS.md) in the repo root for the honest confidence picture — the parallel blood-lab exercise found real syntax drift in every upstream-docs-sourced snippet when the compiler was actually run.

## What you've learned once this is clear

- A Rattle function's signature can carry a formal specification.
- The specification is written in AnTT, not Rust/Rattle.
- `#[total]` is a strong guarantee (no panic + terminates) that fits only pure functions.
- The proof side is a separate file, and most tactics — like the two `grind_qf` here — are automatic.
