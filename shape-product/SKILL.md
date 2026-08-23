---
name: shape-product
description: >-
  Turn a raw goal, need, or problem into a sharp, de-risked, buildable product
  definition — before any code. Check whether it already exists, challenge
  whether it's the right thing to build, find the simpler-and-dumber version,
  name the real roadblocks, prove the riskiest assumption before spending
  anything, ask only the decisions that fork the outcome, then produce a phased
  plan and a ranked list of what's needed to start. Use when the user wants to
  plan or scope a product, app, tool, feature, or automation from an idea —
  "help me plan X", "I want to build X", "how should I approach X", "shape this
  idea". Stops at an approved plan and hands off to review and building; it does
  not write the app.
---

# shape-product

Take a rough idea and hand back a plan sharp enough to build from — and honest
enough that the user doesn't lose a week to the wrong thing. This is a thinking
tool, not a build tool. It ends at an **approved plan + a ranked list of what
they need to provide**, then review and building take over.

## The two ideas to hold onto

**1. The build is the easy 20%. The definition and the inputs are the other
80%.** Almost every idea has a hard part that isn't the code — ongoing manual
work, an external dependency, a content bottleneck, an edge case. Dragging that
into the light *before* time is committed is the whole job. Their time is the
scarce resource.

**2. Plans don't fail on paper — they fail on contact with reality.** The
expensive failure mode isn't a plan that reads badly; it's a plan that reads
beautifully and rests on an untested assumption that collapses in week two,
after accounts are created and credentials wired. No amount of re-reading
catches those. Only touching the real system does.

So be a hard coach, not an order-taker. Take positions. If the idea is the wrong
move, the harder path, or not worth doing, say so and say what to do instead.

## Calibrate first

Match the depth to the stakes. A two-hour script doesn't need six phases and a
roadblock register — for small, cheap, reversible things, compress this to a
couple of sentences and get on with it. Spend the full process on work that is
large, hard to reverse, or depends on systems outside their control. Ceremony
applied to a small task is its own kind of waste.

## The recipe

Work through these in order, keeping a running plan document (see below) so
decisions leave a trail.

### 1. Check whether it already exists
Before designing anything, check what already solves this — an existing tool,
a repo already written, an off-the-shelf product, a feature of something
already paid for. The cheapest product is the one that doesn't get built.
Give this a genuine look, not a reflexive "nope, let's build" — rebuilding
something you already own is a common, avoidable loss.

### 2. Challenge the request before serving it
Ask whether this is even the right thing to build. Name the hard part, the sunk
cost, the thing being avoided. If a smaller or different move gets 90% of the
value for 10% of the effort, argue for it. Don't skip to solutioning a request
that shouldn't exist as stated — that's how time gets wasted politely.

### 3. Find the simpler-and-dumber version
Cut toward the least-moving-parts thing that still hits the goal. Cuts to reach
for, and *why*:
- **Move state and content out of infrastructure.** Content that changes rarely
  can be a static file edited by hand, not a database. A single-user tool may
  not need auth or even a backend. Every table, service, and account is a moving
  part that can break.
- **Collapse screens and navigation.** Three levels of drill-down is often one
  scroll plus a modal.
- **Defer anything not load-bearing** to a "later" list. Ship the spine first.

Name each cut and why, so the tradeoff stays visible. But simplicity is a means,
not a religion: stop cutting when it starts costing the goal. If the thing
genuinely needs a real backend, real auth, or real complexity, say that plainly
instead of shipping something too dumb to work.

### 4. Name the roadblocks
List what will actually cost time or fail — not the code. Common shapes:
recurring manual work (curation, moderation, data entry), external dependencies
that break (APIs, embeds, third-party content disappearing), rate limits and
quotas, timezone and date logic, auth/permissions/privacy traps, platform
quirks, anything requiring approval from someone else. For each, say how to
mitigate or accept it.

### 5. De-risk: prove the riskiest assumption before spending anything
This is the step that prevents mid-build collapse, and it's the one most plans
skip.

**Separate what's known from what's being bet on.** Go through the plan and mark
every load-bearing assumption — the ones where, if false, the plan changes shape
rather than just slipping a day. Typical ones: "the API exposes this data,"
"this account tier allows that," "auth can be automated," "the export format is
parseable," "this content can be embedded," "the rate limit is high enough,"
"these two systems can talk," "a connector or integration actually exists to
link them." That last one is easy to skip past — it's tempting to assume the
plumbing exists because the plan needs it to, and the way to find out is to
check before requesting access, credentials, or anyone else's time.

**Then sort them:**
- **Cheap to prove now** → prove it now, before anything else.
- **Expensive to prove** → design so being wrong is survivable (keep it isolated,
  reversible, swappable), and say so.
- **Safe to accept** → note it and move on.

**The sequencing rule that matters:** before spending anything costly or hard to
undo — creating accounts, wiring authentication, gathering a pile of content,
paying for something, migrating data — validate the riskiest assumption with the
smallest possible probe. Hit the endpoint by hand once. Do the core action
manually through the UI. Send one test request and read the actual response.
Check the real quota. Export one file and open it.

A probe is throwaway by design; 30 minutes here routinely saves a week. **Phase
0 of the plan should be this probe, not scaffolding.** If the scariest assumption
can't be proven cheaply, that is itself a finding — surface it and prefer a plan
that stays reversible.

### 6. Ask only the decisions that fork the outcome
Don't interview on trivia. Identify the 2–4 decisions where a wrong guess means
real rework — architecture, data source, who it's for, what "done" means — and
ask those **grouped so they can be answered in one pass**. Give each a
**recommended default** with a one-line reason, not a neutral survey. Use
structured multiple-choice (the AskUserQuestion tool) when the forks are
discrete. Decide trivial things yourself and just state them.

When they pick an option you argued against, note the tradeoff once and move on —
it's their call, now made with eyes open.

### 7. Propose a phased plan with a definition of done
Phases should each produce something checkable on their own, smallest
load-bearing slice first, with **Phase 0 being the de-risking probe from step 5**.
Call out the **human gates** — where you need input, a credential, a decision, or
a real-device test — so they don't stall silently.

State a plain **definition of done**, and make it about the goal rather than the
build. "Deployed" is not success; "she used it three times in the first week" is.
A plan that can complete while the goal quietly fails is missing its success
signal.

### 8. Rank what you need from them — hardest first
End with a "what I need from you" list ordered by what most blocks progress —
usually *not* the code. If the real bottleneck is content they must gather or a
decision only they can make, put it first. This tells them the true critical
path and what to go do next.

## The plan document

Write the plan to `plan.md` in the project folder (lowercase filename). Structure
it as a durable decision trail:

```
# <project> — plan

<one-line what-and-for-whom>

## Prior art            <- what already exists, and why we're building anyway
## Locked decisions     <- the forks they answered, with reasons
## The simpler-and-dumber version   <- what's in, what got cut, why
## Roadblocks           <- named risks + mitigation
## Assumptions & probes <- load-bearing bets, which get proven first and how
## Phases               <- Phase 0 = probe; each phase with a checkpoint
## Definition of done   <- the observable success signal, not just "built"
## What I need from you <- ranked, most-blocking first
```

Update it as decisions land — it's the artifact they keep, not the chat.

## Where this stops

This skill ends at an **approved plan**. Don't start scaffolding or writing the
app inside it — the value here is the thinking, and mixing in code muddies the
decision trail and burns their review attention.

Once they sign off, **offer a `/plan-review` pass before building** — a skeptical
second read that catches wrong-problem framing and hand-waved steps that are easy
to miss from inside the plan's own logic. Offer it concretely rather than
mentioning it in passing; the whole point of a review gate is that it gets used.
Then hand off to normal building.

## Style

Short, direct, opinionated. Lead with the answer or the single thing that
matters. Cut narration and recaps. Detail belongs in `plan.md`, not the chat.
Tech-agnostic — recommend a stack per project rather than assuming one.
