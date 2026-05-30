---
description: Write a handoff for the next agent (or resume from one with `/handoff resume`)
argument-hint: "[resume] [optional notes about focus/state]"
---

Invoke the `creating-handoffs` skill and apply it now.

Decide the path from the arguments below:
- If the arguments start with `resume` (or are empty but the user clearly means
  to continue prior work), follow the skill's **Resuming from a Handoff** path:
  read `docs/handoffs/HANDOFF.md`, run its verification commands, then
  verify-then-restate-then-wait before changing anything.
- Otherwise, follow the skill's **Writing a Handoff** path: discover the repo's
  docs, route knowledge by the three-destination model, update each active plan's
  `## Status` section, write `docs/handoffs/HANDOFF.md`, and run the cold-start
  test before declaring the handoff done.

Arguments: $ARGUMENTS
