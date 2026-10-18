# 原生监督自动策略

读完本页，你可以编写 `sandbox.strategy` 的逐次决策逻辑，正确关联状态与交易回执，并理解启动、预算、停止和恢复的真实边界。返回[文档首页](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Home)。

本页核对的是 2026-10-18 的 `main` 提交 `f12feae30e9ee2478ca86fde6e050b83bc66e6f2`，覆盖 v6/v7。当天最新安装包 v0.7.0 包含 v6，但不包含 v7 交易管理；不要仅凭文档出现 v7 就认为已安装应用支持它。v5 账户工作流需要逐次确认；v6/v7 在明确授权启动真实自动交易后，不再逐单确认。

## 来宾决定一件事，原生宿主负责执行

每次回调只返回一个决策。原生监督器掌握调度、重新读取数据、授权检查、风险检查、不可变预算、持久化意图与回执、订单归属及恢复。来宾不持有 API Key、Secret、任意网络、文件、WASI、第三方 SDK 或后台线程能力。

`sandbox.strategy` 的参数字段固定为 `runtime`、`abi`、`moduleBase64`、`defaultInput`，其中运行时必须是 `wasm-v1`，ABI 必须是 `strategy-json-v1`；`defaultInput` 是内容为 JSON 对象的字符串。请从仓库里的真实 [v6 清单](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/examples/plugins/threshold-strategy/manifest.json)或 [v7 清单](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/examples/plugins/managed-entry/manifest.json)开始，不要把占位 Base64 当可导入模块。

v6/v7 至少声明并实际授权 `account.read`、`strategy.run`，其他读取与交易能力按需选择。v6/v7 可以混合显示信息与固定页面命令，不能混合 v5 的 `sandbox.accountWorkflow`。当前清单解析虽接受混入 `sandbox.computeSeries`，但原生计算入口只执行 v4/v5，v6/v7 中的独立计算命令会返回 `plugin_compute_not_supported`。需要独立计算命令时使用 v4/v5 插件；策略仍可在自己的回调内计算，详见[数值计算的当前版本限制](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Compute)。能力申请只是声明，导入、更新、启用都不授权。

实际使用撤单能力还必须授予 `orders.read`。旧 v6 清单即使声明 `trade.cancel` 而未声明 `orders.read`，仍可按兼容的安全子集使用其他能力；这不意味着启动时可以获得缺少订单读取能力的撤单权限。v7 的 `trade.protect` 还依赖 `trade.place` + `market.read`，`trade.amend` 还依赖 `trade.place` + `orders.read` + `market.read`。

## 回调上下文、输入与输出

模块导出 `memory`、`alloc(i32) -> i32` 和 `run(i32, i32, i32, i32) -> i64`。`run` 的前两个参数是上下文指针/长度，后两个是用户输入指针/长度；返回值高 32 位为输出指针、低 32 位为长度。完整内存与原生预检规则见 [Wasm ABI](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Wasm-ABI)。

上下文对象只有以下字段：

| 字段 | 含义 |
| --- | --- |
| `schemaVersion` | 固定为数字 `1`，不是 manifest 版本 |
| `runId` | 当前运行的标识；不能把另一个运行的订单当作本运行所有 |
| `sequence` | 本次回调的规范 u64 十进制字符串；初次回调为 `"1"`，不是 JSON 数字 |
| `event` | `start`：新运行首次回调；`timer`：后续定时回调；`update`：恢复后的首次回调或合并的原生更新唤醒 |
| `snapshot` | 本次新读取、按实际授权裁剪后的账户快照 |
| `state` | 上一次保存的来宾状态对象；新运行初始为 `{}` |
| `lastReceipt` | `null` 或最近一次原生交易回执，不一定由本次回调产生 |

`snapshot` 包含 `schemaVersion`、`account`、`capturedAtMs`、`symbol`、`grantedCapabilities` 以及可空的 `balances`、`positions`、`orders`、`market`。列表分区包含 `items`、`fetchedAtMs`、`partial`；行情分区包含 `ticker`、`fetchedAtMs`。未授权的数据不因插件声明过能力就出现。订单快照是普通活动订单，不是条件单、TP/SL 或完整历史账本；`partial` 快照中缺少某一行不能证明订单或仓位已消失。字段来源与限制见[能力与数据](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Capabilities-and-Data)。

用户输入必须是最多 4,096 个 UTF-8 字节的 JSON 对象；上下文最多 65,536 字节。输出必须恰好是包含 `state`、`action`、`message` 的对象。例如，等待下次回调：

```json
{
  "state": { "phase": "waiting" },
  "action": { "kind": "none" },
  "message": "等待下一次新鲜快照。"
}
```

`state` 必须是序列化后不超过 4,096 字节的对象；`message` 是不超过 2,000 个 UTF-8 字节的纯文本；整个输出最多 16,384 字节。宿主对输出外层及动作等封闭结构严格拒绝缺失、重复、未知字段、错误类型和尾随 JSON；`state` 内部业务字段由作者定义并校验。`action` 的六种形状见[交易动作](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Trading-Actions)。

不要把 Wasm 内存当持久存储，也不要假设 JSON 对象键顺序不变。来宾应结构化解析自己的状态字段，校验允许的字段与状态转移；宿主重序列化后键顺序可能改变。每次计算最多 2,000,000 fuel、2 秒，内存最多 1 MiB；它不是高频交易或任意长期计算环境。

## 用回执推进状态，不凭 HTTP 成功或猜测推进

`lastReceipt` 只有 `sequence`、`kind`、`status`、`submissionId`、`orderId`、`errorCode`。下面是合成的普通下单确认示例，不是真实订单：

```json
{
  "sequence": "1",
  "kind": "placeOrder",
  "status": "accepted",
  "submissionId": "00000000-0000-4000-8000-000000000001",
  "orderId": "synthetic-owned-order",
  "errorCode": null
}
```

`kind` 为 `placeOrder`、`cancelOrder`、`placeProtectedOrder` 或 `amendOrder`。两种下单回执带原生 `submissionId`；撤单/改单不生成新的 `submissionId`，改单回执带目标的精确交易所 `orderId`。可空字段仍会出现。状态含义是：

| `status` | 作者应如何处理 |
| --- | --- |
| `accepted` | 请求已被接受。不是成交、收益、撤单终态、最终改单状态，也不是 TP/SL 已生效 |
| `rejected` | 已知拒绝；`errorCode` 为 `plugin_strategy_rejected`。已扣的提交预算不返还 |
| `unknown` | 结果不确定；`errorCode` 为 `plugin_strategy_unknown`。原生监督器进入 `recoveryRequired`，禁止自动重试 |

在 `state` 中记录本次请求的回调 `sequence` 和阶段。下次看到回执时，先匹配动作种类、产生动作的序号以及已有的精确订单/提交身份，再推进状态。回执序号不必等于当前回调序号；`none` 不会清除最近回执，不能把同一份旧回执消费成多次新成功。准备撤单或改单还需等待精确自有订单在新快照中可见，不能从一个 `accepted` 跳过归属与活动状态验证。

## 明确启动与不可变预算

启动界面展示当前账户/环境、声明能力、交易对、JSON 参数和全部强制限制。能力默认不勾选，真实自动交易确认也默认不勾选。用户必须明确选择并启动；原生端使用新鲜、一次性授权票据，且逐次变更前重新核对绑定。打开页面、导入、启用、查看权限、重连或重启都不会启动。

每次启动必须提供完整策略限制，下面仅演示合法形状，不建议这些交易参数：

```json
{
  "intervalMs": 5000,
  "maxOrderQty": "0.001",
  "maxTotalQty": "0.01",
  "maxActions": 20,
  "maxRunSeconds": 3600,
  "reduceOnly": false
}
```

| 限制 | 规则 |
| --- | --- |
| `intervalMs` | 整数，5,000–60,000 毫秒 |
| `maxRunSeconds` | 整数，60–86,400 秒；恢复不延长期限 |
| `maxActions` | 整数，1–1,000；下单、撤单、保护下单、改单均消耗动作次数 |
| `maxOrderQty`、`maxTotalQty` | 最多 64 字节的正 Decimal 字符串，前者不得大于后者 |
| `reduceOnly` | 为 `true` 时，每次下单必须只减仓，因此不能保护开仓 |

数量单位是交易所订单数量单位，不是美元或名义金额。`maxTotalQty` 是保守累计提交量，不是当前净仓位：普通/保护下单按数量扣除，改单按请求的新总数量完整扣除；例如下单 `0.001` 再以总量 `0.001` 改单，累计为 `0.002`。已进入提交流程的拒绝或未知结果仍计入，撤单不返还数量预算；撤单本身消耗动作次数而不新增提交数量。`none` 和 `stop` 不提交交易动作。

预算运行期间不可修改，即使全局交易风险关闭仍强制执行；宿主全局交易风险检查也仍适用。这些限制不是最大仓位、最大亏损、名义敞口或盈利保证。每账户最多一个活动运行，全局最多四个工作者，最多保留 32 条运行记录。记录承载归属和恢复历史，不会自动裁剪；容量满会明确拒绝新启动，不能靠删除状态文件绕过。

## 调度、暂停、停止与状态

定时以完成一轮处理为锚点，错过的节拍不追补，原生唤醒合并处理，不会并发堆积回调。每运行同时最多一个回调/动作在途，每轮使用新读取的数据。读取失败、读取超过 30 秒、权限/内容/账户绑定丢失、来宾无效，或调度间隔超过 `max(30 秒, 3 × intervalMs)` 时，宿主会暂停或故障，不能用旧数据继续交易。

| 运行状态 | 含义 |
| --- | --- |
| `running` | 正在监督运行，不代表每轮都下单 |
| `paused` | 暂停新准入；重新连接不自动恢复授权 |
| `stopping` | 已阻止新准入，等待已准入网络变更记录回执后排空 |
| `stopped` | 用户停止后的状态；不表示挂单或仓位已清理 |
| `recoveryRequired` | 有待核对意图/回执，先做只读协调 |
| `faulted` | 来宾、校验或运行设施发生故障；先检查原因 |
| `completed` | 来宾返回 `stop`，或运行到期/达到限制等完成条件；不是交易盈利或成交证明 |

暂停/停止会同步关闭新的交易准入并通知来宾取消。已准入的网络变更可能仍返回，所属工作者必须先记录回执；因此停止期间可能看到 `stopping`。停止不撤销交易所挂单、不平仓、不清算。插件移除或账户断开后仍可使用紧急停止；若停止 IPC/网络结果不明，必须刷新权威状态，不能直接宣称已停止。

关闭策略面板不会停止运行；工作者仅在桌面进程存活且电脑保持唤醒时运行。睡眠、关机和退出都可能中断调度，不是托管服务。

## 崩溃恢复、协调与重新授权

HTTP 提交前，原生端先扣预算并持久记录规范动作和待提交意图；收到结果后再持久化回执、归属、下一状态和计数，之后才允许下一回调。下单的订单日志确认也必须与持久策略记录一致。结果未知时从不自动重试或重放。

重启后，有未决意图的记录进入 `recoveryRequired`；原先活动但没有未决意图的记录以 `paused` 加载，均不恢复实时交易权限。协调仅按原动作的精确身份查询，查无记录仍未解决，不重新发单，也不启动运行。

保护下单协调还需核对原请求的 TP/SL 和触发源原始字段；规范化订单 DTO 不足以证明保护。改单协调必须确认精确交易所/客户端身份、原始不可变字段，以及新观察到的请求价格和总数量。旧价格、缺失或冲突数据不能视为成功；撤单协调所需终态规则不能直接套到改单。

恢复必须重新明确授权，同一插件内容、账户/环境、交易对、输入、能力及原策略限制都必须匹配；它保留原计数、累计数量、状态、订单归属和到期时间，不是刷新预算。尚未解决的意图、已过期或达到上限等情况不能靠“恢复”绕过。

## 相关页与来源

继续阅读[交易动作](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Trading-Actions)、[真实示例与验证](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Examples-and-Validation)、[排错](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Troubleshooting)。

核对来源：[策略契约](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/docs/plugin-strategy-runtime.md)、[原生类型](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/src-tauri/src/plugin/strategy/types.rs)、[执行循环](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/src-tauri/src/plugin/strategy/execution.rs)、[监督器](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/src-tauri/src/plugin/strategy/supervisor.rs)、[恢复](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/src-tauri/src/plugin/strategy/recovery.rs)。
