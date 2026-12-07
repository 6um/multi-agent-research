# T-003 · R1 · Codex independent draft (excerpt)

Baseline a1b2c3d… · 2026-03-03 · not exposed to the other draft. All papers and numbers below are fictional examples.

## Hypothesis
H1: audio helps most for species pairs that look alike but sound different; the overall accuracy gain may be small.

## Candidates
| Option | How | Cost | Risk |
|---|---|---|---|
| A Late fusion | Classify image and audio separately, weighted average of logits | Lowest; both pretrained models untouched | Cannot learn cross-modal interactions |
| B Spectrogram as 4th channel | Resize the spectrogram to image size and concatenate | Low | Spatial alignment is physically meaningless and breaks the pretrained first layer (main argument against the user's idea) |
| C Mid-level cross-attention | Image tokens attend to audio tokens | High; needs many paired samples | Overfits on small data |

**Recommend A** as the mandatory baseline; C as an extension if there is enough data.

## Discriminating experiment
Report gains per species pair; add an "audio shuffle" control (break the sample–audio pairing): only if the gain disappears can it be attributed to audio.

## For the user to decide
The share of samples with missing audio is unknown and must be counted first.
