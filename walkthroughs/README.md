# Walk-throughs

Short annotated readings of real Rattle code from upstream. Each is a page or two of commentary over a verbatim snippet, with pointers back to the relevant chapter.

| # | Walk-through | What it shows | Chapter |
|---|-------------|---------------|---------|
| 01 | [`01-max-u8`](01-max-u8/) | The smallest useful `ensures` | [03](../docs/03-contracts.md) |
| 02 | [`02-vec-at`](02-vec-at/) | Bounds-check elision via `requires` | [06](../docs/06-operators.md) |
| 03 | [`03-word-frequency`](03-word-frequency/) | The Rust dialect — safety without contracts | [04](../docs/04-two-dialects.md) |
| 04 | [`04-even-invariant`](04-even-invariant/) | A type invariant as a ghost field | [03](../docs/03-contracts.md), [05](../docs/05-linearity.md) |
| 05 | [`05-upstream-demos`](05-upstream-demos/) | Pointers to `exprc`, `zlib`, `ray_tracer` | [10](../docs/10-proof-chain.md) |

## Code vs. running code

Rattle requires Linux x86-64 with AVX2 and 16 GB RAM, so these walk-throughs are reading-first. Each directory now holds the actual `.rt` / `.antt` source quoted from upstream (or synthesized from the GUIDE for the inline examples it ships without a committed file). When you have a Linux box or a VM available, each walk-through directory stands as a Rattle crate skeleton to extend.
