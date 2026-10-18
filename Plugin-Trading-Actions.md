# 策略交易动作

读完本页，你可以构造 `strategy-json-v1` 的六种严格动作对象，检查方向、订单归属、保护开仓和改单限制，避免把请求确认误认为交易终态。返回[文档首页](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Home)。

本页以提交 `f12feae30e9ee2478ca86fde6e050b83bc66e6f2` 为准。`none`、`stop`、`placeOrder`、`cancelOrder` 属于 v6/v7；`placeProtectedOrder`、`amendOrder` 仅 v7。2026-10-18 最新安装包 v0.7.0 含 v6，不含 v7；使用管理动作需要包含 v7 实现的构建。

以下 JSON 是合成数据的动作格式示例，不是交易建议或完整 manifest。它们应放在完整输出对象的 `action` 字段中；每次回调只能选一种动作，不能返回动作数组。完整输出还必须有 `state` 对象和 `message` 字符串，见[自动策略](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Automatic-Strategy)。

## 通用检查

对象必须精确符合封闭联合类型：不接受额外字段、重复字段、缺字段、非法枚举或尾随 JSON。不要直接把交易所请求、宿主内部 `PlaceOrderRequest` 或第三方 SDK 对象原样返回。

所有交易只能针对启动选择的同一 `symbol`。交易对是 1–32 个大写 ASCII 字母/数字。价格和数量使用正 Decimal 字符串，每值最多 64 字节，由宿主精确解析并规范化；不是浮点 JSON 数字，也不接受指数、正号、空格、`.5`、`1.` 等形式。订单 ID 是最多 128 字节的非空、无控制字符字符串，但格式合法不代表有归属。

| 动作 | 实际启动授权中的要求 |
| --- | --- |
| `none`、`stop` | 策略本身必须已获得 `account.read` + `strategy.run` |
| `placeOrder` | 另需 `trade.place` |
| `cancelOrder` | 另需 `trade.cancel` + `orders.read` |
| `placeProtectedOrder` | v7；另需 `trade.protect` + `trade.place` + `market.read` |
| `amendOrder` | v7；另需 `trade.amend` + `trade.place` + `orders.read` + `market.read` |

声明不等于授权。启动后的每个动作仍受原生校验、不可变预算、数据新鲜度、账户/内容绑定和交易风险检查约束，来宾输出不是绕过检查的通道。

## 不提交与结束运行

```json
{ "kind": "none" }
```

`none` 保存本次状态/消息并继续监督；不提交交易，也不会清掉最近回执。

```json
{ "kind": "stop" }
```

`stop` 保存本次状态/消息并让运行进入 `completed`，不等同于用户控制的 `stopped`。它不会撤单、平仓、清算或证明先前动作成功。两者都不能附带 `order` 等多余字段。

## 普通下单：`placeOrder`

```json
{
  "kind": "placeOrder",
  "order": {
    "symbol": "BTCUSDT",
    "side": "Buy",
    "orderType": "Limit",
    "qty": "0.001",
    "price": "50000",
    "timeInForce": "GTC",
    "positionIdx": 1,
    "reduceOnly": false
  }
}
```

`order` 恰好包含上面八个字段。`side` 只能是 `Buy` / `Sell`；`orderType` 只能是 `Limit` / `Market`。限价单必须有正价格，`timeInForce` 只能是 `GTC`、`IOC`、`FOK`；市价单必须显式写 `"price": null`，并使用 `"timeInForce": "IOC"`，不能省略价格字段。例如：

```json
{
  "kind": "placeOrder",
  "order": {
    "symbol": "BTCUSDT",
    "side": "Sell",
    "orderType": "Market",
    "qty": "0.001",
    "price": null,
    "timeInForce": "IOC",
    "positionIdx": 1,
    "reduceOnly": true
  }
}
```

`side`、`reduceOnly`、`positionIdx` 必须作为整体选择：

| 意图 | `side` | `reduceOnly` | `positionIdx` |
| --- | --- | --- | --- |
| 开多 | `Buy` | `false` | `1` |
| 开空 | `Sell` | `false` | `2` |
| 减多 | `Sell` | `true` | `1` |
| 减空 | `Buy` | `true` | `2` |

不支持 `positionIdx: 0` 的下单提案。运行策略的 `reduceOnly: true` 会强制只减仓，不能通过动作中的 `false` 绕过。`orderLinkId` / 客户端提交身份由原生宿主生成，来宾不能自选。

### 多空索引不是合仓/分仓选择

`positionIdx` 的 1/2 表示多空方向，不表示合仓/分仓，也不选择全仓/逐仓。当前 Position DTO 不包含 `margin_mode`、`is_separate_mode`、`pz_link_id`；普通仓位处理按 `symbol:positionIdx` 去重。因此插件不能可靠识别并针对唯一分仓执行操作，不能把上述减仓样例宣称为“精确平掉某个分仓”。

下单沿用交易所已有模式，接口没有模式选择/切换、保证金模式、杠杆或唯一分仓标识字段。若策略依赖这些区分，应先认定当前插件契约不满足需求，而不是自行添加未知字段。

## 撤销自有普通活动订单：`cancelOrder`

```json
{
  "kind": "cancelOrder",
  "order": {
    "symbol": "BTCUSDT",
    "orderId": "synthetic-owned-order"
  }
}
```

`order` 只有 `symbol`、`orderId`。订单必须是本运行可证明曾经下出的订单，且未记录过撤单请求；还必须在新读取的普通订单快照中以相同 ID、同一交易对处于 `New` / `PartiallyFilled` 可撤状态。手工订单、另一插件/运行的订单、猜测的 ID 都不能撤。

v5 账户工作流的撤单提案规则与本运行归属规则不同，不要把“v5 快照可选到”当作“v6/v7 有权撤销”。旧 v6 的取消声明仍可兼容导入，但真正授权 `trade.cancel` 必须同时包含 `orders.read`；缺少后者时只能选择不含取消的安全能力子集。

撤单 `accepted` 仅为请求确认，不证明撤单终态。订单可能与成交并发竞争；`partial` 快照缺行不证明撤掉了，未知结果不能重发。已提交撤单消耗一次动作预算，不返还先前下单数量预算。

## 开仓附带保护：`placeProtectedOrder`（v7）

```json
{
  "kind": "placeProtectedOrder",
  "order": {
    "symbol": "BTCUSDT",
    "side": "Buy",
    "orderType": "Limit",
    "qty": "0.001",
    "price": "50000",
    "timeInForce": "GTC",
    "positionIdx": 1,
    "reduceOnly": false
  },
  "protection": {
    "takeProfit": "55000",
    "stopLoss": "45000",
    "triggerBy": "LastPrice"
  }
}
```

`order` 沿用普通下单八字段约束，但只允许开仓：动作 `reduceOnly` 必须为 `false`，运行也不能是只减仓运行。`protection` 恰好三个字段：`takeProfit`、`stopLoss`、`triggerBy`。两个价格字段都必须出现，可以有一个为 `null`，不能同时为 `null`；非空值必须是正的受限 Decimal 字符串。`triggerBy` 只允许 `LastPrice` 或 `MarkPrice`。

按选定触发源使用新鲜参考价，并严格校验：

- 多单：已提供的 TP 大于参考价，SL 小于参考价。
- 空单：已提供的 TP 小于参考价，SL 大于参考价。
- 限价入场还需对入场价满足相同关系；不能等于边界。

原生端在异步准备之后、最终准入之前重新检查。它是一次创建订单请求附带保护，不是先下无保护单再补一次 TP/SL。不能用于已存在仓位的 TP/SL、条件单或任意保护修改。

保护下单按普通下单扣动作/数量预算。`accepted` 与 `submissionId` 只确认请求关联，不证明 TP/SL 已激活；规范化订单 DTO 缺少足够保护信息。未知结果只能按精确提交身份及原始保护字段只读核对，不能把它重写成普通下单再试。

## 修改自有普通限价单：`amendOrder`（v7）

```json
{
  "kind": "amendOrder",
  "order": {
    "symbol": "BTCUSDT",
    "orderId": "synthetic-owned-order",
    "price": "50010",
    "qty": "0.001"
  }
}
```

`order` 恰好包含 `symbol`、`orderId`、`price`、`qty`。必须同时提供新价格和新总数量，不支持仅提供一个。`qty` 是新的总委托数量，不是增量、剩余量或新增仓位。`orderId` 必须取自本运行原生回执中的精确交易所 ID，不是客户端 `submissionId` 或猜测 ID。

目标与变更必须同时满足：

- 本运行拥有，且原生记录保留了原始下单元数据；只有旧归属记录但没有原始元数据的订单不能改。
- 新鲜快照中恰好一条匹配记录，是普通 `Limit`，状态为 `New` / `PartiallyFilled`，未申请撤单。
- 交易所 ID、原生客户端身份及原方向等不可变信息一致；重复或冲突行拒绝。
- 新总量不大于当前总量，且严格大于已成交量；不允许加量。
- 新价格或总量至少变化一个；无变化请求拒绝，并继续满足单次/累计预算。

方向、`positionIdx`、`reduceOnly`、`timeInForce`、条件类型与原保护不可改变。自有且原本附带保护的普通限价单可以只改入场价格/总量，但必须保留原保护身份，新入场价仍严格位于原 TP/SL 约束内。原生端还读取新鲜原始订单元数据和风险行情；规范化快照不能单独证明附带保护完整。并发成交/撤单仍可能与请求竞争。

改单使用原生改单请求，不模拟“撤单再下单”。每次消耗一个动作和完整新总量预算：下单 `0.001` 后以总量 `0.001` 改单，累计扣除 `0.002`；已提交的拒绝/未知结果也不返还。改单回执不生成新的 `submissionId`，保留精确目标 `orderId`；`accepted` 不代表最终订单价格/数量已稳定。

## 不确定结果与未开放能力

所有动作的 `unknown` 都不自动重试。先在宿主中按原身份只读协调：保护下单需匹配原请求保护字段；改单需确认原不可变身份及新观察到的目标价格/总数量。查无记录、旧值或冲突数据都保持未解决。协调不重放动作，也不自动恢复策略。

本契约未开放仓位级 TP/SL、杠杆、保证金/交易模式切换、唯一分仓操作、转账、提现、任意交易所 API、多交易对动作或任意账户接管。不要通过额外 JSON 字段、外部 SDK 或来宾联网尝试补齐。

## 相关页与来源

继续阅读[自动策略](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Automatic-Strategy)、[账户工作流](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Account-Workflow)、[示例与验证](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Examples-and-Validation)。

核对来源：[动作类型](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/src-tauri/src/plugin/strategy/types.rs)、[普通订单校验](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/src-tauri/src/plugin/workflow/contract.rs)、[策略动作准入](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/src-tauri/src/plugin/strategy/execution.rs)、[保护/改单校验](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/src-tauri/src/plugin/strategy/management.rs)、[原生交易管理](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/src-tauri/src/plugin/workflow/production/management.rs)、[交易 DTO](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/src-tauri/src/models/trading.rs)。
