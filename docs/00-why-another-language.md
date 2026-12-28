# 00 — Why another language

## The problem Rattle exists to solve

A coding model produces code that *looks* right at a glance. Rust's type system accepts it. Tests pass. The code ships. Later: a wrong computation that no test exercised, a security bug in the error path, a crash under rare input.

This is the gap between "safe to run" and "proven correct." Rust closes the former but not the latter. Formal-methods tools like Coq, Lean, and Dafny close the latter, but you don't write systems in them — you write proofs *about* systems, in a different language, then hope the translation back to C or Rust is faithful.

Both halves are needed, under one roof:

- The implementation language has to be systems-capable (kernels, drivers, runtimes).
- The proof language has to be powerful enough for functional correctness.
- The compiler has to connect them so the proof is about *your actual binary*.

Rattle is Anthropic's bet that this is now feasible because AI can mechanize the proof work.

## What Rattle changes

From the [upstream GUIDE](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md):

> Rattle should feel familiar if you know Rust. Each value has a single owner, who can lend it to many readers with `&` or to one writer with `&mut`, and the language has structs, enums, pattern matching, generics, traits, closures and `async`.
>
> The main difference is that Rattle asks for a proof wherever the type system can't show that code is safe. You can then use the same machinery to prove that your code is correct.

Three design choices make that work, and each is a chapter in this lab:

| Choice | Rust equivalent | Chapter |
|---|---|---|
| **`requires` / `ensures` contracts** — conditions written in AnTT, a dependent type theory, that the compiler lifts to proof obligations | Doc comments + tests | [03](03-contracts.md) |
| **Operators create proof obligations instead of runtime checks** — `a + b` must be proven not to overflow; `a[i]` must be proven in bounds | `wrapping_add` / `panic!` on overflow; bounds checks at runtime | [06](06-operators.md) |
| **Verified compilation** — MIR has defined formal semantics; backends prove MIR-to-x86 is semantics-preserving; the final x86 is checked against a formal CPU model | Trust LLVM | [10](10-proof-chain.md) |

## What Rattle keeps from Rust

Everything surface-level. Structs, enums, pattern matching, generics, traits, closures, async, `&` / `&mut`. If you can read Rust you can read a Rattle source file on first look.

## What Rattle deliberately removes

| Thing | Why |
|---|---|
| Runtime bounds checks | Prove the index is in range; the check goes away |
| Overflow panics | Prove it doesn't overflow, or use `wrapping_*` explicitly |
| NaN production | Arithmetic on `f32`/`f64` must prove it doesn't produce NaN |
| Unwinding | Panics abort with `SIGILL`; no `Drop` on panic path |
| `.unwrap()` on `lock()` / `join()` | No poisoning story to work around |
| LLVM | Verified backend from MIR straight to x86 |

## What Rattle adds

| Thing | What it does |
|---|---|
| **AnTT** | A dependent type theory and proof assistant, in which contracts and proofs are written |
| **Models and invariants** | Types can carry ghost fields and model values that only exist in proofs |
| **`#[total]`** | Attribute meaning: no panics, terminates (if no thread is starved) |
| **Agent Skills** | Two skill files in upstream `skills/` that teach a model how to discharge proof obligations |

## Status

Rattle is a **research preview**, not maintained, not accepting contributions. Linux x86-64 + AVX2 only. From the upstream README:

> AnTT and Rattle both have known holes, and there may be more. Please do not use either for production use cases.

## Where this lab goes next

[Chapter 01](01-from-rust.md) if you want the translation map first; [Chapter 02](02-three-artifacts.md) if you want to understand the three artifacts (`rattle/`, `antt/`, `x86-model/`) before the language details.
