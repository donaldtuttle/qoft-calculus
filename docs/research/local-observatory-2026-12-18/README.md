# Local Observatory · Does trajectory history improve a forecast?

**18 December 2026 · Experimental research**

The Local Observatory uses a Python v5.1 simulation and a locally served GPT-OSS 20B model. The model receives telemetry and forecasts the next ten ticks. This study changes no operator definition, canonical engine, kernel, or runtime contract. It is separate from the historical Llama experiments.

| Study | Status | Decision |
|---|---|---|
| L3-VAL-01 | Completed · engineering pass | Both prompt variants scored below both frozen rules on the primary comparison. Retain this negative result. |
| L3-VAL-02 | Frozen · local model run pending | Compare a single frame, five frames, a numerical predictor and explicit scoring instructions on four new seeds. |

## L3-VAL-01 results

The original GPT-OSS seed 0 smoke test retained two malformed replies and used a short final window. The subsequent four-seed run used schema-constrained output, 501 engine ticks and 49 complete forecast windows per seed. The model saw the same five-frame history under two v3.1 prompts. A used operator vocabulary and B used behavioral vocabulary. The order alternated. All 13 controls passed and all 392 scored responses were valid. The original smoke record stays separate.

Both comparison rules predict a collapse event and the collapsing regime when current ρ ≥ 0.82. Below that threshold they predict no event and a fixed regime. Each cell below is a count of correct four-class forecasts.

| Seed | Windows | Operator prompt | Behavioral prompt | Converging fallback | Drifting fallback |
|---|---:|---:|---:|---:|---:|
| 0 · development | 49 | 24 | 23 | 30 | 29 |
| 1 | 49 | 13 | 16 | 25 | 15 |
| 14 | 49 | 30 | 23 | 36 | 34 |
| 22 | 49 | 26 | 18 | 35 | 30 |
| Validation total | 147 | 69 | 57 | 96 | 79 |
| Equal-seed accuracy | | 46.9% | 38.8% | 65.3% | 53.7% |

Seed 0 informed baseline selection and was excluded from the primary mean. The [aggregate counts](L3-VAL-01-counts.csv) support recomputation. Divide each correct count by its row’s window count, then average across seeds 1, 14 and 22.

On the 97 validation windows outside the collapsing regime, the two prompts scored 22 and 27 correct. The converging and drifting fallbacks scored 48 and 31. Each prompt recognized one of the 18 oscillating windows. Both prompts agreed on 97 of 147 regime labels, with only 43 correct agreements. Agreement on collapsing was right 29 of 30 times, while agreement on drifting was right 8 of 45 times.

The operator prompt matched the binary threshold on all 147 forecasts. The rule and that prompt both scored 145/147. The sampled binary target switched just twice within the three seeds. These paired forecasts share simulation histories. The study does not establish generalization, a causal effect of terminology, or a lack of predictive information in the telemetry.

## L3-VAL-02 protocol

The [frozen protocol](L3-VAL-02-protocol.json) defines the four conditions below. Letters refer to this experiment only. The previous two fallback rules remain separately named reference scores.

| Condition | Inputs and predictor | Comparison |
|---|---|---|
| A | GPT-OSS with the current frame only | Reference for the history test |
| B | Same instructions as A, with observations at t−8, t−6, t−4, t−2 and t plus endpoint changes | B minus A measures the effect of adding history and changes together |
| C | Deterministic trend forecast from the same rounded five observations | Numeric reference for B and D |
| D | GPT-OSS with B’s observations and ordered definitions of the future scoring rules | D minus B includes a change in instruction length |

The seeds are **40572842, 303446135, 1098528884 and 1179890346**. They were derived from the L3-VAL-01 archive digest before inspecting any new trajectories. No substitution by outcome is allowed. The protocol records the derivation and source hashes.

The primary estimate is the accuracy of B minus A among windows whose reference regime is not collapsing. Compute the paired difference within each seed and take the unweighted mean across all four seeds. A positive value favors adding history under this prompt. An empty eligible seed or an invalid response withholds the primary result. Report full-window performance, oscillation support and recall, agreement and confidence separately.

Each seed uses 501 ticks and 49 forecast origins. The binary label asks whether any event occurs during t+1 through t+10. The regime classifier first checks for at least three events, then tests variability and direction, then trend, then convergence. Only observations through t enter a forecast. The new study rotates the six possible orders of the three model conditions. It schedules 14 unscored checks, 588 model forecasts and 196 numerical forecasts.

## Evidence boundary

Offline replay reproduced the L3-VAL-01 targets and scores. The new launcher was tested with simulated model replies. Those checks do not supply L3-VAL-02 model results. The local experiment package retains the implementation, exact prompts and raw evidence. The [checksums](SHA256SUMS) cover this checkpoint. Preserve this frozen design when reporting later results in a separate record.

This checkpoint documents an external Python experiment. It does not evaluate the TypeScript realization in this repository. The aggregate release excludes raw model replies and local execution files.
