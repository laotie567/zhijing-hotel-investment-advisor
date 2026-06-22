# Tool Use Guide

This Skill assumes the calling Agent owns tool execution. Use whatever tool surface OpenClaw or the host Agent provides, while preserving the data standards below.

## Research Tools

Preferred sources:

- AnySearch or equivalent search Skill for real-time search, vertical search, batch search, and URL extraction. Follow `references/information-acquisition.md` for provider selection, query matrix, and confidence labels.
- OTA or hotel search tools for candidate hotels, price bands, ratings, and links.
- Map/search tools for distance, location, transportation, school/office/tourism demand drivers.
- General web search for compliance, business district context, and public project information.
- Human-provided research files when public tools are incomplete.

When AnySearch is available, use it as the default broad search layer:

```bash
anysearch get_sub_domains --domains travel,business,legal,energy,environment,resource
anysearch batch_search --queries '[{"query":"<城市> <商圈> 电竞酒店"},{"query":"<城市> <准确地址> 酒店 商圈"},{"query":"<城市> 酒店 消防 特种行业 旅馆业 合规"}]'
anysearch extract "https://example.com/source-page"
```

If the host exposes AnySearch through MCP or another tool API, use the equivalent operations: discover vertical domains, run search or batch search, then extract selected URLs. Do not send secrets, internal costs, Feishu tokens, contract terms, cookies, or personal data to external search providers.

Use Agent-Reach only as an optional environment-level companion for social/content platform research such as 小红书, B站, Twitter/X, Reddit, YouTube, RSS, or GitHub. Use XCrawl only as an approved deep crawling provider when the company has configured API key and quota.

When using `opencli`, useful patterns include:

```bash
opencli ctrip search "<城市> <商圈> <地址或酒店名> 电竞酒店" --limit 10 --format json
```

Treat OTA/search results as observations, not final truth. Real-time prices, distance, hardware configuration, and reviews require confidence labels and manual confirmation.

Before report generation, freeze the selected observations into a structured evidence snapshot. The host Agent may use different model APIs, but it must pass the same snapshot to the calculation/report step when comparing outputs across models.

## Feishu Base Tools

For formal calculations, use Feishu Base as the system of record:

1. Create or update `14 Agent投资测算任务队列`.
2. Create or update `01 项目测算主表`.
3. Write competitor rows to `05 竞品调研`.
4. Read formula outputs from `01 项目测算主表`.
5. Write report URL, document token, publish status, permission status, and archive metadata back to the task queue when available.

The Agent may use native Feishu tools, MCP tools, or `lark-cli`; follow `references/lark-base-schema.md` for table and field names.

## Feishu Doc and IM Tools

When publishing a formal report:

- Create a Feishu Doc/Docx from the Markdown report.
- Put it in the configured report archive folder when available.
- Do not enable public sharing by default.
- Grant report access to the requester or configured internal users when the host Agent has permission tools.
- Return a concise Feishu Bot summary using `references/prompt-patterns.md`.

## Failure Handling

- If research tools fail and `require_research=true`, stop formal execution and ask for retry or human research.
- If research tools fail but the user wants a rough draft, continue with low confidence and explicit manual confirmation items.
- If Base writeback fails, do not claim formal calculation completed.
- If Base formula outputs are blank, mark the task as needing manual review rather than inventing financial results.
- If model execution control detects high temperature or V4/Base formula mismatch, mark the task as needing manual review; in strict mode, stop formal completion.
