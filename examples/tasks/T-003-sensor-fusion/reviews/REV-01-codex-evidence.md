# REV-01 · T-003 · Informed review of route evidence and control design

2026-03-05 · Codex Reviewer · Owner Claude Code · reviewed main@f00dbabe (example) · read both drafts and the comparison. Checked dataset metadata and both drafts' citations; no training was run.

## F01 · Blocking · The same recording site appears in both train and test

- **Location and evidence**  Comparison, "shared omission"; the dataset's default random split. Counting by `site_id` in the metadata, 38% of test samples come from sites that also appear in train. Background sound and lighting at one site are highly similar, so a model may memorise sites rather than species; audio is especially sensitive to this.
- **Fix and re-verification**  Split grouped by `site_id`; acceptance requires zero sites shared across splits. Keep the random split only as a compatibility result for comparison with published numbers.
- Owner disposition: **accepted, independently re-verified** (03-05). An independent count gives the same 38%. The split is a user decision and is item 0 of the decision list. **User decision (03-06)**: adopt the site-based split, see [D-001](../../../docs/decisions/D-001-fusion-strategy.md).

## F02 · Major · Zero-initialised gate and weights give zero gradients

- **Location and evidence**  r1-claude option C. If the new term is g·(Wx) and both g and W start at zero, both gradients are zero; the new layer never learns and produces a spurious negative result.
- **Fix and re-verification**  Zero-initialise only the gate g and initialise W randomly; in the first step check that at least one new parameter has a non-zero gradient.
- Owner disposition: **accepted**. The derivation holds; option C rewritten and a smoke-test check added.

## F03 · Major · Audio shuffling changes the audio distribution

- **Location and evidence**  Comparison, "consensus". Shuffling across classes creates impossible image–audio combinations, and a model may learn to detect "mismatch".
- **Fix and re-verification**  Within-class shuffling (swap audio between samples of the same species) as the main control; cross-class shuffling as a supplement.
- Owner disposition: **partly accepted**. Main control changed to within-class shuffling; cross-class shuffling kept as exploration, excluded from main conclusions.

## F04 · Minor · Draft citations lack access dates

- Owner disposition: **accepted**, added.

## Conclusion
Acceptable once F01 is resolved. F02 and F03 are carried into the experiment protocol. Needs the user's decision: the main split.
