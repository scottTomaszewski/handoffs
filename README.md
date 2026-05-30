# creating-handoffs

A Claude Code skill (plus a `/handoff` slash command) for handing off
in-progress work between agent sessions. When you stop mid-task — going to bed,
running low on context, switching agents — only what's written to disk survives.
This skill makes sure the *right* things get written, in the *right* places, so a
fresh agent can pick up safely.

## What it does

It treats a handoff as two jobs and routes every piece of knowledge by how long
it lives:

| Knowledge | Where it goes |
|-----------|---------------|
| **Durable** (architecture decisions, conventions, "the build needs a reload") | Living docs: `CLAUDE.md` / `ARCHITECTURE.md` / `ROADMAP.md` |
| **Plan-scoped** (phase/task progress, what's half-done, dead ends tried) | A `## Status / Handoff` section inside that plan/spec doc |
| **Cross-cutting session state + "you are here" router** | One canonical living file: `docs/handoffs/HANDOFF.md` |

Key ideas:

- **One canonical handoff file**, overwritten each time — git is the dated
  archive. No "which handoff is latest?" guessing.
- **Write-side cold-start test**: before declaring a handoff done, a subagent
  reads *only* the handoff and tries to restate the next action — exposing your
  blind spots.
- **Resume-side verify-then-restate-then-wait gate**: the next agent runs the
  handoff's verification commands, diffs reality against the claimed state, and
  waits for a go-ahead before changing anything.

See `SKILL.md` for the full skill and `DESIGN.md` for the rationale.

## Contents

| File | Role | Installs to |
|------|------|-------------|
| `SKILL.md` | The skill | `~/.claude/skills/creating-handoffs/SKILL.md` |
| `COMMAND.md` | The `/handoff` slash command | `~/.claude/commands/handoff.md` |
| `DESIGN.md` | Design rationale (not installed) | — |
| `install.sh` | Symlinks the two files into `~/.claude` | — |

## Install

Clone the repo wherever you like, then symlink the skill and command into
`~/.claude`. Symlinks mean a `git pull` updates your installed copy instantly.

### Quick way (recommended)

```bash
git clone <repo-url> creating-handoffs
cd creating-handoffs
./install.sh
```

`install.sh` is idempotent, creates the needed directories, backs up any
existing non-symlink files, and links from this clone — so it works no matter
where you cloned it.

### Manual way

```bash
REPO="$(pwd)"   # run from inside the clone

# Skill
mkdir -p ~/.claude/skills/creating-handoffs
ln -sfn "$REPO/SKILL.md" ~/.claude/skills/creating-handoffs/SKILL.md

# Command (note the rename: COMMAND.md -> handoff.md)
mkdir -p ~/.claude/commands
ln -sfn "$REPO/COMMAND.md" ~/.claude/commands/handoff.md
```

Start a new Claude Code session afterward so the skill and command are picked up.

## Usage

- `/handoff` — write a handoff (discover docs, route by the table above, update
  plan `## Status` sections, write `docs/handoffs/HANDOFF.md`, run the cold-start
  test).
- `/handoff resume` — read the handoff, run its verification commands, then
  restate state and wait for a go-ahead before acting.
- `/handoff <notes>` — steer focus, e.g. `/handoff focus is the auth refactor,
  leave the migration paused`.

The skill also triggers automatically on phrases like "hand off," "wrap up for
the night," "running low on context," or "pick up where we left off."

## Updating

```bash
cd creating-handoffs && git pull
```

Symlinks point at the clone, so the new version is live in your next session —
no reinstall needed.

## Uninstall

```bash
rm ~/.claude/commands/handoff.md
rm -r ~/.claude/skills/creating-handoffs
```

## Team distribution (alternative)

For sharing across a team, this can instead be packaged as a **Claude Code
plugin** served from a marketplace, so teammates run `/plugin install` rather
than cloning and symlinking. The clone + symlink flow above is simplest for
individual use; ask if you want the plugin packaging added.
