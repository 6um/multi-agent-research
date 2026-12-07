# T-003 · R1 · Claude Code independent draft (excerpt)

Baseline a1b2c3d… · 2026-03-03 · not exposed to the other draft. All papers and numbers below are fictional examples.

## Hypothesis
H1: mid-level fusion can exploit complementary "partly occluded but audible" information; the gain should come mainly from occluded samples.

## Candidates
| Option | How | Cost | Risk |
|---|---|---|---|
| A Late fusion | Classify separately, then weight | Low | Uses only two independent confidences |
| C Mid-level cross-attention | Zero-initialised cross-attention layers in the later image encoder | Medium; zero init makes the starting point equal to the image-only model | Must verify gradients reach the new layers under zero init |
| D Audio as a text prompt | An audio model proposes candidate species names, fed as a prompt | Low | Depends on the audio model's label set |

**Recommend C**: zero init makes "image vs image + audio" strictly comparable at initialisation.

## Discriminating experiment
Report occluded and non-occluded samples separately; add a "blank audio" control with the same parameter count to rule out extra capacity.

## For the user to decide
Whether to unfreeze the last layers of the image encoder.
