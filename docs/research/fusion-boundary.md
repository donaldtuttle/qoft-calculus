# Reading the fusion boundary in Realization A

19 December 2026 · Source review at [0f440d8](https://github.com/donaldtuttle/qoft-calculus/tree/0f440d8d45ea078c61f2fe06ee0a6b9b0f2646bd)

The [public operator contract](../../SKILL.md) gives `⊕ : Ψᴽ × G → Ψ`. Its two inputs are the projected state and the update. A concrete merger can also take configuration. To check that boundary, follow where each state-dependent value comes from.

## What the TypeScript source does

1. [xiStep](../../src/engine.ts#L386-L398) computes the projection and gradient, then passes the current state itself into `fuse(reflex, gamma, psi, ctx)`.
2. [fuse](../../src/engine.ts#L283-L290) reads `psi.coherence` to calculate the mix and gate. It also copies the state record and advances time. Even if the copy and clock are treated as bookkeeping, coherence still changes the vector calculation through a separate input.
3. The [simulator session](../../apps/simulator/src/session.ts#L334) uses `xiStep`. The session inherits this behavior. Existing determinism tests can confirm replay while this extra dependency remains.

**Conclusion.** The inspected TypeScript path has an additional state dependency beyond the two operands in the public signature. This observation describes the current implementation. This note leaves its behavior, public contract, test fixtures and release identifiers unchanged.

## Review criteria for a future implementation

- List all state inputs to the merge, including fields read from context or closures. Separate static policy from data derived during the current step.
- Show the conversion from each declared operand to the numerical merge and back to a state. Specify which metadata accompanies the result.
- Hold the declared operands and policy fixed. Vary a suspected extra input to test whether it can affect the result. Exercise a nonzero update away from saturation.
- Check the dependency graph separately from replay. A claim of preserved behavior requires comparisons of states, events, memory and telemetry for this implementation. Evidence from another runtime cannot establish equivalence here.

The public TypeScript implementation and the [Local Observatory study](local-observatory-2026-12-18/README.md) have different source identities. This review changes neither the Observatory study nor the status of Kernel v1.1.
