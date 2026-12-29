# 03 — `word_frequency` — the Rust dialect

Chapter: [04 — Two dialects](../../docs/04-two-dialects.md).

## The code (verbatim from upstream)

From [`rattle/tests/first_programs/word_frequency/src/main.rt`](https://github.com/anthropics/rattle/blob/main/rattle/tests/first_programs/word_frequency/src/main.rt), via the upstream GUIDE:

```rattle
fn normalize(word: &str) -> String {
    word.chars()
        .filter(|c| c.is_alphabetic())
        .collect::<String>()
        .to_lowercase()
}
```

## What makes this interesting

This is a `.rt` file (plain Rattle extension) but it reads as plain Rust. From the GUIDE:

> Rattle proves this function safe without any contracts or handwritten proofs.

The compiler proves:

- No memory unsafety.
- No undefined behavior.
- The return type matches.

It does **not** prove:

- Termination. (The function does terminate, but the compiler hasn't been asked to prove it.)
- Functional correctness. (It might lower-case "ÀBC" differently than you'd expect — the function doesn't carry a spec.)
- Absence of panics.

## Why you'd use this dialect

- You're porting an existing Rust codebase. Start in `#![dialect(Rust)]`, run the compiler, fix memory/UB findings. You get Rust-like safety with Rattle's compile-time guarantees — for free, no contracts written.
- You're exploring an algorithm. Write it in the Rust dialect. Once it works, decide whether to promote critical parts to plain Rattle with `#[total]` and contracts.

## The stepping-up path

```rattle
// Step 1: Rust dialect. Compiles, runs, no contracts.
fn normalize(word: &str) -> String { ... }

// Step 2: Plain Rattle. Prove totality.
#[total]
fn normalize(word: &str) -> String { ... }

// Step 3: Add an ensures that names what the function guarantees.
#[total]
fn normalize(word: &str) -> String
    ensures { ∀ c. c ∈ result.chars → specs.IsLowerAlphabetic c }
{ ... }
```

Each step tightens the guarantee. You pay more proof work; you get more promise.

## Comparison

| Dialect | `rustc`-equivalent | What Rattle adds for free |
|---|---|---|
| Rust (`.rs` or `#![dialect(Rust)]`) | Memory safety, no UB, type correctness | Panics on overflow / OOB / NaN, same as Rust debug mode |
| Plain Rattle (`.rt`) | — | Overflow / OOB / NaN become proof obligations, not runtime panics; totality attributes |

## Files in this walkthrough

| File | Content |
|---|---|
| [`src/main.rt`](src/main.rt) | `normalize` + `count_words` + `#[cfg(test)]` block — all Rust-dialect |

> **Status:** unverified against a running Rattle toolchain. See [`LESSONS.md`](../../LESSONS.md) for context.

## What you've learned once this is clear

- The Rust dialect is a gentle on-ramp.
- Most code can live in the Rust dialect and still benefit from Rattle's memory-safety proofs.
- Plain Rattle is the step up when you want to prove something stronger.
