# Observer memory under a fixed storage budget

**Experimental research · 18 December 2026 · Eight synthetic studies**

A memory can still influence a forecast after a long interruption, yet carry too little weight to guide the next decision. These studies separate three questions. Which experience should the observer keep? When should it influence a forecast? How long does information about a previous context remain usable?

The experiments extend selected numerical operations from [the pinned 12-dimensional reference implementation](https://github.com/donaldtuttle/qoft-calculus/blob/d29ebfaf58746d26fe32bbdc2fe96e82c131f3dc/src/engine.ts). They use a separate Python and C++ simulator with one 96-byte memory slot. No engine behavior, operator definition or implemented contract changes here.

## What held up

| Evidence | What the observer did | Where it fell short |
|---|---|---|
| Studies 1–2 · Selection and use | Kept a useful one-time experience 80.33% of the time. Learned when to suppress and reuse it. | A simple trend forecast selected useful items slightly more often. Complete use, suppression and return cycles fell from 91.73% in longer spells to 51.97% with irregular changes. |
| Studies 3–5 · Confidence | Estimating how much to trust recent evidence improved forecasts over several matched controls. | Gains over tuned alternatives were small. A learned scalar still missed the target of recovering 90% of the joint model’s error improvement. |
| Studies 6–7 · Exposure and boundaries | A remembered change helped rank which sequence lasted longer. | An unchanged or cycling context provided little timing information. Ordinary exponential averages performed better after a switch. |
| Study 8 · Ambiguity | Keeping the trace raised first-decision accuracy above erasing, shuffling or omitting it. | A decay control won three of four accuracy comparisons. After 240 neutral readings only 1.07–2.15% of useful memories crossed the activation threshold. |

## What 90% meant

The learned-confidence observer passed both predefined continuity checks. Across 19,200 primary histories, all paired restarts returned within 5° of a reference. On neutral observations, decisions agreed with a memory-disabled model 94.89–95.11% of the time.

The restart test kept a near-copy of the target available. In the final study, the evaluator used the original stored direction regardless of the learned trace. All 8,192 paired checks passed, but that study did not repeat the neutral decision check. These results demonstrate stability under specified conditions. They leave open whether the observer would retain a distinctive identity without the protected reference.

## What to inspect

- [Findings and limits](FINDINGS.md) describes every study, the strongest controls, the unsuccessful comparisons and a statistical reporting correction.
- [Reproduction guide](REPRODUCING.md) maps each archive to its protocol, replay commands, optional refit and key result files. [Checksums](SHA256SUMS.txt) identify the 24 separate originals.
- [State precision proposal](STATE-PRECISION.md) examines why an 8-bit confidence value almost preserved the earlier scalar model’s decisions and how to test a reallocation of the remaining budget.
- [Credits and source history](CREDITS.md) distinguishes inherited code, software, methods and prior research.

The benchmark uses simulated observations. It does not measure human experience, establish consciousness or demonstrate a physical mechanism. The compression proposal remains untested.
