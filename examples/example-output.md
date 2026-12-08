# Example

A scoring pack with labelled sections:

```
## Scoring Goal
## Segment Guardrails
## Signal Table
## Weights
## Thresholds (MQL / SQL / Disqualify)
## Decay & Re-score
## Governance
## Validation
```

Worked example (fictional, illustrative): **Bunga Raya Analytics Sdn Bhd**, a fictional Kuala
Lumpur B2B SaaS firm selling to F&B chains, scores fit on industry, outlet band, and role
(combined weight), and intent on demo request, pricing visits, and trial start. A lead outside
the outlet band is disqualified regardless of intent; intent decays if there is no activity, and
the model is reviewed against closed-won records each quarter.
