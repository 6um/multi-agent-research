# D-001 · Fusion route and evaluation split

Accepted · 2026-03-06 · related [T-003](../../tasks/T-003-sensor-fusion/plan.md), T-004

## Question, options and trade-offs

Evidence: the [comparison of drafts](../../tasks/T-003-sensor-fusion/artifacts/comparison.md) and [REV-01](../../tasks/T-003-sensor-fusion/reviews/REV-01-codex-evidence.md).

| Item | Options | Trade-off |
|---|---|---|
| 0 Evaluation split | Random / **grouped by recording site** | In the random split, 38% of test samples come from sites seen in train (F01); memorising sites cannot be told apart from recognising species |
| 1 Main approach | **A late fusion** / C cross-attention / B fourth channel | A is cheapest and mandatory; C depends on sample counts (X1); B's spatial alignment is physically meaningless |
| 2 Controls | **Within-class audio shuffle + equal-parameter blank audio** / only one | They rule out "changed audio distribution" and "extra capacity" respectively |
| 3 Freezing | Frozen / unfrozen / **one run each** | Avoids mistaking a freezing difference for a modality effect |

## Decision and confirmation

On 2026-03-06, in a Claude Code session, the user replied "as recommended" to each item:

- Main split grouped by `site_id`, about 80/10/10, zero sites shared across splits; the random split only as a compatibility result.
- Main line A; if X1 shows C is significantly better, C becomes the main line with a new D record.
- Controls and freezing as in the bold items above.

Impact: T-004 implements the split; the route in PROJECT.md has been updated.

## Re-evaluation

- Revisit item 1 once X1 results are in.
- If the advisor provides independent test sites outside the recorded ones, revisit the proportions in item 0.
- If more than 30% of samples lack audio, a separate decision on missing-audio handling is needed.
