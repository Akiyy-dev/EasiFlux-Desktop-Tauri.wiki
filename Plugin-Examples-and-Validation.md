# 真实示例与验证

读完本页，你可以找到六个真实可导入示例，沿着源码、固定生成器、离线检查和原生验证的路径制作自己的清单。返回[文档首页](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Home)。

本页来源固定到 `f12feae30e9ee2478ca86fde6e050b83bc66e6f2`。2026-10-18 最新安装包 v0.7.0 已含 v6，尚未含 v7；v7 示例需要包含 v7 实现的构建。以下命令是仓库已有入口的使用说明，不表示本轮文档编写已经运行或通过这些测试，也不表示已完成真实账户/交易所验收。

## 六个起点

| 示例 | 真实入口 | 学到什么 |
| --- | --- | --- |
| 工作区指南 v2 | [清单](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/examples/plugins/workspace-guide/manifest.json) · [说明](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/examples/plugins/workspace-guide/README.md) | 两个 `host.showInfo` 纯文本命令，不运行来宾、不申请账户权限 |
| 工作区快捷入口 v3 | [清单](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/examples/plugins/workspace-shortcuts/manifest.json) · [说明](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/examples/plugins/workspace-shortcuts/README.md) | 三个固定页面入口和一条说明；打开交易页不是下单 |
| Series SMA v4 | [清单](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/examples/plugins/series-sma/manifest.json) · [说明](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/examples/plugins/series-sma/README.md) | `plugin.wat` 内计算均线；输入 `1,2,3,4,5`、周期 `3` 时结果为 `4` |
| 账户工作流 v5 | [清单](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/examples/plugins/account-workflow/manifest.json) · [说明](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/examples/plugins/account-workflow/README.md) | 三个 WAT：读取第一条授权余额、用户参数下单提案、选择快照中第一条订单准备撤单；每次变更另行确认 |
| 阈值单次策略 v6 | [清单](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/examples/plugins/threshold-strategy/manifest.json) · [说明](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/examples/plugins/threshold-strategy/README.md) | 价格触发一次下单，匹配原生回执及活动自有订单后请求一次撤单，随后请求停止 |
| 受管开仓 v7 | [清单](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/examples/plugins/managed-entry/manifest.json) · [说明](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/examples/plugins/managed-entry/README.md) | 附带 TP/SL 的 Buy Limit 开仓，匹配回执与精确自有订单后只改单一次，再等待匹配确认停止 |

这些示例是执行机制教学，不是策略收益、保护生效或实盘成功证明。v5 的余额示例不是固定选择 USDT 或资产汇总；应同时检查宿主快照中的资产。v6 示例的撤单请求确认也不保证订单已撤终态。

v3 还有同 ID 的[更新候选清单](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/examples/plugins/workspace-shortcuts/update-candidate.json)：先导入原版再选择候选，只体验比较，不会覆盖更新。源 README 中关于 v0.6.1 的说明是旧版本边界，不应理解为当前 v0.7.0 仍缺少 v3。

## 从源码到可导入清单

1. 先选择最小版本与能力，阅读对应 manifest 和 README。v2/v3 没有 Wasm 生成步骤；v4–v7 的可读源分别是 `series-sma/plugin.wat`、`account-workflow/{balance,place,cancel}.wat`、`threshold-strategy/strategy.wat`、`managed-entry/strategy.wat`。
2. 修改作者源与对应 manifest 输入约束，保留可审阅源码。先用示例现有身份验证机制；示例验证器会断言特定 ID、贡献或能力集合，改成自己的标识时需要同步维护有意义的测试，不是删除失败断言。不要把 API Key、Secret、账户数据、生产端点或私人路径写入清单/模块。
3. 对选定示例运行 `build.mjs --write`，将 WAT 经仓库锁定的 Rust `wat` 开发依赖编译后写回其固定 manifest；再运行 `--check` 检查可复现性。
4. 对 v5/v6/v7 运行对应 `verify.mjs`，检查打包字节对合成输入/状态/回执的行为；随后执行适用的原生测试或为改动增加原生测试。Node 能实例化不代表 Wasmi 兼容。
5. 将验证过的 manifest 复制为自己分发的普通本地 JSON，使用自己的插件 ID/发布者元数据并重新检查最终文件。生成器不是针对任意复制目录的打包 CLI；复制源码后需自行维护等价打包逻辑与测试，不能假定原命令会找到新目录。
6. 在支持对应版本的应用里选择单个 JSON，检查预览、模块字节/ABI、能力、参数与真实动作，再明确导入、启用。导入后的受管副本与原始文件不同，之后编辑原始文件不会自动更新已安装内容。

同 ID 的覆盖安装/自动更新不受支持。需要人工替换时先保留旧清单，停用、正常移除旧副本，再导入新文件；这是独立操作，不是原子更新或失败回滚，见[生命周期与分发](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Lifecycle-and-Distribution)。

## 固定生成与离线验证命令

以下从仓库根目录执行，需要 Node、Rust 工具链及锁定依赖可用。`build.mjs` 只接受 `--check`（默认）或 `--write`，不接收调用者指定的源路径、输出路径、模块路径或新依赖；它内部调用 `src-tauri/examples` 中的 Rust 示例生成器。`--write` 修改固定的示例 manifest，`--check` 不写清单，二者均不启动应用、不连接账户，也不实例化来宾；Cargo 仍可能需要获取尚未缓存的构建依赖。

只检查现有 v4 打包结果：

```powershell
node examples/plugins/series-sma/build.mjs --check
```

修改 v4 的 `plugin.wat` 后生成，再检查：

```powershell
node examples/plugins/series-sma/build.mjs --write
node examples/plugins/series-sma/build.mjs --check
```

v5 的三个模块由同一个生成器写入固定贡献 ID 对应的位置：

```powershell
node examples/plugins/account-workflow/build.mjs --write
node examples/plugins/account-workflow/build.mjs --check
node examples/plugins/account-workflow/verify.mjs
```

v6 阈值策略：

```powershell
node examples/plugins/threshold-strategy/build.mjs --write
node examples/plugins/threshold-strategy/build.mjs --check
node examples/plugins/threshold-strategy/verify.mjs
```

v7 受管开仓：

```powershell
node examples/plugins/managed-entry/build.mjs --write
node examples/plugins/managed-entry/build.mjs --check
node examples/plugins/managed-entry/verify.mjs
```

如果只是验证仓库现成示例，跳过各组 `--write`，先运行 `--check`。`--check` 失败表示清单与源码生成结果不一致，不能将其当作“已验证”；也不要用修改校验器或直接改 Base64 绕过。

### 原生兼容性不能只靠 Node

v6/v7 仓库已有测试，实际使用同一份打包字节经过 Wasmi 预检/fuel 和监督器，宿主与日志使用注入合成数据及临时存储：

```powershell
cargo test --locked --manifest-path src-tauri/Cargo.toml plugin::strategy::tests::supervisor::packaged_threshold_guest --lib --target-dir src-tauri/target
cargo test --locked --manifest-path src-tauri/Cargo.toml packaged_managed_entry --lib --target-dir src-tauri/target
```

这些命令过滤的是仓库现有测试，不是通用的“校验任意 manifest 文件”命令；测试名称过滤后应确认确有目标测试被执行，而不是零测试成功。修改了模块、状态机或生成器时，也应核对测试确实引用修改后的打包文件，并覆盖新分支。

原生沙箱要求无 import/WASI/start/table/element/tag，只有一个普通 32 位非共享内存，声明初始值和最大值均不超过 16 页（1 MiB）；导出、数据段和函数等还有结构上限。`memory.copy` 等 bulk-memory、可变全局、多值等扩展被禁用。解码模块最多 8,192 字节，完整 manifest 最多 16,384 字节。详细约束见 [Wasm ABI](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Wasm-ABI)。

不要直接套用任意 Rust/C/C++/TypeScript/Python 编译产物：当前插件不是通用语言 SDK，编译器可能生成导入、运行库、扩展指令、过多数据段或超大模块。示例采用受限 WAT 是为了让实际原生边界可审阅；Node 验证器的二进制结构检查也不能替代原生执行。

## 示例参数的额外限制

阈值 v6 是小型 WAT 解析器，不是通用 JSON SDK。其输入要求 README 展示的紧凑键顺序，无额外字段或转义：

```json
{"threshold":"100","order":{"symbol":"BTCUSDT","side":"Buy","orderType":"Limit","qty":"0.001","price":"100","timeInForce":"GTC","positionIdx":1,"reduceOnly":false}}
```

输入格式限制属于这个示例，不是宿主要求所有 JSON 对象固定键序。保存的 `state` 可能被宿主重排；该示例兼容自己已知的状态布局，仍拒绝未知字段。

受管开仓 v7 输入要求六个字段全部存在，键顺序无关：

```json
{"symbol":"BTCUSDT","qty":"0.001","entryPrice":"50000","amendPrice":"50010","takeProfit":"55000","stopLoss":"45000"}
```

这个示例固定为 Buy、Limit、GTC、`positionIdx: 1`、`reduceOnly: false`、LastPrice 且同时提供 TP/SL；入场与改单价格均须严格位于 SL/TP 之间，改单价必须变化。原生契约虽支持其他方向、MarkPrice 或单边保护，该示例并未开放这些输入选项。一次 `0.001` 保护下单加一次总量 `0.001` 改单，预算至少按累计 `0.002` 计算。

## 导入不等于运行，离线不等于交易验收

v2/v3 需要用户点击命令；v4 需要明确 Run；v5 需要当前会话逐项授权，Run 只准备提案，真实变更还要逐次确认。v6/v7 需要另一次真实自动交易启动，启动后无逐单提示。启用、搜索、预览、授权和渲染本身不会发单。

验证时区分三层证据：生成一致性、合成数据行为/原生沙箱兼容、真实应用与交易所集成。前两层不能替代最后一层；不要仅为验证插件就启动真实自动交易。`accepted` 不是成交、撤单终态、最终改单状态或 TP/SL 生效；`unknown` 不重试；停止不撤单/平仓，重启不自动恢复。

## 相关页与来源

继续阅读[快速开始](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Quickstart)、[Wasm ABI](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Wasm-ABI)、[自动策略](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Automatic-Strategy)。

核对来源：上表六个 README/manifest，以及 [SMA 生成器](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/src-tauri/examples/build_series_sma_manifest.rs)、[账户工作流生成器](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/src-tauri/examples/build_account_workflow_manifest.rs)、[策略共用生成器](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/src-tauri/examples/support/strategy_manifest.rs)、[v6 验证器](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/examples/plugins/threshold-strategy/verify.mjs)、[v7 验证器](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/examples/plugins/managed-entry/verify.mjs)、[原生打包策略测试](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/src-tauri/src/plugin/strategy/tests/supervisor.rs)。
