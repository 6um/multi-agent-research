# Lessons learned

These come from pitfalls hit while running the original project and from findings in the two agents' reviews of each other. They are already built into the rules and templates.

## On independence

- **Worktrees provide no access isolation.** All worktrees share an object store; `git log --all` shows everything. Isolation relies only on the "must not read" list in the dispatch and the researcher's self-reporting.
- **Conclusions leak from unexpected places.** Commit messages, branch names, file names, STATUS.md and execution logs can all carry a candidate conclusion. Check the baseline and the last five commit messages before dispatching; during independent research, commit messages name only the action.
- **Private memory is both a leak channel and a source of errors.** A client's memory feature can carry another session's conclusions or outdated facts. The rules treat private memory only as a lead; facts must have a source in the repository.
- **Informed review is valuable too.** When blind drafts are too expensive, having the other side review with full knowledge, specifically hunting for errors, still finds critical problems.

## On evidence

- **Ask reviewers for a way to recompute, not just a verdict.** The most valuable findings came with a re-runnable script or derivation, and the Owner verified them independently before accepting.
- **Check official splits of public datasets for leakage.** In the original project, a public dataset's official train/test split overlapped almost completely in space, although the project page claimed a geographic split. Check for overlap from spatial or temporal proximity as part of the protocol.
- **Misreading tables in the source is a real risk.** An agent once attributed a number from a paper's table to the wrong configuration; it was later retracted. Record page and table number for important numbers and check them against the original during review.
- **Recompute metrics from raw predictions.** Summary numbers are only a cache; reviewers should recompute from raw outputs.

## On process

- **Make consequential operations explicit-only.** Early on, the handoff skill could be triggered by the model on its own, so a casual "let's stop here" could lead to commits and pushes. Now handoff and experiment can only be invoked explicitly by the user.
- **Do not commit TASK_STATE.md.** It was committed at first and later moved to a per-worktree local file: parallel worktrees each have their own state, merging them overwrites each other, and one session's scratch state is easily mistaken for the authoritative record. Cross-device handoffs go into execution.md.
- **Test with a clean clone.** In a fresh clone without a local checkpoint, can you recover the current state from README, indexes, plans and execution logs alone? That is the best test of whether the records are sufficient.
- **Verify the remote SHA after pushing.** Do not trust the literal "push succeeded" output; compare local HEAD with the remote branch SHA, and check the remote URL and visibility before pushing.
- **One Owner per task; shared indexes are maintained serially by one Integrator.** Several Owners editing tasks/INDEX.md and STATUS.md at the same time is the main source of conflicts.
- **Keep ID schemes distinct.** Review IDs (REV-NN) and run IDs (RNNN) were once mixed up and were later separated.
- **Plans need a depth ceiling.** Research tasks expand without limit. State in the spec "depth only as far as needed for deliverable X on date Y", and list anything beyond that as follow-ups.
- **A decision list beats discussing items one at a time.** Number every open question on the route with a recommendation each; the user confirms item by item in one pass, and the Owner turns them into D records in one go.
