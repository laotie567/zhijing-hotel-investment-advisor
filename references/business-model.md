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

## V4 Model Profiles

Use a versioned model profile instead of mixing formulas from different cooperation contracts.

### `standard_joint_operation_30_60_10`

Default profile for general stock-hotel screening and Feishu Base project-pool triage.

- Default share ratios: Zhijing 30%, hotel owner 60%, partner 10%.
- Core time grain: monthly.
- Key outputs: Zhijing asset payback, ordinary-room opportunity cost, incremental conversion payback, risk-gated project recommendation.
- Best for: early leads, projects without a signed contract, mobile quick intake, business-development prioritization.

### `contract_net_50_50_qingbaijiang`

Contract-specific profile for the Qingbaijiang/KaiBin-style 50:50 net-distribution contract.

- Public operating costs are deducted before distribution.
- Zhijing and owner then each bear their own dedicated OpEx.
- Core time grain: annual plus 6-year cash-flow sequence.
- Key outputs: annual cash flow, payback with reset cost, IRR, NPV, breakeven OCC, exit-redline OCC margin.
- Best for: contract-specific investment review and board-style financial analysis.

The two profiles may share defaults such as cloud-box unit price and net-fee unit price, but their distribution logic and decision thresholds are different.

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

6. Local draft calculation and Base outputs must reconcile.
   - The local V4 calculation core can produce draft and testable outputs.
   - Feishu Base remains the system of record for formal applied tasks.
   - If local V4 outputs conflict with Base formula readback, mark the case as requiring manual review.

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
4. For `standard_joint_operation_30_60_10`: 智竞投入资产回收期 <= 9 months AND 能源风险评分 >= 70 AND 竞争压力指数 <= 70 => `优先推进`
5. For `standard_joint_operation_30_60_10`: 智竞投入资产回收期 <= 16 months => `谨慎推进`
6. For `contract_net_50_50_qingbaijiang`: 智竞含重置回收期 <= 3 years AND IRR >= 20% AND 能源风险评分 >= 70 AND 竞争压力指数 <= 70 => `优先推进`
7. For `contract_net_50_50_qingbaijiang`: 智竞含重置回收期 <= 4.5 years => `谨慎推进`
8. Otherwise => `暂缓`

## Decision Language

Reports should avoid over-certainty. Prefer:

- "基于当前公开数据和用户输入，建议..."
- "该结论依赖以下待确认假设..."
- "若合规/能源/房型条件确认后发生变化，应重新测算。"
