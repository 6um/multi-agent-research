# T-003 · Comparison of the two drafts

2026-03-04 · Owner Claude Code · written after both drafts were merged into main.

## Consensus
- Late fusion (A) is the cheapest and should be the mandatory baseline.
- A control ruling out "extra parameters / extra training" is required: Codex proposes audio shuffling, Claude a blank-audio control with equal parameters. They complement each other; adopt both.

## Unique to each
- Codex: explicitly refutes "spectrogram as a fourth channel" (spatial alignment is physically meaningless).
- Claude: zero-initialised cross-attention so both arms start identical; stratified analysis of occluded samples.

## Conflict
Recommend A or C? The root is a different assumption about **paired samples per class**: Codex assumes few, Claude assumes enough to train a cross-attention layer. This is a measurable fact, not something to vote on.

## Shared omission
Neither draft checks the data split itself (left to the review).

## Discriminating experiment X1
First count paired samples per class; on the 5 smallest classes, run A and C with 3 seeds each at small scale. If C is not significantly better than A, A is the main line.

## For the user to decide
1. Main approach (recommended: A as main line, C as an extension depending on X1)
2. Controls (recommended: both audio shuffling and equal-parameter blank audio)
3. Whether to unfreeze the last encoder layers (recommended: test frozen and unfrozen once each)
