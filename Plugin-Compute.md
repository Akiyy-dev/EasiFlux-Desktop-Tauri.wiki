# 本地数值计算

本页帮助你用 `sandbox.computeSeries` 编写和检查纯数值 Wasm 插件。返回 [文档首页](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Home)。

适用 ABI 为 `series-f64-v1`。v4 引入该能力；当前原生执行入口接受 v4/v5 清单。它没有账户权限，不提供行情、订单、文件或网络数据，不能后台交易。

## 从真实示例开始

直接审阅仓库的 [Series SMA 清单](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/examples/plugins/series-sma/manifest.json) 与 [WAT 源码](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/examples/plugins/series-sma/plugin.wat)。均值循环真正位于 guest，不是宿主内置 SMA。下列命令从仓库根目录运行，需要已具备锁定的 Rust 依赖：

```powershell
node examples/plugins/series-sma/build.mjs --check
```

该命令只证明打包 Base64 与 WAT 编译结果一致，不实例化模块、不运行应用、不访问账户，也不证明任意其他模块兼容。若你修改了示例的 WAT，可使用固定路径生成器更新这一份清单：

```powershell
node examples/plugins/series-sma/build.mjs --write
```

它没有自选输入路径或输出路径参数。修改前保留自己的文件；不要把凭据或业务数据写入清单。

在支持 v4 的应用中导入该清单、确认预览并显式启用，然后打开计算命令，输入 `1,2,3,4,5`，参数 `3`，点击 Run；示例的结果应为 `4`。导入、启用、搜索和打开表单本身都不执行 guest。

## 清单参数

计算贡献使用 `kind: "command"`、`actionId: "sandbox.computeSeries"`。`params` 的固定字段如下；这是参数说明表，不是可直接导入的完整清单。

| 字段 | 要求 |
| --- | --- |
| `runtime` | 精确为 `"wasm-v1"` |
| `abi` | 精确为 `"series-f64-v1"` |
| `moduleBase64` | 规范的带填充标准 Base64；解码后为非空 Wasm v1 模块且不超过 8192 字节 |
| `parameter` | 只有 `label`、`default`、`min`、`max`；标签最多 80 字节，数值元数据为 -1000000–1000000 内整数并满足 `min <= default <= max` |

完整清单最多 16384 字节，未知或重复字段被拒绝。纯 v4 清单的 `requestedCapabilities` 必须为 `[]`。v5 可包含计算贡献，但其清单整体还必须包含账户工作流并声明 `account.read`；这不会让计算 guest 自动获得任何账户数据。

当前构建的已知限制：清单结构校验目前没有完全禁止 v6/v7 混入计算贡献，旧策略说明也提到混用；但实际 `capture_compute` 只接受 schema 4–5，v6/v7 的独立计算命令执行会返回 `plugin_compute_not_supported`。不要把“可导入”当成“可执行”，也不要依赖这种混合方式。这不影响 `sandbox.strategy` 的正常回调计算和自动策略能力。

## 输入、输出与 ABI

```text
memory
alloc(bytes: i32) -> i32
run(ptr: i32, count: i32, parameter: f64) -> f64
```

模块导出名与类型必须完全匹配；禁止 import 和 start。宿主向 `alloc` 传入 `count * 8` 字节，在经过边界检查的内存区间中，以 little-endian 连续写入 `f64`。`run` 的第二个参数是元素数，不是字节数。结果只能是一个有限 `f64`，不能返回 JSON、指针或 `NaN`/无穷值。

表单序列最多 128 KiB 文本，以逗号或空白分隔，接受 1–4096 个十进制或科学计数法有限数值；拒绝空输入、十六进制、`NaN`、`Infinity`、尾随垃圾和过多项。参数框接受一个有限数值，必须在声明的闭区间内，允许小数，不会因为清单元数据是整数而自动取整。算法是否接受小数由 guest 决定；Series SMA 对小数周期或大于序列长度的周期返回 `NaN`，宿主将其拒绝。

每次 Run 都创建新的实例和 store。不能依赖上次调用的内存、全局变量或持久状态；宿主不把输入与结果写入清单、插件状态或日志。要处理十进制账户资金，请使用 [账户数据契约](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Capabilities-and-Data)，不要把二进制浮点计算当作精确资金账本。

## 运行条件与取消

后端从当前目录解析已启用贡献，绑定目录 generation、revision 和内容身份。WebView 请求不能替换模块字节、路径或导出名。目录不可用、生命周期待协调、插件已停用或内容身份变化时拒绝执行/拒收结果。

全进程共享一个计算 worker 槽位，v4、v5 和策略回调会竞争它。关闭表单、离开上下文、停用、移除、重扫或内容变化会请求取消或使结果过期；worker 真正退出前仍占用槽位。取消在检查边界协作执行，不保证瞬间停止；过期结果不展示，也不自动重试。

| 限制 | 当前值 |
| --- | --- |
| 模块/完整清单 | 8192 / 16384 字节 |
| 线性内存 | 一个 memory，最多 1 MiB（16 页） |
| fuel | 总计 2000000，每 10000 fuel 检查取消/期限 |
| 回调期限 | 协作式 2 秒；不是完整编译过程的硬实时保证 |
| 输入/结果 | 1–4096 个有限 `f64` / 一个有限 `f64` |

还有类型、函数、导出、locals、栈和指令集限制，完整清单见 [Wasm ABI](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Wasm-ABI)。浏览器/Node 能实例化并不保证原生 Wasmi 接受。当前是进程内受限解释器，不是独立操作系统沙箱进程，不支持 WASI、SDK、任意 JS/npm 或通用编译产物即插即用。

## 处理失败

先依据固定错误码区分问题；界面不会输出 guest trap 原文、模块、路径或用户输入。

| 错误码 | 首先检查 |
| --- | --- |
| `plugin_compute_invalid_input` / `plugin_compute_invalid_parameter` | 项数、有限值与参数范围 |
| `plugin_compute_invalid_module` | 模块结构、imports/start、资源与指令集 |
| `plugin_compute_invalid_abi` | `memory`、`alloc`、`run` 的导出名与签名 |
| `plugin_compute_memory` | `alloc` 返回负地址、溢出或越界 |
| `plugin_compute_invalid_output` | 返回了 `NaN` 或无穷值 |
| `plugin_compute_budget` / `plugin_compute_deadline` / `plugin_compute_trap` | 有界算法、fuel、期限与执行错误 |
| `plugin_compute_busy` | 上一 worker 是否真正退出；不要密集重试 |
| `plugin_compute_stale` / `plugin_compute_cancelled` | 当前内容/生命周期与取消状态，重新核对后再手动运行 |
| `plugin_compute_disabled` / `plugin_compute_unavailable` / `plugin_compute_not_found` / `plugin_compute_not_supported` | 启用状态、当前目录与贡献/清单版本 |

参数层的畸形 JSON、错误类型、未知或重复字段可能在业务入口前失败，不保证使用这些错误码。其余请求/内部失败见 [排错](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Troubleshooting)。

## 相关页面与源码

- [清单](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Manifest)、[Wasm ABI](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Wasm-ABI)、[示例与验证](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Examples-and-Validation)。
- [计算契约](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/src-tauri/src/plugin/compute.rs)、[原生沙箱](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/src-tauri/src/plugin/compute/sandbox.rs)、[执行版本校验](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/src-tauri/src/plugin/registry/compute.rs)、[示例说明](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/examples/plugins/series-sma/README.md)。
