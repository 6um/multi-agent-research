# Collaboration and tasks

## Assignment

The user dispatches work manually; either client (Codex, Claude Code) can take a task. The table below is the default division of labour; adjust it based on how each performs, and record the models each client currently uses. Whoever does the work records the actual client and any known model information.

| Scenario | Lead | Review |
|---|---|---|
| Day-to-day project management, development, data, debugging | <Agent A> | As needed |
| Architecture and experiment design, result analysis | <Agent A or B> | The other |
| Literature search and independent research | <Agent B> | The other |
| Close reading, writing, academic logic review | Alternate | The other |
| Direction-setting questions, novelty exploration | Both independently | User |

Each task has exactly one Owner, who maintains the plan and formal outputs and integrates commits. When work runs in parallel, the user designates one Owner as Integrator, who maintains shared indexes and milestones serially in the main worktree; other Owners report changes to them. Parallel developers commit code on their own branches and worktrees. Researchers write only their assigned artifacts draft, Reviewers only their assigned reviews file; the task Owner reviews and merges them.

## Lifecycle

- Each independent deliverable gets a T-XXX-slug. The Owner checks the index and disk first and reserves the number. Small fixes belong to the related task. Create reviews/ and artifacts/ in the task folder as needed.
- Backlog → Planning (create spec, plan, execution) → Ready (acceptance, dependencies, required authorisation clear) → In Progress → Review → Done. A failed review returns to In Progress. A blocked task moves to Blocked with an unblock condition, then back to Planning or In Progress. Cancelled keeps the reason and outputs.
- tasks/INDEX.md is the only register of task status and Owner. plan.md tracks step checkboxes, acceptance and revisions. execution.md appends actual commands, output, failures, deviations and durable handoff entries. STATUS.md records only phases and milestones. Major revisions keep the old rationale, date and confirmation record.
- Done requires verifying the spec item by item, recording deliverable paths, resolving review findings, clearing Blockings, updating the index, updating STATUS.md when the phase changes, and committing. If syncing fails, list it as a separate to-do and retry; never claim the remote is up to date.

## Two-round research

Use for questions that strongly shape the research direction: choice of base model, core architecture, novelty, main experimental design, route feasibility.

### Round one · common starting point

Using the [dispatch template](templates/dispatch.md), the Owner commits a neutral spec, a shared input list and acceptance criteria, with a commit message that only names the action. First check whether the baseline files or the last five commit messages already disclose a candidate conclusion. If they do, choose an uncontaminated baseline or mark the round as an informed review. Run the following on the dispatch commit on main, replacing task number and round, using sibling directories outside the repository.

```sh
base=$(git rev-parse HEAD)
git worktree add -b research/T-003/r1-codex ../__PROJECT__-T003-r1-codex "$base"
git worktree add -b research/T-003/r1-claude ../__PROJECT__-T003-r1-claude "$base"
```

Send each side the absolute directory, branch, full baseline SHA, the spec and source files it may read, and its unique artifacts filename. Each side opens a new session in its directory and first checks `git rev-parse --show-toplevel`, `git branch --show-current`, `git rev-parse HEAD` and `git status --porcelain`. The first HEAD must equal the baseline and the worktree must be clean. On resume, check only your own changes and local checkpoint.

In round one, read only the dispatch list and rules; skip other branches, shared history, other worktrees, private memory and unassigned material. Each side produces hypotheses, evidence, counter-examples, proposals and discriminating experiments, and writes only its own draft and local checkpoint. If you have seen the other side's conclusions, say so immediately and downgrade to an informed review. Worktrees share one Git object store, so access isolation cannot be enforced; isolation depends on procedure and discipline.

### Round two · after both drafts are in

1. Both sides report only the draft path and completion status. Once both are in, the Owner checks each worktree's diff, commits by path, merges them into main one after the other, and confirms both drafts are complete before either side sees the other. Extra changes on a branch are reviewed separately.
2. The Reviewer checks against sources and actual results for omissions, baselines, fairness, data leakage, cost, falsifiability and alternative explanations, recording findings as Blocking / Major / Minor in reviews/REV-NN-agent-topic.md. Blocking prevents acceptance, Major affects credibility, Minor is a local improvement.
3. The Owner records, per finding, accept, reject or defer with reasons and re-verification results. Disagreements are settled with source material, code or experiments. Core trade-offs are confirmed by the user. Model consensus does not replace evidence.

## Handoff

Freeze writes following the [handoff procedure](skills/__PREFIX__-handoff.md), stating owner, baseline, jobs, to-dos and permissions. Once the user names a successor, the new Owner verifies the workspace and updates ownership. Read-only review does not transfer ownership.
