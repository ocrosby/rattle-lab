# Lessons

Meta-observations collected while building this lab, kept honest so future readers aren't misled by what the chapters assert.

## Upstream docs lag the compiler

Verified empirically on [blood-lab](https://github.com/ocrosby/blood-lab) (the sibling repo for Anomaly's Blood language, which I could run on this Darwin host).

When I wrote the Blood lab, I used `anomalyco/blood`'s upstream `docs/guide/examples_tests.blood` and the chapter guides as my reference. Every code snippet in the lab was quoted from a committed upstream file that CI claims to compile. I then installed Blood 0.0.26, ran `blood test` across all nine projects, and **every single project had at least one real compile error**. In total, 34 passing tests — but only after a round of fixes covering roughly a dozen distinct drift categories:

- `let mut` had been removed in favor of plain `let` (mutable until borrowed).
- `as` cast operators had been replaced with `.to_u64()` / `.to_i64()` methods.
- `println` / `write_all_text` had been renamed.
- `use` imports no longer exist.
- Closures changed syntax (`fn (x) -> R { ... }` → `|x| -> R { ... }`).
- `Task` moved behind `std.tasks.Task`.
- `std.tasks.sleep` now raises `std.tasks.Cancelled` and must be handled.
- Channel operations returning `Result<..., SendError<T>>` can't be `try`/`catch`'d because the error type is generic.

The full list, with each category's error signature, is in the blood-lab README's commit `e77cd24`.

The takeaway for **this** repo: **the Rattle snippets reproduced in `walkthroughs/` have not been run against a real Rattle compiler on this host**, because Rattle 0.0.x is Linux x86-64 + AVX2 only, and this host is Darwin arm64. I therefore cannot promise the same about them. The snippets are faithful to the GUIDE and the upstream repository at the commit this lab was written against; they will almost certainly need small adjustments when run.

## What I'd want to do before trusting these walkthroughs

1. **Build Rattle on Linux**. Follow `rattle/README.md#building-from-source`. Budget 4–6 hours on 12 cores for the bootstrap, 32 GB RAM.
2. **Run each walkthrough** through `bazel run //<path>:name.dev` or `rattle check --incremental --unproved`. Note which snippets compile and which don't.
3. **Diff each failing snippet** against the real upstream example at a pinned commit (not the GUIDE, which inlines code without a committed file counterpart). Prefer upstream `rattle/examples/*` or `rattle/compiler/**/tests/` over GUIDE inlines.
4. **Record the gap** here in `LESSONS.md` with the same shape as the Blood findings above — category, before/after, upstream commit.

## Why synthesize at all if the toolchain isn't available

Because the alternative is to leave rattle-lab empty, and the pedagogical value of the comparative chapters (Rust → Rattle translation maps, operator proof obligations, linearity vs Drop) is independent of whether every quoted snippet compiles under the exact tag the GUIDE references. The syntax may drift; the *concepts* the chapters teach are what the research preview is actually about.

Readers should treat each snippet as illustrative until a Linux run proves otherwise — same instinct as reading a tutorial for a brand-new tool: the ideas transfer, the exact calls may need tweaking.

## Where blood-lab and rattle-lab differ on confidence

| Lab | Toolchain on this host | Tests run? | Confidence |
|---|---|---|---|
| blood-lab | 0.0.26 installed | 34/34 passing | high — the code in the repo is the code that ran |
| rattle-lab | not installable | none | medium — syntax is from upstream docs but unverified |
