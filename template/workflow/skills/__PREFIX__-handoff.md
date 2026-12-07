# __PREFIX__-handoff

1. Check this session's diff, tests, unfinished items and jobs per workflow/collaboration.md and workflow/git.md. In a rehearsal, return a draft in the conversation only. A non-Owner reports only on its assigned scope.
2. The Owner appends a handoff entry to execution.md per workflow/templates/handoff.md, with baseline, uncommitted changes, jobs, recovery commands, open items and next step. Check index ownership and plan steps; update source files only where that information changed. Refresh this worktree's TASK_STATE.md and never stage it.
3. Commit by path and verify the remote sync; attach the final SHA, branch, sync result, risks and a clear next step to the handoff message. Mark failures honestly. Stop concurrent writes.
4. Produce one copy-paste instruction for the target client containing $__PREFIX__-start or /__PREFIX__-start, the task ID, role, authorisation and recovery checks.
