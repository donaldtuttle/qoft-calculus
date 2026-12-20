# Reading the fusion boundary in Realization A

19 December 2026 · Source review at [0f440d8](https://github.com/donaldtuttle/qoft-calculus/tree/0f440d8d45ea078c61f2fe06ee0a6b9b0f2646bd)

The [public operator contract](https://github.com/donaldtuttle/qoft-calculus/blob/0f440d8d45ea078c61f2fe06ee0a6b9b0f2646bd/SKILL.md#L91) gives `⊕ : Ψᴽ × G → Ψ`. Its two inputs are the projected state and the update. A concrete merger can also take configuration. To check that boundary, follow where each state-dependent value comes from.

## What the TypeScript source does

1. [xiStep](https://github.com/donaldtuttle/qoft-calculus/blob/0f440d8d45ea078c61f2fe06ee0a6b9b0f2646bd/src/engine.ts#L386-L398) computes the projection and gradient, then passes the current state itself into `fuse(reflex, gamma, psi, ctx)`.
2. [fuse](https://github.com/donaldtuttle/qoft-calculus/blob/0f440d8d45ea078c61f2fe06ee0a6b9b0f2646bd/src/engine.ts#L283-L290) reads `psi.coherence` to calculate the mix and gate. It also copies the state record and advances time. Even if the copy and clock are treated as bookkeeping, coherence still changes the vector calculation through a separate input.
3. The [simulator session](https://github.com/donaldtuttle/qoft-calculus/blob/0f440d8d45ea078c61f2fe06ee0a6b9b0f2646bd/apps/simulator/src/session.ts#L334) uses `xiStep`. The session inherits this behavior. Existing determinism tests can confirm replay while this extra dependency remains.

## A check you can reproduce

The [numerical rule](https://github.com/donaldtuttle/qoft-calculus/blob/0f440d8d45ea078c61f2fe06ee0a6b9b0f2646bd/SKILL.md#L157-L162) uses coherence to scale the update. The question is where that value enters the calculation.

Call `fuse` directly with a zero projected vector and an update vector whose first coordinate is 1 and whose other 11 coordinates are zero. Hold the context and all other fields fixed. The first output coordinate equals `gate × (1 − mix)` in both cases because neither output reaches the bound.

| Current `psi.coherence` | Mix | Gate | First output coordinate |
|---:|---:|---:|---:|
| 0 | 0.35 | 0.85 | 0.5525 |
| 1 | 0.85 | 0.535 | 0.08025 |

Changing only the coherence supplied through `psi` changes the vector. This isolates an extra input to the function. It does not establish that both combinations occur during a normal run. Replaying a full session can reproduce this dependency exactly.

## Review criteria for a future implementation

- List all state inputs to the merge, including fields read from context or closures. Separate static policy from data derived during the current step.
- Show the conversion from each declared operand to the numerical merge and back to a state. Specify which metadata accompanies the result.
- Hold the declared operands and policy fixed. Vary a suspected extra input to test whether it can affect the result. Exercise a nonzero update away from saturation.
- Check the dependency graph separately from replay. A claim of preserved behavior requires comparisons of states, events, memory and telemetry for this implementation. Evidence from another runtime cannot establish equivalence here.

The public TypeScript implementation and the [Local Observatory study](local-observatory-2026-12-18/README.md) have different source identities. This review changes neither the Observatory study nor the status of Kernel v1.1.
