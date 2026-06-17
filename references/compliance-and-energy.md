# Compliance and Energy Risk Reference

## Compliance Principle

Compliance is a gate before financial attractiveness. A financially attractive project cannot be recommended as `优先推进` if compliance is not verified.

## Required Compliance Checks

- 特种行业许可证。
- 消防验收/消防安全。
- 电竞房未成年人禁入提示。
- 实名登记与同行人管理。
- OTA 页面显著提示。
- 网络安全与设备日志。

## Compliance Status

Allowed project-level statuses:

- `通过`
- `待核验`
- `不通过`

Default to `待核验` when not verified.

If any veto item is confirmed not passing, use `不通过`.

## Energy and Property Conditions

Collect when available:

- 电费单价。
- 是否独立电表。
- 能源费是否公摊。
- 电力容量是否满足。
- 宽带是否可升级。
- 弱电/布线改造难度。
- 物业施工限制。
- 房间面积、承重、散热、噪音等条件。

## Energy Risk Interpretation

Use:

- High score / low risk: independent metering, reasonable electricity price, sufficient power capacity, network upgrade feasible.
- Medium score / uncertain risk: some data missing, but no obvious blockers.
- Low score / high risk: high electricity price, shared energy with unclear allocation, insufficient power capacity, weak network upgrade conditions.

Do not mark energy as confirmed safe without human/property confirmation.

## Report Language

Use:

- "当前能源条件待核验"
- "若电力容量不足，可能影响机位规模或改造成本"
- "若能源公摊无法拆分，联营结算和收益测算需谨慎"

Avoid:

- "合规已通过" unless verified.
- "电力完全满足" unless confirmed.

