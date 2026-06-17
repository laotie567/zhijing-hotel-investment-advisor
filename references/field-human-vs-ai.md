# Field Ownership and Input Rules

## Field Categories

| Category | Meaning | Examples |
| --- | --- | --- |
| User-provided | Must come from the employee/user if known | city, address, planned esports-room count |
| AI-researched | Can be gathered from search, map, OTA, public sources | competitor price, ratings, distance |
| AI-estimated | Can be estimated but must be labeled as assumption | esports ADR, occupancy, competitive pressure |
| Base-calculated | Must be read from Feishu Base formulas | payback periods, monthly net profit, project recommendation |
| Manual-confirmation | Must be verified by human before final investment decision | compliance, power capacity, contract口径 |

## Minimum Formal Inputs

Required before formal writeback:

- `城市`
- `地址` or `酒店名称`
- `计划改造电竞房间数`

If any are missing, ask follow-up questions.

## Recommended Inputs

- `商圈`
- `准确门牌号`
- `酒店现有房间数`
- `合作模式`
- `方案类型`
- `原普通ADR`
- `原普通入住率`
- `电竞ADR`
- `电竞入住率`
- `电费单价`
- `能源费是否公摊`
- `电力容量是否满足`
- `酒店一次性改造投入`
- `是否有特种行业许可`
- `消防和网络安全情况`

## Follow-up Question Priority

Ask in this order:

1. "这个项目计划改造多少间电竞房？"
2. "酒店准确地址或门牌号是什么？"
3. "倾向云电脑、实体机还是混合方案？如果不确定，我可以按云电脑/混合做初步假设。"
4. "是否知道原普通房 ADR 和入住率？不知道的话我会用周边公开信息估算。"
5. "是否有独立电表、电费单价、电力容量信息？不知道的话先标记待核验。"

Do not ask more than 3 consecutive question rounds unless the user requests precision.

## AI Estimation Rules

Allowed with source/confidence label:

- 商圈描述
- 客群结构
- 周边酒店价格带
- 周边电竞酒店价格带
- 竞争压力指数建议
- 电竞ADR建议
- 电竞入住率建议

Not allowed as final facts without human confirmation:

- 合规状态为通过
- 消防验收通过
- 特种行业许可有效
- 电力容量满足
- 合同分成比例
- 酒店一次性改造投入
- 智竞内部真实现金成本

## Base Calculated Fields

Do not manually write:

- `测算房间数`
- `总机位`
- `智竞投入资产价值`
- `电竞房月收入`
- `月度经营成本`
- `联营主体月净收益`
- `智竞月收益`
- `酒店月收益`
- `智竞投入资产回收期(月)`
- `联营改造增量回款期(月)`
- `能源风险评分`
- `项目建议`

