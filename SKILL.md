---
name: creating-handoffs
description: Use when wrapping up a session with work still in progress (going to bed, running low on context, switching agents), or when starting a session that must continue a prior agent's work ("pick up where we left off", "resume from the handoff"). Covers both writing a handoff and resuming from one.
---

# Creating Handoffs

## Overview

A handoff transfers an in-progress effort from one agent to a fresh agent that
will lose **all** conversation context. Only what's persisted in markdown
survives. The next agent's success is bounded entirely by what you write down.

**Core principle:** route knowledge by how long it lives, keep one canonical
"you are here" file, and never claim state you didn't verify.

Repos differ — discover the docs that exist; don't assume a fixed set.

## When to Use

**Write a handoff when:** wrapping up with work unfinished, running low on
context, going to bed mid-plan, or handing to another agent.

**Resume from a handoff when:** starting a session told to continue prior work,
or you find a `docs/handoffs/HANDOFF.md`.

## The Three-Destination Model

Every piece of pending knowledge goes to exactly one place, by lifespan:

| Knowledge | Destination | Rule |
|-----------|-------------|------|
| **Durable** — architecture decisions, "build needs a plugin reload", conventions | Living docs: `CLAUDE.md` / `ARCHITECTURE.md` / `ROADMAP.md` | Fold it in **now**. One source of truth. |
| **Plan-scoped** — phase/task progress, what's half-done, approaches tried & rejected | A `## Status / Handoff` section **inside that plan/spec doc** | Lives with the plan; can't be missed. |
| **Cross-cutting session state + the "you are here" router** | **One** file: `docs/handoffs/HANDOFF.md` | Single living file, overwritten each time. |

**`docs/handoffs/HANDOFF.md` is a single, canonical, living file** — not a dated
file, not one-per-session. Overwrite it. **Git log is your dated archive.** One
known path means the next agent never has to guess which handoff is current.
(Baseline testing showed agents waste real effort reconciling competing handoff
files when there's more than one.)

Concurrency is handled by the router, not by extra files: it lists every active
effort, flags the one **in focus**, and points into each plan's `## Status`
section. Discovered/unplanned work starts as an entry in `HANDOFF.md` and
graduates to its own plan doc (via **writing-plans**) if it grows.

## Writing a Handoff

1. **Discover the repo's docs.** Scan for `CLAUDE.md`, `ARCHITECTURE.md`,
   `ROADMAP.md`, `docs/`, and plan/spec files. If you can't tell what a file is
   for, ask. Create `docs/handoffs/HANDOFF.md` if it doesn't exist.
2. **Route each piece of pending knowledge** by the table above. Fold durable
   lessons into living docs *now* — don't strand them in the dated handoff.
3. **Update each active plan's `## Status` section** — phase/task state, what's
   half-done, what you tried and rejected and why.
4. **Write `HANDOFF.md`** using the structure below.
5. **Run the cold-start test (required).** Dispatch a subagent that may read
   **only** `HANDOFF.md` plus the docs it links — no conversation context. Ask it
   to restate: the in-focus effort, the single next action, and the gotchas.
   Whatever it gets wrong or has to ask about is a gap in your handoff. Fix every
   gap, then re-run if substantial. You have the context, so you cannot see your
   own blind spots — the subagent can.
6. **Persist it.** Commit the handoff + doc updates if the repo's norm is to
   commit as you go (or the user asks). Otherwise leave the changes staged/saved
   so the next agent finds them — the point is that they're on disk, not in chat.

### `HANDOFF.md` structure

```markdown
# Handoff — <timestamp>

## Active efforts
- **<effort A>** — IN FOCUS. Resume at `docs/.../plan-A.md` → `## Status`.
- **<effort B>** — paused. <one line why>

## You are here
The single next concrete action. One thing.

## Verified state (as of <timestamp>)
- Branch / uncommitted changes
- Build: `<cmd>` → <result>
- Tests: `<cmd>` → <result; which are red and WHY>
- Running processes / ports / env quirks

## Gotchas & lessons (cross-cutting)
What you learned that isn't captured in any one plan and would trip up the
next agent. Dead ends tried, so they aren't retried.

## Verification commands
The exact cheap commands the next agent runs to confirm the state above.
```

**Always fill in Verification commands.** They are the lever that lets the next
agent detect drift; without them the resume gate can't function.

## Resuming from a Handoff

**Verify, then restate, then wait — before changing anything.**

1. **Read the canonical file**: `docs/handoffs/HANDOFF.md`. Follow the in-focus
   effort into that plan's `## Status` section. If you find more than one handoff
   file, the canonical `docs/handoffs/HANDOFF.md` wins.
2. **Run the listed Verification commands** and diff actual output against
   "Verified state." The repo may have moved (new commits, env changed, tests
   now pass/fail differently).
3. **Restate to the user and STOP:** "You are here / last verified state was X /
   the next action is Y / these things drifted: …" Then **wait for a go-ahead**
   before editing, committing, or running anything that mutates state.

Don't trust the handoff's claimed state over what the commands actually show —
report the discrepancy.

## Anti-Patterns

- **Self-contained dump.** Copying living-doc content into `HANDOFF.md` instead of
  linking it. Causes drift and burying. Link, don't copy.
- **Dated/multiple handoff files.** Defeats the canonical-location guarantee. One
  living file; git is the archive.
- **Stranding durable lessons** in the dated handoff where no one re-reads them.
  Promote them to living docs.
- **Claiming unverified state.** "Tests pass" without running them. Run the
  commands; record real output.
- **Resuming straight into edits** without the verify-restate-wait gate.
- **Skipping the cold-start test** because the handoff "looks complete to you." It
  always does — you have the context the next agent won't.

## Red Flags — STOP

- "The handoff is obviously clear" → run the cold-start test anyway.
- "I'll just start coding from the handoff" → verify-restate-wait first.
- "Tests are probably still green" → run them; record real output.
- "I'll put it all in one file so it's not missed" → route by lifespan instead.
