# T-003 · R1 independent research dispatch (Codex)

Dispatched 2026-03-02 by the Owner (Claude Code). This is round one of independent research for T-003; the researcher is Codex. The list sent to Claude Code differs only in worktree, branch and output file.

## Workspace

- Worktree: /home/user/Projects/BirdSense-T003-r1-codex
- Branch: research/T-003/r1-codex
- Common baseline: a1b2c3d4e5f60718293a4b5c6d7e8f9012345678 (example)
- First checks: `git rev-parse HEAD` equals the baseline, `git status --porcelain` is empty

## Research question

How should synchronised audio be fed into an image classifier so that "image only vs image + audio" tests the project hypothesis?

1. Which fusion approaches are feasible (early, mid-level, late, …)? What do they imply for pretrained weights, memory and implementation effort? Are there open-source precedents?
2. How should samples with missing or noise-drowned audio be handled?
3. How should controls be designed so that a gain can be attributed to the audio itself rather than to extra parameters or extra training?
4. In a meeting the user mentioned "using the spectrogram as a fourth image channel". That is one candidate; it may be supported or refuted.

## May read

- Rules: workflow/RULES.md, collaboration.md, research.md, git.md, AGENTS.md
- Goals and requirements: PROJECT.md, docs/requirements.md
- Sources: meeting notes and emails under docs/; the two PDFs under literature/ plus INDEX.md and references.bib
- This dispatch list
- Public web material, read online only

## Must not read

- Anything outside this worktree: the main worktree, other worktrees, other branches (`git log --all`, …), remote branches
- Task files under tasks/ other than this file and tasks/INDEX.md
- The client's private memory or other session transcripts
- If you accidentally see someone else's T-003 conclusions, say so at the top of your draft; this round becomes an informed review

## Deliverable

- Single output: tasks/T-003-sensor-fusion/artifacts/r1-codex.md
- At minimum: testable hypotheses, evidence (URL, version, access date), counter-examples, 2–3 candidates with costs and risks, discriminating experiments, decisions for the user
- Distinguish what the source reports, inference and to-be-verified; never invent citations or numbers
- Write only this draft and the local TASK_STATE.md; put new BibTeX entries at the end of the draft

## Constraints

- Submit by 2026-03-04 12:00; depth only as far as needed for the 03-10 proposal draft
- No downloads, no paid resources, no contacting anyone
- Commit only on this branch, messages naming only the action, e.g. `[T-003][R1] research: write independent draft`. Do not push or merge
- On completion, report only the draft path, last SHA and completion status
