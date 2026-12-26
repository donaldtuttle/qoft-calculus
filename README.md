# qoft-calculus

[![skills.sh](https://skills.sh/b/donaldtuttle/qoft-calculus)](https://skills.sh/donaldtuttle/qoft-calculus)
[![CI](https://github.com/donaldtuttle/qoft-calculus/actions/workflows/ci.yml/badge.svg)](https://github.com/donaldtuttle/qoft-calculus/actions/workflows/ci.yml)
![Node 22.12+](https://img.shields.io/badge/Node-22.12%2B-339933?logo=nodedotjs&logoColor=white)
![Package 1.0.2](https://img.shields.io/badge/package-1.0.2-2563EB)
![License: MPL-2.0](https://img.shields.io/badge/license-MPL--2.0-6B7280)
[![Pages](https://github.com/donaldtuttle/qoft-calculus/actions/workflows/deploy-memory-weather-pages.yml/badge.svg)](https://github.com/donaldtuttle/qoft-calculus/actions/workflows/deploy-memory-weather-pages.yml)
[![Live probe](https://img.shields.io/badge/live-QOSMOS%20R12%20probe-4DA3FF)](https://qosmos-r-12.grok.me)
[![QOFT Lab](https://img.shields.io/badge/live-QOFT%20Lab%20n%3D2-F59E0B)](https://qoft-lab-toy.grok.me/)

> **The contract names the operators. The engine shows what they actually do.**

`qoft-calculus` is a deterministic TypeScript reference engine and agent-facing contract for studying typed recursive state updates. It is for developers and researchers who want an inspectable implementation, ablations, and reproducible traces, not evidence that QOFT describes physics, consciousness, or neural dynamics.

## Install the agent skill with skills.sh

From your agent project directory, run:

```sh
npx skills add https://github.com/donaldtuttle/qoft-calculus/tree/main/skills/qoft-qosmos --skill qoft-qosmos
```

Installs the portable **Kernel v1.1 DEVELOP candidate**, for explicit invocation only. This does not install, replace, or adopt the authoritative root v1.0 operator contract. HME is optional. The [pairing guide](skills/qoft-qosmos/references/install.md#pairing-with-hme) covers the standalone HME 3.1.0 memory API and the limits of that pairing.

## What is this?

A TypeScript reference implementation that turns a typed state-update
contract into a concrete, inspectable 12-dimensional simulation.

## Why care?

A symbolic update rule leaves practical choices open. Here you can inspect one
implementation, switch mechanisms off, and compare traces to see what those
choices actually do. That helps separate a stated contract from the behavior
of a particular realization.

## Try this

Follow [Run it in sixty seconds](#run-it-in-sixty-seconds), then open the
repository simulator and step a run. Repeat with the same seed, input, and
step count while disabling one mechanism, and compare the telemetry.
Keep comparisons within that implementation: Memory Weather and the separately
hosted Grok workbench have different realization boundaries. These checks do
not establish physical or cognitive validity.


## Live demos

| Surface | Realization | URL |
|---|---|---|
| **Repository app launcher** | hosting index; no engine | [donaldtuttle.github.io/qoft-calculus/apps](https://donaldtuttle.github.io/qoft-calculus/apps/) |
| **Memory Weather** | v0.1.1 DEVELOP typed realization; clarified regime labels | [donaldtuttle.github.io/qoft-calculus/memory-weather](https://donaldtuttle.github.io/qoft-calculus/memory-weather/) |
| **QOSMOS R¹² simulator** | Public Typed Realization A | [donaldtuttle.github.io/qoft-calculus/simulator](https://donaldtuttle.github.io/qoft-calculus/simulator/) |
| **Compact repository probe** | Public A via `QosmosSession → xiStep`; no fallback | [simulator/probe.html](https://donaldtuttle.github.io/qoft-calculus/simulator/probe.html) |
| **Memory Weather Lab** | sync-checked React viewport of the v0.1.1 Memory Weather realization | [memory-weather-lab](https://donaldtuttle.github.io/qoft-calculus/memory-weather-lab/) |
| **QOSMOS R¹² probe** | named-spine Realization A + CE-9 Ω-map | [qosmos-r-12.grok.me](https://qosmos-r-12.grok.me) |
| Operator guide | same probe | [qosmos-r-12.grok.me/guide](https://qosmos-r-12.grok.me/guide) |
| Glyphogenic Calculus workbench | Typed Realization B | [glyphogenic-calculus.grok.me](https://glyphogenic-calculus.grok.me) |
| **QOFT Lab (n=2 lattice toy)** | separate DEVELOP GU×QOFT toy; canonical weight none | [qoft-lab-toy.grok.me](https://qoft-lab-toy.grok.me/) · [GitHub Pages](https://donaldtuttle.github.io/qoft-lab/) |

QOFT Lab is **not** Public Typed Realization A, Memory Weather, the R¹² probe, or Typed Realization B. It is a lattice toy with identity Πᴽ and an experiment-only phase flip. Source: [donaldtuttle/qoft-lab](https://github.com/donaldtuttle/qoft-lab).

The four hosted repository interfaces run client-side from one GitHub Pages package; Pages supplies static files, not a Python daemon, persistent backend, or server-side state. The existing `/` and `/memory-weather.html` addresses remain compatibility redirects to the exact manifest-covered app at `/memory-weather/`. Shared hosting does not merge the engines, imply trajectory equivalence, confer canonical status, or identify any repository interface with the separate Grok Typed Realization B.

The Grok-hosted probe is a 12-axis radar instrument: run / step / Φ pulse, independent ablations, spark telemetry, replay digest, and A/C parity. It is a **separate hosted surface** from both `apps/simulator` and the Realization B workbench, and it is **not** claimed trajectory-equivalent to `src/engine.ts` under the same seed.

## Related repositories

| Repo | Role |
|---|---|
| [donaldtuttle/qoft-calculus](https://github.com/donaldtuttle/qoft-calculus) | This reference engine + public operator contract |
| [donaldtuttle/qoft-lab](https://github.com/donaldtuttle/qoft-lab) | n=2 lattice toy + [live Grok lab](https://qoft-lab-toy.grok.me/) |
| [donaldtuttle/qosmos-kernel](https://github.com/donaldtuttle/qosmos-kernel) | Minimal contract-enforced QOSMOS runtime kernel |
| [donaldtuttle/HME](https://github.com/donaldtuttle/HME) | Hybrid field+ledger memory engine |
| [donaldtuttle/ARC-CEB-1.0](https://github.com/donaldtuttle/ARC-CEB-1.0) | ARC candidate-enumeration boundary suite |

Older notes are private and are not part of this project. That includes the old scaffold, the separate equation writeup, and the private core spec. This repository does not depend on them. You do not need them to read, run, or check the code here.

## What you can do here

- open the hosted [QOSMOS R¹² probe](https://qosmos-r-12.grok.me) without installing anything;
- launch every hosted repository interface from the [QOSMOS Research Apps index](https://donaldtuttle.github.io/qoft-calculus/apps/);
- run the separate [QOFT Lab n=2 lattice toy](https://qoft-lab-toy.grok.me/) ([source](https://github.com/donaldtuttle/qoft-lab));
- run one concrete 12-dimensional realization with a fixed seed;
- explore that realization in an interactive browser simulator;
- run the separate Memory Weather v0.1.1 state-dynamics viewport offline;
- run the React Memory Weather lab, a viewport of that same engine;
- inspect every tick, diagnostic frame, collapse event, memory update, and regime change;
- disable individual mechanisms and test whether behavior changes;
- verify self-model ownership, hysteresis, deterministic noise, and configuration rejection;
- load the public agent contract without silently mixing it with the newer DEVELOP candidate;
- compare the reference engine with the separately deployed interactive workbench.

## Run it in sixty seconds

Node 22.12+:

```bash
npm ci
npm run typecheck
npm test
npm run test:skill-fetch
npm run run
```

The test suite pins deterministic behavior, operator ownership, hysteresis, configuration validation, and individual ablations. A passing run establishes the tested implementation invariants only; it is not full v1.0 tick-contract conformance.

Interactive simulator:

Live: [full R¹² simulator](https://donaldtuttle.github.io/qoft-calculus/simulator/) · [compact probe](https://donaldtuttle.github.io/qoft-calculus/simulator/probe.html)

```bash
cd apps/simulator
npm ci
npm run check
npm run dev
```

The simulator provides play/pause/step/reseed controls, flux modes, one-tick
field pulses, independent mechanism ablations, live R¹²/ρ/Γ/Φ telemetry,
collapse hashes, the Σ◯ memory mesh, trace export, and browser-safe
determinism/integrity checks. See
[`apps/simulator/REALIZATION.md`](apps/simulator/REALIZATION.md) for the exact
canonical-target/runtime boundary.

The same build includes `probe.html`, a compact radar and parity view wired to
the identical `QosmosSession → xiStep` path. It fails closed if the engine cannot
initialize and contains no synthetic fallback realization.

Memory Weather viewport:

Live: [Memory Weather v0.1.1](https://donaldtuttle.github.io/qoft-calculus/memory-weather/)

```bash
cd apps/memory-weather
npm run verify
python3 -m http.server 8000
```

Then open `http://localhost:8000`, or open the dependency-free
`apps/memory-weather/dist/memory-weather.html` directly. Memory Weather is a
separate DEVELOP typed realization with its own JavaScript engine, projection
provenance, staged-routing experiment, and deterministic replay fixtures. Its “weather” vocabulary is a presentation-layer regime analogy with technical
primary labels and preserved aliases. See
[`apps/memory-weather/docs/TERMINOLOGY.md`](apps/memory-weather/docs/TERMINOLOGY.md).
It does not replace the original simulator or the root TypeScript engine.

React Memory Weather lab (same engine, same hashes):

Live: [Memory Weather Lab](https://donaldtuttle.github.io/qoft-calculus/memory-weather-lab/)

```bash
cd apps/memory-weather-lab
npm ci
npm run verify
npm run dev
```

This is a Vite + React viewport of `apps/memory-weather`. It does not replace
the vanilla HTML instrument. See
[`apps/memory-weather-lab/REALIZATION.md`](apps/memory-weather-lab/REALIZATION.md).


## The model in plain English

Each tick behaves like a small, inspectable state machine:

```text
current state
    ↓
bounded self-model
    ↓
contextual flux + optional seeded modulation
    ↓
proposal for change
    ↓
typed fusion into a provisional next state
    ↓
diagnostics + optional thresholded projection
    ↓
memory, consolidation, and recurrence
```

The invariant is:

```text
Ξ(ψ) = ψꟽ ⊕ Γ(ψ)
```

`ψꟽ` is the bounded reflexive projection, `Γ(ψ)` is the update carrier, and `⊕` is typed fusion. The `+` symbol found in older writing is a historical synonym for `⊕`, never arithmetic addition.

Older notes that traced that wording change are private and are not part of this project. The equation in this repository is the one to use. Those notes are not an authority here, and you do not need them to read, run, or check the code.

## Repository map

| Path | Role |
|---|---|
| [`SKILL.md`](SKILL.md) | Authoritative public v1.0 operator contract and firewall |
| [`src/engine.ts`](src/engine.ts) | Public Typed Realization A, locked to R¹² |
| [`tests/determinism.ts`](tests/determinism.ts) | Determinism, ownership, ablation, hysteresis, and validation suite |
| [`apps/simulator`](apps/simulator) | Original interactive visualizer around Public Typed Realization A |
| [`apps/memory-weather`](apps/memory-weather) | Memory Weather v0.1.1 DEVELOP typed realization and auditable viewport |
| [`apps/memory-weather-lab`](apps/memory-weather-lab) | React viewport of Memory Weather v0.1.1; same engine, not a replacement |
| [`scripts/fetch-skill.sh`](scripts/fetch-skill.sh) | Refresh only from the reviewed hash; use `--check` for a no-write audit |
| [`skills/qoft-qosmos/SKILL.md`](skills/qoft-qosmos/SKILL.md) | Kernel v1.1 DEVELOP candidate, pending adoption |
| [`docs/agent-skill.md`](docs/agent-skill.md) | Authority and version boundary between the two skill surfaces |
| [`docs/RELEASE_PLAN.md`](docs/RELEASE_PLAN.md) | Stable and DEVELOP tag coordinates |
| [Observer memory studies](docs/research/observer-memory-2026-12-18/README.md) | Eight numerical experiments, continuity limits, reproduction guide and proposed precision study |
| [Fusion boundary review](docs/research/fusion-boundary.md) | How Realization A uses the current state in its merge and what replay checks establish |
| [Local Observatory](docs/research/local-observatory-2026-12-18/README.md) | GPT-OSS forecasts against numerical rules and a frozen follow-up on trajectory history |
| [R¹² memory and forecasting](https://github.com/donaldtuttle/R12-app/tree/main/docs/memory-forecast) | Seven synthetic studies and an exploratory analysis of saved lookup scores on the Batch 1.1.1 external-input adapter. These results are specific to that v1 input path. |
| [`CHANGELOG.md`](CHANGELOG.md) | Versioned implementation and documentation history |

## Public engine, repository apps, and Grok workbench

```text
root SKILL.md v1.0
    ↓ public operator contract / firewall
src/engine.ts ── apps/simulator
Public Typed Realization A

apps/memory-weather
Memory Weather v0.1.1 DEVELOP typed realization

apps/memory-weather-lab
React viewport of that same v0.1.1 engine

QOSMOS R¹² probe (Grok-hosted)
named-spine Realization A radar instrument

separate deployed Grok workbench
Typed Realization B

separate QOFT Lab Grok app
n=2 lattice toy (identity Πᴽ; experiment-only phase flip)
```

The repository simulator is a new interface around `src/engine.ts` and therefore
uses Realization A trajectories. The Grok workbench remains separate Typed
Realization B; the two realizations are **not trajectory-equivalent under the
same seed**.

The hosted QOSMOS R¹² probe is a Grok-published radar instrument on the
named-spine Realization A path (Πꟽ Θλ Ωµ Φ Γ ⊕ ρ Λψ Σ◯ + CE-9 Ω-map). It is
not a replacement for `apps/simulator`, and it is not claimed to be byte-identical
to `src/engine.ts`.

Memory Weather has its own declared interpretation map into `Ψsim`, explicit
projection provenance, and realization-local fusion policy. Its structural
compatibility with the r2.2 type spine is not a claim of trajectory equivalence
with either Public Typed Realization A or the Grok workbench, and it carries no
canonical weight. `apps/memory-weather-lab` is a React shell over that same
Memory Weather engine; it is trajectory-equivalent with `apps/memory-weather`
under identical seed/config/input, and it is not Realization B.


Default seed `0x51e1d` in periodic mode:

| Tick | Grok workbench (Typed Realization B) ρ | Public engine ρ |
|---:|---:|---:|
| `1` | `0.664` | about `0.60` |
| `5` | `Λψ → closure` | still rising |

Do not assume `src/engine.ts` is the deployed workbench source unless that exact source is published and hash-verified.

QOSMOS R¹² probe: <https://qosmos-r-12.grok.me>  
Operator guide: <https://qosmos-r-12.grok.me/guide>  
Grok Typed Realization B: <https://glyphogenic-calculus.grok.me>  
Public skill endpoint: <https://glyphogenic-calculus.grok.me/SKILL.md>  
QOFT Lab n=2 toy: <https://qoft-lab-toy.grok.me/>  
QOFT Lab source: <https://github.com/donaldtuttle/qoft-lab>  
QOFT Lab Pages: <https://donaldtuttle.github.io/qoft-lab/>

## Agent skill versions

The root [`SKILL.md`](SKILL.md) remains the authoritative v1.0 contract used by Public Typed Realization A. `scripts/fetch-skill.sh` preserves its documented no-argument refresh command, but writes only when the downloaded bytes match the reviewed SHA-256 pin; use `--check` for a no-write audit or `--apply` for an explicit refresh.

The portable [`qoft-qosmos`](skills/qoft-qosmos/SKILL.md) skill packages a **Kernel v1.1 DEVELOP candidate** with focused references. Its implicit invocation is disabled and formal adoption is pending. It preserves:

```text
Ξ(ψ) = ψꟽ ⊕ Γ(ψ; ctx)
⊕ : Ψꟽ × G → Ψ
```

The two skill files are versioned independently. Publishing the candidate beside v1.0 does not silently merge, supersede, adopt, or promote it.

## Closed operator set

```text
Ξ  Πꟽ  Γ  ⊕  Λψ  Σ◯  Θλ  Ωµ  Π↺  Ψmeta  Φ  ρ
```

Do not add glyphs to this realization. Compose the existing set or declare a local helper without promoting it into the operator alphabet.

## Reference tick

```text
ψꟽ = Πꟽ(ψ)
Φ  = sampleFlux(Θλ(ψ))          // includes Ωµ Gaussian when active
Γ  = gradient(Φ, ρ)
ψ̃ = fuse(ψꟽ, Γ)                 // ⊕
if ρ ≥ τ for dwell ticks: ψ ← Λψ(ψ̃)
emit Ψmeta                      // after Λψ; entropy from final ψ
maybe Σ◯                         // mean-pool stateHistory window
phase ← (phase + 1) mod 8
```

The sketch shows the two operands of `⊕`. The TypeScript implementation also
passes the current state to `fuse` and reads `psi.coherence` to scale the update.
The [fusion boundary review](docs/research/fusion-boundary.md) shows how this
affects the result even when the two operands stay fixed.

This block records Public Typed Realization A's implemented order. Root
`SKILL.md` v1.0 is internally contradictory: §3 emits `Ψmeta` before `Λψ`, §4
and the §5 tick body explicitly emit it after `Λψ`, and the §5 public predicate
signature again accepts `meta` before collapse. Section 1 separately lists
`Σ◯` before `Λψ`. Public A selects the post-collapse branch stated in §4 and the
§5 body; this is a disclosed realization choice under an ambiguous contract,
not a deviation from an unambiguous rule. The tests establish the runtime
invariants above, not complete tick-contract conformance.

`Λψ` must not write `Πꟽ` or `selfModel`. `Πꟽ` is the only licensed self-model writer.

## Typed Realization A details

- state dimension `D` is locked to `12`; other dimensions are rejected;
- the local `∇Φ` proxy is `Φ − ψ`;
- `⊕` uses the mix/gate formula declared in the root skill;
- `Ωµ` is seeded Gaussian modulation generated once per tick with Box-Muller and logged;
- the six local basins are closure, insight, identity, tension, recall, and threshold;
- `hold = 6` means six full post-snap suppression ticks, with the next eligible collapse at `+7`;
- mesh IDs are monotonic and remain unique past capacity;
- `Σ◯` mean-pools latent state history rather than only a self-model snapshot;
- configuration validation rejects NaN, non-finite values, and non-integer count fields.

Determinism uses the default periodic drive. Collapse reachability, integrity, and mechanism ablations use basin drive.

## Scope

This repository is an operational model of typed observer-state recursion. It does not claim physical equivalence to quantum collapse, light transport, neuroscience, or consciousness.

## License

This repository is licensed under the **Mozilla Public License 2.0**.

- Modified MPL-covered QOFT source files must remain available under MPL-2.0.
- Larger applications may remain proprietary, provided the MPL-covered files and notices are preserved as required by the license.

See [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE).

Copyright 2026 Donald Tuttle.
