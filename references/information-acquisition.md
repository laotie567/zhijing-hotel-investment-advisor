# Information Acquisition Standard

This reference defines how the calling Agent should acquire, mine, and validate external information for Zhijing hotel joint-operation investment evaluation.

The Skill does not own third-party credentials or run a crawler service. The calling Agent executes available tools and follows this standard for source selection, evidence quality, and fallback behavior.

## 1. Default Provider Decision

Use AnySearch as the preferred general information acquisition layer when the host Agent has `anysearch` Skill, AnySearch CLI, or an equivalent AnySearch tool available.

Use AnySearch for:

- General web search about a target property, hotel name, address, business district, and surrounding demand.
- Vertical search for travel, business, legal, energy, environment, resource, finance, or social-media adjacent topics.
- Batch search across several research questions in one step.
- URL extraction when search results point to useful pages and the Agent needs page-level evidence.

Do not embed AnySearch API keys, copied scripts, or service credentials in this Skill. Keys belong to the host Agent or runtime environment.

## 2. Query Matrix For Investment Research

Run a targeted query set instead of one broad search. Adapt the exact wording to the user's city, address, business district, and hotel name.

| Research question | Suggested query shape | Preferred domain |
| --- | --- | --- |
| Target property identity | `<城市> <准确地址> <酒店名或物业名>` | general/resource |
| Business district demand | `<城市> <商圈> 客流 商业 办公 旅游 大学` | business/travel |
| Esports hotel competitors | `<城市> <商圈> 电竞酒店` and `<城市> <地址附近> 电竞酒店` | travel/business |
| Hotel price band | `<城市> <商圈> 酒店 价格 评分` | travel |
| Transport and demand drivers | `<城市> <地址> 地铁 机场 火车站 商场 学校 写字楼` | general/resource |
| Compliance and permits | `<城市> 酒店 消防 特种行业 旅馆业 电竞酒店 合规` | legal/resource |
| Energy and power risk | `<城市> 酒店 用电 容量 电费 商业电价` | energy/environment |
| Public reputation | `<酒店名> 评价 投诉` and `<商圈> 电竞酒店 评价` | social_media/general |

For formal reports, keep at least one source per major claim whenever available: target property, competitor set, price band, demand driver, and risk item.

For cross-model consistency, persist the final research payload as an evidence snapshot before report writing. Different model APIs may search or summarize differently; only a locked evidence snapshot makes their downstream analysis comparable.

## 3. AnySearch Usage Rules

When using AnySearch:

1. Prefer vertical search for domain-specific questions.
2. Call `get_sub_domains` before vertical searches and cache the result during the session.
3. Use `batch_search` for multi-topic research. Include one general query plus domain-specific queries when unsure.
4. Use `extract` only for URLs that look relevant enough to support a claim.
5. Do not send secrets, internal cost data, Feishu tokens, private contract terms, personal data, or cookies to AnySearch.

Typical command shapes:

```bash
anysearch get_sub_domains --domains travel,business,legal,energy,environment,resource
anysearch batch_search --queries '[{"query":"<城市> <商圈> 电竞酒店"},{"query":"<城市> <准确地址> 酒店 商圈"},{"query":"<城市> 酒店 消防 特种行业 旅馆业 合规"}]'
anysearch extract "https://example.com/source-page"
```

If the runtime exposes AnySearch through MCP or another tool surface instead of CLI, preserve the same intent: discover vertical domains, search, batch search, then extract selected URLs.

## 4. Role Of Agent-Reach

Agent-Reach is an optional environment-level companion for multi-platform research. Use it only when the host environment already has it configured or the user explicitly asks to install/configure it.

Use Agent-Reach for:

- Chinese social content and review mining, especially 小红书 and B站.
- Overseas social discussions, especially Twitter/X and Reddit.
- YouTube/B站 video transcript extraction.
- RSS monitoring or broad multi-platform internet research.

Do not require Agent-Reach for ordinary investment measurement. Do not make formal investment reports depend on logged-in social platforms unless the report marks those facts as sourced from social listening and records confidence.

## 5. Role Of XCrawl

XCrawl is an optional deep crawling provider. Use it only when:

- The company has configured an XCrawl API key and approved quota usage.
- A specific site needs mapping, bounded crawling, or structured single-page extraction.
- Search and OTA tools are insufficient.

Do not use XCrawl as the first step for normal hotel investment measurement. Do not store XCrawl API keys in this Skill.

## 6. Evidence Quality

Label every external observation with a confidence level:

- `high`: official source, direct OTA/detail page, government/public authority source, or multiple independent sources agreeing.
- `medium`: reputable platform/search result with enough detail but not directly official.
- `low`: single unverified page, social post, forum comment, dated/ambiguous content, or result with unclear location match.

For each competitor or key fact, store:

- source title or platform
- URL when available
- collection time
- observed value
- confidence
- whether manual confirmation is required

The Agent should hash the normalized evidence snapshot and show the hash in the report audit section. If no evidence snapshot is available, label the evidence layer as not locked.

## 7. Fallback Rules

- If AnySearch is unavailable, use the host Agent's web search, OpenCLI, OTA, map, or browser tools.
- If all external research fails and `require_research=true`, stop formal execution and ask for retry or human research.
- If the user accepts a rough draft, continue only with explicit `低置信度` labels and manual confirmation items.
- If search results conflict, report the conflict instead of forcing one answer.
- If no source supports a claim, write it as an assumption, not as a fact.
