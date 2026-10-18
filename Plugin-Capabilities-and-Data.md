# 权限与数据契约

本页帮助你选择最小权限，并按真实字段解析 v5 工作流和 v6/v7 策略收到的账户快照。返回 [文档首页](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Home)。

本文按 2026-10-18 的 `main` 提交 `f12feae30e9ee2478ca86fde6e050b83bc66e6f2` 核对。v7 是该源码中的能力，不表示已进入 v0.7.0 安装包；版本与分发见 [生命周期与分发](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Lifecycle-and-Distribution)。

## 声明、启用与授予是三件事

`requestedCapabilities` 只声明插件可以申请的权限。导入和启用不授予账户访问权，也不启动策略。用户实际授予的集合只能是声明的子集，插件授权不能提升交易所 API Key 原有的读取或交易权限。

| 权限 | 支持版本 | 实际用途与依赖 |
| --- | --- | --- |
| `account.read` | v5–v7 | 允许绑定当前账户；v5 任何非空授予必须包含它，运行也必须具备它 |
| `balances.read` | v5–v7 | 在 `balances` 中读取余额 |
| `positions.read` | v5–v7 | 在 `positions` 中读取所选交易对仓位 |
| `orders.read` | v5–v7 | 在 `orders` 中读取所选交易对普通活动订单；撤单运行权限必需 |
| `market.read` | v5–v7 | 在 `market` 中读取所选交易对的单次行情 |
| `trade.place` | v5–v7 | v5 生成待确认下单提案；v6/v7 在显式授权启动后允许自动下单 |
| `trade.cancel` | v5–v7 | 实际撤单必须同时有 `orders.read`；v5 逐次确认，策略另有本轮订单所有权限制 |
| `strategy.run` | v6/v7 | 策略声明和每次启动授权都必须同时有 `account.read` |
| `trade.protect` | v7 | 为新开仓单附带 TP/SL；声明及启动授权都依赖 `trade.place` + `market.read` |
| `trade.amend` | v7 | 修改本轮拥有的普通限价单；声明及启动授权都依赖 `trade.place` + `orders.read` + `market.read` |

v1–v4 的 `requestedCapabilities` 必须为 `[]`。v5 不能申请策略权限；v6 不能申请 `trade.protect` 或 `trade.amend`。列表不得有未知值或重复项。

v5 权限是当前应用会话中的插件授权，不写入清单。可授予空集合以撤销；非空集合必须含 `account.read`。撤销、账户/连接/会话、插件内容或目录生命周期变化会使旧运行结果及待确认提案失效。一次工作流的某个命令获得权限，不代表 guest 拿到了 API 客户端或任意接口。

v6/v7 不复用 v5 的会话授予面板作为自动交易授权。启动/恢复时，用户明确选择权限子集、交易对、JSON 参数和不可变限额，并确认真实自动交易；之后允许的动作没有逐单确认。暂停、停止、重连、重启不自动重新授权。

兼容边界：旧 v6 清单即使声明 `trade.cancel` 却没有声明 `orders.read`，仍可通过清单校验；不要把整份旧声明说成失效。但不能授予这个不完整撤单组合来启动运行。可以只选择不含撤单的安全子集，例如声明允许的 `account.read` + `strategy.run` + `market.read`。要实际撤单，作者必须声明并由用户授予 `orders.read` + `trade.cancel`。

## guest 看到的是哪个对象

v5 的第一个 JSON 缓冲区就是下述 `Snapshot` 本身：读取 `context.balances`，不是 `context.snapshot.balances`。

v6/v7 的第一个缓冲区是策略包装对象，快照放在 `context.snapshot` 中；另有 `schemaVersion`、`runId`、`sequence`、`event`、`state`、`lastReceipt`。详见 [Wasm ABI](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Wasm-ABI)。

下列是有效的合成快照 JSON，用于理解字段，不是清单，不能作为插件直接导入；其中所有标识与数值都是虚构测试值。

```json
{
  "schemaVersion": 1,
  "account": {
    "accountId": "fixture-account",
    "sessionEpoch": "7",
    "environment": "fixture-environment"
  },
  "capturedAtMs": "1792281600010",
  "symbol": "BTCUSDT",
  "grantedCapabilities": ["account.read", "balances.read", "positions.read", "orders.read", "market.read"],
  "balances": {
    "items": [{"asset": "USDT", "available": "100.25", "frozen": "3.5", "total": "103.75"}],
    "fetchedAtMs": "1792281600001",
    "partial": true
  },
  "positions": {
    "items": [{"symbol": "BTCUSDT", "side": "Buy", "size": "0.001", "entryPrice": "50000", "leverage": "2", "unrealisedPnl": "0.1", "positionIdx": 1}],
    "fetchedAtMs": "1792281600002",
    "partial": true
  },
  "orders": {
    "items": [{"orderId": "fixture-order", "symbol": "BTCUSDT", "side": "Buy", "orderType": "Limit", "price": "49000", "qty": "0.001", "status": "New", "orderLinkId": null, "filledQty": "0", "avgPrice": "0"}],
    "fetchedAtMs": "1792281600003",
    "partial": true
  },
  "market": {
    "ticker": {"symbol": "BTCUSDT", "lastPrice": "50000", "bidPrice": "49999", "askPrice": "50001", "markPrice": "50000"},
    "fetchedAtMs": "1792281600004"
  }
}
```

`account` 确实进入 guest，且只有 `accountId`、`sessionEpoch`、`environment`。它不是设置界面的 `AccountProfile`：没有 `label`、`baseUrl`、`credentialState`、`active`。原生 `private_session` 不可序列化，不进入 guest；API Key/Secret、私有安装身份、连接句柄、原始交易所响应也不进入 guest。不要把账户标识当作可用于自行认证的凭据，也不要把 `environment` 当成固定枚举或可调用的服务地址。

顶层 `symbol` 是本次用户选择并经校验的交易对（1–32 个大写 ASCII 字母/数字），不是所有市场。`grantedCapabilities` 是本次实际权限，不是清单声明。没有授予对应读取权限时，四个可选数据分区保留字段并取 `null`，不以空数组代替。只授予 `account.read` 时不会自动提供余额、仓位、订单或行情。

## 数据分区与字段

| 分区 | guest 中的每项/内容 | 边界 |
| --- | --- | --- |
| `balances.items` | `asset`、`available`、`frozen`、`total`，均为字符串 | 最多 100 项；不能假设第一项是 USDT，也不能跨币种直接相加 |
| `positions.items` | `symbol`、`side`、`size`、`entryPrice`、`leverage`、`unrealisedPnl`、`positionIdx` | 所选交易对，最多 100 项；前六项为字符串，`positionIdx` 为整数 |
| `orders.items` | `orderId`、`symbol`、`side`、`orderType`、`price`、`qty`、`status`、`orderLinkId`、`filledQty`、`avgPrice` | 所选交易对，最多 100 项；`orderLinkId` 是字符串或 `null`，其余字段为字符串 |
| `market.ticker` | `symbol`、`lastPrice`、`bidPrice`、`askPrice`、`markPrice` | 五个字符串；价格必须为正；不是深度、K 线或订阅流 |

余额使用交易账户余额来源，不提供资金账户、充提或转账权限。生产适配器对交易所文档中的余额形状把 `frozen` 派生为十进制 `position_margin + order_margin`，把 `total` 取为 `equity`；已存在的受支持 `frozen` 等字段会优先按其值读取。它不是简单的 `available + frozen` 公式，不能把 `total` 误称钱包余额。

仓位 `side` 为 `Buy` 或 `Sell`；快照校验允许 `positionIdx` 为 0、1、2。下单提案则只接受 1/2：1 表示多头方向，2 表示空头方向，不是合仓/分仓开关。当前 `Position` DTO 没有 `margin_mode`、`is_separate_mode`、`pz_link_id`。普通应用仓位列表按 `symbol:positionIdx` 去重；插件专用快照读取也不提供唯一分仓标识，不能由数组下标或 `positionIdx` 推导唯一分仓。插件无法可靠针对某个唯一分仓操作，也不能选择/切换仓位或保证金模式；下单沿用交易所已有模式。

订单来源是 `order_filter=Normal` 的普通活动订单请求，不是历史全量、条件单或 TP/SL 列表。`status` 为 `New`、`PartiallyFilled`、`Filled`、`Cancelled`、`Rejected`、`Unknown` 之一；请求与返回之间的竞争可能让终态行仍出现在结果中。`PendingCancel` 等未映射状态会成为 `Unknown`，不得据此撤单。

当上游未直接提供均价时，`avgPrice` 用有效累计成交额除以正的累计成交量派生；只有权威累计成交量确实为零时才取 `"0"`。缺失或畸形数值不会默认为零。`Market` 订单的 `price` 可以为 `""`，不能把这个空字符串解释为成交价零。此 DTO 没有订单级 `positionIdx`、`reduceOnly`、TP/SL、触发方式或模式元数据，不能单凭它证明附带保护已生效。v7 的原生校验使用更窄的权威元数据，guest 不会因此获得原始响应。

## partial、时间与十进制

三个列表分区的 `partial` 当前始终是 `true`，即使 `items` 为空或不足 100 条。宿主只获取有界数据并截取最多 100 项，没有向 guest 提供全量分页保证。缺席不等于余额为零、没有仓位、订单消失或撤单完成。行情分区只有 `ticker` 和 `fetchedAtMs`，没有 `partial` 字段。

`fetchedAtMs` 是宿主在对应读取完成后的本地毫秒时间字符串；`capturedAtMs` 是所有已授予分区读取结束后的宿主本地毫秒时间字符串。分区按顺序读取，不是交易所原子快照，也不是交易所事件时间或行情新鲜度保证。`sessionEpoch` 是会话代次，不能当时间戳。保留这些十进制整数字符串，避免转换成可能丢精度的浮点数；策略还会另外执行原生新鲜度和生命周期校验。

金额、数量、价格、杠杆及盈亏使用十进制字符串，不是 JSON number 或二进制 `f64`。宿主按有界 Decimal 校验；快照通常保留原字符串，派生值会规范化。提案的正数量/正价格只允许最多 64 字节的普通十进制写法，不接受科学计数法、前导 `+`、空白、`.5` 或 `1.`。不要用二进制浮点比较或累计资金值；v4 数值序列 ABI 则确实使用 `f64`，两者不可混淆。

读取失败、缺失必需字段、错误交易对或不合法数值会阻止本次运行，不会静默补造空账户。即使快照有效，账户仍可在下一瞬间变化，交易提案必须经过后续原生复核。

## 相关页面与源码

- [账户工作流](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Account-Workflow)、[自动策略](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Automatic-Strategy)、[交易动作](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Trading-Actions)。
- [快照契约](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/src-tauri/src/plugin/workflow/contract.rs)、[分区捕获与校验](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/src-tauri/src/plugin/workflow/host.rs)、[生产适配与派生值](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/src-tauri/src/plugin/workflow/production.rs)。
- [余额 DTO](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/src-tauri/src/models/account.rs)、[仓位和订单 DTO](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/src-tauri/src/models/trading.rs)、[普通仓位去重](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/src-tauri/src/api/mapper.rs)。
