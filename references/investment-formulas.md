# Investment Formula Reference

This reference defines the V4 calculation口径. Local V4 calculation is allowed for draft estimates, tests, and Base reconciliation. For formal applied tasks, Feishu Base remains the system of record; if Base output conflicts with local V4 output, mark the result as `需人工复核` and explain the conflict.

## V4 Profiles

| Profile | Use | Time Grain | Share / Distribution |
| --- | --- | --- | --- |
| `standard_joint_operation_30_60_10` | General stock-hotel screening and Base project-pool triage | Monthly | Joint net profit x Zhijing 30%, hotel 60%, partner 10% |
| `contract_net_50_50_qingbaijiang` | Qingbaijiang/KaiBin-style contract analysis | Annual plus 6-year cash flow | Public costs deducted first, then 50:50 net distribution; each side bears own OpEx |

## Shared Default Values

| Field | Default |
| --- | ---: |
| 云盒单价 | 1480 |
| 5060月网费单价 | 350 |
| 5070月网费单价 | 410 |
| 5060单机位设备估值 | 1894 |
| 5070单机位设备估值 | 2959 |
| 游戏加速器/月 | 1000 |
| 选住系统月费 | 300 |
| 线上运营团队月成本 | 2000 |
| 设备维护月费 | 500 |

## Profile A: `standard_joint_operation_30_60_10`

### Revenue

```text
电竞房月收入 = 电竞ADR * 电竞入住率 * 测算房间数 * 30
附加收入 = 电竞房月收入 * 附加收入率
OTA佣金 = 电竞房月收入 * 12%
```

### Asset Value

```text
电脑外设桌椅投入 =
  房型配置费用汇总
  OR 手填5060机位数 * 5060单机位设备估值
   + 手填5070机位数 * 5070单机位设备估值

5060网络云盒投入 = 5060总机位 * 云盒单价
5070网络云盒投入 = 5070总机位 * 云盒单价

智竞投入资产价值 =
  电脑外设桌椅投入
  + 5060网络云盒投入
  + 5070网络云盒投入
  + 服务器/本地算力投入
  + 系统部署投入
  + 安装调试投入
```

### Monthly Operating Cost

```text
5060月网费 = 5060总机位 * 5060月网费单价
5070月网费 = 5070总机位 * 5070月网费单价

月度经营成本 =
  5060月网费
  + 5070月网费
  + 云服务月费
  + 平台广告费
  + 运营人工服务费
  + 游戏加速器/特权
  + 选住系统月费
  + 维修维护费
  + OTA佣金
  + 其他月度成本
```

### Profit and Payback

```text
联营主体月净收益 = 电竞房月收入 + 附加收入 - 月度经营成本

智竞月收益 = 联营主体月净收益 * 智竞分成比例
酒店月收益 = 联营主体月净收益 * 酒店分成比例
伙伴月收益 = 联营主体月净收益 * 伙伴分成比例

智竞投入资产回收期(月) = 智竞投入资产价值 / 智竞月收益

原普通房月贡献 =
  原普通ADR * 原普通入住率 * 测算房间数 * 30
  - 原普通房月变动成本

增量月净收益 = 联营主体月净收益 - 原普通房月贡献

联营改造总投入价值 = 智竞投入资产价值 + 酒店一次性改造投入

联营改造增量回款期(月) = 联营改造总投入价值 / 增量月净收益
```

## Profile B: `contract_net_50_50_qingbaijiang`

### Revenue

```text
总机位 = 合作房间数 * 单间机位数

加权ADR =
  传统房型基准ADR
  * (旺季占比 * 旺季溢价系数 + (1 - 旺季占比) * 淡季溢价系数)

过夜房费收入 = 加权ADR * 合作房间数 * 电竞房平均入住率 * 年经营天数
钟点/包场收入 = 合作房间数 * 钟点房日均翻台次数 * 钟点房单价 * 年经营天数
衍生收入 = (过夜房费收入 + 钟点/包场收入) * 衍生收入占比
营业总收入 = 过夜房费收入 + 钟点/包场收入 + 衍生收入
```

### Public Cost Before Distribution

```text
OTA平台佣金 = 营业总收入 * 线上营收占比 * OTA佣金率
投流费 = 营业总收入 * 投流费率
刷单+探店费 = 营业总收入 * 刷单+探店费率
线下推广费 = 营业总收入 * 线下推广费率
OTA运营绩效提成 = OTA运营绩效提成基准 * 12
税费 = (营业总收入 - 前述公共成本) * 综合税费率

公共成本合计 = OTA平台佣金 + 投流费 + 刷单+探店费 + 线下推广费 + OTA运营绩效提成 + 税费
可分配净收入 = 营业总收入 - 公共成本合计
智竞分成收入 = 可分配净收入 * 智竞分成比例
业主分成收入 = 可分配净收入 * 业主分成比例
```

### CapEx and OpEx

```text
智竞设备投入 =
  (瘦终端云盒单价 + 显示器单价) * 总机位
  + (外设单价 + 电竞桌椅单价 + 单间安装调试) * 合作房间数

智竞初始CapEx = 智竞设备投入 + 平台部署一次性
设备重置成本 = (外设单价 + 电竞桌椅单价) * 合作房间数 * 设备重置比例
业主装修CapEx = 业主装修分摊(每间) * 合作房间数

智竞现金OpEx =
  网费/云算力月费 * 总机位 * 12
  + 游戏加速器/月 * 12
  + 选住系统月费 * 12
  + 线上运营团队月成本 * 12
  + 设备维护月费 * 12

业主现金OpEx =
  (单间月电费 + 单间月房租物业分摊 + 单间月能耗布草耗材)
  * 合作房间数 * 12
```

### Returns

```text
智竞年净现金流 = 智竞分成收入 - 智竞现金OpEx
业主年净现金流 = 业主分成收入 - 业主现金OpEx

智竞含重置回收期(年) = (智竞初始CapEx + 设备重置成本) / 智竞年净现金流
业主回收期(年) = 业主装修CapEx / 业主年净现金流

智竞现金流序列:
  第0年 = -智竞初始CapEx
  第1-2年 = 智竞年净现金流
  第3年 = 智竞年净现金流 - 设备重置成本
  第4-6年 = 智竞年净现金流

IRR = 现金流序列内部收益率
NPV = sum(第t年现金流 / (1 + 折现率)^t)

智竞盈亏平衡OCC ~= 当前预测OCC * 智竞现金OpEx / 智竞分成收入
业主盈亏平衡OCC ~= 当前预测OCC * 业主现金OpEx / 业主分成收入
红线安全边际 = 当前预测OCC - 合同退出红线OCC
```

### Stock-Hotel Incremental Layer

Even for the contract-specific profile, stock-hotel opportunity cost should be calculated when inputs are available:

```text
原普通房年贡献 =
  原普通ADR * 原普通入住率 * 合作房间数 * 年经营天数
  - 原普通房年变动成本

业主改造增量年现金流 =
  业主年净现金流
  - 原普通房年贡献
  - 施工停房损失 / 合作年限

项目整体增量年现金流 = 智竞年净现金流 + 业主改造增量年现金流
联营改造增量回款期(年) = 双方总投入 / 项目整体增量年现金流
```

## Recommendation Logic

Common gates:

1. 合规状态为 `不通过` => `不建议`
2. 合规状态不是 `通过` => `待合规核验`

For `standard_joint_operation_30_60_10`:

1. 联营主体月净收益 <= 0 => `不建议`
2. 智竞投入资产回收期 <= 9 months AND 能源风险评分 >= 70 AND 竞争压力指数 <= 70 => `优先推进`
3. 智竞投入资产回收期 <= 16 months => `谨慎推进`
4. Other => `暂缓`

For `contract_net_50_50_qingbaijiang`:

1. 智竞年现金流 <= 0 => `不建议`
2. 智竞6年NPV < 0 => `不建议`
3. 智竞含重置回收期 <= 3 years AND IRR >= 20% AND 能源风险评分 >= 70 AND 竞争压力指数 <= 70 => `优先推进`
4. 智竞含重置回收期 <= 4.5 years => `谨慎推进`
5. Other => `暂缓`

## Interpretation Rules

- `智竞投入资产回收期(月)` primarily represents Zhijing's asset recovery view.
- `联营改造增量回款期(月/年)` primarily represents stock-hotel incremental conversion value.
- A project may look attractive to Zhijing but weak for the hotel owner, or vice versa.
- Always explain both.
- If local V4 calculation and Base output conflict, mark `需人工复核` or explicitly explain the mismatch.
