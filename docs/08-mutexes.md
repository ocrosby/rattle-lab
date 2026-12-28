# 08 — Leveled mutexes, proven deadlock-free

## Two kinds of `Mutex`

From the upstream [GUIDE](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md):

> A plain `Mutex` doesn't need any proofs, but it may deadlock. To rule this out, use a `Mutex<T, Leveled>`, which gives each lock a numeric level. You then prove that your code takes locks from the highest level to the lowest and releases every guard. Rattle only proves a program free of deadlocks if its `main` is `#[total]`, which means that it can't read or write. Unlike in Rust, `lock()` and `join()` don't need an `unwrap()`.

Two concurrency primitives in the same shape; one carries a proof obligation that rules out deadlock.

## Why leveled

Deadlock happens when two threads each hold a lock the other wants, in opposite order. The classical remedy is a global lock ordering — always take `A` before `B`. Leveled mutexes encode that ordering **in the type system**: each `Mutex<T, Leveled>` has a numeric level, and the compiler refuses code that takes them out of order.

## Shape of a leveled mutex

```rattle
// Illustrative — see upstream for the exact import paths.

const L_HIGH: u32 = 10;
const L_LOW:  u32 = 1;

let outer: Mutex<State, Leveled<L_HIGH>> = ...;
let inner: Mutex<State, Leveled<L_LOW>>  = ...;

let g1 = outer.lock();          // taking L_HIGH
let g2 = inner.lock();          // taking L_LOW — OK, lower than L_HIGH
```

If the code tried to take `inner` first and then `outer`, the compiler would refuse the second `lock()`: the locks are not being taken in descending level order.

## Why `main` must be `#[total]` for the deadlock-freedom guarantee

`#[total]` means the function can't do IO. A `main` that reads or writes the outside world can block on syscalls, and the deadlock guarantee is only about Rattle's own synchronization primitives — not about blocking on the kernel.

This is a specific choice: the guarantee is proven for *pure* concurrent code, not for IO-bound code. Pair it with carefully isolating IO at the edges.

## No `.unwrap()` on `lock()` and `join()`

### Rust

```rust
let v = m.lock().unwrap();     // panics if the mutex was poisoned
let r = h.join().unwrap();     // panics if the joined thread panicked
```

### Rattle

```rattle
let v = m.lock();              // no unwrap
let r = h.join();              // no unwrap
```

Rattle has no poisoning (a panic aborts the whole process; no half-updated state to poison). `join` doesn't fail because its task cannot produce an error.

## Compared to Rust and Go

| Concern | Rust | Go | Rattle |
|---|---|---|---|
| Lock | `Mutex<T>` | `sync.Mutex` | `Mutex<T>` or `Mutex<T, Leveled>` |
| Lock poisoning | Yes, via `.unwrap()` | No | No |
| Deadlock prevention | Convention or `parking_lot` fairness | Convention | **Compile-time** for `Leveled` |
| Guard lifetime | RAII `MutexGuard` | `defer m.Unlock()` | Proof that every guard is released |

## Where this breaks down

The guarantee applies to Rattle's own primitives. If you call into FFI that takes locks (POSIX `pthread_mutex_lock`, kernel mutexes via syscalls), the deadlock-freedom proof doesn't cover those. The upstream guide is honest about where the trust boundary is.

## See also

- Upstream [GUIDE § Threads](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md).
- The `counter` example in upstream: [`rattle/tests/programs/counter/src/main.rt`](https://github.com/anthropics/rattle/blob/main/rattle/tests/programs/counter/src/main.rt).
