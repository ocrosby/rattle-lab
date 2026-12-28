# rattle-lab

A reading-first lab for [Rattle](https://github.com/anthropics/rattle), Anthropic's research-preview language for end-to-end machine-checked correctness of AI-written code.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

<p align="center">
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

You know Rust — `fn`, `pub`, `&self`, memory safety enforced at compile time. You also know what a precondition and a postcondition are, even if you have never written one that a compiler actually proved.

Rust proves memory safety but leaves functional correctness to the human: the doc comment says what the function should do, a handful of unit tests sample a few inputs, and you hope. Formal methods tools (Coq, Lean, Dafny) can prove correctness, but you don't write real systems in them, and the gap between them and your actual x86 binary is still an act of faith. This is the gap where AI-generated code is most dangerous — it looks right.

Closing that gap by hand means picking a theorem prover, learning a proof assistant, translating your Rust logic into it, reasoning about every branch, keeping the proof in sync as the code changes, trusting a separate toolchain, and hoping the model of your executable matches the one running on the CPU. Most people stop before step three.

Rattle's bet is that machine-checked proofs can fill that gap, with AI models writing the proofs and a small trusted checker confirming them. A function is annotated with `requires` and `ensures` clauses in a dependent type theory called AnTT, the compiler lifts them to proof obligations over MIR, and verified backends prove MIR-to-x86 lowering. From [the upstream `Vec` accessor](https://github.com/anthropics/rattle/blob/main/rattle/tests/programs/vec/vec/src/lib.rt):

```rattle
#[total]
pub fn at(&self, index: usize) -> &T
    requires { index < length self.now }
    ensures { specs.IsAt self.now index result.now }
{
    unsafe { &*self.buffer.as_ptr().add(index) }
}
```

Buys: no bounds check at runtime (the caller proved the index is in range), a specification that stays attached to the code, and a proof chain that reaches all the way down to the bytes Linux loads.

This repo is where I work through Rattle: what the language says, what AnTT does, what the x86 model proves, and what Anthropic's two Agent Skills actually hand to a coding model.

## Features

- Reading notes tracking the three artifacts upstream ships: `rattle/` (the language), `antt/` (the proof assistant), and `x86-model/` (the formal x86 + Linux model).
- Worked walk-throughs of the upstream demos: the verified expression-language compiler, the verified zlib, the verified ray tracer.
- Notes on the two Agent Skills files in upstream `skills/` and what shape of prompt actually produces a discharged proof obligation.
- Status log of what runs on my hardware and what doesn't (see Requirements below — Rattle is Linux-only).

## Requirements

Rattle's toolchain, per the upstream README:

- x86-64 Linux with AVX2
- 16 GB RAM to run the compiler
- ~10 GB disk
- 32 GB RAM and 4–6 hours on 12 cores to bootstrap from source

My own machine is macOS/Apple Silicon, so this lab is primarily a reading lab. The runnable work happens on a Linux box or in a VM; see `docs/running-on-linux.md` once that note exists.

To read along without running the toolchain, you only need a browser and a copy of the upstream repository checked out somewhere for cross-reference.

## Installation

The install commands below are **illustrative** — they come from upstream docs and I have not executed them on this host (wrong architecture). See [the upstream install docs](https://github.com/anthropics/rattle/blob/main/rattle/README.md#building-from-source) as the authoritative source.

```bash
git clone https://github.com/anthropics/rattle.git
cd rattle
# follow rattle/README.md § Building from source
```

For this lab itself, cloning is enough:

```bash
git clone https://github.com/ocrosby/rattle-lab.git
cd rattle-lab
```

## Usage

This repository has no runnable toolchain of its own. Open a note in `docs/` or walk the headings in this README.

## Examples

Not yet written. Planned progression, each a short note with cross-links into upstream code:

1. `requires` and `ensures` on a pure total function — the smallest possible contract.
2. The upstream `Vec.at` snippet above, read from both ends: the caller's proof obligation and the elided bounds check.
3. The [verified expression-language compiler](https://github.com/anthropics/rattle/tree/main/rattle/examples/exprc) — specification as interpreter, theorem as one line.
4. The [verified zlib](https://github.com/anthropics/rattle/tree/main/rattle/examples/zlib) — three implementations against one 500-line spec, including proven inline AVX-512.

Each example will land as `docs/examples/NN-*.md` with the upstream file links and what reading it taught me.

## Configuration

N/A — this is a notes repository. No runtime, no config.

## Development

Edit markdown, commit, push. There is no build step yet.

When example notes start referencing upstream files, pin them to a specific upstream commit SHA inside the link — Rattle is a research preview and upstream can and will move paths.

## Contributing

This is a personal learning lab. PRs that correct factual errors in the notes are welcome; PRs that expand scope are not — that's what my other repos are for.

## License

MIT — see [LICENSE](LICENSE). Rattle itself is Apache-2.0; nothing in this repo redistributes Rattle source.
