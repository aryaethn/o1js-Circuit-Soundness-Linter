# o1js Circuit Soundness Linter (Application-Layer Under-Constraint Detection)

- **Intent**: Develop an open-source, lightweight, CI-friendly analysis tool that detects under-constrained and unsound patterns in o1js application circuits (`ZkProgram`s and `SmartContract` methods), giving zkApp and gadget developers fast first-pass soundness feedback without requiring formal-verification expertise or an audit engagement.

## Abstract

This work proposes a developer-facing soundness linter for o1js. The tool extracts the Kimchi constraint system from compiled circuits using o1js's existing introspection API, detects structurally free witness variables, applies a set of o1js-specific lint rules for known footguns, and offers a dynamic differential-testing harness that flags accepted invalid witnesses. It is deliberately scoped as a fast, annotation-free first pass that complements, rather than replaces, audit-grade formal verification. The deliverable is an open-source CLI and CI action, validated by reproducing real findings in existing o1js gadget libraries.

## Introduction

Under-constrained circuits are the dominant bug class in zero-knowledge systems. According to a published survey of ZK audit reports, over eighty percent of findings trace back to the circuit layer, and under-constrained circuits have been linked in the literature to real losses such as the Tornado Cash and Aztec incidents. The failure mode is structural: when a circuit admits multiple witnesses for a given public input, a malicious prover can produce a bogus witness that the verifier still accepts, breaking soundness.

For o1js specifically, idiomatic usage is largely protected by the o1js standard library, which the o1Labs team audits and tests heavily. As Mina's own security documentation states, that protection weakens the moment a developer writes their own low-level provable methods, where there are many pitfalls and an adversarial mindset is required. The ecosystem's growing set of community gadget libraries (for example provable EdDSA, ZK regex, field packing, and ElGamal implementations) is precisely this expert surface, and it is expanding as the ecosystem matures.

The tooling gap is concrete. Automated under-constraint analyzers exist for R1CS and Circom (Picus, Ecne, ZKAP, ScaleCirc, AC4) and for Halo2's explicit tabular PLONKish layout (korrekt, AC4). None targets o1js. Two reasons explain this: o1js builds its circuit imperatively at runtime rather than from a static circuit source, and it deliberately hides the PLONKish layout that the Halo2-oriented tools assume is already given. Formal-verification efforts that do reach PLONKish (Veridise's Picus together with the LLZK intermediate representation, and Coq- or Lean-based approaches) are audit-grade: heavy, annotation-driven, and aimed at teams who can afford a dedicated engagement. They do not give the average gadget author fast feedback inside a normal development loop.

This work addresses that gap with a lightweight, source-aware linter that any developer can run in CI with zero annotations.

## Objectives

1. **Constraint-system extraction.** Recover the Kimchi gate system (gate types, wiring, and coefficients) from compiled `ZkProgram`s and `SmartContract` methods using o1js's public introspection API.
2. **Structural under-constraint detection.** Identify witness/advice cells that are wired into no gate constraint and connected by no copy constraint in the permutation argument. Such a cell is a free variable and is therefore under-constrained.
3. **o1js-aware lint rules.** Flag known unsound patterns: a `Provable.witness` output that is never asserted, constraint shapes that vary between executions, missing range checks before field operations that can exceed the native modulus, unconstrained `Provable.if` branches, and missing account-update preconditions.
4. **Dynamic confirmation.** Provide a differential and metamorphic testing harness with fault injection that mutates witnesses on small instances, runs prove-then-verify, and reports any case where an invalid witness is accepted.
5. **Developer ergonomics.** Map every finding back to its TypeScript source location, and ship the tool as a CLI plus a CI action.

## Motivation and Rationale

A focused, lightweight linter for o1js circuits would:

1. Catch the most common soundness footguns before they reach mainnet or a paid audit, lowering both risk and audit cost.
2. Give gadget and library authors, the highest-risk group, continuous in-CI feedback that no current tool provides.
3. Strengthen the security posture of the whole zkApp ecosystem as a shared public good, since gadget libraries are dependencies for many downstream applications.
4. Complement audit-grade formal verification by acting as the fast first pass, leaving deep semantic proofs to the heavyweight tools rather than competing with them.

## Scenarios and Use Cases

### Scenario 1: Gadget author CI check

| Aspect | Description |
|---|---|
| **Description** | A developer writing a custom provable gadget runs the linter automatically on every commit. |
| **Requirements** | Extraction must run on `ZkProgram` and `SmartContract` methods; the structural pass and lint rules must produce source-mapped findings within a normal CI time budget. |
| **Expected Outcome** | Free variables and known footguns are flagged at the exact source line before merge. |
| **Impact Analysis** | Removes the most common soundness bug class from the development loop at near-zero marginal cost. |

### Scenario 2: Pre-audit triage

| Aspect | Description |
|---|---|
| **Description** | A team about to commission a formal audit runs the linter first to clear trivial issues. |
| **Requirements** | The tool must run with zero annotations and report a triaged list of suspected under-constraints. |
| **Expected Outcome** | Trivial findings are fixed before the engagement, focusing paid audit time on deep semantic issues. |
| **Impact Analysis** | Reduces audit cost and turnaround, and complements rather than duplicates formal verification. |

### Scenario 3: Ecosystem-wide regression scan

| Aspect | Description |
|---|---|
| **Description** | The tool is run across existing public o1js gadget libraries to surface and upstream real findings. |
| **Requirements** | A maintained test corpus and a severity-grading convention. |
| **Expected Outcome** | Genuine bugs are reported and fixed via upstream pull requests; the corpus becomes a regression baseline. |
| **Impact Analysis** | Demonstrates concrete value, hardens shared dependencies, and seeds adoption. |

## Scope and Non-Goals

This section is deliberately explicit to avoid overclaiming.

**In scope**: constraint-system extraction, structural free-variable detection, o1js-specific lint rules, dynamic differential and metamorphic testing, source-location mapping, CLI and CI delivery.

**Out of scope**: full symbolic or SMT-based under-constraint proof of the Picus class; formal verification of semantic equivalence between in-circuit and out-of-circuit behavior; any protocol-layer or network-layer verification.

**Soundness and completeness of the method**: the structural pass is a sound necessary-condition check for the free-variable case, meaning it does not produce false assurances of safety for that class, but it is not complete and will not catch every under-constraint bug. Cases where a witnessed cell appears in gates yet remains under-determined require uniqueness-propagation reasoning (Ecne-style) or symbolic solving (Picus-class), which this tool does not attempt. The dynamic harness is best-effort and finds bugs, it does not prove their absence. These limits are stated plainly so that adopters understand the tool as a fast first pass, not a verification guarantee.

## Deliverables and Milestones

The work is scoped for a solo, part-time contributor on commodity hardware; it requires no heavy proving or large-memory solving.

- **Milestone 1 (prototype)**: Constraint-system extractor plus structural free-variable detector, exposed as a CLI, with a documented test corpus and at least one reproduced real finding in an existing public o1js gadget library.
- **Milestone 2 (developer tool)**: The o1js-specific lint rule set, source-location mapping, and a packaged CI action, with documentation and examples.
- **Milestone 3 (dynamic layer and hardening)**: The differential, metamorphic, and fault-injection harness; an ecosystem regression scan; a public writeup of findings; and upstream pull requests for any genuine bugs discovered.

Each milestone is independently demonstrable. Indicative funding follows Mina's existing bands (Exploration scale for Milestone 1, Builder scale across Milestones 2 and 3); exact figures and hour budgets are proposed at the RFP or grant-application stage.

## Open Issues and Discussion Points

1. Does the current o1js introspection API expose sufficient granularity for every custom gate and lookup, or are there gate families where the wiring alone is insufficient and a lower-level hook is needed?
2. How should lookups and complex custom gates (foreign-field, elliptic-curve, Poseidon, range-check) be modeled in the structural pass without false positives?
3. Should the tool's output align with or feed into a shared intermediate representation (such as Veridise's LLZK) to interoperate with downstream formal-verification tools?
4. What is the right initial lint rule set and severity-grading convention, and how should it be governed as o1js evolves?
5. How should the test corpus be assembled and maintained so that it serves as a credible regression baseline for the ecosystem?

## Related Work

This work sits at the application-circuit layer. It is distinct from the prior RFC-0010 ("Protocol Introspection and Verification Framework," now abandoned and archived), which targeted protocol-layer Coq formal verification and network monitoring. It is also distinct from, and complementary to, audit-grade formal verification such as Veridise's Picus and LLZK: those provide deep semantic guarantees for teams who engage them, while this tool provides fast, annotation-free, in-CI feedback for everyday gadget and application authors. Existing automated under-constraint tools (Picus, Ecne, korrekt, AC4) target R1CS, Circom, or Halo2's explicit tabular layout, none of which is o1js.

## Appendices

- A proof-of-concept extraction has been validated against o1js v2.15.0: `Provable.constraintSystem` returns a constraint-system summary including the full gate list, where each gate carries its wiring (`wires: { row, col }[]`) and coefficients. A properly constrained witness produces a gate that binds its cells; an unconstrained witness produces an empty gate set, confirming the structural signal is observable through the public API.
