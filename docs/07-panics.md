# 07 — Panics abort, no unwinding

From the upstream [GUIDE](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md):

> There is no unwinding, so a panic kills the process with `SIGILL` without running any destructors. Most of the library's panics print a message to standard error, but `panic!` and `assert!` generally only do so in crates that use the Rust dialect. A stack overflow silently kills the process with `SIGTRAP`.

## Consequences

### `Drop` does not run on the panic path

In Rust, stack unwinding runs destructors on the way up. This is how `MutexGuard` releases locks even when the critical section panics, how `File` gets closed, how `TempDir` cleans up. It's also how exception-safety bugs happen.

In Rattle, panic → `SIGILL` → kernel kills the process. The kernel reclaims memory; file descriptors; open sockets. No `Drop` ran; no partial state was left behind in your own memory. That's deliberately simpler to reason about.

### No `std::panic::catch_unwind`

You cannot write code that treats a panic as a recoverable error. If your library can panic, the only way a caller "handles" it is by not calling it under conditions that could panic. In practice, this means prefer `#[total]` and `#[never_panics]` for library code — the compiler proves the body won't panic.

### `#[total]` as the escape hatch

A `#[total]` function is proven to not panic and to terminate. This is how Rattle gets a "no panic path" guarantee locally without the ceremony of a global `#[no_panic]` attribute.

## Why Rattle picked this trade-off

Unwinding is expensive and ambiguous. The exception-safety contract in C++ (strong, basic, nothrow) and the panic-safety story in Rust are both sources of real bugs because they expose intermediate state at unpredictable points.

Rattle's bet: panics are rare *and* a sign that the proof story has a hole. If you've proven the function `#[total]`, panics in it are impossible. If you haven't, panicking the whole process is the cleanest option.

## Compared to Rust and Go

| Concern | Rust | Go | Rattle |
|---|---|---|---|
| Unwinding on panic | Yes (by default) | Yes (`panic` unwinds to `recover`) | **No** — abort with `SIGILL` |
| Destructors run on panic | Yes | Deferred functions run | **No** — kernel reaps |
| Catch a panic | `std::panic::catch_unwind` | `recover()` | Impossible |
| Local proof of no-panic | `#[no_panic]` crates | — | `#[never_panics]` / `#[total]` |

## Compared to abort-mode Rust

Cargo's `panic = "abort"` setting is the closest Rust equivalent. The semantic is the same: no unwinding, `Drop` doesn't run. But:

- In Rust, you lose the ability to run destructors on cleanup paths you *did* want.
- In Rattle, the type system's linearity + `requires` discipline means you've proven cleanup is explicit at compile time.

The combination is why Rattle can say "no unwinding" without paying what Rust would pay for the same setting.

## Stack overflow

> A stack overflow silently kills the process with `SIGTRAP`.

Not unique to Rattle — Rust `panic = "abort"` has similar behavior for genuine stack exhaustion. The upstream guide also notes:

> A contract never rules out running out of stack, and only [a special limit](https://github.com/anthropics/rattle/blob/main/rattle/compiler/proving/statements/README.md#what-a-call-may-do) rules out running out of heap.

Translation: `#[total]` guarantees the logic terminates, but stack/heap exhaustion is still possible and intentionally not covered by the type system's proofs.

## See also

- Upstream [GUIDE § Panics abort](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md).
- Chapter [05 — linear vs Drop vs Copy](05-linearity.md) — why Rattle's cleanup story works without unwinding.
