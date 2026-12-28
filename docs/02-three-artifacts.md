# 02 — The three artifacts

The upstream `anthropics/rattle` repo ships three major pieces:

| Folder | Contents | What it does |
|---|---|---|
| [`rattle/`](https://github.com/anthropics/rattle/tree/main/rattle) | The language, its compiler, program logic, standard library, and examples | The thing you write programs in |
| [`antt/`](https://github.com/anthropics/rattle/tree/main/antt) | AnTT: a dependent type theory and proof assistant | The thing you write contracts and proofs in |
| [`x86-model/`](https://github.com/anthropics/rattle/tree/main/x86-model) | A formal model of x86 processors and Linux processes | The thing the verified backend proves against |

## Why three, not one

Rust has one artifact — the Rust compiler — because its guarantees stop at the type-checker boundary. If you want to prove something about the actual binary, you're outside of what `rustc` promises.

Rattle splits the work so each artifact proves something different, and the trust base of each can be minimized separately:

- The **Rattle compiler** lifts your `requires` / `ensures` into proof obligations over MIR. It trusts the Rattle frontend (parser, elaborator). The MIR semantics are formally defined.
- **AnTT** is the proof assistant you (and models) use to discharge those obligations. It has a small trusted checker. See [chapter 09](09-proofs.md).
- The **x86 model** is where the verified backend lives: it proves MIR-to-x86 lowering preserves semantics. Linux boots on this model, GCC runs on this model, Python runs on this model — it's complete enough to run real programs.

## The proof chain

```
your source (.rt)
     │
     │  trusted frontend elaborates to MIR
     ▼
MIR with formally defined semantics
     │
     │  verified backend proves MIR-to-x86 preserves semantics
     ▼
x86 executable
     │
     │  checked against the formal x86 + Linux model
     ▼
bytes Linux loads into memory
```

From the upstream guide:

> Because the surface language does not currently have defined semantics, the frontend's compilation of Rattle source to MIR is trusted.

## The trusted base

In formal verification, everything that could have a bug and quietly produce a wrong result is in your **trusted base**. The Rattle threat model is explicit about what's in theirs:

- The AnTT proof checker (small — the whole point of a dependent-type-theory proof assistant).
- The Rattle frontend (parser, elaborator).
- The Bazel build system.
- The compiler is [bootstrapped from AnTT](https://github.com/anthropics/rattle/blob/main/rattle/README.md#bootstrapping) but statically links Rust-built AnTT + musl; theorems do not strictly carry over to the executable.

See the upstream [`THREAT_MODEL.md`](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md).

## What each artifact is good at — demos from the upstream README

### Rattle

- **[`exprc`](https://github.com/anthropics/rattle/tree/main/rattle/examples/exprc)** — a verified compiler from a small expression language to x86 executables. Its specification is just an interpreter; its theorem is one line: when Linux loads and runs the bytes it emits, they print what the interpreter returns.
- **[`zlib`](https://github.com/anthropics/rattle/tree/main/rattle/examples/zlib)** — a verified zlib that decompresses about 1.5× as fast as libdeflate (preliminary). Three implementations meet the same 500-line spec. Even inline AVX-512 is proved.
- **[`ray_tracer`](https://github.com/anthropics/rattle/tree/main/rattle/examples/ray_tracer)** — proved from the physics over real numbers down to floating point, SIMD, and threads.

### AnTT

- Nearly all of Lean's **Mathlib**, as an AnTT library: 230,000+ theorems translated and checked.
- An existing Lean proof of the Generalized Riemann Hypothesis, translated into 1.4 GB of AnTT proof terms.

### The x86 model

- Linux boots on the model, from reset to a shell, on four processors. A second Linux boots inside a VM on it.
- Full user-space programs run: GCC, Python, Java-with-JIT, nginx, Doom. Lean itself runs on the model.

## Comparison: what Rust's artifact stack proves

| Artifact | Rust | Rattle |
|---|---|---|
| Frontend / elaborator | `rustc` (trusted) | Rattle frontend (trusted) |
| Type-checker guarantees | Memory safety, no data races | Memory safety + arbitrary functional correctness contracts |
| IR | MIR (not formally specified) | MIR (formally specified) |
| Code generator | LLVM (trusted; huge) | Verified backend (proven correct) |
| Target machine | assumed | Formal x86 + Linux model |

## Next

[Chapter 03 — contracts](03-contracts.md) steps into the `requires` / `ensures` world.
