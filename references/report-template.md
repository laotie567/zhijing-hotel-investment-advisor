# Investment Advisory Report Template

Use this structure for formal reports.

## Report Header

```markdown
# 智竞未来酒店联营投资决策参谋报告

项目：<酒店名称或地址>
城市/商圈：<城市> / <商圈>
报告时间：<YYYY-MM-DD HH:mm>
Skill 版本：<version>
数据口径：飞书 Base 投资测算模型
运行控制：<control_status> / <formula_authority> / <control_policy_version>
```

## 1. 执行摘要

Include:

- Project recommendation.
- One-sentence rationale.
- Biggest opportunity.
- Biggest risk.
- Whether manual review is required.

## 2. 用户输入与结构化结果

Table:

| 字段 | 值 | 来源 | 置信度 |
| --- | --- | --- | --- |

## 3. 地址与商圈判断

Include:

- Location summary.
- Demand drivers.
- Traffic/accessibility.
- Business district quality.
- Suitability for esports hotel demand.

## 4. 竞品调研

Include:

| 竞品 | 距离 | 价格/ADR | 评分 | 评论数 | 配置摘要 | 压力判断 | 来源 |
| --- | --- | ---: | ---: | ---: | --- | --- | --- |

Then summarize:

- Price band.
- Direct competitor count.
- Competitive pressure index.
- ADR assumption.
- Occupancy assumption.

## 5. 测算假设

Include:

- Planned esports rooms.
- 5060/5070 seat count.
- ADR and occupancy.
- Revenue assumptions.
- Cost assumptions.
- Revenue share assumptions.
- Unknowns.

## 6. V4 本地草算结果

Include local V4 model version, profile, draft metrics, and Base reconciliation status. State clearly that local V4 results are draft/reconciliation evidence unless formal Base readback is available.

## 7. Base 公式读回结果

Read values from Feishu Base.

The `解读` column must explain the business meaning of each metric. Do not fill every row with a generic statement such as "use Base formula as source of truth"; the report already declares the data口径 elsewhere.

| 指标 | 结果 | 解读 |
| --- | ---: | --- |
| 智竞投入资产价值 | <value> | <interpretation> |
| 电竞房月收入 | <value> | <interpretation> |
| 月度经营成本 | <value> | <interpretation> |
| 联营主体月净收益 | <value> | <interpretation> |
| 智竞月收益 | <value> | <interpretation> |
| 酒店月收益 | <value> | <interpretation> |
| 智竞投入资产回收期(月) | <value> | <interpretation> |
| 联营改造增量回款期(月) | <value> | <interpretation> |
| 项目建议 | <value> | <interpretation> |

## 8. 模型运行控制与审计

Include:

| 控制项 | 当前值 | 说明 |
| --- | --- | --- |
| 控制状态 | <locked/controlled_with_warnings/manual_review_required> | Whether the run can be reproduced and trusted without manual review |
| 公式权威层 | <feishu_base_readback/v4_local_draft_only> | Formal apply must use Base readback |
| 模型 API | <provider/model> | Underlying model service used by the host Agent |
| temperature / top_p | <temperature/top_p> | Must follow the temperature policy |
| Prompt 版本 | <prompt_version> | Locks the instruction protocol |
| 结构化输入 Hash | <hash> | Fingerprint of normalized inputs |
| 调研证据 Hash | <hash> | Fingerprint of research evidence snapshot |
| V4 输出 Hash | <hash> | Fingerprint of local formula output |
| Base 输出 Hash | <hash> | Fingerprint of Base readback output |

List all control warnings or blocking issues. If there is a reconciliation mismatch or temperature-policy violation, mark the report as requiring manual review.

## 9. 智竞视角判断

Discuss:

- Asset payback.
- Operating upside.
- Resource pressure.
- Whether worth business development priority.

## 10. 酒店方视角判断

Discuss:

- Incremental return versus ordinary-room baseline.
- Renovation burden.
- Potential impact on existing business.

## 11. 合规、能源与物业风险

Table:

| 风险项 | 当前判断 | 影响 | 是否需人工确认 |
| --- | --- | --- | --- |

## 12. 项目建议与推进策略

Allowed recommendations:

- 优先推进
- 谨慎推进
- 待合规核验
- 暂缓
- 不建议

Include next actions:

- What to verify next.
- Who should follow up.
- What data will change the conclusion.

## 13. 待人工确认事项

List required confirmations:

- 合规状态。
- 电力容量。
- 房间数量和房型方案。
- 原普通房 ADR/入住率。
- 酒店改造投入。
- 合同分成比例.

## 14. 数据来源

List:

- Search queries.
- Source URLs.
- OTA/platform observations.
- Feishu Base record links.
- Collection time.
- Model execution control status and fingerprints.

## Feishu Bot Summary

Use this compact message for Bot reply:

```text
【投资测算完成】<项目名称>
建议：<项目建议>
核心原因：<一句话>

关键指标：
- 智竞投入资产价值：<value>
- 联营主体月净收益：<value>
- 智竞回收期：<value>个月
- 联营改造增量回款期：<value>个月
- 竞争压力：<low/medium/high>
- 合规状态：<status>

报告：<doc_url>
Base记录：<base_record_url>
待确认：<top 3 confirmation items>
```
