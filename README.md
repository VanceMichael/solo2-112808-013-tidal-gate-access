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

links 表示从一闸到支沟或池区的有向关系 group，capacity 是涨落潮表以立方米给定的合成可用量。holdings 的 reserve 为所述潮次中保留量，只有对应池区受益。works 的 from 到 to 为施工申请窗口。gate_notices 的 checked、failed、released 为值守或监理给出的事实，notice_at 为业务记录时间，各门分别核实。route_permissions 指定可被哪一个小组使用的末端水门及潮次，容量还受上游共享门的 capacity 约束。work_handover 是工程实际接管与复验请求的编号。
原始资料的空值以 JSON null 表示，编号按各表的来源解释。除另有说明外，带时区的时间戳按实际时点比较。

- `links` 包含 `id`、`upstream`、`downstream`、`gate`、`capacity`。
- `tides` 包含 `id`、`from`、`to`、`kind`。
- `holdings` 包含 `id`、`group`、`pond`、`tide`、`reserve`。
- `works` 包含 `id`、`contract`、`gate`、`tide`、`from`、`to`。
- `gate_notices` 包含 `id`、`work`、`gate`、`event`、`notice_at`。
- `drawings` 包含 `id`、`group`、`tide`、`gate`、`volume`、`occurred_at`、`received_at`。
- `route_permissions` 包含 `id`、`group`、`gate`、`tide`。
- `work_handover` 包含 `id`、`work`、`request`、`gate`、`kind`。
