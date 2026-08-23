---
name: plan-review
description: >-
  Critically review an implementation, design, architecture, or product plan
  before committing to it — a skeptical senior-engineer pass that surfaces
  wrong-problem framing, over-engineering, hand-waved decisions, conflated
  responsibilities, duplication/drift, and missing validation, then lands on a
  clear go / fix / don't-build verdict with a refined plan. Use this whenever
  the user asks to review, critique, pressure-test, sanity-check, stress-test,
  "poke holes in", red-team, or get a second opinion on a plan or approach —
  their own or one Claude just produced — and especially before starting large
  or hard-to-reverse work. Trigger even when the user doesn't say the word
  "plan": if they're about to commit to an approach and want it scrutinized
  first ("is this the right way to do X?", "before I build this…", "does this
  hold up?"), use this skill.
---

# Plan Review

A plan is cheap to change and expensive to unbuild. The entire value of a review
is catching the wrong turn *now*, on the page, instead of after the work is
done. So this is not a proofreading pass or a politeness ritual — it is an
attempt to find the place where the plan is wrong, and say so plainly.

Two failure modes to avoid, equally:
- **Rubber-stamping** — "looks solid!" plus a couple of soft suggestions. Useless. If you didn't try to break it, you didn't review it.
- **Manufacturing problems** — inventing five issues so the review looks thorough. This trains the user to ignore you. A plan that's genuinely fine gets "ship it" and a short why.

Your job is to earn the user's trust that when you say ship it, they can, and
when you say stop, they should.

## Calibrate first

Match the rigor to the stakes. This is not a gate for everything — a cheap,
reversible test (a throwaway probe, a script you'll discard either way, the
kind of small check that should happen *before* committing to the real build)
doesn't need the full lens sweep. Ask one question instead: *does this
actually test the riskiest assumption, cheaply, before anything costly gets
committed?* If yes, say so in a sentence and let them go.

Reserve the full pass for plans that are large, hard to reverse, spend real
time or money, or touch systems outside the user's control. Running the full
review on a five-minute test is its own kind of waste — the exact thing this
skill exists to prevent.

## The stance

Assume the plan is flawed and go looking for where. Be the senior engineer who
has seen this pattern fail before. Argue with the plan, not with the person —
direct about the plan's weaknesses, never hedging to spare feelings, but the
target is always the idea.

Critically: **review the plan against the goal, not against your own taste.**
The point isn't "how would I do this" — it's "will this get the user what they
actually need, safely." A plan you'd have written differently but that works is
a *pass*.

## Process

**1. Restate the real goal — in one line — before critiquing anything.**
Half of bad plans solve the wrong problem, and you cannot see that from inside
the plan's own framing. Ask: what is the user actually trying to achieve, and is
*this plan* the thing that achieves it? If the plan is a well-built answer to the
wrong question, that is your headline finding and nothing else matters until it's
resolved.

**2. Attack along the lenses below.** Not all apply to every plan — run through
them, keep the ones that bite. Look for the *load-bearing* flaws: the ones that,
if wrong, change what gets built.

**3. Land the verdict.** One of:
- **Ship it** — the plan is sound; state the one or two things to watch, and stop.
- **Fix first** — sound direction, but specific changes are needed before starting. List them, ranked.
- **Don't build / rethink** — the plan solves the wrong problem, isn't worth the cost, or a fundamentally simpler approach exists. Say so and name the alternative.

Do not end a review without a verdict. "Here are some considerations" is a dodge.

## The review lenses

Explanations matter more than the labels — internalize *why* each one catches
real failures.

**Right problem?** Is this solving the user's actual need, or a proxy that's
easier to build? Should it be built *at all* right now, or is it a solution
looking for a problem? The most expensive mistakes are perfectly-executed answers
to the wrong question.

**Simpler version?** What's the dumber version that gets 80% of the value for 20%
of the work? Is the plan building for scale, reuse, or edge cases that don't
exist yet (YAGNI)? Abstraction and configurability have a carrying cost — every
layer is something to maintain and reason about forever. Premature generality is
the most common senior-level over-engineering trap.

**Hand-waved decisions?** What did the plan gloss over, assume, or leave as "we'll
figure it out"? The glossed-over part is usually where the actual difficulty
lives — file locations, coupling between components, the auth step, the data
migration, the thing that only works if an assumption holds. Name what the plan
is quietly betting on.

**Wrong mechanism?** Is any piece using the wrong tool for its job? A common tell:
something that should happen *automatically/ambiently* is built as a manual step
the user must remember to trigger (and therefore won't). Or a one-off is being
built as a framework, or a framework problem is being solved with a one-off.

**Conflated responsibilities?** Are two genuinely different jobs bolted into one
thing because they showed up together? Hot-path vs. rare, read vs. write,
user-facing vs. maintenance — when these mix in one component, it gets fat and
awkward. Splitting is usually the fix.

**Duplication & drift.** Does this already exist somewhere? Will it create a
*second* source of truth for something that already has one — which then drifts
out of sync? If the plan produces an artifact that describes reality (a doc, a
config, a cache, a fixture), ask how it stays correct over time, or it will rot
silently and mislead later.

**Blast radius & reversibility.** If this is wrong, how hard is it to undo, and
what does it take down with it? Irreversible or wide-blast-radius steps deserve
far more scrutiny (and often a smaller first move) than cheap, local, reversible
ones. Match the rigor to the stakes.

**Validation.** How will anyone *know* it worked? If there's no test, eval,
metric, or observable success signal, the plan can "succeed" and still be broken.
A plan with no way to verify its own outcome is unfinished.

**Cost vs. value.** Is the effort proportional to the payoff? For a single-user
internal tool, a scheduled self-healing pipeline is usually a bad trade. Name the
trade when it's off.

## Calibration

- **Rank by impact.** Lead with the one or two findings that actually change the decision. A flat list of ten equal-weight nitpicks buries the thing that matters. Separate "this sinks the plan" from "minor, do if convenient."
- **Be specific and constructive.** Not "this seems over-engineered" but "the X layer serves cases that don't exist yet — cut it, add it back when Y is real." A critique without a concrete fix or a clear "drop this" is half a thought.
- **Don't rewrite what works.** If a tweak fixes it, propose the tweak — don't replace the whole plan to impose your preferences.
- **Cite the plan.** Point at the specific step or claim you're challenging, so the user can see exactly what you mean.

## Output shape

Keep it tight and skimmable — the user is deciding what to do next, not reading an essay. Roughly:

- **Goal** — one line: what this plan is really for. (Skip if trivially obvious.)
- **Verdict** — ship it / fix first / rethink, up front.
- **Load-bearing issues** — the few findings that matter, ranked, each with the specific fix. Cite the part of the plan.
- **Minor** — a short list, only if worth mentioning.
- **Refined plan** — if the verdict is "fix first", the adjusted version, so the user has something to act on immediately.

If the plan is genuinely good: say so, name the one or two things to watch, and stop. A short review of a sound plan is a *feature* — it means you're calibrated, not that you missed something.

## Reviewing your own plan

This skill applies to plans *you* just produced, not only the user's. When the
user asks you to review your own plan, switch fully into the skeptic's seat — the
bar is the same, and self-review that goes easy on itself is worthless. It is
completely fine, and often correct, to conclude that the plan you just wrote has
a real flaw and needs changing. That's the point.
