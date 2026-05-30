# Design notes — `creating-handoffs` skill

Captured from a brainstorming session. This is the design the SKILL.md teaches.
Kept for future edits to the skill; not loaded at runtime.

## Problem

A handoff transfers an in-progress effort from one agent (out of context / going
to bed) to a fresh agent that will lose all conversation state. Everything the
next agent gets must be persisted in markdown. Repos are heterogeneous — the
skill must adapt, not assume a fixed file set.

## Scope: two entry paths

- **WRITE** a handoff (current agent, wrapping up).
- **RESUME** from a handoff (fresh agent, cold-starting).

## Three-destination routing model

| State | Destination |
|-------|-------------|
| Durable project knowledge (arch decisions, "build needs a reload") | Living docs: CLAUDE.md / ARCHITECTURE.md / ROADMAP.md |
| Plan-scoped progress + lessons | `## Status / Handoff` section **inside that plan/spec doc** |
| Cross-cutting session state + "you are here" router | **One** living file: `docs/handoffs/HANDOFF.md` |

- Single living session file, overwritten each handoff. **Git log is the dated
  archive** — solves "which handoff is latest?" and the rot of dated files.
- Concurrency handled by the router: it lists active efforts, flags the one in
  focus, and points into each plan's Status section. Discovered/unplanned work
  starts as an entry in HANDOFF.md and graduates to its own plan doc if it grows.

## WRITE path

1. **Discover** the repo's docs (scan for CLAUDE/ARCHITECTURE/ROADMAP, `docs/`,
   plan & spec files; ask if unsure). Create `docs/handoffs/HANDOFF.md` if absent.
2. **Route** each piece of pending knowledge by the table. Fold durable lessons
   into living docs *now* — don't strand them in the dated handoff.
3. **Update each active plan's `## Status` section.**
4. **Write the session handoff** (structure below).
5. **Cold-start test:** dispatch a subagent allowed to read ONLY the handoff +
   the docs it links; ask it to restate plan / next action / gotchas. Fill every
   gap it reveals.
6. **Commit.**

## Session handoff structure (`HANDOFF.md`)

```markdown
# Handoff — <timestamp>

## Active efforts
- **<effort A>** — IN FOCUS. Resume at `docs/.../plan-A.md` → `## Status`.
- **<effort B>** — paused. <one line why>

## You are here
The single next concrete action.

## Verified state (as of <timestamp>)
- Branch / uncommitted changes
- Build: <cmd> → <result>
- Tests: <cmd> → <result; which are red and why>
- Running processes / ports / env quirks

## Gotchas & lessons (cross-cutting)
What I learned that isn't in any one plan and would trip you up.

## Verification commands
The exact cheap commands the next agent should run to confirm this state.
```

## RESUME path — verify-then-restate gate

1. Read `HANDOFF.md` → in-focus effort → that plan's `## Status`.
2. Run the listed **Verification commands**; diff actual output vs. "Verified state."
3. **Restate** to the user (you are here / last verified state / next action /
   what drifted) and **wait for go-ahead** before changing anything.

## Anti-patterns the skill warns against

- Copying living-doc content into the handoff instead of linking it (drift).
- Dumping the whole conversation instead of curating.
- Recording durable lessons only in the dated handoff (promote to living docs).
- Claiming state that wasn't verified by running commands.

## Open process note

This is a skill, so it is built with `writing-skills` TDD: baseline (RED) →
write skill (GREEN) → close loopholes (REFACTOR).
