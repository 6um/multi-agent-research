# Two-round independent research

Ask a second agent to "check whether the first one's proposal is right" and you usually get agreement plus a few wording changes. Anchoring works on models too. Two-round research makes each side form a complete judgement **before** it sees the other's conclusions.

## When to use it

- Choosing a base model or core architecture
- Exploring novelty
- Settling the main experimental design
- Judging whether a research route is feasible

Not suited to: fact checks with a clear answer, small changes, very tight deadlines (use an informed review instead, see below).

## Round one · common starting point

### 1. The Owner writes a neutral spec

The spec states only the question, constraints and acceptance criteria, without hinting at an answer. Ideas the user or Owner already has are written as "one candidate; may be supported or refuted".

### 2. Leak check

Before dispatching, check:

- Do any of the files the researchers may read already contain a candidate conclusion?
- Do the last five commit messages disclose a conclusion? (`docs: pick option B` is a leak.)
- Do branch names or file paths carry a conclusion?

If something leaked: choose an uncontaminated baseline commit, or downgrade the round to an **informed review**.

### 3. Create two worktrees from the same commit

On the dispatch commit on main:

```sh
base=$(git rev-parse HEAD)
git worktree add -b research/T-003/r1-codex  ../Proj-T003-r1-codex  "$base"
git worktree add -b research/T-003/r1-claude ../Proj-T003-r1-claude "$base"
```

Put worktrees in sibling directories outside the repository.

### 4. Dispatch lists

Write one per side with the [dispatch template](../template/workflow/templates/dispatch.md):

- Absolute worktree path, branch, **full** baseline SHA
- Research question (numbered sub-questions)
- What may and must not be read
- The single output path and minimum content
- Deadline, depth ceiling, prohibitions (downloads, paid resources, contacting people, pushing, merging)
- Report format: only path, last SHA, completion status

A complete example: [examples/tasks/T-003-sensor-fusion/r1-dispatch.md](../examples/tasks/T-003-sensor-fusion/r1-dispatch.md).

### 5. Researchers start

Each side opens a **new session** in its worktree and first checks:

```sh
git rev-parse --show-toplevel   # the assigned directory
git branch --show-current       # the assigned branch
git rev-parse HEAD              # equals the baseline SHA
git status --porcelain          # empty
```

Then it reads only what the dispatch list allows and writes its own draft and local `TASK_STATE.md`. Commit messages name only the action (`[T-003][R1] research: write independent draft`), never the conclusion.

If a researcher accidentally sees the other side's conclusions, it says so at the top of its draft, and the round becomes an informed review.

> **Isolation is procedural, not technical.** All worktrees share one Git object store; `git log --all` shows the other branch. The reading boundary is maintained by rules and discipline, which is why it goes into the dispatch list and the rules, and why researchers must self-report exposure.

## Round two · after both drafts are in

1. **Collect**: both sides report only path and status. The Owner checks each worktree's actual diff (the branch should contain nothing but the draft), commits by path, merges both into main one after the other, and confirms both are complete before either side sees the other.
2. **Compare**: the Owner writes a comparison (prompt D3) listing consensus, findings unique to each side, conflicts, shared omissions, the best-supported approach and disagreements that need a discriminating experiment.
3. **Review**: the Reviewer checks against sources for omissions, baselines, fairness, data leakage, cost, falsifiability and alternative explanations, writing a Blocking / Major / Minor REV (see [review and decisions](04-review-and-decisions.md)).
4. **Decide**: disagreements are settled with sources, code, derivations or minimal discriminating experiments (prompt D4). Where evidence is insufficient, state "what result would change the conclusion". Core trade-offs go to the user and become D records.

## Informed review: a compromise when time is short

Two fully blind drafts are expensive. When time was short, the original project used a mix: one critical sub-question was researched blind by both sides, and the rest were drafted by one side and given an **informed review** by the other (knowing the conclusions and specifically hunting for errors). Informed review still pays off: in the original project it found that a public dataset's official train/test split overlapped almost completely in space, which changed the main evaluation design.

Rule of thumb: the more months of work a decision locks in, the more it deserves a blind round.
