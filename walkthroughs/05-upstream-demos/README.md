# 05 — The big upstream demos

Chapters: [02 — The three artifacts](../../docs/02-three-artifacts.md), [10 — Proof chain](../../docs/10-proof-chain.md).

Pointers into Rattle's three signature demonstrations. These are the proof-of-concept artifacts the research preview is built around.

## `exprc` — a verified expression-language compiler

[`rattle/examples/exprc`](https://github.com/anthropics/rattle/tree/main/rattle/examples/exprc)

> A verified compiler from a small expression language to x86 executables. Its specification is just an interpreter, and its theorem is one line: when Linux loads and runs the bytes it emits, they print what the interpreter returns.

The signature pattern of the whole research direction — the spec is an interpreter (you can read and reason about it), the theorem is one sentence, and the proof terminates at the actual x86 bytes.

### Why read this first

- Smallest of the three demos — the whole flow fits in your head.
- Shows the shape of `src/` + `specs/` + `proofs/` at a tractable scale.
- The one-line theorem makes "what does the proof chain buy me" concrete.

## `zlib` — a verified decompressor

[`rattle/examples/zlib`](https://github.com/anthropics/rattle/tree/main/rattle/examples/zlib)

> A verified zlib that decompresses whole files about 1.5x as fast as libdeflate, the fastest unverified library in our preliminary benchmark. Three implementations meet the same 500-line specification, and even the inline AVX-512 assembly is proved.

Three implementations, one spec. The same 500-line specification is met by:

- A reference implementation (readable, slow).
- An optimized scalar implementation.
- An AVX-512 implementation with inline assembly.

All three are proven equivalent to the spec. The AVX-512 version is *faster than libdeflate*, which is itself heavily tuned.

### Why read this

- Demonstrates that the proof story scales to performance code.
- Shows how a shared spec constrains multiple implementations.
- The inline-assembly proof is the headline — verified machine code.

## `ray_tracer` — verified from physics to SIMD threads

[`rattle/examples/ray_tracer`](https://github.com/anthropics/rattle/tree/main/rattle/examples/ray_tracer)

> A verified ray tracer, proved from the physics over real numbers down to floating point, SIMD and threads. Its specification is proven to converge to the rendering equation, and the implementation is competitive with industry ray tracers on millions of shapes (preliminary).

The most ambitious of the three. The specification is the **rendering equation** — a continuous mathematical statement about light transport. The proof chains all the way down to floating-point SIMD and threaded execution.

### Why read this

- Shows the proof system reaches continuous mathematics, not just discrete data structures.
- The convergence proof is of a different kind than functional-correctness proofs — it's about numerical approximation.
- Hints at where Rattle expects to go: proving domains where today's practice is "measure and hope."

## Where to go after these

- [`rattle/examples/chunks`](https://github.com/anthropics/rattle/tree/main/rattle/examples/chunks) and [`rattle/examples/rounding`](https://github.com/anthropics/rattle/tree/main/rattle/examples/rounding) — smaller examples.
- [`antt/mathlib/README.md`](https://github.com/anthropics/rattle/blob/main/antt/mathlib/README.md) — the Lean-Mathlib port into AnTT.
- [`x86-model/x86-examples/README.md`](https://github.com/anthropics/rattle/blob/main/x86-model/x86-examples/README.md) — Linux booting on the model, GCC/Python/Doom running on it.

## Reading tips

For each demo, work in this order:

1. The example's own `README.md` for the theorem statement.
2. `specs/` to see what claim the implementation is meeting.
3. `src/` to see the implementation itself.
4. `proofs/` only after the above — the proofs are dense and only make sense once you know what they're closing.

## Reporting back

When each demo has been read with a local checkout, write a short note here answering:

- What's the one-line theorem?
- What's the trusted base beyond the standard Rattle one?
- What's the speed/correctness trade-off made against unverified competitors?

## Files kept here for cross-reference

The two files below are excerpts from upstream `rattle/examples/chunks/`, kept here so the walkthrough's commentary sits alongside the real code. Apache-2.0 upstream.

| File | Upstream path |
|---|---|
| [`src/chunks_excerpt.rt`](src/chunks_excerpt.rt) | `rattle/examples/chunks/src/lib.rt` (excerpt — top-level functions only) |
| [`specs/Lib.antt`](specs/Lib.antt) | `rattle/examples/chunks/specs/Lib.antt` (excerpt — predicate vocabulary) |

> **Status:** these excerpts are verbatim from upstream and should compile at the pinned commit; the surrounding commentary is unverified against a running Rattle toolchain. See [`LESSONS.md`](../../LESSONS.md) for context.
