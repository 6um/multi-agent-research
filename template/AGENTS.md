# __PROJECT__ · Codex

At the start of every session, read the [shared rules](workflow/RULES.md) and follow the start-up procedure and topic rules for your role.
Project skills live in `.agents/skills/`. Use `$__PREFIX__-start T-000` to pick up work; if skills are unavailable, read the matching `workflow/skills/__PREFIX__-*.md` directly.

## Context compaction checkpoint

Before any manual or automatic context compaction, create or update `TASK_STATE.md` in the current workspace root with:

- current goal
- completed changes
- remaining work
- important constraints
- known failures
- commands/tests already run

Keep the file concise, current, and sufficient for continuing the task after compaction. Preserve useful existing information while replacing stale status.
