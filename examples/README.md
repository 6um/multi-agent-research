# Example: a route decision in BirdSense

> This directory is a **fictional** example project. The topic, papers, dataset, numbers and URLs are invented to demonstrate file formats and the process. Do not cite them.

**BirdSense** is an imaginary master's project: does adding synchronised audio recordings to camera-trap images improve bird species classification? The skill prefix is `bs`.

This example shows task T-003, "how to fuse images and audio", from dispatch to decision. It corresponds to [mode 3: dual independent research](../guide/02-collaboration-modes.md#mode-3-dual-independent-research).

## Timeline

| Date | Who | What | Files |
|---|---|---|---|
| 03-02 | User | `/bs-plan T-003`, asking for independent research by both sides | — |
| 03-02 | Claude Code (Owner) | Neutral spec and plan, baseline leak check, two worktrees, dispatch lists | [spec](tasks/T-003-sensor-fusion/spec.md), [plan](tasks/T-003-sensor-fusion/plan.md), [dispatch](tasks/T-003-sensor-fusion/r1-dispatch.md) |
| 03-02 → 03-04 | New Codex and Claude Code sessions | Each researches in its own worktree and submits, unseen by the other | [r1-codex](tasks/T-003-sensor-fusion/artifacts/r1-codex.md), [r1-claude](tasks/T-003-sensor-fusion/artifacts/r1-claude.md) |
| 03-04 | Owner | Checks both branches' diffs, merges, writes the comparison | [comparison](tasks/T-003-sensor-fusion/artifacts/comparison.md) |
| 03-05 | Codex (Reviewer) | Informed review, finds 1 Blocking | [REV-01](tasks/T-003-sensor-fusion/reviews/REV-01-codex-evidence.md) |
| 03-05 | Owner | Handles each finding, re-verifies the Blocking, proposes a decision list | "Owner disposition" lines in REV-01 |
| 03-06 | User | Confirms item by item | [D-001](docs/decisions/D-001-fusion-strategy.md) |
| 03-06 | Owner | Updates PROJECT.md and the index; task Done | [execution log](tasks/T-003-sensor-fusion/execution.md), [task index](tasks/INDEX.md) |

## Things to notice

1. **The dispatch's "must not read" list** is specific, including other branches, private memory, and what to do if exposed.
2. **The two drafts recommend different approaches**: Codex late fusion, Claude mid-level cross-attention. The comparison does not vote; it finds the root of the disagreement (different assumptions about data volume) and designs a discriminating experiment.
3. **The Blocking came from the data, not the method**: the Reviewer found that samples from the same recording site appear in both train and test. Both drafts missed it — two-round research does not replace review.
4. **The decision record** states its re-evaluation triggers.
5. **Commit messages** name only actions throughout, e.g. `[T-003][R1] research: write independent draft`.
