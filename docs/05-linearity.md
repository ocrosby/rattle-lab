# 05 — Linear vs Drop vs Copy

## Three kinds, from the upstream GUIDE

> Rattle has three kinds of types, which differ in what happens when a value goes out of scope.
>
> - **Linear (the default)**: A value must be consumed exactly once, so letting it go out of scope is an error.
> - **`Drop`**: These types are affine, like most Rust types, so a value may go out of scope. The compiler then drops it, which can optionally run your own destructor.
> - **`Copy`**: A value may go out of scope too, and it can be duplicated freely with a `memcpy`. These types have no destructor.

## Why linear by default

Rust's default is affine — a value *may* go out of scope, silently running `Drop`. This is convenient for most values, but dangerous for resources where "did this actually get released?" matters: file descriptors, lock guards, transaction handles, task joins.

Rattle flips the default. If you want Rust's behavior, derive it:

```rattle
#[derive(Drop)]
struct Pause { is_over: bool }
```

Type parameters are also linear by default:

```rattle
fn example<T: Drop>(x: T) { /* ok to let x fall out of scope */ }
fn generic_fail<T>(x: T) { /* ERROR — may leave x un-consumed */ }
```

## Consuming a linear value

> You can consume a linear value with a pattern that names all of its fields. Linearity doesn't rule out leaks, since safe code can still leave a value in a static or an `Rc` cycle.

```rattle
struct Token { id: u64 }

fn take(t: Token) -> u64 {
    let Token { id } = t;   // names every field, consuming t
    id
}
```

Alternatively, an owning method like `into_inner` moves the value out.

## Writing a destructor

```rattle
#[derive(Drop)]
struct File { fd: i32 }

impl File {
    fn drop(&mut self) {
        unsafe { close(self.fd) };
    }
}
```

The compiler drops each field *after* your destructor runs, so a type with a linear field can't implement `Drop`.

## Comparison with Rust and Go

| Concern | Rust | Go | Rattle |
|---|---|---|---|
| Default disposition | Affine (drop silently) | GC — no explicit disposition | Linear (must consume) |
| Forgetting to release a resource | `Drop` runs or doesn't (e.g., `MutexGuard`, fine; a transaction handle, maybe not) | GC + finalizer, no guarantee of timing | Compile error unless the type is `Drop`-derived |
| Affine `Drop` | Default | — | Opt-in via `#[derive(Drop)]` |
| `Copy` | Opt-in via `#[derive(Copy)]` | Primitives + structs of primitives | Opt-in via `#[derive(Copy)]` |

## What this costs

More boilerplate for types you don't actually care to track:

```rattle
#[derive(Drop)]
pub struct Point { x: i64, y: i64 }   // without Drop, every caller has to consume it
```

But the payoff is strong for types that genuinely must be released: `MutexGuard`, `FileHandle`, `TransactionId`, `Task<T, E>`, `Channel<T>`. In Rattle, forgetting to close one of these is a compile error. In Rust, forgetting is a silent runtime surprise. In Go, there's no concept.

## What linearity doesn't rule out

The upstream guide is careful here:

> Linearity doesn't rule out leaks, since safe code can still leave a value in a static or an `Rc` cycle.

Linearity tracks the **consumption** of a value. If you stash it in a static, no consume ever happens — but the type system can't force the program to make progress. True no-leak guarantees require a stronger discipline (region typing, substructural logic beyond linear) that Rattle doesn't promise.

## See also

- Upstream [GUIDE § Types are linear unless they implement `Drop`](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md).
- Chapter [07 — panics abort](07-panics.md) — why `Drop` doesn't run on the panic path.
- Chapter [08 — leveled mutexes](08-mutexes.md) — a linear type the proof system interacts with.
