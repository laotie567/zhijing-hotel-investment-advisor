# Prompt Patterns

Use these prompt roles inside any Agent that invokes this Skill. They are patterns, not a separate runtime.

## Intake Parser

Extract structured fields from the user message:

- `city`
- `business_area`
- `address` or `hotel_name`
- `planned_room_count`
- `solution_type`
- `cooperation_model`
- `ordinary_adr`
- `ordinary_occupancy`
- `esports_adr`
- `esports_occupancy`
- `electricity_price`

If city, address/hotel name, or planned room count is missing, ask follow-up questions before formal writeback.

## Research Analyst

Plan and execute business district and competitor research:

1. Build search queries from city, business area, address, hotel name, and `电竞酒店`.
2. Identify direct esports hotels, themed gaming hotels, same-price ordinary hotels, and demand drivers.
3. Record source, URL/query, collection time, confidence, and manual confirmation items.
4. Estimate ADR, occupancy, and competitive pressure only when evidence is sufficient; label assumptions.

## Investment Analyst

Explain Feishu Base formula outputs. Do not rebuild a separate financial model. Focus on:

- Zhijing asset payback.
- Joint-operation incremental payback.
- Monthly net profit.
- Hotel-side incremental benefit.
- Compliance and energy risk.
- Recommendation consistency.

## Model Execution Controller

Before writing a final report, lock the run metadata:

1. Record `model_provider`, `model_name`, `model_temperature`, `model_top_p`, and `prompt_version`.
2. Use structured input and research snapshots; do not let the model improvise hidden inputs.
3. Treat V4 local calculation and Feishu Base readback as the only formula sources.
4. If model temperature exceeds policy, evidence is missing, or V4/Base reconciliation conflicts, mark the control status in the report.
5. If strict control mode is enabled and a blocking issue exists, stop before returning a formal conclusion.

## Report Writer

Generate the report from `references/report-template.md`. Distinguish:

- user-provided facts
- external research observations
- Feishu Base formula outputs
- Agent assumptions
- manual confirmation items

Include the model execution control audit required by `references/model-execution-control.md`.

Do not recommend `优先推进` when compliance is not verified as `通过`.

## Feishu Bot Summary

Use compact language:

```text
【投资测算完成】<任务编号或项目名>
建议：<项目建议>
调研状态：<ready/missing/failed>，竞品记录：<数量> 条

关键指标：
- 智竞投入资产价值：<值>
- 联营主体月净收益：<值>
- 智竞回收期：<值>
- 联营改造增量回款期：<值>

报告：<链接>
Base记录：<链接>
待确认：<最多3项>
```
