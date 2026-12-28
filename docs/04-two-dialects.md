# 04 — Two dialects: Rust and plain Rattle

Rattle ships two dialects. You pick per file or per crate.

| Dialect | File | Crate flag | Behavior |
|---|---|---|---|
| **Plain Rattle** | `.rt` | (default) | Operators generate proof obligations; types are linear by default; no runtime overflow / NaN / bounds checks |
| **Rust** | `.rs` | `#![dialect(Rust)]` | Operators behave like Rust: overflows and OOB indices panic; floats can be NaN; every type can be dropped |

From the upstream [GUIDE](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md):

> Rattle proves [this function](https://github.com/anthropics/rattle/blob/main/rattle/tests/first_programs/word_frequency/src/main.rt) safe without any contracts or handwritten proofs.
>
> ```rattle
> fn normalize(word: &str) -> String {
>     word.chars()
>         .filter(|c| c.is_alphabetic())
>         .collect::<String>()
>         .to_lowercase()
> }
> ```

Notice: this is a `.rt` file but reads as Rust. In the Rust dialect no contracts are required; the compiler still proves memory safety and the absence of UB for you.

## When to use which

### The Rust dialect — start here

- You're porting Rust code to try Rattle.
- You care about memory safety (which the compiler proves either way) but not yet about functional correctness.
- You want to feel what "proofs happen for free" is like before committing to contracts.

### Plain Rattle — step up when ready

- You want a function to carry a specification.
- You want operator-level guarantees (no bounds checks at runtime because the index is *proven* in range).
- You want totality (`#[total]` — terminates, no panic).

## Mixing

The two dialects can call each other. A Rust-dialect `main` with `println!` is `#[unconfined]`; it can call `#[total]` plain-Rattle helpers that return values. In the other direction, a plain-Rattle function can call into a Rust-dialect function if it tolerates the latter's weaker guarantees.

## What the Rust dialect specifically weakens

| Behavior | Rust dialect | Plain Rattle |
|---|---|---|
| Overflow | Panics (as in Rust debug builds) | Prove it can't happen |
| Out-of-bounds index | Panics | Prove the index is in range |
| NaN from floats | Allowed | Prove the result isn't NaN |
| `Drop` on every type | Default | Must `#[derive(Drop)]`; otherwise linear |
| IO | `#[unconfined]` by default | `#[total]` is the default-default |

From the upstream guide:

> This only shows that the program is safe, so it may still panic, run forever or print the wrong answer.

That's the honest summary: the Rust dialect buys memory safety for free; functional correctness is what plain Rattle adds on top.

## See also

- Upstream [`tests/dialect/README.md`](https://github.com/anthropics/rattle/blob/main/rattle/tests/dialect/README.md) for the full behavioral differences.
- Walkthrough [`03-word-frequency`](../walkthroughs/03-word-frequency/) — the Rust-dialect example above, annotated.
