# Entropy Folding: Foundational Ontic Layer
Author: Anthony Paterson  
Version: 1.0-pre (2025-03-12)  
Repository: www.github.com/instance001/entropy-folding-foundational-frameworks  
License: AGPLv3

## Abstract
This paper clarifies the ontic substrate for Entropy Folding: what counts as a state, how states are grounded, and how entropy is measured without hidden priors. We separate representational issues (what observers record) from ontic claims (what exists for the system). The paper introduces explicit state schemas, observability constraints, and invariants that must hold before any entropy fold is meaningful. It also outlines methods to audit state definitions, avoid semantic leakage, and align ontic commitments across scales. All materials are released under AGPLv3 to enable open critique and reuse.

## Keywords
Entropy folding; ontology; state grounding; observability; semantic leakage; invariants; open-source AI.

## 1. Motivation
Entropy calculations are only as valid as the states they reference. Ambiguous or drifting state definitions can make entropy appear to fall while the underlying system becomes less understood. This paper therefore fixes the ontic layer first: enumerating state variables, observables, and invariants that make entropy accounting coherent.

## 2. Core framing
- **Ontic state `Ω_t`:** the minimal set of variables that exist for the system independent of any observer. Representations `R_t` are lossy views derived from `Ω_t`.
- **Observability:** a variable is admissible only if it is measurable or inferable with bounded error; otherwise it is treated as latent noise.
- **Invariant set `I`:** relationships among variables that must hold (e.g., conservation laws, symmetry constraints). Entropy metrics are computed with respect to `I`.
- **Semantic hygiene:** prevent representational shortcuts (labels, prompts, or heuristics) from being mistaken for ontic structure.

## 3. Ontic axioms for entropy folding
1. **Explicit schema:** list every variable, unit, and allowable range before computing entropy; unspecified variables live in a latent bucket.
2. **Observer independence:** ontic states do not depend on logging conventions. Changing file formats or prompts must not change `Ω_t`.
3. **Invariance first:** if an invariant in `I` is violated, entropy estimates are invalid until the violation is explained or repaired.
4. **Versioned ontologies:** schemas evolve through explicit versioning with migration notes; entropy time-series must be mapped across versions or invalidated.
5. **Symmetry audits:** check for hidden symmetries or degeneracies that collapse multiple states; adjust entropy calculations accordingly.

## 4. Sketch of formulation
Let `Ω_t` be the ontic state and `R_t = f(Ω_t)` be the representation. Entropy used for folding is:
```
H_fold = H(Ω_t | I)  ≈  H(R_t | I, ε_meas)
```
where `ε_meas` captures measurement noise. Folding operations are allowed only when `ε_meas` is bounded and the mapping `f` is documented.

## 5. Experimental and audit program
- **Schema validation:** publish JSON/YAML schemas for `Ω_t` and tests that assert ranges, units, and invariants.
- **Measurement error studies:** quantify `ε_meas` with repeated measurements; publish confidence intervals alongside entropy values.
- **Ontology drift detection:** track schema versions and report any discontinuities in entropy traces that coincide with schema updates.
- **Cross-scale mapping:** document how microstates aggregate into mesostates and macrostates; include loss functions for each aggregation step.

## 6. Applications
- Foundation models where token representations must be linked to latent variables without prompting artifacts.
- Embodied agents where sensor noise and calibration affect state certainty.
- Scientific simulations where conservation laws define valid state space.

## 7. Reproducibility and materials
- Derived from `../entropy_foundation_ontic/paper_v0.1.md`; raw slice remains for auditing.
- Include schemas and validation tests under AGPLv3; prefer human-readable formats (YAML/JSON) with checksumed releases.
- Publish any aggregation functions or encoders used to move between scales; include unit tests for invariants in `I`.

## 8. Citation
Paterson, Anthony (2025). “Entropy Folding: Foundational Ontic Layer.” www.github.com/instance001/entropy-folding-foundational-frameworks. AGPLv3.
