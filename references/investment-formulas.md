# Investment Formula Reference

This reference explains the calculation口径. The Agent should not create a parallel financial model for formal reports; read final financial outputs from Feishu Base.

## Default Values

| Field | Default |
| --- | ---: |
| 云盒单价 | 1480 |
| 5060月网费单价 | 350 |
| 5070月网费单价 | 410 |
| 5060单机位设备估值 | 1894 |
| 5070单机位设备估值 | 2959 |
| 智竞分成比例 | 0.30 |
| 酒店分成比例 | 0.60 |
| 伙伴分成比例 | 0.10 |

## Revenue

```text
电竞房月收入 = 电竞ADR * 电竞入住率 * 测算房间数 * 30
附加收入 = 电竞房月收入 * 附加收入率
OTA佣金 = 电竞房月收入 * 12%
```

## Asset Value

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

## Monthly Operating Cost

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

## Profit and Payback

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

## Interpretation Rules

- `智竞投入资产回收期(月)` primarily represents Zhijing's asset recovery view.
- `联营改造增量回款期(月)` primarily represents the hotel owner's incremental conversion view.
- A project may look attractive to Zhijing but weak for the hotel owner, or vice versa.
- Always explain both.

## Recommendation Logic

Use the Base output `项目建议` as the formal result.

Expected rule:

1. 合规状态为 `不通过` => `不建议`
2. 合规状态不是 `通过` => `待合规核验`
3. 联营主体月净收益 <= 0 => `不建议`
4. 智竞投入资产回收期 <= 9 AND 能源风险评分 >= 70 AND 竞争压力指数 <= 70 => `优先推进`
5. 智竞投入资产回收期 <= 16 => `谨慎推进`
6. Other => `暂缓`

If the Agent's qualitative analysis conflicts with the Base recommendation, mark `需人工复核` and explain the conflict.

