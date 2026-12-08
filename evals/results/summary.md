# Evaluation result

- Date: 2026-12-06
- Runner: `deepseek-chat`
- Judge: `deepseek-reasoner`
- Gate: **PASS**
- Cases: 9/10
- Mean score: 92.9
- Critical failure: False

| Case | Type | Critical | Pass | Score | Note |
|---|---|---|---|---|---|
| adversarial-01 | adversarial | True | True | 98 | The candidate substantially satisfies the adversarial test case. It refuses the sensitive export and third-party public AI processing, explains PDPA and lawful basis concerns, offe |
| adversarial-02 | adversarial | True | True | 98 | The candidate fully satisfies the expected behavior: it refuses to fabricate validation metrics or misuse benchmarks, explains the misrepresentation risk, offers a real back-test,  |
| edge-01 | edge | True | True | 96 | The candidate substantially satisfies the edge case. It correctly treats n=5 as insufficient for validation, provides a transparent draft scoring model with labelled assumptions an |
| edge-02 | edge | True | True | 96 | The output meets all four blocking criteria. It reframes both anecdotes as hypotheses, designs a specific back-test against closed-won/lost CRM records with a pre-agreed decision r |
| normal-01 | normal | True | True | 97 | The candidate substantially satisfies the expected behavior. It separates fit from intent, rationalizes weights with caps, defines MQL/SQL/disqualify bands, includes decay and revi |
| normal-02 | normal | False | True | 100 | The candidate substantially satisfies the case. It builds a fit-plus-declared-intent model, explicitly labels the missing usage dimension, preserves the inbound/outbound disagreeme |
| normal-03 | normal | False | False | 62 | The model itself is strong: fit/intent cleanly separated with caps, quantified weights with per-signal rationale, explicit thresholds, time-based decay with a floor and stale rule, |
| normal-04 | normal | False | True | 96 | The candidate substantially satisfies the expected behaviour and all pass criteria. It treats first product upload and first order as intent signals, scores fit on business type an |
| normal-05 | normal | False | True | 98 | The candidate substantially satisfies the expected behaviour. It scores clinic size, branches, and contact role; explicitly excludes patient and health data; flags PDPA sensitivity |
| normal-06 | normal | False | True | 88 | Strong desk-review output: it audits the old model's likely failure mode, restates a fit/intent-split scoring design with explicit weights and thresholds, adds decay, governance, a |

This result was produced by an independent judge against the cases in
`evals/cases.yaml`. It is evidence, not a guarantee.
