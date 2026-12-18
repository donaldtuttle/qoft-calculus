# When should a stored experience influence a decision?

**18 December 2026 · Numerical studies 1–8 · Experimental**

[Checkpoint overview](README.md) · [Reproduce the studies](REPRODUCING.md) · [State precision](STATE-PRECISION.md) · [Attribution](CREDITS.md)

Keeping information and acting on it are separate abilities. In the final experiment, a trace of the preceding context helped when two histories ended with identical observations. After the longest interruption, the observer used the returning memory strongly enough to pass the activation threshold only **1.07–2.15%** of the time. A calibrated exponential average was usually more effective.

## How to read these results

The simulations use a single stored 12-dimensional direction and two common active references. On each prediction task, the observer forecasts a sensor reading before it sees that reading. The sign of the forecast determines a binary decision. A memory weight controls how much the stored direction contributes. A low weight suppresses its influence without removing the direction.

The synthetic worlds supply passive evidence. The user specified research questions and storage constraints. The designs supply the possible states, sensor models, comparators and evaluation rules. Later studies learn from subsequent readings or the chronological order of snapshots. A separate duration diagnostic uses labeled lengths. No human memory, subjective time or consciousness was measured.

| Term | Measurement | Limit |
|---|---|---|
| Sign accuracy | Share of forecasts whose sign matches the observed reading | A correct sign can coexist with a poor numerical forecast. |
| Mean squared error | Average squared difference between forecast and reading | Lower is better. Changes depend on the sensor scale. |
| Continuity | Return to a protected direction and, where tested, agreement with memory disabled on neutral steps | Neither check requires recognizing a unique individual. |
| Duration ranking | Share of pairs for which the longer sequence scores higher, with half credit for ties | Fixed-rate exposure gives no information about unobserved idle time. |
| Reactivation in study 8 | Weight above 0.5 on a true return, half credit for ties | Smaller weights still influence predictions. |
| Balanced accuracy in study 8 | Mean of the true return rate and the correct suppression rate | A model that always suppresses scores 50%. |

Numbers separated by a slash follow the test order named in each section. Percentage-point differences are absolute. Multiple readings, gaps and branches can belong to one history. The individual decisions are not independent replications. Reported results condition on the fitted policies and the simulated environments.

## 1. Lasting Influence

**Can a useful one-time experience beat eight repetitions of a distraction?**

Two runs of 11,200 histories each varied recency and repetition independently of which observation would improve later forecasts. The selector learned from the difference between prediction errors with the stored contribution available and masked. Context tags and five noisy context samples were available at selection.

- It kept the useful singleton in 9,043 of 11,258 cases (80.33%). When the repeated observation was useful, it kept that item in 8,950 of 11,142 cases (80.33%).
- Later sign accuracy on decisions 97–128 improved by 5.96 / 5.84 points versus masking. When neither item mattered, the observer passed the neutral agreement criterion at 90.69% yet lost accuracy versus masking, 87.77% against 92.70%.
- In a separate count-swap check, 11,109 of 11,200 choices stayed the same. Writing the alternative item reduced final decision accuracy from 85.92% to 80.33%.
- **Limit.** A simple trend extrapolation picked the useful source in 81.05% of the main cases, ahead of 80.33% for the learned selector. The simulation establishes conditional usefulness in a predictable world. It leaves intrinsic or permanent importance unresolved.

Evidence in the study archive includes `PROTOCOL.md`, `summary.csv`, `groups.csv`, `SWAP.md` and `swaps.json`.

## 2. Memory Confidence

**Can the observer stop using a stored memory and bring it back?**

A probability of applicability changed after each observation. A cutoff fitted on separate calibration data selected the active or disabled forecast. Each of two environments used 8,400 histories.

| Result | Longer spells | Irregular changes |
|---|---:|---:|
| Adaptive sign accuracy | 86.35% | 86.20% |
| Always active | 84.65% | 84.67% |
| Disabled | 84.24% | 84.25% |
| Simple recent-error rule | 86.19% | 86.06% |
| Agreement on neutral observations | 99.03% | 98.64% |
| Complete use, suppress and return cycles | 91.73% | 51.97% |

A complete cycle required a correct majority over the last five decisions of **each** of three phases, using all available decisions for shorter phases. These descriptive rates were 15,410/16,800 and 14,474/27,849 opportunities. Multiple opportunities could occur within one history. They measure a full sequence of decisions. Study 8 tests the first decision before new evidence.

**Limit.** Independent resampling at every step favored always-active memory. A simple rule based on recent errors came close in the changing environments.

Evidence includes `PROTOCOL.md`, `MODEL.md`, `summary.csv`, `outcomes.json` and the separate `SPEED.md` comparison.

## 3. Confidence Reliability

**Does the observer benefit from estimating when recent evidence is trustworthy?**

Across 6,300 histories per environment, estimating reliability increased sign accuracy over the earlier adaptive rule by 0.144 points in longer periods and 0.127 in irregular periods. Mean squared error fell from 0.47832 to 0.46345 and from 0.48476 to 0.46964. The model also beat always-on, disabled and calibrated fixed-blend controls. Neutral agreement was 95.71% and 95.43%.

**Limit.** On the irregular test, a refitted single estimate with continuous blending scored 85.346% against 85.298% for the reliability model, with slightly lower error. A separate matched comparison found a clear association with predictive value only in longer periods. The benefit depends on the competing policy.

Evidence includes `PROTOCOL.md`, `summary.csv`, `results.json`, `MATCHED.md` and `matched.json`.

## 4. Confidence Fusion

**Can the observer learn how to combine confidence and reliability?**

On abrupt blocks and continuous drift, with 6,400 histories each, the learned combination gained 0.079 and 0.043 percentage points over the tuned scalar. The corresponding paired intervals were 0.064–0.094 and 0.029–0.057 points. Mean squared errors were 0.447967 and 0.456104, below the best primary single-estimate errors of 0.449956 and 0.456781. The two estimates shared 51 mutable bits. A scalar could use all 51.

**Limit.** The previous two-estimate rule retained a slight sign-accuracy edge in blocks. A fixed blend performed better on independent draws. After local recalibration on other histories in the new environment, four of six follow-up comparisons with slower scalar filters were inconclusive. The experiment establishes an advantage over the tested primary scalar rules. It does not establish that every possible scalar must fail.

Evidence includes `FUSION.md`, `summary.csv`, `conditional_audit.json`, `SLOW.md` and `slow-results.json`.

## 5. Learned Confidence

**What if the single estimate can learn its own update rule?**

The scalar learned a recurrence from raw readings. It reduced mean squared error relative to the earlier tuned scalar in all three suites of 6,400 histories each. The two-estimate policy remained ahead.

| Environment | Learned scalar sign accuracy | Agreement on neutral steps | Share of joint error improvement recovered |
|---|---:|---:|---:|
| Blocks | 85.68% | 95.11% | 48.1% |
| Drift | 85.48% | 94.94% | 32.5% |
| Restless | 85.47% | 94.89% | 12.6% |

There were two different 90% criteria. **Continuity passed.** Both perturbed restarts succeeded in all 19,200 primary histories. The lowest primary neutral-agreement lower confidence limit was 94.84%. The separate neutral suite also passed its checks. **Recovery of the joint model’s advantage failed.** That study-specific target used (tuned error − learned error) / (tuned error − joint error). This is a share of improvement, independent of the observer’s absolute accuracy.

The [8-bit diagnostic](STATE-PRECISION.md) motivates a separate storage experiment. It did not change the primary decision.

Evidence includes `LEARNED.md`, `summary.csv`, `one-results.json`, `by_angle.csv` and `scalar-audit.json`.

## 6. Clockless Time

**Can the final state rank how long two sequences lasted?**

Each primary suite used 4,096 histories. A learned readout received pairs in chronological order during training. At evaluation it received only a final state. The primary comparison matched the final 12 observations.

- The joint observer ranked lengths correctly 52.43% / 52.77% of the time immediately after initialization. After 216 prior readings it scored 50.28% / 50.41%. Single-rate decay reached 59.22% / 58.77% in the latter condition.
- Neither learned observer reliably compressed routine sequences. The decay models shifted in the opposite direction.
- In a separate exploratory continuation after 3,072 earlier observations, all four models approached chance. Increasing the idle gap fivefold between identical observations left the checked states unchanged. A model that updates only when it receives a reading cannot sense an unobserved pause.

**Limit.** A separate evaluator received true lengths in training to test what information could be extracted. Those labels did not reach the deployed observer. There is no evidence here for elapsed seconds or human time perception.

Evidence includes `TIME.md`, `summary.csv`, `results.json`, `continuous.csv` and `independent.json`.

## 7. Boundary Memory

**Does remembering the preceding context provide a reference for judging duration?**

The detector shifted a trace toward the previous applicability estimate when a reading reduced the inferred stability of the current state. The designers specified that update form. The model fitted transition probabilities and readouts. After 3,072 prior readings, each of two suites used 2,048 new identities.

| Relative-duration task | Suite 1 | Suite 2 |
|---|---:|---:|
| No sustained switch | 49.67% | 49.69% |
| Sustained switch | 82.50% | 75.87% |
| Familiar cycle continues | 49.66% | 50.34% |
| Strongest decay score after a switch | 95.62% | 94.80% |

The strongest decay result came from smoothing prior applicability in suite 1 and two-rate evidence in suite 2. The trace improved duration ranking after a switch versus refitting without it. A routine-compression effect passed the primary condition in only one suite. A separate four-condition follow-up detected small shifts that decay could also produce.

In a separate 4,096-identity memory test, stored influence rose again on return and stayed lower in the obsolete branch. Adding the trace failed to reduce forecast error consistently versus an otherwise comparable model without it across all futures and both gaps.

**Statistical note added at review.** The archived protocol describes a Bonferroni divisor of 256 as covering six measures × eight models × two suites × three conditions. The table actually displays 288 intervals. The script used 256. Using 288 widens the reported normal half-widths by a factor of 1.007948. A retrospective check found no changes in which intervals crossed their relevant threshold. We make no claim of simultaneous 95% coverage over the original full table. The original protocol, scores and reported intervals remain intact.

Evidence includes `BOUNDARY.md`, `score.py`, `duration.csv`, `memory.csv`, `findings.json` and `crossed.csv`.

## 8. Ambiguous Context

**Can two observers facing the same present use the order of their histories to choose differently?**

Each of two suites contained 4,096 simulated identities. Each identity supplied two histories built from identical A and B blocks, including noise, in opposite orders. The simulator made the last sustained context govern the next 16 readings. Interference added the same brief visits to both sources in both histories. At the first decision, the probe and forecasts matched and no distinguishing outcome was visible.

The model kept the earlier update law and learned a new mapping from state to influence. It used the likelihood of the first subsequent passive reading under two existing observation models. The experimenter chose the query points. No return indicator reached the live observer.

| First decision, averaged over gaps | Direct 1 | Direct 2 | Interference 1 | Interference 2 |
|---|---:|---:|---:|---:|
| Recalibrated trace, balanced accuracy | 60.12% | 67.67% | 54.90% | 57.52% |
| Erased trace | 50.00% | 50.00% | 50.00% | 50.00% |
| Shuffled trace | 50.00% | 50.00% | 50.00% | 50.00% |
| Refit without trace | 50.00% | 50.00% | 50.00% | 50.00% |
| Decay of applicability | 58.62% | 77.07% | 61.12% | 71.60% |
| True returns activated by recalibrated trace | 41.59% | 42.81% | 28.19% | 29.57% |
| Obsolete branches activated by recalibrated trace | 21.34% | 7.46% | 18.40% | 14.53% |

The intact trace improved first-decision accuracy over erasure, shuffling and omission. Shuffling averages scores over the two possible assignments. Decay of applicability won three accuracy comparisons. At least one calibrated decay control achieved lower mean predictive log loss in every setting. The full criterion required recovery and suppression above chance and superiority on both accuracy and log loss across controls and conditions. **It failed.**

After 240 neutral readings the model reactivated only 1.07–2.15% of useful memories, with false activation below 0.8%. Without interference, an evaluator comparing both matched histories ranked the useful one higher 73.07% / 79.42% of the time. Comparing different identities at the same angle reduced that retrospective ranking to 59.11% / 67.15%. A live observer has only one history. Both possible scores were often below the 0.5 activation threshold.

On readings 9–16, after new evidence arrived, the original frozen model reached 92.84–93.27% balanced accuracy. The first-query model reached 60.37–69.47%. This diagnostic reveals a cost of optimizing for the initial ambiguous decision. Obsolescence here lasts only through the observation window. The study never deletes or relearns the direction.

Evidence includes `AMBIGUITY.md`, `summary.csv`, `results.json`, `adaptation.csv`, `check.json` and the retrospective `diagnostic.csv`.

## Why a perfect restart score is insufficient

The anchor is a protected reference direction. In the final kit, `source/base/world.py` constructs a common active reference by adding four copies of the target to a copy tilted by 0° or 12°, then normalizing. This places the reference approximately 0° or 2.39° from the target. The scoring tolerance is 5°.

The restart probes begin 15° away. Both have the near-target reference available throughout 1,536 updates. One closes the stored slot and the other forces it open. In `common.py`, the evaluator passes the original stored direction to `anchor_probe`. The final learned confidence and historical trace do not determine this result.

All 8,192 paired checks passed. This is direct evidence of stability with that reference present. The final study did not repeat the neutral behavior check. Even the earlier neutral check can be passed by matching the disabled policy. Together these measures leave independent identity persistence unresolved.

A discriminating test would remove or exchange the active reference, control the information in the starting direction, and ask a blinded evaluator to distinguish the correct prior history from plausible alternatives. That test has not been run.
