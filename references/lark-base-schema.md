# Feishu Base Schema Reference

This public Skill does not include live Feishu Base tokens, table IDs, field IDs, folder tokens, app secrets, user tokens, or tenant-specific URLs.

The host Agent must load production resource IDs from its private environment, secret manager, or local configuration.

Recommended environment/config keys:

| Key | Purpose |
| --- | --- |
| `ZHJ_FEISHU_BASE_TOKEN` | Production Feishu Base token. |
| `ZHJ_FEISHU_BASE_URL` | Human-facing Base URL. |
| `ZHJ_FEISHU_REPORT_FOLDER_TOKEN` | Feishu Drive folder token for report archive. |
| `ZHJ_FEISHU_REPORT_FOLDER_URL` | Human-facing report folder URL. |
| `ZHJ_LARK_TABLE_ID_PROJECT_MAIN` | Table ID for `01 项目测算主表`. |
| `ZHJ_LARK_TABLE_ID_ROOM_DETAIL` | Table ID for `02 房型配置明细`. |
| `ZHJ_LARK_TABLE_ID_COST_DICT` | Table ID for `03 成本费用字典`. |
| `ZHJ_LARK_TABLE_ID_ENERGY_SCORE` | Table ID for `04 选址能源评分`. |
| `ZHJ_LARK_TABLE_ID_COMPETITOR` | Table ID for `05 竞品调研`. |
| `ZHJ_LARK_TABLE_ID_OTA` | Table ID for `06 OTA运营考核`. |
| `ZHJ_LARK_TABLE_ID_COMPLIANCE` | Table ID for `07 合规准入清单`. |
| `ZHJ_LARK_TABLE_ID_AGENT_QUEUE` | Table ID for `14 Agent投资测算任务队列`. |

Never hardcode credentials or tenant-specific IDs in this public Skill. The calling Agent should resolve actual IDs at runtime.

## Tables

| Table | Runtime ID source | Role |
| --- | --- | --- |
| `01 项目测算主表` | `ZHJ_LARK_TABLE_ID_PROJECT_MAIN` | Project input, formula outputs, recommendation, follow-up status. |
| `02 房型配置明细` | `ZHJ_LARK_TABLE_ID_ROOM_DETAIL` | Detailed room-type and seat configuration. |
| `03 成本费用字典` | `ZHJ_LARK_TABLE_ID_COST_DICT` | Cost categories, default ownership, formula口径. |
| `04 选址能源评分` | `ZHJ_LARK_TABLE_ID_ENERGY_SCORE` | Electricity, energy sharing, power capacity, location risk. |
| `05 竞品调研` | `ZHJ_LARK_TABLE_ID_COMPETITOR` | Competitor and market pressure data. |
| `06 OTA运营考核` | `ZHJ_LARK_TABLE_ID_OTA` | Post-opening OTA ramp-up target. |
| `07 合规准入清单` | `ZHJ_LARK_TABLE_ID_COMPLIANCE` | Compliance checks and veto items. |
| `14 Agent投资测算任务队列` | `ZHJ_LARK_TABLE_ID_AGENT_QUEUE` | Agent task status, user input, parsed fields, linked Base record, report URL, Skill version. |

## Agent Task Queue

Table: `14 Agent投资测算任务队列`

Core fields:

- `任务编号`
- `任务标题`
- `任务状态`
- `优先级`
- `任务类型`
- `发起人`
- `飞书会话ID`
- `飞书消息ID`
- `使用入口`
- `Skill名称`
- `Skill版本`
- `原始输入`
- `解析城市`
- `解析商圈`
- `解析地址`
- `解析酒店名称`
- `计划改造房间数`
- `方案类型`
- `合作模式`
- `数据置信度`
- `项目建议快照`
- `关联测算项目`
- `关联竞品记录`
- `报告链接`
- `报告文档Token`
- `报告发布状态`
- `报告权限状态`
- `报告归档目录`
- `报告归档目录Token`
- `Base记录链接`
- `数据来源摘要`
- `待人工确认事项`
- `错误信息`
- `是否正式测算`
- `是否已写回Base`
- `是否已回传Bot`
- `完成时间`
- `报告生成时间`
- `最近处理日志`

System fields:

- `创建时间`
- `更新时间`
- `创建人`
- `更新人`

Operational views:

- `00 全部任务`
- `01 待处理任务`
- `02 运行中任务`
- `03 已完成任务`
- `04 失败需处理`
- `05 待人工确认`

## Project Main Table Field Groups

### Project Identity

- `项目编号`
- `项目名称`
- `酒店名称`
- `城市`
- `商圈`
- `合作模式`
- `方案类型`
- `合规状态`
- `跟进状态`

### Quick Input

- `外部填报人`
- `联系电话`
- `语音/文字输入原文`
- `手填房间数`
- `手填5060机位数`
- `手填5070机位数`
- `5060单机位设备估值`
- `5070单机位设备估值`
- `电竞ADR`
- `电竞入住率`
- `附加收入率`

### Asset and Cost Inputs

- `云盒单价`
- `5060月网费单价`
- `5070月网费单价`
- `服务器/本地算力投入`
- `系统部署投入`
- `安装调试投入`
- `酒店一次性改造投入`
- `平台广告费`
- `运营人工服务费`
- `游戏加速器/特权`
- `选住系统月费`
- `维修维护费`
- `云服务月费`
- `其他月度成本`

### Energy and Market Inputs

- `电费单价`
- `能源费是否公摊`
- `电力容量是否满足`
- `竞争压力指数`

### Formula Outputs

Do not write these manually:

- `测算房间数`
- `5060总机位`
- `5070总机位`
- `总机位`
- `电脑外设桌椅投入`
- `5060网络云盒投入`
- `5070网络云盒投入`
- `智竞投入资产价值`
- `电竞房月收入`
- `附加收入`
- `OTA佣金`
- `5060月网费`
- `5070月网费`
- `月度经营成本`
- `联营主体月净收益`
- `智竞月收益`
- `酒店月收益`
- `伙伴月收益`
- `智竞投入资产回收期(月)`
- `原普通房月贡献`
- `增量月净收益`
- `联营改造总投入价值`
- `联营改造增量回款期(月)`
- `能源风险评分`
- `项目建议`

## Input Priority

If room-type detail records exist, use detailed room-type records for room count, seat count, and configuration cost.

If no room-type detail exists, use quick-input fields:

- `手填房间数`
- `手填5060机位数`
- `手填5070机位数`

## Writeback Rules

Formal Agent tasks must:

1. Resolve runtime Base token and table IDs from private config.
2. Create or update `01 项目测算主表`.
3. Write competitor rows into `05 竞品调研`.
4. Store task metadata in `14 Agent投资测算任务队列`.
5. Read `01 项目测算主表` outputs after formulas calculate.
6. Write report link, report document token, publish status, permission status, and archive folder metadata back to the task record when supported.

## Report Publishing Metadata

When report publishing is enabled by the calling Agent:

- Import the Markdown report as Feishu docx into the private folder token from `ZHJ_FEISHU_REPORT_FOLDER_TOKEN`.
- Write `报告链接` with the cloud doc URL.
- Write `报告文档Token` with the returned doc token.
- Write `报告发布状态` as `已发布` after import succeeds.
- Write `报告权限状态` as `创建者可见` unless a later permission step grants access to specified employees or groups.
- Write `报告归档目录` and `报告归档目录Token` so later agents can locate the archive without URL parsing.

Do not enable public sharing by default. Permission expansion should be a separate, explicit step.

Useful Agent options:

- Grant `view` permission on the generated docx to the Feishu message sender open_id when available.
- Grant `view` permission to explicit internal open_ids from private runtime config.
- If all grant calls succeed, write `报告权限状态=指定人员可见`.
- If any grant call fails, write `报告权限状态=权限设置失败` and keep the report link in the task record for manual handling.

## Validation

After writeback:

- Read the created project record.
- Confirm formula output fields exist.
- Confirm `项目建议` is present.
- If formulas are blank, check required input fields and wait/retry if the Base is still calculating.
