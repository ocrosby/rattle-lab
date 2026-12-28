# Walk-throughs

Short annotated readings of real Rattle code from upstream. Each is a page or two of commentary over a verbatim snippet, with pointers back to the relevant chapter.

| # | Walk-through | What it shows | Chapter |
|---|-------------|---------------|---------|
| 01 | [`01-max-u8`](01-max-u8/) | The smallest useful `ensures` | [03](../docs/03-contracts.md) |
| 02 | [`02-vec-at`](02-vec-at/) | Bounds-check elision via `requires` | [06](../docs/06-operators.md) |
| 03 | [`03-word-frequency`](03-word-frequency/) | The Rust dialect — safety without contracts | [04](../docs/04-two-dialects.md) |
| 04 | [`04-even-invariant`](04-even-invariant/) | A type invariant as a ghost field | [03](../docs/03-contracts.md), [05](../docs/05-linearity.md) |
| 05 | [`05-upstream-demos`](05-upstream-demos/) | Pointers to `exprc`, `zlib`, `ray_tracer` | [10](../docs/10-proof-chain.md) |

## Why no runnable code

Rattle requires Linux x86-64 with AVX2 and 16 GB RAM. I'm on macOS/Apple Silicon. These walk-throughs are reading exercises, not runnable projects — the snippets are quoted verbatim from upstream with their upstream file paths. When a VM or Linux box is available, each walk-through will get a "running notes" section with observed compiler output.
