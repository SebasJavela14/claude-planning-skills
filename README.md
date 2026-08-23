# Claude planning skills

Two [Claude Code skills](https://docs.claude.com/en/docs/claude-code/skills) for planning before you build, and reviewing the plan before you trust it.

Built after burning a full week automating the wrong solution — the plan looked fine on paper, but rested on an assumption nobody tested until it was too late to change course cheaply. These two skills exist to catch that earlier: force the hard questions and a cheap test up front, then a skeptical second read before anything real gets built.

**They're a pair — grab both, not just one.** `shape-product` hands off to `plan-review` at the end; installing only one breaks that handoff.

## What's inside

- **`shape-product/`** — turns a raw idea into a de-risked, buildable plan. Checks if it already exists, challenges whether it's worth building, cuts it down to the simplest version, names the real roadblocks, and forces the riskiest assumption to be proven with a cheap probe *before* anything costly (accounts, access, credentials) gets committed.
- **`plan-review/`** — a skeptical pass over a plan before you commit to it. Looks for wrong-problem framing, over-engineering, hand-waved decisions, and missing validation, then lands on a clear verdict: ship it, fix first, or don't build. Calibrated to skip the full review on small, cheap, reversible tests — it's a gate for real decisions, not a tax on every experiment.

## Install

1. Download or clone this repo.
2. Copy both folders into your `~/.claude/skills/` directory:

```bash
cp -r shape-product plan-review ~/.claude/skills/
```

3. Restart Claude Code (or start a new session). The skills trigger automatically when you ask to plan/scope something, or ask for a plan to be reviewed — no slash command needed, though `/shape-product` and `/plan-review` also work directly.

## License

MIT — use, modify, and share freely.
