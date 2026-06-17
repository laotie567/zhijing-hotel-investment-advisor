# Competitor Research Standard

## Goal

Estimate market opportunity and competitive pressure around a hotel property for esports hotel conversion.

## Research Radius

Default radius:

- Core urban business district: 1-3 km.
- University/office park/suburban district: 3-5 km.
- Tourism destination: include transportation corridor and core attraction area.

Adjust radius when the user specifies a meaningful local商圈.

## Competitor Types

Classify competitors:

1. Direct esports hotel competitors.
2. Gaming-room themed hotels.
3. Ordinary hotels with similar price band.
4. High-quality budget/midscale hotels that constrain ADR.
5. Nearby entertainment, school, office, tourism demand drivers.

## Required Data Per Competitor

For each meaningful competitor, collect when available:

- Name.
- Address or area.
- Distance from target property.
- Platform/source.
- Room type.
- Price/ADR observation.
- Rating.
- Review count.
- Esports configuration summary.
- Whether it is a direct competitor.
- Data collection time.
- Source URL or search query.
- Confidence.

## Competitive Pressure Index

Use 0-100:

- 0-30: low pressure.
- 31-60: moderate pressure.
- 61-80: high pressure.
- 81-100: severe pressure.

Factors:

- Number of direct esports hotel competitors.
- Distance and overlap with target demand.
- Competitor price advantage.
- Competitor rating/review strength.
- Hardware/configuration strength.
- Local demand density.
- Whether target hotel has location or operational advantages.

## ADR Estimation

Estimate电竞ADR using:

- Direct esports room price band.
- Ordinary hotel price band uplift.
- Target hotel's current ordinary ADR.
- Room type, machine configuration, and商圈 strength.

Always label estimated ADR as assumption if not user-provided.

## Occupancy Estimation

Estimate电竞入住率 using:

- Business district demand.
- Hotel baseline occupancy if provided.
- Competitor demand signals.
- Seasonality if known.
- OTA rating and operation capability.

Always label estimated occupancy as assumption if not user-provided.

## Output Summary

Competitor research should produce:

- `竞品摘要`
- `价格带判断`
- `电竞ADR建议`
- `电竞入住率建议`
- `竞争压力指数建议`
- `主要机会`
- `主要风险`
- `需要人工复核的数据`

Do not invent exact OTA data. If data is inferred from search snippets or partial public data, mark confidence as medium or low.

