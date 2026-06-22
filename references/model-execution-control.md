# Model Execution Control

This reference defines how different underlying model API services can call this Skill while keeping financial outputs stable and auditable.

## Control Principle

The model provider may change, but the decision system must keep three layers separate:

| Layer | Authority | Drift allowance |
| --- | --- | --- |
| Formula layer | Feishu Base formula readback for formal apply; V4 local core for draft/reconciliation | No free-form model reasoning |
| Evidence layer | Structured research snapshot with sources, collection time, and confidence | May update only when a new snapshot is recorded |
| Interpretation layer | Agent/model-generated analysis and report language | May vary, but must cite the same locked evidence and formula outputs |

Do not let the language model directly calculate or override payback, IRR, NPV, revenue share, project recommendation thresholds, or compliance gates.

## Required Runtime Metadata

Every Agent run should record:

- `model_provider`
- `model_name`
- `model_temperature`
- `model_top_p`
- `prompt_version`
- `skill_version`
- `model_profile`
- `model_version`
- `normalized_input_hash`
- `research_snapshot_hash`
- `local_model_output_hash`
- `base_output_hash` when Base readback exists
- `formula_authority`: `feishu_base_readback` or `v4_local_draft_only`

If model provider or model name is missing, the report must mark the run as not fully reproducible across model providers.

## Temperature Policy

Recommended values:

| Flow | Temperature | Top P | Notes |
| --- | ---: | ---: | --- |
| Formal apply/report | 0 to 0.2 | 1 | Use low variance for structured analysis and report generation |
| Draft/scenario discussion | 0 to 0.5 | 1 | Higher values are allowed only for exploratory language, not formulas |

If a formal run uses temperature above `0.2`, mark it as `manual_review_required`. In strict mode, block the run before returning a formal conclusion.

## Evidence Snapshot Rules

For the same property, different models can only be compared fairly when they use the same structured input and the same evidence snapshot.

A valid evidence snapshot must include:

- target property identity or address query
- search/OTA/map provider
- source URLs or platform names
- collection time
- competitor observations
- ADR and occupancy suggestions when used
- confidence labels
- manual confirmation items

If research status is missing or failed, the report must state that the evidence layer is not locked and that model outputs may differ in the interpretation layer.

## Reconciliation Rules

The Agent should compare local V4 outputs with Feishu Base readback when both exist.

- If outputs match within tolerance, mark the formula layer as reconciled.
- If any financial metric or project recommendation conflicts beyond tolerance, mark `manual_review_required`.
- In strict mode, block formal completion when reconciliation mismatches exist.

## Report Requirements

Formal or draft reports must show:

- control status
- formula authority
- model provider/name
- temperature/top_p
- prompt version
- structured input hash
- research snapshot hash
- V4 output hash
- Base output hash when available
- control warnings or blocking issues

This information belongs in an audit section. Do not expose secrets, API keys, Feishu tokens, cookies, or raw private credentials in the audit section.
