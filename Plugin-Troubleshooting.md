# 排错与常见问题

本页按开发和运行时遇到的现象定位问题。先确认当前应用构建、插件内容和宿主状态，再修改来宾源码或参数。

[返回文档首页](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Home)

## 导入清单被拒绝

依次检查：

1. 应用是否支持该 `schemaVersion`。截至文档核对日，发布版 v0.7.0 不包含 v7；v7 需要包含 PR #43 的构建。
2. 文件是否为单个普通 JSON 文件，且整份文件不超过 16,384 字节。ZIP、目录、链接和设备文件不受支持。
3. 所有必填字段、ID、版本、贡献数量及动作参数是否符合[清单契约](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Manifest)。未知字段和重复键均会拒绝。
4. Base64 是否为规范的带填充标准编码，解码后是否为合法且不超过 8,192 字节的 Wasm。带 `moduleBase64` 占位文字的结构示意不可导入。
5. 同一个 ID 是否已存在。现阶段只有更新前比较，没有同 ID 覆盖安装。

先以仓库原始生成清单复现。原始示例可接受而修改版失败时，比较版本、能力、动作、ABI 与模块生成结果。不要为了绕过校验随意降低版本号或删除权限依赖。

## 清单导入了，但命令或运行按钮不可用

导入后默认停用，必须明确启用当前内容。启用后从“已安装插件”的卡片或命令工作台打开命令。v4/v5 还需要在对应表单点击 Run，v6/v7 还需要独立的启动授权。

加载、重新扫描、内容改变、停用、移除或结果未知会撤销旧执行上下文。先完成重新扫描并读取权威状态，再重新打开命令；不要复用旧按钮、旧请求或确认令牌。

插件市场是内置目录展示，不是在线下载和执行入口。导入入口位于“已安装插件”或“插件管理”。

## Node 能运行 Wasm，应用却拒绝

Node/浏览器 WebAssembly 支持的指令集和结构比当前原生沙箱更宽。常见原因包括：

- 编译结果引入 WASI、其他 import 或 start 函数。
- 使用 mutable globals、`memory.copy` 等 bulk-memory 指令、表、引用类型、SIMD 或其他未开放特性。
- 缺少固定的 `memory`、`alloc`、`run` 导出，或函数签名属于另一种 ABI。
- 超过模块大小、内存页数、data segment 或其他结构上限。

按[示例与验证](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Examples-and-Validation)核对源码与清单，并使用真实原生沙箱验证。当前没有“任意语言编译成 Wasm 就能直接加载”的兼容承诺。

另外，当前 `sandbox.computeSeries` 的原生执行入口只接受 v4/v5。v6/v7 清单即使通过混合贡献解析，点击其中的独立计算命令仍会得到 `plugin_compute_not_supported`。这是当前构建的已知限制；需要独立计算命令时使用单独的 v4/v5 插件。v6/v7 策略在自身回调内进行计算不受这个贡献版本判断影响。

## 常见计算错误

| 错误代码 | 检查方向 |
| --- | --- |
| `plugin_compute_invalid_input` | 输入是否为 1–4096 个有限数值，是否混入非数值或无穷值 |
| `plugin_compute_invalid_parameter` | 参数是否有限且位于清单声明的闭区间 |
| `plugin_compute_invalid_module` | 模块结构、指令、内存声明、imports/start 是否符合限制 |
| `plugin_compute_invalid_abi` | 导出名和函数类型是否与所选 ABI 一致 |
| `plugin_compute_memory` | `alloc` 返回地址、长度和来宾内存范围是否正确 |
| `plugin_compute_budget` / `plugin_compute_deadline` | 是否存在过大循环、无界解析或超过 fuel/期限的工作 |
| `plugin_compute_trap` | 用合成输入定位来宾异常，不依赖宿主显示底层 trap 文本 |
| `plugin_compute_busy` | 上一个 worker 是否真正退出；关闭表单不等于立即释放 worker |
| `plugin_compute_stale` / `plugin_compute_cancelled` | 内容或运行上下文是否变化，是否已请求取消 |

完整计算错误表见[原生数值计算契约](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/docs/plugin-compute-runtime.md)。原生参数解码失败不一定进入这些业务错误代码。

## 读不到余额、持仓或行情

清单声明不是授权。检查当前账户是否连接、用户是否实际授予对应读取能力，以及交易所 API Key 本身是否已有读取权限。插件授权不能提升交易所权限。

未授权的数据段为 `null`。已授权也不表示数据必然可用：源数据缺失、格式不符或读取失败会使宿主拒绝或暂停，而不是编造默认数据。

快照带捕获时间和分段时间戳；列表具有 `partial` 标记和数量边界。列表中没有某一项，不足以证明交易所上的订单或持仓已经消失。

## 交易提案没有自动提交

如果使用的是 v5 `sandbox.accountWorkflow`，这是预期行为。Run 只产生展示结果或提案，每笔真实下单/撤单必须由用户再确认一次。不要用定时器或自动点击模拟 v6 策略。

需要明确授权后连续运行时，使用 v6/v7 `sandbox.strategy`。详见[账户工作流](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Account-Workflow)与[自动交易策略](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Automatic-Strategy)。

## 策略不能启动或不能恢复

| 错误代码 | 检查方向 |
| --- | --- |
| `plugin_strategy_invalid_request` | symbol、JSON 参数和所有强制限制是否有效 |
| `plugin_strategy_denied` | 是否有 `account.read`、`strategy.run` 和动作所需实际授权，是否勾选自动交易确认 |
| `plugin_strategy_token_invalid` | 一次性授权凭据是否过期、被使用或被控制操作撤销 |
| `plugin_strategy_stale` | 插件内容、账户、连接或授权上下文是否已经变化 |
| `plugin_strategy_capacity` | 该账户是否已有活动策略，全局 worker 或保留记录是否达到上限 |
| `plugin_strategy_busy` | 服务是否正在处理另一项控制操作；先重新读取状态 |
| `plugin_strategy_recovery_required` | 是否存在必须先核对的未决动作 |
| `plugin_strategy_storage_unavailable` | 持久化是否不可用；宿主会保持自动交易关闭 |

恢复保留原输入、能力、策略限制、累计数量、动作计数、状态和期限。恢复不是新建预算；不能通过更换参数或删除状态文件绕过限制。保留记录最多 32 条，涉及所有权和未决恢复，当前不会自动清理。

## 策略为什么暂停、故障或结束

运行状态和原因代码是两个字段。常见原因如下：

| 原因代码 | 含义 |
| --- | --- |
| `plugin_strategy_restarted` | 应用重启后等待明确重新授权 |
| `plugin_strategy_expired` | 原运行期限已到 |
| `plugin_strategy_limit_reached` | 动作或数量额度已用尽 |
| `plugin_strategy_data_unavailable` | 权威数据无法及时获取或不再新鲜 |
| `plugin_strategy_compute_failed` | 来宾未能完成受限计算 |
| `plugin_strategy_invalid_output` | 输出 JSON、动作、状态或参数不符合严格契约 |
| `plugin_strategy_recovery_required` | 某次交易结果需要只读核对 |
| `plugin_strategy_ack_failed` | 订单回执和持久记录的确认流程未完成 |
| `plugin_strategy_stale` | 内容、账户或授权上下文改变 |

电脑睡眠、进程退出、超过允许的调度间隔或读取超时都会影响运行。关闭监控面板不会停止原生策略；要停止应使用对应控制操作并重新读取状态。

## `accepted`、`rejected`、`unknown` 应怎样处理

- `accepted`：请求得到确认。后续仍需用新鲜数据判断成交、撤单、改单或保护状态。
- `rejected`：本次请求被拒绝。不要把下一次尝试当作原请求的重复确认；策略仍受累计预算约束。
- `unknown`：不能确认本次动作是否发生。保留原动作身份，通过宿主只读恢复检查；不要重新下单、换客户端 ID 或自动重试来“补偿”。

关联策略回执时同时检查动作类型、`sequence` 和订单/提交身份。HTTP 成功、`lastReceipt` 非空或某条订单消失，都不能单独授权下一笔交易。

## 止盈止损由谁执行

v7 `placeProtectedOrder` 把保护参数附在同一次开仓 API 请求中，目标是交易所原生 TP/SL。软件负责校验、提交与状态核对，不是仅靠本地盯盘触发这一保护。

它只适用于新开仓，并未开放已有持仓级 TP/SL 修改。请求被受理不代表开仓已经成交或交易所保护已生效。策略停止不会撤销已有订单，也不会自动平仓。

## 全仓/逐仓与合仓/分仓能否由插件管理

当前不能。插件数据和动作缺少这些模式字段及分仓唯一 ID；`positionIdx` 的 1/2 只是多空方向。普通持仓去重还存在同交易对、同方向多笔分仓互相覆盖的限制，不能据此实现逐笔分仓管理。界面固定的“全仓”文字不是账户模式的读取结果。

## 更新、导入或移除结果未知

先“重新扫描本地插件”确认实际状态，不重放旧预览/确认令牌。当前版本不支持覆盖更新、自动回滚或在线自动更新；导入比较只是预览。已停用的受管副本可以由应用移除，外部放置和归属证据不足的包不会由应用删除。

需要维护暂存目录时，遵循[源文档的逐项维护说明](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/docs/plugin-local-manifests.md)，不要删除整个用户配置或策略状态目录。

## 报告问题时提供什么

提供应用版本/构建提交、插件清单版本、插件及贡献 ID、发生步骤、公开错误代码、可复现的合成参数和预期结果。优先用最小示例复现；可附不含私人信息的 WAT 与生成命令。

不要提交 API Key/Secret、真实账户记录、私有日志或安装目录中的凭据文件。清单和 Wasm 都是普通分发文件，不适合存放这些信息。

## 对照源码

- [计算错误与限制](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/docs/plugin-compute-runtime.md)
- [策略请求错误](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/src/services/pluginStrategyService.ts)
- [策略状态与原因](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/src-tauri/src/plugin/strategy/types.rs)
- [回执与恢复契约](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/docs/plugin-strategy-runtime.md)
