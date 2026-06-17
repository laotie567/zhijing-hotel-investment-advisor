# Business Model Reference

## Business Context

Zhijing Future cooperates with operating stock hotels, not greenfield hotels. The goal is to convert part of an existing hotel's ordinary rooms into esports hotel rooms through joint operation.

The model must answer two questions at the same time:

1. Is the project attractive for Zhijing Future's asset contribution?
2. Is the conversion attractive for the hotel owner relative to ordinary-room opportunity cost?

## Cooperation Modes

Supported cooperation modes:

- `轻改电竞房`
- `联名楼层`
- `店中店`
- `深度联营`

Supported technical方案:

- `云电脑`
- `实体机`
- `混合`

## Model Principles

1. Stock-hotel baseline matters.
   - Compare esports-room incremental contribution against ordinary-room contribution.
   - Do not judge only by esports-room gross revenue.

2. Zhijing asset value and cash cost are different.
   - External cooperation uses `智竞投入资产价值`.
   - Internal cash cost may be a later private model and must not replace external asset-value口径.

3. Network and cloud fees are monthly operating costs.
   - They reduce monthly net profit.
   - They are not one-time investment.

4. Energy is an admission/risk dimension.
   - Electricity price, energy sharing, and power capacity affect risk scoring.
   - They are not currently direct deductions in the standard monthly net profit formula.

5. Compliance is ahead of financial attractiveness.
   - If compliance is not verified, the project cannot be treated as clearly recommended.
   - If compliance fails, the project is not recommended regardless of financial output.

## Project Recommendation Labels

Allowed labels:

- `优先推进`
- `谨慎推进`
- `待合规核验`
- `暂缓`
- `不建议`

## Recommendation Order

Use this order:

1. 合规状态为 `不通过` => `不建议`
2. 合规状态不是 `通过` => `待合规核验`
3. 联营主体月净收益 <= 0 => `不建议`
4. 智竞投入资产回收期 <= 9 months AND 能源风险评分 >= 70 AND 竞争压力指数 <= 70 => `优先推进`
5. 智竞投入资产回收期 <= 16 months => `谨慎推进`
6. Otherwise => `暂缓`

## Decision Language

Reports should avoid over-certainty. Prefer:

- "基于当前公开数据和用户输入，建议..."
- "该结论依赖以下待确认假设..."
- "若合规/能源/房型条件确认后发生变化，应重新测算。"

