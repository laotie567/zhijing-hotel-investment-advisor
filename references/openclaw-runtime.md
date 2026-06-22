# OpenClaw Agent Integration

This reference defines how an OpenClaw Agent should use this Skill. The Skill is not a daemon, Bot service, or standalone runtime.

## Responsibility Boundary

OpenClaw Agent owns:

- Feishu Bot event receiving.
- Conversation state and follow-up questions.
- Tool selection and execution.
- Search, OTA, map, crawler, and data-analysis plugins.
- Feishu Base, Doc, Drive, and IM tools.
- Scheduling, retries, permissions, logging, and deployment.

This Skill owns:

- Investment-evaluation workflow.
- Required input fields and follow-up rules.
- Feishu Base field mapping and writeback standards.
- Competitor and business district research standards.
- Compliance and energy risk standards.
- Formula interpretation rules.
- Report and Bot summary structure.

## Recommended Agent Flow

1. Receive a user message from Feishu Bot or another channel.
2. Invoke this Skill when the message concerns hotel joint-operation investment evaluation.
3. Extract structured input using `references/prompt-patterns.md` and `references/field-human-vs-ai.md`.
4. Ask follow-up questions if city, address/hotel name, or planned esports-room count is missing.
5. Use available research tools according to `references/tool-use.md`.
6. Write formal calculation inputs to Feishu Base according to `references/lark-base-schema.md`.
7. Read formula outputs from Feishu Base.
8. Interpret results using `references/investment-formulas.md`.
9. Generate model execution control metadata according to `references/model-execution-control.md`.
10. Generate the full report using `references/report-template.md`.
11. Publish the report to Feishu Doc when available.
12. Reply to the user with a compact Feishu Bot summary.

## Model API Metadata

When the host Agent uses an external model API, pass these fields into the Skill runtime or record them in the report audit:

- `model_provider`
- `model_name`
- `model_temperature`
- `model_top_p`
- `prompt_version`
- `strict_controls` when formal completion should stop on blocking control issues

Use low-temperature settings for formal reports. The model may draft language, but formulas, thresholds, Base readback, and reconciliation rules stay outside free-form model control.

## Task Queue States

Use these states when writing `14 Agent投资测算任务队列`:

- `待补充信息`
- `待处理`
- `调研中`
- `测算中`
- `报告生成中`
- `已完成`
- `失败`
- `人工复核中`

## Formal Calculation Persistence

Formal calculations should persist:

- Raw input.
- Parsed fields.
- Research result and sources.
- Base project record ID.
- Competitor record IDs.
- Report URL.
- Report document token.
- Report archive folder URL and folder token.
- Report publish status and permission status.
- Skill version.
- Model provider/name, prompt version, temperature/top_p, evidence snapshot hash, and formula-output hashes.
- Error details when failed.

## Security

- Do not store Feishu app secrets, user tokens, cookies, or API keys in the Skill.
- Use the host Agent's secret manager, environment variables, or authorized Feishu tools.
- Do not expose internal costs, internal notes, tokens, or other projects' data in user-facing reports.
- Restrict production Bot access to authorized internal employees.
