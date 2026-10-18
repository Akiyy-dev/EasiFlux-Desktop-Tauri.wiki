# 账户工作流（v5）

本页帮助你实现一次性账户分析或下单/撤单提案，并理解“运行”与“确认真实交易”的边界。返回 [文档首页](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Home)。

v5 的动作是 `sandbox.accountWorkflow`，运行时为 `wasm-v1`，ABI 为 `account-json-v1`。guest 只处理宿主捕获的已授权数据和用户 JSON；没有账户密钥、任意网络、文件、时钟、随机数或宿主调用导入。它不是无人值守策略：每个下单或撤单提案都必须另行确认。需要显式启动后自动执行的插件，请读 [自动策略](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Automatic-Strategy)。

## 示例与清单

优先审阅并使用已生成的 [账户工作流清单](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/examples/plugins/account-workflow/manifest.json)。它包含三个 guest：读取第一个余额项的 `available`、返回用户输入的下单提案、从捕获订单中提取撤单目标。第一个余额项不保证是 USDT，示例也不汇总多币种资金。

v5 清单至少包含一个账户工作流并声明 `account.read`。其 `params` 恰好为四个字段：

| 字段 | 值或约束 |
| --- | --- |
| `runtime` | `"wasm-v1"` |
| `abi` | `"account-json-v1"` |
| `moduleBase64` | 规范带填充标准 Base64，解码后不超过 8192 字节的 Wasm v1 模块 |
| `defaultInput` | JSON 对象的文本，如字符串 `"{}"`；UTF-8 最多 4096 字节 |

这张表是结构说明，不是完整清单，不能直接导入。完整清单不超过 16384 字节。不得在清单或模块中放 API Key、Secret、账户数据、认证地址或私有会话信息。

`requestedCapabilities` 只能声明 `account.read`、`balances.read`、`positions.read`、`orders.read`、`market.read`、`trade.place`、`trade.cancel` 的无重复子集。启用不等于授予；用户可只授予声明的一部分。任何非空授权都要包括 `account.read`，Run 也要求该权限。详见 [权限与数据](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Capabilities-and-Data)。

## 一次运行的数据流

1. 导入后仍未启用、没有账户授权。用户显式启用，并在工作流界面核对当前已连接账户、环境、交易对及会话权限。
2. Run 以当前插件内容身份、账户会话和授权版本读取有权限的分区。读取失败或内容过期会拒绝，不会默认为空账户。
3. 宿主把快照本身和用户 JSON 对象分别写进两个 UTF-8 缓冲区，执行全新 guest 实例。第一个对象是 `context.balances` 等顶层分区，不是 `context.snapshot`。完整字段、`null`、partial 和时间语义见 [权限与数据](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Capabilities-and-Data)。
4. guest 返回严格输出对象。纯文本立即展示；有效交易输出只创建原生待确认提案，Run 本身不会发单或撤单。
5. 用户读取宿主不可变账户与规范化动作摘要，再单独确认真实下单/撤单。确认仅提交宿主 token，不能替换提案里的账户、数量或目标。
6. 原生代码再次核对账户、内容与授权，单次消费 token，再通过已有风控、幂等和恢复路径提交。读取 `accepted`、`rejected`、`unknown`，不要将通信成功等同交易终态。

token 有效期为 60 秒，单次使用，且不是 guest 输入的一部分。当前最多保留 32 个待确认提案；过期、撤权、账户/连接/会话、目录或内容变化会使旧提案失效。确认前会先消费 token；失败或 `unknown` 不能重用它。宿主为下单生成提交身份，guest 不能指定 `orderLinkId` 或接管提交标识。

## 严格输出格式

下面三个都是有效的 guest 输出 JSON 示例，不是可导入清单，也不表示推荐这些测试价格或数量。每次只返回一种 `kind`，不返回数组、批量动作或额外字段。

纯文本（UTF-8 最多 2000 字节，以普通文本渲染，不执行 HTML）：

```json
{"kind":"display","text":"本次读取完成；请在宿主快照中核对币种与时间。"}
```

限价开多提案：

```json
{"kind":"placeOrder","order":{"symbol":"BTCUSDT","side":"Buy","orderType":"Limit","qty":"0.001","price":"50000","timeInForce":"GTC","positionIdx":1,"reduceOnly":false}}
```

撤单提案（ID 必须来自本次已授权快照）：

```json
{"kind":"cancelOrder","order":{"symbol":"BTCUSDT","orderId":"fixture-captured-order"}}
```

下单需要 `trade.place`；撤单需要 `trade.cancel` + `orders.read`。v5 的撤单不要求订单由该插件创建，但目标必须是本次捕获的同交易对订单，状态只能为 `New` 或 `PartiallyFilled`。不能猜 ID、撤销未捕获订单、使用 `Unknown`/`PendingCancel` 行或操作条件/TP/SL 订单。v6/v7 策略的撤单另有“本轮自己拥有”的限制，不能把 v5 规则外推过去。

下单 `order` 的字段全部必填，`price` 可为 `null` 但不能省略：

| 条件 | 要求 |
| --- | --- |
| `symbol` | 必须等于本次选择的交易对 |
| `side` / `orderType` | 精确为 `Buy` 或 `Sell` / `Market` 或 `Limit` |
| `qty` | 正的、有界普通十进制字符串 |
| 限价单 | `price` 为正十进制字符串，`timeInForce` 为 `GTC`、`IOC` 或 `FOK` |
| 市价单 | `price: null` 且 `timeInForce: "IOC"` |
| 开仓 | `reduceOnly: false`；Buy/1 或 Sell/2 |
| 减仓 | `reduceOnly: true`；Sell/1 或 Buy/2 |

`positionIdx` 只能为 1（多头方向）或 2（空头方向），不是合仓/分仓模式。宿主把 `GTC`、`IOC`、`FOK` 映射为交易所对应名称；不接受 `PostOnly` 或任意新枚举。数量/价格校验和模式缺口见 [交易动作](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Trading-Actions) 与 [权限与数据](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Capabilities-and-Data)。

宿主会规范化数量和价格、独立复核提案与权限；返回 JSON 不是执行权。清单/动作对象中的未知字段、重复字段、错误类型、畸形输出和未授权动作会被拒绝。用户输入本身是由插件定义内容的有界 JSON 对象，作者应对其自己的字段另行解析和校验。

## 回执如何使用

`accepted` 只表示请求被接受，不等于订单成交或撤单终态。撤单接受后的回执保留捕获订单字段并把订单状态设为 `Unknown`，不会伪造已撤销结果。`rejected` 表示可识别的拒绝，`unknown` 表示无法安全确定结果。

遇到 `unknown` 不得重新确认或盲目生成相同提交；先检查已有交易与恢复界面，按原提交身份确定交易所结果。关闭表单或撤销后续授权不会撤回已经被原生准入的网络交易。v5 没有后台循环、定时器、自动确认、自动重试、自动恢复或附带 TP/SL/改单动作。

## 离线检查

从仓库根目录运行：

```powershell
node examples/plugins/account-workflow/build.mjs --check
node examples/plugins/account-workflow/verify.mjs
```

前者核对 WAT 与清单 Base64 一致性；后者只用合成上下文实例化三个打包 guest，检查输出确实依赖输入。若你修改 WAT，固定路径生成器可用 `node examples/plugins/account-workflow/build.mjs --write` 更新对应清单。Node 通过不代表原生沙箱或交易所验收通过；不要为验证文档去连接账户或下真实订单。原生限制与有范围的验证命令见 [Wasm ABI](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Wasm-ABI) 和 [示例与验证](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Examples-and-Validation)。

## 相关页面与源码

- [权限与数据](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Capabilities-and-Data)、[Wasm ABI](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Wasm-ABI)、[排错](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Troubleshooting)。
- [契约与输出校验](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/src-tauri/src/plugin/workflow/contract.rs)、[运行/确认与 token 生命周期](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/src-tauri/src/plugin/runtime/workflow.rs)、[前端类型](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/src/types/pluginWorkflow.ts)、[示例说明](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/examples/plugins/account-workflow/README.md)。
