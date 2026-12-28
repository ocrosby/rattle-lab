# 01 — If you're coming from Rust

Rattle is intentionally close to Rust syntactically. This chapter is a translation map: what reads the same, what changes, and what Rattle adds.

## Direct correspondences

| Rust | Rattle | Note |
|---|---|---|
| `fn f(x: T) -> U` | `fn f(x: T) -> U` | Identical |
| `let`, `let mut`, `match`, `if let` | same | Identical |
| `struct`, `enum`, `trait`, `impl`, generics | same | Identical |
| `&x`, `&mut x` | `&x`, `&mut x` | Identical |
| `#[derive(Debug)]` | `#[derive(Drop)]` and similar | Attribute syntax same; the set of built-in derives differs |
| `?` on `Result` | `?` on `Result` | Identical |
| Crate with `Cargo.toml` | Crate with `BUILD.bazel` | Rattle uses Bazel |

## What Rattle *removes* from Rust

### Runtime bounds / overflow checks

From the upstream [GUIDE](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md):

> Rattle doesn't check for overflows or out of bounds indices at run time. Instead, each of these operators creates a proof obligation.

| You write | You prove |
|---|---|
| `a + b`, `a - b`, `a * b`, `-a` | It doesn't overflow |
| `a / b`, `a % b` | `b` isn't zero; the quotient doesn't overflow |
| `a << n`, `a >> n` | `n` is not negative and is less than the bit-width |
| `a[i]` | `i` is in bounds |
| `n as u8` | The number fits |
| Arithmetic on `f32` / `f64` | The result isn't NaN |

Use methods like `wrapping_add`, `std::num::MaybeNan<f64>` when you want wrapping or NaN-allowing semantics.

### Unwinding

> There is no unwinding, so a panic kills the process with `SIGILL` without running any destructors.

No `std::panic::catch_unwind`. Panics abort. `Drop` does not run on the panic path. Stack overflow kills with `SIGTRAP`.

### `.unwrap()` on locks and joins

> Unlike in Rust, `lock()` and `join()` don't need an `unwrap()`.

Rattle's `Mutex` has no poisoning. `join()` can't fail.

### `Cargo.toml`

Rattle crates use a Bazel `BUILD.bazel` file:

```
load("@rattle//bazel:rules.bzl", "rattle_binary")

rattle_binary(
    name = "program",
    deps = ["@rattle//library/std"],
)
```

### Unsized types in generic position

From the guide:

> `str`, `[T]` and `dyn Trait` aren't types in Rattle. Instead, pointers like `&[T]` and `Box<dyn Trait>` are two-word library structs, and a generic item only accepts these arguments if it explicitly supports them.

### LLVM

Rattle has a self-hosted O3 backend with a verified MIR-to-x86 lowering. LLVM is not in the trusted base. See [chapter 10](10-proof-chain.md).

## What Rattle *adds* to Rust

### `requires` / `ensures` on signatures

```rattle
#[total]
pub fn max(x: u8, y: u8) -> u8
    ensures { result ≡ specs.larger x y }
{
    if x < y { y } else { x }
}
```

- `requires { P }` — each caller must prove `P`.
- `ensures { Q }` — `Q` holds if the function returns.
- `#[total]` — no panic, terminates.
- `#[never_panics]` — no panic.
- `#[unconfined]` — may exit or do any IO (think `fn main` with `println!`).

See [chapter 03](03-contracts.md).

### Two dialects

> The easiest way to get started is the Rust dialect, which you get from `#![dialect(Rust)]` or a `.rs` file. In this dialect, overflows and out of bounds indices panic, floats can be NaN, and every type that you declare can be dropped.

A `.rs` file in a Rattle crate behaves like Rust. A `.rt` file behaves like plain Rattle. They can call each other. See [chapter 04](04-two-dialects.md).

### Linear types by default

```rattle
#[derive(Drop)]
struct Pause { is_over: bool }
```

Without `#[derive(Drop)]` the type is **linear** — a value must be consumed exactly once. Letting it go out of scope is a compile error. Rust types are affine (letting one go out of scope silently runs `Drop`). See [chapter 05](05-linearity.md).

### Invariants and models on types

```rattle
#[derive(Drop)]
pub struct Even {
    n: u8,
    ghost even: { n % 2 ≡ 0 },
}

impl Model for Even {
    ghost Value = { ℕ };
    ghost Even = { λ n. n };
}
```

A `ghost` field only exists in proofs. Code that creates or modifies an `Even` has to prove its invariant; code that has an `Even` can assume it. The `Value` / `Even` model lets contracts treat an `Even` as a natural number. See [chapter 03](03-contracts.md).

### Leveled mutexes for deadlock freedom

> A plain `Mutex` doesn't need any proofs, but it may deadlock. To rule this out, use a `Mutex<T, Leveled>`, which gives each lock a numeric level. You then prove that your code takes locks from the highest level to the lowest and releases every guard.

See [chapter 08](08-mutexes.md).

### Optional monomorphization

> The compiler is free to compile a generic function just once and pass in its types' sizes and methods at run time, similar to Swift. It can also specialize the function for particular types, as Rust does.

Monomorphization becomes an optimization choice, not a semantic requirement.

## Where Rust stays ahead

- Production maturity. Rattle is a research preview.
- Ecosystem. Rust has crates.io; Rattle has the standard library and the demos.
- Cross-platform. Rust runs everywhere; Rattle runs on Linux x86-64 with AVX2.

## Next

[Chapter 02 — the three artifacts](02-three-artifacts.md) if you want the macro picture; [chapter 03 — contracts](03-contracts.md) if you want to start writing them.
