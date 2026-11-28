# 潮沟施工与养殖水门接续

## 本地资料服务

资料使用模拟编号、组织和时点，供合作方在本机联调。它们记录各方分别报告的事实。准备 Node.js 22.23.4 与 npm 后，可直接运行：

```sh
npm ci --offline
npm test
npm run sources
```

默认在本机 8040 端口读取演练资料，环境变量 `PORT` 可更改监听端口。
`GET /feeds` 返回资料名称清单，`GET /feeds/资料名` 返回对应原始记录的 JSON 数组。所有资料也可直接从 `samples` 读取。
测试检查资料与读取接口、来源记录之间的关联和原始记录内容。

## 资料约定

links 表示水路可用范围，capacity 是合成业务中同潮次通过该水门的最大体积，单位为立方米。tides 的时间左闭右开。holdings 的 reserve 为该组名下总量，protected_volume 是本潮不能转让的基础保障，potential_common 为约定可供共益池的上限。water_windows 是外部值守单位公告的业务事实，不含施工或闸控命令。
meter_notes 有主表和分表，scope 表示被覆盖的物理口，group 在主表可以为空。claim_lines 是养殖户的认领申报，需匹配对应的用水事实，不能认领同财务编号两次。swaps 用一组 swap 编号分别列出 source_tide 与 target_tide 两端的额度条目。quota_order 用较小 rank 表示同潮调度优先。payment_terms 的 shortfall_rate_cents 为合成协议中按每立方米计算的差额补款分值。
原始资料的空值以 JSON null 表示，编号按各表的来源解释。除另有说明外，带时区的时间戳按实际时点比较。

- `links` 包含 `id`、`upstream`、`downstream`、`gate`、`capacity`。
- `tides` 包含 `id`、`from`、`to`、`source`。
- `holdings` 包含 `id`、`group`、`pond`、`tide`、`reserve`、`protected_volume`、`potential_common`。
- `water_windows` 包含 `id`、`gate`、`tide`、`capacity_now`、`published_at`。
- `swaps` 包含 `id`、`swap`、`owner_from`、`owner_to`、`source_tide`、`target_tide`、`requested_m3`、`accepted_at`。
- `quota_order` 包含 `id`、`tide`、`group`、`rank`。
- `meter_notes` 包含 `id`、`meter_type`、`scope`、`group`、`tide`、`measured`、`occurred_at`、`received_at`。
- `claim_lines` 包含 `id`、`group`、`meter_note`、`amount`、`claimed_at`。
- `payment_terms` 包含 `id`、`swap`、`shortfall_rate_cents`、`first_paid_at`。
