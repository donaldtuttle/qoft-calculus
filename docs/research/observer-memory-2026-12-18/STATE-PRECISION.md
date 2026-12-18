# Can fewer confidence bits make room for useful history?

**Proposal · 18 December 2026 · No new allocation has been tested**

[Checkpoint overview](README.md) · [Study findings](FINDINGS.md) · [Reproduction guide](REPRODUCING.md) · [Related work](CREDITS.md)

A stored direction in this simulation occupies twelve 64-bit numbers, or 96 bytes. A unit vector has a useful constraint. Given eleven components and the sign of the missing one, we can recover its magnitude by taking the square root of one minus the sum of the other squared components. The implementation chooses the largest absolute component for numerical stability.

The code preserves the sign and replaces that component’s magnitude with a value between 2 and 3. The marker is easy to locate because all ordinary unit-vector components have magnitude at most 1. Its fractional part holds 51 mutable bits. Initial reconstruction can involve floating-point rounding. The tests check stability of the decoded direction after packing.

## Evidence already available

The single-confidence model in study 5 used the 51 bits for one changing number. A prespecified diagnostic rounded the confidence to an integer code from 1 through 254, divided by 255, at initialization and after each update. This simulates 8-bit state precision. The rest of the calculation retained its usual precision.

The following counts come from a retrospective comparison of the original and quantized decision signs on the same records. A correction or new error is relative to the original 51-bit decision.

| Environment | Changed signs | Corrections | New errors | Net correct | Change in accuracy, points | Increase in mean squared error |
|---|---:|---:|---:|---:|---:|---:|
| Blocks | 955 | 426 | 529 | −103 | −0.005029 | 0.0003053 |
| Drift | 1,028 | 513 | 515 | −2 | −0.000098 | 0.0001094 |
| Restless | 1,043 | 529 | 514 | +15 | +0.000732 | 0.0000501 |
| **All three** | **3,026** | **1,468** | **1,558** | **−90** | **−0.001465** | **Higher in every suite** |

There were 6,400 histories per suite and 320 decisions per history. The signs agreed on 6,140,974 of 6,144,000 decisions, or **99.951%**. The two models can agree on incorrect answers. Actual sign accuracy was about 85.5–85.7%. A small change in sign accuracy can coexist with worse numerical forecasts. The analysis set no equivalence margin.

## Which bits are available?

| Existing design | Mutable state allocation | Total |
|---|---|---:|
| Learned single confidence | One value, 51 bits | 51 |
| Joint confidence and reliability | Two values, 26 + 25 bits | 51 |
| Retained boundary | Two current-context coordinates and one previous-context trace, 17 + 17 + 17 bits | 51 |

The difference of **43 bits** is a candidate allocation only if we start with the single-confidence model and can deploy its confidence in 8 bits. The later boundary model already uses all 51 bits. None of the models demonstrated a reduction in total deployed bytes. A smaller number of representable states by itself frees no physical storage.

## Proposed comparison

1. **Start with the original scalar.** Keep its 96-byte slot and 2,504-byte static parameter ceiling. Retain the same external references, input stream, passive observations and training budget. Record actual serialized sizes, decoded direction error and update cost.
2. **Separate rounding from additional history.** Compare the original 51-bit state with a genuinely packed 8-bit state whose remaining bits are unused. Then test the same 8-bit state with a retained context or uncertainty value encoded inside the remaining 43 bits. Include the existing 26 + 25 and 17 + 17 + 17 allocations and retune exponential-decay controls on the same development histories.
3. **Preserve ambiguity.** Use held-out geometries and paired histories with identical present evidence, short and long interruptions, and cases where the old context returns or remains irrelevant. Before testing, freeze update rules, candidate splits, margins and the comparison family. Keep new readings hidden until after every forecast.
4. **Require a useful trade.** Measure missed returns, false reactivations, first-choice balanced accuracy, later adaptation, forecast error, predictive log loss and neutral agreement. Compare paired history-level differences. Set a practical noninferiority margin for accuracy and error on development data. Require improved long-gap recovery versus both the unused-bit control and competitive decay without exceeding the agreed false-recall or forecast-error limits.
5. **Reject unsupported conclusions.** If rounding alone explains the gain, the extra field adds no demonstrated value. If statistical precision is insufficient, report the comparison as inconclusive. The protected-reference test remains a separate structural check.

### How to verify the original numbers

Use the Learned Confidence **Records** archive. The archived `summary.csv` contains the `learned` and `eight_bit` rows. The 8-bit ablation is in `score_one.py`, with the update in `one_state.py` and weights in `one.npz`. The saved interval estimates are under `ablation_gaps` in `one-results.json`.

To reconstruct the sign-change counts, use `records/blocks.npz`, `records/drift.npz` and `records/restless.npz`. Initialize with the first saved learned weight, round and clip as above, and predict `off + weight × (on − off)` before each reading. Reapply the same update using that quantized state, the residual, the difference between endpoints and the load. Compare the sign test `forecast > 0` for the two policies against `truth > 0`. Count the disagreements, the newly correct cases and the newly incorrect cases separately. Summing rounded accuracy rates cannot recover those counts.
