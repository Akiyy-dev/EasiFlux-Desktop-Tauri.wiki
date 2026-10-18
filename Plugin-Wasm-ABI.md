# Wasm ABI 与沙箱边界

本页帮助你实现固定 Wasm 导出、正确传递数值或 JSON，并在构建前排除原生沙箱不支持的模块。返回 [文档首页](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Home)。

当前只有 `runtime: "wasm-v1"`，不是通用插件 SDK 或 WASI 环境。以下契约按 `f12feae30e9ee2478ca86fde6e050b83bc66e6f2` 的原生实现核对；v7 属于该源码，不能据此推断 v0.7.0 安装包已支持 v7。

## 选择 ABI

| 动作 | ABI | 固定 `run` 类型 | 输出 |
| --- | --- | --- | --- |
| `sandbox.computeSeries` | `series-f64-v1` | `(i32, i32, f64) -> f64` | 一个有限 `f64` |
| `sandbox.accountWorkflow`（v5） | `account-json-v1` | `(i32, i32, i32, i32) -> i64` | display / 待确认 placeOrder / 待确认 cancelOrder |
| `sandbox.strategy`（v6/v7） | `strategy-json-v1` | `(i32, i32, i32, i32) -> i64` | state、一个 action、message |

全部模块还必须导出名为 `memory` 的线性内存和 `alloc(bytes: i32) -> i32`。函数名、参数、结果类型固定，清单不能选择别名。所有执行从当前已启用、身份匹配的目录记录解析模块，不接受调用方替换字节或文件路径。计算贡献的实际清单版本限制见 [本地数值计算](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Compute)。

每次计算/工作流/策略回调都创建全新实例与 store，没有上次调用留下的 guest 内存。策略跨回调状态必须通过 JSON `state` 回传，不能依赖 Wasm 全局变量。

## 数值 ABI

```text
alloc(bytes: i32) -> i32
run(ptr: i32, count: i32, parameter: f64) -> f64
```

宿主接受 1–4096 个有限 `f64`，调用 `alloc(count * 8)`，检查非负返回指针和内存区间后，把数组按 little-endian 连续写入。`count` 是元素数；第三个参数为范围内有限 `f64`。只接受有限结果，`NaN`、正/负无穷均为失败。数值文本与参数范围见 [本地数值计算](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Compute)。

## JSON ABI 的内存与返回值

```text
alloc(bytes: i32) -> i32
run(context_ptr: i32, context_len: i32,
    input_ptr: i32, input_len: i32) -> i64
```

宿主先分别调用两次 `alloc`，得到 context 与 input 的地址，检查两段区间在当前 memory 内且互不重叠，再分别写入 UTF-8 JSON。长度以字节计，不是字符数；不额外追加 C 风格 NUL。guest 应严格使用长度解析，不能越界扫描，也不能靠 JSON 键顺序识别对象。

返回 `i64` 不是 JSON 数字或内存地址本身，而是打包的输出地址与字节长度：

```text
packed = (u64(output_ptr) << 32) | u64(output_len)
output_ptr = packed >> 32
output_len = packed & 0xffffffff
```

宿主把返回位模式按无符号 `u64` 解包：高 32 位是指针，低 32 位是长度。guest 需确保输出缓冲区在当前 memory 内、完整存活到 `run` 返回，编码为 UTF-8；不要把 ptr/len 反过来，也不要返回指向局部原生栈或宿主地址的指针。示例 WAT 用 `i64.extend_i32_u`、移位和按位或打包。返回文本不需要 NUL，若把尾随 NUL 算入 JSON 长度，后续 JSON 解析会失败。

| 缓冲区 | 上限与结构 |
| --- | --- |
| context | 65536 UTF-8 字节；由宿主序列化，不由 guest 选择账户或填入 |
| input | 4096 UTF-8 字节；必须是 JSON 对象，清单 `defaultInput` 也是对象的文本 |
| output | 16384 UTF-8 字节；还要通过相应 ABI 的严格 JSON 结构和业务校验 |
| 策略 state | 单独序列化后最多 4096 字节，必须是 JSON 对象 |
| display text / 策略 message | 最多 2000 UTF-8 字节，按纯文本显示 |

`alloc` 返回负地址、溢出、重叠输入或越界区间均失败；输出越界、超长或无效 UTF-8 也失败。沙箱只检查字节与范围，工作流/策略层再解析严格输出对象。未知/重复的宿主契约字段不被当作扩展点；不要发送额外交易字段。用户 input 和策略 state 的内部字段由作者定义并校验，不存在通用指标/策略参数 SDK。

## v5 的 context 和输出

v5 context **就是快照本身**，其顶层字段是：

```text
schemaVersion, account, capturedAtMs, symbol, grantedCapabilities,
balances, positions, orders, market
```

这是结构字段清单，不是可直接导入或执行的 JSON。`account` 中实际包含 `accountId`、`sessionEpoch`、`environment`，不包含密钥、私有会话、账户标签或凭据状态。各分区的字段与 `null`/partial/Decimal 语义见 [权限与数据](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Capabilities-and-Data)。读取路径例如 `context.market.ticker.lastPrice`。

合法输出分为三种，以下为有效 JSON 示例而非清单：

```json
{"kind":"display","text":"已读取授权快照"}
```

```json
{"kind":"placeOrder","order":{"symbol":"BTCUSDT","side":"Buy","orderType":"Limit","qty":"0.001","price":"50000","timeInForce":"GTC","positionIdx":1,"reduceOnly":false}}
```

```json
{"kind":"cancelOrder","order":{"symbol":"BTCUSDT","orderId":"fixture-captured-order"}}
```

输出交易动作只产生短期、单次待确认提案；不会因 `run` 返回而提交。全部字段与条件见 [账户工作流](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Account-Workflow)。

## v6/v7 的 context 和输出

策略 context 使用包装对象，不兼容 v5 的顶层读取路径。以下是有效的合成首次回调 JSON，未授予分区为 `null`；它不是清单，不能直接导入。

```json
{
  "schemaVersion": 1,
  "runId": "00000000-0000-4000-8000-000000000001",
  "sequence": "1",
  "event": "start",
  "snapshot": {
    "schemaVersion": 1,
    "account": {"accountId": "fixture-account", "sessionEpoch": "7", "environment": "fixture-environment"},
    "capturedAtMs": "1792281600010",
    "symbol": "BTCUSDT",
    "grantedCapabilities": ["account.read", "strategy.run"],
    "balances": null,
    "positions": null,
    "orders": null,
    "market": null
  },
  "state": {},
  "lastReceipt": null
}
```

`event` 为 `start`、`timer` 或 `update`；恢复后的首次实际回调使用 `update`。`sequence` 是十进制 u64 字符串；宿主每次回调重新读取已授权快照。`state` 首次为 `{}`，后续来自已持久化的 guest 输出；键顺序不是契约。`lastReceipt` 为 `null` 或下面这种结构（有效合成 JSON）：

```json
{"sequence":"1","kind":"placeOrder","status":"accepted","submissionId":"00000000-0000-4000-8000-000000000002","orderId":"fixture-owned-order","errorCode":null}
```

`kind` 还可为 `cancelOrder`、`amendOrder`、`placeProtectedOrder`；`status` 可为 `accepted`、`rejected`、`unknown`。`submissionId`、`orderId`、`errorCode` 都保留字段并允许 `null`。下单/保护下单带提交身份；改单带交易所订单 ID 而没有新提交身份。guest 应关联动作种类、序号与身份，不能只看一次成功响应。`accepted` 不证明成交、撤单终态、最终改单状态或 TP/SL 已生效；`unknown` 不自动重试。

策略返回对象必须恰好有 `state`、`action`、`message`。例如“不交易，保留状态”的完整有效输出为：

```json
{"state":{},"action":{"kind":"none"},"message":"本轮不提交动作"}
```

每次最多一个 action。v6 支持 `none`、`stop`、`placeOrder`、`cancelOrder`；v7 同一 `strategy-json-v1` ABI 增加 `amendOrder`、`placeProtectedOrder`，由声明、实际启动权限和原生动作校验共同限制。只有 action 对象而没有外层 `state`/`message` 不合法。详细交易对象与约束见 [交易动作](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Trading-Actions)。显式授权启动后没有逐单确认；停止不是撤单或平仓，重启不会自动恢复，生命周期见 [自动策略](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Automatic-Strategy)。

## 原生资源与指令集限制

共同预检/解释器比浏览器或 Node 的 WebAssembly 更窄。不要直接假定任意 Rust/C/C++/TypeScript/Python 工具链的默认产物能导入：运行时、imports、可变全局、bulk memory 或体积都可能不兼容。当前最直接的入口是仓库内小型 WAT 与固定路径生成器。

| 项目 | 当前上限/规则 |
| --- | --- |
| 模块编码 | 标准 Base64，规范填充，重新编码必须完全一致；必须以 Wasm v1 文件头开始 |
| 解码模块 / 完整清单 | 8192 / 16384 字节 |
| 类型 / 函数 / code bodies | 分别最多 128 |
| 函数签名 | 最多 16 参数、1 结果 |
| globals / exports | 最多 64 / 32；mutable globals 禁用 |
| 每函数局部变量 | 最多 256 个 local 声明且 locals 总数最多 256 |
| data segments | 最多 32 |
| memory | 必须导出一个 32-bit、非 shared 的 memory；初始页数和声明的最大页数都不超过 16 |
| store 线性内存 | 最多 1 MiB；即使未声明 maximum 也受此限制，作者应显式声明上限 |
| fuel / 期限 | 总计 2000000 fuel，以 10000 为切片检查；协作式期限 2 秒 |
| 值栈 / 递归 | 初始 1024 字节、最多 65536 字节；递归深度最多 64 |

禁止任何 import、start、table、element、tag、component 和未知 section；custom section 可被忽略。只开放所需 MVP 数值操作与浮点能力；不支持 mutable globals、sign extension、saturating float-to-int、multivalue、multimemory、bulk memory（包括 `memory.copy`）、reference types、tail calls、extended const、custom page sizes、wide arithmetic、SIMD 或 memory64。即使代码体积很小，使用禁用特性也会拒绝。

原生还启用 Wasmi 严格限制：函数体总字节达到 1000 时，平均函数体至少为 40 字节；大量极小函数可能在函数数目未超限时被拒绝。模块解析/编译受体积和结构限制，但不是可中断的硬实时操作。2 秒在 fuel/调用检查边界执行，不是操作系统抢占式超时。

没有 WASI、文件/操作系统 API、Tauri IPC、宿主 imports、任意网络、密钥、第三方交易 SDK、guest 自带后台线程或任意 UI。策略定时、行情读取、提交、持久化和恢复由原生宿主完成，不是向 guest 开放这些系统能力。全进程计算槽位一次只运行一个 worker；策略的多个监督 worker 不等于同时运行多个 guest。

这是进程内解释器隔离，而非独立 OS 沙箱进程；store 内存限额不是整个应用进程的内存保证。离线 Node 验证只能验证示例的有限语义，必须另外检查原生契约。已有示例、固定生成器与验证范围见 [示例与验证](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Examples-and-Validation)。

## 相关页面与源码

- [本地数值计算](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Compute)、[账户工作流](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Account-Workflow)、[自动策略](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Automatic-Strategy)。
- [共同沙箱与两种 run 签名](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/src-tauri/src/plugin/compute/sandbox.rs)、[v5 契约](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/src-tauri/src/plugin/workflow/contract.rs)、[v5 context 序列化](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/src-tauri/src/plugin/runtime/workflow.rs)。
- [策略包装 context 与执行](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/src-tauri/src/plugin/strategy/execution.rs)、[策略输出与回执](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/src-tauri/src/plugin/strategy/types.rs)、[策略 ABI 与权限依赖](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/src-tauri/src/plugin/strategy/contract.rs)。
