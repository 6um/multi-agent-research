# T-XXX · R1 independent research dispatch

Dispatched YYYY-MM-DD by the Owner (client and model). This is round one of independent research for T-XXX; the researcher is <client>. Follow the [collaboration rules](../collaboration.md#two-round-research). After copying to tasks/T-XXX-slug/r1-dispatch.md, adjust the link to ../../workflow/collaboration.md#two-round-research.

## Workspace

- Worktree: <absolute path>
- Branch: research/T-XXX/r1-<client>
- Common baseline: <full SHA>
- First checks: `git rev-parse --show-toplevel`, `git branch --show-current`, `git rev-parse HEAD` (must equal the baseline), `git status --porcelain` (must be empty)

## Research question

<State the question neutrally and number the sub-questions to answer. Any idea the user or Owner already has is one candidate, not the expected answer; it may be supported or refuted.>

## May read

- Rules: `workflow/RULES.md`, `workflow/collaboration.md`, `workflow/research.md`, `workflow/git.md`, this client's entry file
- Goals and requirements: `PROJECT.md` and <requirements document>
- Sources: <paths of source material>
- This dispatch list
- Public web material (papers, code repositories, model cards), read online only

## Must not read

- Anything outside this worktree: the main worktree, other worktrees, other branches (`git log --all`, `git show <other branch>`, …), remote branches
- Task files under `tasks/` other than this file and `tasks/INDEX.md`
- The client's private memory or other session transcripts
- If you accidentally see someone else's T-XXX conclusions, say so at the top of your draft; this round becomes an informed review

## Deliverable

- Single output: `tasks/T-XXX-slug/artifacts/r1-<client>.md`
- At minimum: testable hypotheses, evidence (with URL, version, access date), counter-examples and negative results, 2–3 candidate approaches with costs and risks, discriminating experiments, decisions the user must make, follow-ups beyond this round's depth
- Label evidence per `workflow/research.md`: distinguish what the source reports, inference and to-be-verified; never invent citations or numbers
- Write only this draft and `TASK_STATE.md` in the worktree root (git-ignored). Do not change indexes, requirements, the bibliography or other shared files; put new BibTeX entries in a code block at the end of the draft

## Constraints

- Depth ceiling: <e.g. enough to support the proposal draft due on some date>; submit by <deadline>
- No downloads, no paid resources, no contacting anyone
- Commit only on the assigned branch, with messages that name only the action, e.g. `[T-XXX][R1] research: write independent draft`, never the conclusion. Do not push or merge
- On completion, report only the draft path, the SHA of the last commit and completion status
