# T-003 · Execution log

## 2026-03-02 · Claude Code (Owner) · S01
- Checked the files researchers may read and the last five commit messages; no candidate conclusion found. Dispatch commit `a1b2c3d` (example SHA).
- `git worktree add -b research/T-003/r1-codex ../BirdSense-T003-r1-codex a1b2c3d…`, likewise for claude.
- Both sides' first checks: HEAD equals baseline, `git status --porcelain` empty.

## 2026-03-04 · Claude Code (Owner) · S02–S03
- Both sides reported path and last SHA. `git diff --stat a1b2c3d..` on each branch contains only its own draft; merged by path into main.
- The drafts recommend different approaches; wrote comparison.md. The disagreement stems from assumptions about samples per class; designed discriminating experiment X1.

## 2026-03-05 · Claude Code (Owner) · S04–S05
- Received REV-01: 1 Blocking, 2 Major, 1 Minor.
- Re-verified F01 with `scripts/site_overlap.py` (example): 38% of test samples come from recording sites also in train, matching REV-01.
- Decision list with 3 items sent to the user.

## 2026-03-06 · Claude Code (Owner) · S06
- User confirmed every item "as recommended". Wrote D-001, updated PROJECT.md and the task index. T-003 Done.
- After pushing, `git rev-parse HEAD` matches `git ls-remote origin refs/heads/main`.
