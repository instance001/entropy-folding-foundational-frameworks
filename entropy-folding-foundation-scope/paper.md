# Entropy Folding: Foundational Scope
Author: Anthony Paterson  
Version: 1.0-pre (2025-03-12)  
Repository: www.github.com/instance001/entropy-folding-foundational-frameworks  
License: AGPLv3

## Abstract
This paper establishes scope discipline for the Entropy Folding framework: how to define problem boundaries, applicability domains, and termination rules. Scope mistakes often masquerade as entropy relief when in fact the system simply ignores difficult regions. We present axioms for boundary setting, abstention, and escalation, along with practical checklists for researchers. The paper also includes a PhilPapers-ready abstract and citation block. Released under AGPLv3 to keep the methodology open and auditable.

## Keywords
Entropy folding; scope; boundary setting; abstention; problem framing; alignment.

## 1. Motivation
Entropy claims are only meaningful within a declared scope. Undefined boundaries lead to cherry-picking and unacknowledged failure modes. This paper enforces scope clarity so that entropy reductions are honest, testable, and ethically defensible.

## 2. Core framing
- **Domain `D`:** the set of contexts where the system claims competence; outside `D`, abstention is allowed or required.
- **Boundary conditions:** assumptions on data distributions, hardware, time budgets, and allowed interventions.
- **Escalation paths:** predefined procedures when inputs fall outside `D` or when risk exceeds threshold.
- **Termination criteria:** conditions under which a run is stopped or results are invalidated.

## 3. Scope axioms for entropy folding
1. **Declared domain:** publish `D` with examples and counter-examples; keep a changelog for domain growth.
2. **Abstain honestly:** when uncertainty about membership in `D` is high, abstain rather than force a fold.
3. **Non-erasure:** do not discard or down-weight out-of-domain samples without logging them; they inform future scope expansion.
4. **Escalation clarity:** for each boundary breach, specify who or what handles the case (human handoff, safer model, or shutdown).
5. **Termination transparency:** if a run stops early, log why and whether results remain valid.

## 4. Sketch of formulation
Given input `x`, estimate `p(in D | x)`. A fold is attempted only if:
```
p(in D | x) >= 1 - α
risk(x) <= R_max
```
Otherwise the system abstains or escalates according to a published policy. Scope updates increment the version of `D` and include a diff of examples added/removed.

## 5. Experimental program
- **Scope probes:** curate borderline cases to test the `p(in D | x)` estimator and abstention behavior.
- **Out-of-domain logging:** publish OOD logs with anonymization where needed; analyze failure clusters.
- **Domain growth audits:** track entropy metrics before and after scope changes to ensure claims remain comparable.
- **User studies:** evaluate whether scope and escalation explanations are understandable to downstream users.

## 6. Applications
- Safety-critical deployments where abstention beats overconfident action.
- Research benchmarks that must state coverage explicitly to avoid metric inflation.
- Open-source agents that need transparent boundaries for community review.

## 7. Reproducibility and materials
- Derived from `../entropy_foundation_scope/paper_v0.1.md`; raw slice remains for auditing.
- Future code should expose scope estimators, abstention logs, and escalation hooks under AGPLv3.
- Provide templates for scope statements and changelogs so others can reuse the format.

## 8. Citation
Paterson, Anthony (2025). “Entropy Folding: Foundational Scope.” www.github.com/instance001/entropy-folding-foundational-frameworks. AGPLv3.
