# 06 — Operators need proofs

## The table

From the upstream [GUIDE](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md):

| You write | You prove |
|---|---|
| `a + b`, `a - b`, `a * b`, `-a` | It doesn't overflow |
| `a / b`, `a % b` | `b` isn't zero and the quotient doesn't overflow |
| `a << n`, `a >> n` | `n` isn't negative and is less than the number of bits in `a` |
| `a[i]` | `i` is in bounds |
| `&a[i..j]` | The range is in bounds and, for strings, falls on character boundaries |
| `n as u8` | The number fits. A `usize` may have 32 bits, unless the crate has `#![targets("x86_64-linux")]` |
| Arithmetic on `f32` or `f64` | The result isn't NaN |

> Use methods like `wrapping_add` if you want wrapping, and `std::num::MaybeNan<f64>` if you want to allow NaNs. Only the operators and `f64::sqrt` rule out NaNs, so methods like `mul_add` and `hypot` can still produce one in a verified program.

## Why this is a big deal

In Rust, `a[i]` compiles to a bounds check in the emitted code. Even in release mode, a misindex gives a controlled panic. Fine for safety; costly in hot loops and gives no information about *why* `i` is supposed to be in range.

In Rattle, `a[i]` emits a proof obligation: *at this call, `i < a.len()`*. If you can prove it, the operator compiles to a direct load — the check is gone. If you can't prove it, the code doesn't compile.

## Worked example: `Vec::at` with no bounds check

From [`rattle/tests/programs/vec/vec/src/lib.rt`](https://github.com/anthropics/rattle/blob/main/rattle/tests/programs/vec/vec/src/lib.rt) (via the upstream README):

```rattle
#[total]
pub fn at(&self, index: usize) -> &T
    requires { index < length self.now }
    ensures { specs.IsAt self.now index result.now }
{
    unsafe { &*self.buffer.as_ptr().add(index) }
}
```

The `requires` pushes the proof obligation to callers. No bounds check at runtime; no UB either, because every caller must prove the index is in range.

## What this means for callers

```rattle
fn first_two(v: &Vec<u8>) -> (u8, u8)
    requires { length v.now ≥ 2 }
{
    let a = *v.at(0);
    let b = *v.at(1);
    (a, b)
}
```

The caller has to prove both `0 < length v.now` and `1 < length v.now` — the `requires` above gives you `length v.now ≥ 2`, which is enough.

## The ergonomic affordance: `wrapping_*`, `MaybeNan`

For cases where you *want* wrapping arithmetic (hashing, PRNGs) or you want to allow NaNs (numerical kernels that handle them explicitly):

```rattle
let h = state.wrapping_mul(0x5bd1e9955bd1e995);
let r: MaybeNan<f64> = raw_sqrt(input);
```

These methods have no overflow / NaN proof obligation because the result semantics explicitly allow it.

## Compared to Rust

| Behavior | Rust (debug) | Rust (release) | Rattle plain | Rattle Rust dialect |
|---|---|---|---|---|
| Integer overflow | Panics | Wraps | Prove it can't happen | Panics |
| OOB index | Panics | Panics | Prove it can't happen | Panics |
| NaN production | Allowed | Allowed | Prove it can't happen | Allowed |
| Shift-out-of-range | Panics | UB | Prove it can't happen | Panics |

## Compared to Go

Go wraps on overflow silently. OOB panics. No shift checks beyond the language rules. Rattle's approach (prove it can't happen at compile time) has no direct Go analogue; the closest comparison is a hand-written assertion before every risky operation.

## See also

- Upstream [GUIDE § Operators need proofs](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md).
- Walkthrough [`02-vec-at`](../walkthroughs/02-vec-at/) — the `Vec::at` snippet, annotated with its proof obligation.
