# 10 — The proof chain: MIR to x86

## What the verified backend adds

Rust's compiler lowers MIR to LLVM IR; LLVM lowers to machine code. Both steps are trusted. If LLVM has a miscompile — and it does, periodically — a verified Rust program can still produce a wrong binary.

Rattle has a self-hosted O3 backend, and the backend has a proof that **MIR-to-x86 is semantics-preserving**. From the upstream README:

> Rattle has a fully verified, self-hosted O3 backend that is competitive with LLVM O3.

In other words: the formal meaning of your Rattle program survives all the way to the bytes Linux loads. A miscompile is impossible by construction (modulo the proof checker and the x86 model being right).

## The formal x86 model

From the upstream README:

> [Linux boots on the model](https://github.com/anthropics/rattle/blob/main/x86-model/x86-examples/README.md), from reset to a shell on four processors. It can also boot a second Linux inside a virtual machine. The model is executable (in Lean) and complete enough to run a real kernel.
>
> [Full user-space applications](https://github.com/anthropics/rattle/blob/main/x86-model/x86-examples/README.md), such as GCC, Python, Java with its JIT, nginx and Doom run. Even Lean runs on the model, where it checks a proof about the model while running on the model.

The model is where the backend's proof terminates: "running the emitted x86 against this model yields the behavior the MIR specified."

## What this does not prove

The upstream threat model is honest about assumptions:

> Our proofs end at a model of x86 and Linux, whose match with the real ones is tested, not proved.

Specifically, the following are assumed and not checked:

- No CPU bugs.
- No kernel bugs.
- No debugger attached.
- Nobody writes to the process's memory via `/proc`.
- No hostile build files or forged caches.

These are tight, auditable assumptions — not "we hope it's fine."

## Compared to Rust / Go / C

| Compilation step | Rust | Go | C | Rattle |
|---|---|---|---|---|
| Source → IR | Trusted (rustc) | Trusted (gc) | Trusted (clang/gcc) | Trusted (frontend) |
| IR → machine code | Trusted (LLVM / cranelift) | Trusted (gc backend) | Trusted (LLVM / gcc) | **Proven** (verified backend) |
| Target match with hardware | Assumed | Assumed | Assumed | Assumed (x86 model, tested) |
| Trusted base for code generation | ~200 MB LLVM + rustc | Go toolchain | ~200 MB LLVM / gcc | AnTT checker + frontend + Bazel + musl |

## The one-line theorem for `exprc`

From the upstream README:

> [A verified compiler](https://github.com/anthropics/rattle/blob/main/rattle/examples/exprc/README.md) from a small expression language to x86 executables. Its specification is just an interpreter, and its theorem is one line: when Linux loads and runs the bytes it emits, they print what the interpreter returns.

That's the clearest statement of what the proof chain buys: *the binary behaves like the spec*, not just *the source compiled without errors*.

## Compared to CompCert and seL4

- **CompCert** (verified C compiler) proves source-to-assembly semantic preservation. The source language is subset-C; the assembly is an abstract assembly model. No proofs about the specific binary's behavior on real hardware.
- **seL4** (verified microkernel) proves the C code implements its spec, and separately proves the binary matches the C code — but the proofs are done per build, in a specific proof assistant (Isabelle), outside the compiler.
- **Rattle** folds the backend proof into the compiler itself, and the "match with hardware" step is done against a formal x86 model that runs real software.

## See also

- Upstream [`x86-model/`](https://github.com/anthropics/rattle/tree/main/x86-model).
- Upstream [`THREAT_MODEL.md § The machine`](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md#the-machine).
- Walkthrough [`05-upstream-demos`](../walkthroughs/05-upstream-demos/) — pointers into `exprc`, `zlib`, `ray_tracer`.
