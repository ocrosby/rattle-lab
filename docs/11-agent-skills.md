# 11 — Agent Skills

## The two upstream skill files

Rattle ships [`skills/antt/`](https://github.com/anthropics/rattle/tree/main/skills/antt) and [`skills/rattle/`](https://github.com/anthropics/rattle/tree/main/skills/rattle) — Claude Code Agent Skills files, in the same format as the ones in `~/.claude/skills/`. From the upstream README:

> To work with an AI model, give it [the two skills](https://github.com/anthropics/rattle/tree/main/skills). They follow the Agent Skills format, so you can copy them into your tool's folder of skills.

## What a skill file does

An Agent Skills file is Markdown with YAML frontmatter. It names when the model should use the skill and gives it a playbook. For Rattle:

- **`skills/rattle/`** teaches a model how to write Rattle: syntax, contract discipline, when to reach for `#[total]` vs `#[unconfined]`, how to structure a crate across `src/ specs/ proofs/`.
- **`skills/antt/`** teaches a model how to write AnTT proofs: the proof assistant's syntax, how to read open-goal output, which tactics to reach for, when to introduce an intermediate `prove!`.

Together they're how Anthropic imagines handing proof-heavy work to a coding model.

## Why this matters for Rattle specifically

The upstream GUIDE is explicit that proof automation is partial:

> Code that uses raw pointers needs [a handwritten proof](https://github.com/anthropics/rattle/blob/main/rattle/docs/BY_HAND.md) in separation logic, which is much more work.

Writing separation-logic proofs is the bottleneck. Rattle's thesis — that AI models can mechanize the proof work — rests on skilled models being able to discharge non-trivial AnTT goals. The two skill files are the first-hand statement of what that skill looks like.

## Using them

Copy to your Claude Code skills directory:

```bash
cp -r /path/to/rattle/skills/rattle ~/.claude/skills/
cp -r /path/to/rattle/skills/antt   ~/.claude/skills/
```

Each skill's frontmatter has the trigger condition — Claude will auto-invoke it when the task matches.

## Compared to other languages' AI-assistance stories

| Language | How models get help with the language |
|---|---|
| Rust | Generic training on crates.io; no language-provided playbook |
| Go | Generic training; Go's design helps (simple, small surface) |
| Rattle | **Shipped-with-the-compiler** skill files for both the language and its proof assistant |

The signal: Rattle's authors expect models to be part of the development loop, and they're shipping the playbook to make that work.

## See also

- Upstream [`skills/`](https://github.com/anthropics/rattle/tree/main/skills).
- The Claude Code Agent Skills format: in `~/.claude/skills/` on this host.
- Walkthrough [`05-upstream-demos`](../walkthroughs/05-upstream-demos/) — pointers into the big worked examples the skills are designed to replicate.
