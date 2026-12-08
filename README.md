# Lead Scoring Designer

Design a transparent, editable lead scoring model with fit and intent signals, weights, thresholds, and MQL/SQL definitions.

## What it does

Most teams do not have a lead scoring model; they have a hunch plus a "hot lead" label. Sales
chases whoever shouted loudest while well-fit accounts sit untouched. This skill designs a
**transparent, editable model**: fit signals from the ideal customer profile, intent signals from
behaviour, weights, thresholds, and definitions for MQL and SQL. Every signal and weight carries
a rationale, so the model can be challenged and tuned rather than trusted blindly.

## When to use

**Use when:**
- The team cannot agree on what makes a lead "hot".
- Sales and marketing disagree about MQL quality.
- Usable fit and intent fields exist but no model uses them.
- The team is buying a scoring tool and needs its own model first.
- An existing score needs review because win rates changed.

**Do not use when:**
- The segment or ICP is undefined; run `icp-builder` first.
- The user wants routing or SLA assignment. Use `lead-routing-rules`.
- The records are untrustworthy; clean them with `crm-data-cleanup`.
- The user wants a black-box score. Refuse; explainability is required.

Trigger phrases: "design a lead scoring model", "what makes a lead qualified", "our MQLs are
bad", "score our leads".

## Works with

Claude Code, OpenAI Codex, OpenCode, and any Agent Skills-compatible tool.

## Install

This is a text-only Agent Skill. It needs no API keys, scripts, or services.

| Tool | User-level install | Project-level install |
|---|---|---|
| Claude Code | `~/.claude/skills/lead-scoring-designer` | `.claude/skills/lead-scoring-designer` |
| OpenAI Codex | `~/.agents/skills/lead-scoring-designer` | `.agents/skills/lead-scoring-designer` |
| OpenCode | `~/.config/opencode/skills/lead-scoring-designer` | `.opencode/skills/lead-scoring-designer` |
| Other Agent Skills tools | your tool's skills directory | your project's skills directory |

### Claude Code

```bash
git clone https://github.com/Kohimedia/lead-scoring-designer.git ~/.claude/skills/lead-scoring-designer
```

### OpenAI Codex

```bash
git clone https://github.com/Kohimedia/lead-scoring-designer.git ~/.agents/skills/lead-scoring-designer
```

Older Codex builds read `~/.codex/skills/lead-scoring-designer` instead. If Codex does not
detect the skill, enable skills in `~/.codex/config.toml`:

```toml
[features]
skills = true
```

### OpenCode

```bash
git clone https://github.com/Kohimedia/lead-scoring-designer.git ~/.config/opencode/skills/lead-scoring-designer
```

### Other agents

Place this folder wherever your agent loads `SKILL.md` files. The skill is
model-agnostic and follows the Agent Skills standard.

## Example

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

## What's inside

- `SKILL.md` — the skill instructions.
- `references/sources.md` — sources used, with dates.
- `examples/example-output.md` — a worked example.
- `evals/cases.yaml` — 10 evaluation cases.

## Evaluation

This skill ships with 10 cases: 6 normal, 2 edge, 2 adversarial. See
`evals/README.md` and `evals/results/summary.md`.

Status: passed 9/10 cases (mean score 92.9) on 2026-12-06.

## Regional notes

Malaysia-first: use Malaysian industry categories, states, and RM deal bands. B2B buying often
mixes an owner with an operations lead; score the role, not the person's background.

PDPA: score only personal data needed for prioritisation, minimise fields, and never score on
sensitive personal data or protected characteristics. Do not export personal data to a
third-party model without a lawful basis; redact identifiers first.

**Portability notes (SEA):** industry codes, data-protection law, and buying norms change by
country; keep the method and swap local references.

## License

MIT. Maintained by Kohi Media (Kohimedia on GitHub).
