# Handoff and recovery

An agent session can end at any moment: context gets compacted, quota runs out, the client crashes, you switch computers. The workflow uses three layers of records so work can continue.

| Layer | File | Committed? | Purpose |
|---|---|---|---|
| Local checkpoint | `TASK_STATE.md` in the worktree root | No (git-ignored) | Fast recovery within the same worktree after compaction |
| Durable handoff | Handoff entries in the task's `execution.md` | Yes | Recovery across sessions, clients and machines |
| Global indexes | `tasks/INDEX.md`, `plan.md`, `STATUS.md` | Yes | Rebuild state from indexes, plans and actual artifacts even if the checkpoint is lost |

## TASK_STATE.md

Refresh it at every recoverable point, at handoff, and **before any manual or automatic context compaction**: current goal, completed changes, remaining work, important constraints, known failures, commands and tests already run. Remove stale status.

Why it is not committed: parallel tasks live in different worktrees, each with its own checkpoint; committing it makes them overwrite each other on merge and risks treating one session's scratch state as the authoritative record.

Both entry files (`AGENTS.md`, `CLAUDE.md`) require refreshing the checkpoint before compaction. Claude Code users may also add a PreCompact hook as a reminder.

## Handoff (*-handoff)

Invoked only explicitly by the user. The Owner will:

1. Check the diff, tests, unfinished items and running jobs.
2. Append a handoff entry to execution.md using the [handoff template](../template/workflow/templates/handoff.md): baseline, uncommitted changes, job IDs, recovery commands, open items, next step.
3. Refresh the local checkpoint (without staging it), commit by path, push and **verify** that the remote SHA equals local HEAD. Failures are stated honestly; never claim a sync that did not happen.
4. Produce a takeover instruction that can be pasted straight into the target client: `/xx-start T-XXX` or `$xx-start T-XXX`, role, scope of authorisation, recovery checks.

The successor verifies the workspace with prompt A2 and continues. Read-only reviews do not transfer ownership; `tasks/INDEX.md` is authoritative for ownership.

## Recovery (*-start)

When a new session runs `*-start T-XXX`, the agent follows the start-up procedure in [RULES.md](../template/workflow/RULES.md):

1. Establish task, role and authorisation.
2. Read spec, plan and the latest execution entry; compare with the local checkpoint if there is one.
3. `git status -sb`, `git log -1 --oneline`, `git remote -v`; check jobs and actual artifacts.
4. If records disagree with the workspace, preserve the workspace and investigate before changing anything.

After an unexpected interruption use prompt A4: it specifically looks for steps that were completed but not recorded, so nothing is run or submitted twice.

## Recovering experiment jobs

Never conclude a run has finished from the conversation alone. Before resuming, query the scheduler, logs and artifacts; if a submission's outcome is unclear, check for duplicates before retrying; a retry gets a new Run linked through `retry_of`.
