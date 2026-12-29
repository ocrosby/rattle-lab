# rattle-lab

A reading-first lab for [Rattle](https://github.com/anthropics/rattle), Anthropic's research-preview language for end-to-end machine-checked correctness of AI-written code. This lab explains Rattle by **contrasting it with Rust**, concept by concept.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

<p align="center">
  <a href="#syllabus">Syllabus</a> ·
  <a href="#features">Features</a> ·
  <a href="#requirements">Requirements</a> ·
  <a href="#installation">Installation</a> ·
  <a href="#usage">Usage</a> ·
  <a href="#examples">Examples</a> ·
  <a href="#configuration">Configuration</a> ·
  <a href="#development">Development</a> ·
  <a href="#contributing">Contributing</a>
</p>

## Overview

If you know Rust, you know what the type system does for you — memory safety, no data races, exhaustive matches — and what it stops at: *functional correctness*. Whether `max(x, y)` really returns the larger of its two arguments, whether a sorting function really sorts, whether a compiler really preserves semantics — the compiler has nothing to say.

Rattle's bet is that the same machinery can scale all the way to "is this function correct." A function is annotated with `requires` and `ensures` clauses in a dependent type theory called **AnTT**, the compiler lifts them to proof obligations over its intermediate representation, and verified backends prove MIR-to-x86 lowering. The result: a proof chain from your source code to the bytes Linux loads.

This lab walks you through Rattle's design by tracking what changes relative to Rust. Every chapter answers: *what does Rattle do differently here, and why?* The upstream [GUIDE.md](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md) is the authoritative spec; this lab is my reading of it with Rust comparisons on every page.

> **Status.** Rattle is a research preview, Linux x86-64 + AVX2 only, not security audited, not for production. I'm on macOS/Apple Silicon so this lab is primarily notes; runnable walk-throughs happen on a Linux box or VM. The sibling [blood-lab](https://github.com/ocrosby/blood-lab) exercise found real syntax drift in every upstream-docs-sourced snippet when the compiler was actually run — see [`LESSONS.md`](LESSONS.md) for what that implies for trusting this lab's walkthroughs before you run them.

## Syllabus

| # | Chapter | What it answers |
|---|---------|-----------------|
| 00 | [Why another language](docs/00-why-another-language.md) | What Rattle fixes about proving AI-written code correct |
| 01 | [If you're coming from Rust](docs/01-from-rust.md) | The Rust → Rattle translation map |
| 02 | [The three artifacts](docs/02-three-artifacts.md) | `rattle/`, `antt/`, `x86-model/` — what each one is |
| 03 | [Contracts: requires and ensures](docs/03-contracts.md) | How a function signature carries a specification |
| 04 | [Two dialects: Rust and plain Rattle](docs/04-two-dialects.md) | When you need proofs and when you don't |
| 05 | [Linear vs Drop vs Copy](docs/05-linearity.md) | Why most Rattle types must be consumed |
| 06 | [Operators need proofs](docs/06-operators.md) | No runtime bounds checks — proven in-bounds instead |
| 07 | [Panics abort, no unwinding](docs/07-panics.md) | Why `SIGILL` and no `Drop` on panic |
| 08 | [Leveled mutexes, proven deadlock-free](docs/08-mutexes.md) | Concurrency with proven ordering |
| 09 | [Proofs in AnTT](docs/09-proofs.md) | What a proof file looks like and how `grind_qf` closes most goals |
| 10 | [The proof chain: MIR to x86](docs/10-proof-chain.md) | What the verified backend buys over LLVM |
| 11 | [Agent Skills](docs/11-agent-skills.md) | How the two upstream `skills/` files hand work to a model |

## Features

- Chapters anchored in Rust idioms the reader already knows.
- Every quoted snippet comes verbatim from upstream — no invented syntax.
- Walk-throughs under [`walkthroughs/`](walkthroughs/) tracking Rattle's own example crates (`vec`, `exprc`, `zlib`, `ray_tracer`) at a pinned commit.
- Honest status: if a claim depends on running the toolchain, this lab marks it illustrative until a Linux run confirms it.

## Requirements

Per the upstream [GUIDE.md](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md):

- x86-64 Linux with AVX2
- 16 GB RAM to run the compiler
- ~10 GB disk
- 32 GB RAM and 4–6 hours on 12 cores to bootstrap from source

To **read** this lab you need only a browser and, for cross-reference, a clone of the upstream `anthropics/rattle` repo.

## Installation

The install commands below are **illustrative**. I have not executed them on this host (wrong architecture). [The upstream build-from-source docs](https://github.com/anthropics/rattle/blob/main/rattle/README.md#building-from-source) are authoritative.

```bash
git clone https://github.com/anthropics/rattle.git
cd rattle
# follow rattle/README.md § Building from source
```

To clone this lab:

```bash
git clone https://github.com/ocrosby/rattle-lab.git
cd rattle-lab
```

## Usage

This repository has no runnable toolchain of its own. Open a chapter under `docs/` or a walkthrough under `walkthroughs/`.

## Examples

Walk-throughs under [`walkthroughs/`](walkthroughs/). Each is a short note that:

1. Quotes a snippet verbatim from the upstream repo.
2. Explains what the contract says and what the proof obligation looks like.
3. Links to the upstream file at a pinned commit.

1. [`01-max-u8`](walkthroughs/01-max-u8/) — the smallest `ensures` example from the guide.
2. [`02-vec-at`](walkthroughs/02-vec-at/) — bounds-check elision via `requires`.
3. [`03-word-frequency`](walkthroughs/03-word-frequency/) — the Rust dialect: safety without contracts.
4. [`04-even-invariant`](walkthroughs/04-even-invariant/) — a type whose invariant is a ghost field.
5. [`05-upstream-demos`](walkthroughs/05-upstream-demos/) — pointers to the big demos: `exprc`, `zlib`, `ray_tracer`.

## Configuration

N/A — this is a notes repository. No runtime, no config.

## Development

Edit markdown, commit, push. When a snippet references an upstream file, link to it with a specific commit SHA — Rattle is a research preview and upstream can rearrange paths.

## Contributing

Personal learning lab. PRs that correct factual errors or broken upstream links are welcome. PRs that expand scope are not.

## License

MIT — see [LICENSE](LICENSE). Rattle itself is Apache-2.0; nothing in this repo redistributes Rattle source.
