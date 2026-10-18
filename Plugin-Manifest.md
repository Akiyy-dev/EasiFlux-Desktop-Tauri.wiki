# 清单版本与字段

本页帮助你选择 v1–v7、写出能被严格解析的清单，并区分能力声明、内容启用和运行时授权。完整可导入的入门 JSON 见[快速入门](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Quickstart)。

[返回文档首页](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Home)

规则对应 2026-10-18 核对的 `main` 提交 `f12feae30e9ee2478ca86fde6e050b83bc66e6f2`。最新安装包 v0.7.0 包含 v6，不包含该提交中的 v7；宿主拒绝未知清单版本是兼容性保护，不应通过改版本号绕过。

## 版本矩阵

| 清单版本 | 清单校验允许的贡献 | 必需内容及能力声明 |
| --- | --- | --- |
| v1 | 无命令，仅元数据 | `contributions: []`；`requestedCapabilities: []` |
| v2 | `host.showInfo` | 1–16 个命令；能力数组必须为空 |
| v3 | v2 动作及 `host.openPage` | 1–16 个命令；能力数组必须为空 |
| v4 | v3 动作及 `sandbox.computeSeries` | 1–16 个命令；能力数组必须为空；不强制包含计算命令 |
| v5 | v4 动作及 `sandbox.accountWorkflow` | 1–16 个命令，至少一个账户工作流；必须声明 `account.read` |
| v6 | v4 动作及 `sandbox.strategy`，不能包含账户工作流 | 1–16 个命令，至少一个策略；必须声明 `account.read`、`strategy.run` |
| v7 | 与 v6 相同的命令及策略 ABI，另开放 `trade.protect`、`trade.amend` | 保留 v6 必需项；新能力须满足依赖；不能包含账户工作流 |

声明接受与实际执行并不完全一致：当前清单校验允许 v6/v7 混入 `sandbox.computeSeries`，但原生 `capture_compute` 只接受清单 v4–v5，因此这些混入命令不能实际运行，会被拒绝为 `plugin_compute_not_supported`。请将独立计算命令放在 v4/v5 清单；策略仍可在自己的回调内完成计算。详见[数值计算的当前版本限制](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Compute)。

v1 启用只记录偏好；v2/v3 是宿主声明式动作；v4 才可携带受限 Wasm。v5 每次交易提案必须由用户另行确认。v6/v7 必须另行明确启动真实自动交易，启动后免逐单确认，不是 v5 的“自动确认”模式。

`schemaVersion` 是清单版本，`version` 是插件自身的 SemVer。它们也不同于目录传输协议版本 `3` 和策略 IPC schema `1`；v7 并未将后二者升级为 `7`。

## 九个顶层字段

清单必须是 JSON 对象，下面九个字段全部必填，键名区分大小写。未知、重复、缺失字段和用数组代替结构对象均会拒绝；不要额外添加入口文件、远程脚本 URL、SDK 配置或任意权限名。

| 字段 | 类型与严格规则 |
| --- | --- |
| `schemaVersion` | 整数，当前仅 `1`–`7`；还须满足对应版本的贡献与能力规则 |
| `id` | 至少两段的小写 ASCII 反向域名标识；总长 ≤128 字节，每段 1–63 字节；只含 `a-z`、`0-9`、`-`，段首尾不能是 `-` |
| `publisherId` | 与 `id` 相同的语法；它是元数据和内容身份的一部分，不是发布者认证 |
| `publisher` | 非空白字符串，≤80 个 UTF-8 字节 |
| `name` | 非空白字符串，≤80 个 UTF-8 字节 |
| `description` | 非空白字符串，≤500 个 UTF-8 字节 |
| `version` | 有效 SemVer 字符串，规范化文本 ≤64 字节，例如 `1.0.0`、`1.1.0-rc.1` |
| `contributions` | 数组，按版本要求为空或包含 1–16 个严格命令对象 |
| `requestedCapabilities` | 不重复的字符串数组，只能使用对应版本封闭列表；v1–v4 必须为 `[]` |

字节数不是字符数，中文通常占多个 UTF-8 字节。显示文本不能仅包含 Unicode 空白或 U+FEFF。整份清单最多 16,384 字节，包括内联 Base64 与 JSON 本身；不要只计算模块大小。

## 每个贡献的五个字段

每项严格包含 `kind`、`contributionId`、`title`、`actionId`、`params`：

- `kind` 只能为 `"command"`，没有事件、定时器或后台入口种类。
- `contributionId` 使用与 `id` 相同的标识语法，在本插件内唯一。不同插件可以使用相同贡献 ID，宿主用插件 ID 与贡献 ID 共同定位命令。
- `title` 为非空白普通文本，≤80 个 UTF-8 字节。
- `actionId` 必须属于该清单版本允许的封闭动作列表。
- `params` 必须与动作精确匹配，不接受任意额外字段、路由对象或 IPC 参数。

| `actionId` | `params` 的准确字段与规则 | 详细契约 |
| --- | --- | --- |
| `host.showInfo` | `title`：非空白文本 ≤80 字节；`text`：非空白文本 ≤2,000 字节。仅纯文本，不解释 HTML、Markdown 或链接 | [快速入门](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Quickstart) |
| `host.openPage` | 仅 `destination`；枚举见下文 | 本页下文 |
| `sandbox.computeSeries` | `runtime: "wasm-v1"`、`abi: "series-f64-v1"`、`moduleBase64`、`parameter`；后者严格含 `label`、`default`、`min`、`max` | [数值计算](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Compute) |
| `sandbox.accountWorkflow` | `runtime: "wasm-v1"`、`abi: "account-json-v1"`、`moduleBase64`、`defaultInput` | [账户工作流](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Account-Workflow) |
| `sandbox.strategy` | `runtime: "wasm-v1"`、`abi: "strategy-json-v1"`、`moduleBase64`、`defaultInput` | [自动策略](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Automatic-Strategy) |

`destination` 仅接受 `home`、`trading`、`charts`、`settings.general`、`settings.notifications`、`settings.about`。不接受 URL、文件路径、`settings.account`、交易对、订单或任意设置参数；以宿主显示的实际目标为准，不以插件起的标题为准。

计算参数的 `label` 非空白且 ≤80 字节；`default`、`min`、`max` 为 32 位整数，并满足 `-1,000,000 ≤ min ≤ default ≤ max ≤ 1,000,000`。账户/策略的 `defaultInput` 是内容可解析为 JSON 对象的字符串，不是直接嵌套对象，其字符串内容最多 4,096 个 UTF-8 字节。示例来宾可能对其中字段、顺序或格式施加更窄规则，必须另读该示例说明。

所有 `moduleBase64` 都必须为规范、带填充的标准 Base64，解码后有 Wasm v1 头且 ≤8,192 字节。通过清单解析不等于模块能执行：真实原生沙箱还禁止 import/WASI/start 等，限制内存与指令特性。请使用[生成好的真实清单与验证方法](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Examples-and-Validation)，不要复制含占位符的 ABI 示意当安装包。

## 能力声明与依赖

`requestedCapabilities` 只是请求上限，不代表已经授予。导入、同 ID 比较、启用、搜索或渲染都不授予账户权限；发布者字段和插件版本也不授予权限。

| 版本 | 可声明能力 |
| --- | --- |
| v1–v4 | 无，必须为 `[]` |
| v5 | `account.read`、`balances.read`、`positions.read`、`orders.read`、`market.read`、`trade.place`、`trade.cancel` |
| v6 | v5 的七项加 `strategy.run` |
| v7 | v6 的八项加 `trade.protect`、`trade.amend` |

必需与依赖规则：

- v5 必须声明 `account.read`，且至少包含一个账户工作流；运行时非空会话授权也必须包含它。
- v6/v7 必须声明并在启动/恢复时授权 `account.read` 与 `strategy.run`，且至少包含一个策略；实际授权只能是声明范围内的子集。
- v7 的 `trade.protect` 依赖 `trade.place` + `market.read`；`trade.amend` 依赖 `trade.place` + `orders.read` + `market.read`。清单声明与启动/恢复授权两层均检查依赖，新能力默认未勾选。`trade.amend` 本身不要求另有 `trade.protect`。
- 实际撤单必须具有 `trade.cancel` 与 `orders.read`。特别注意老 v6 的兼容规则：只声明 `trade.cancel`、未声明 `orders.read` 的旧清单并非整份失效；声明解析仍可接受，但启动授权不能授予缺少依赖的取消能力，只能选择不含撤单的安全子集。需要撤单的新清单应同时声明二者并重新导入、启用和授权。

v5 的 Run 只生成结果/提案，每次下单和撤单另行确认。v6/v7 授权的是一次带不可变限制的自动运行；明确启动后不逐单确认。交易所 API Key 原本的读取/交易权限仍需满足，插件授权不能提升 Key 权限；密钥绝不能写入清单或来宾模块。

能力对应的数据范围、快照完整性与模式缺口见[能力与数据](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Capabilities-and-Data)。`positions.read` 不意味着可按唯一分仓管理仓位；下单沿用交易所现有模式，没有模式选择或切换接口。

## 兼容与内容变化

选择满足需求的最低版本；不要向 v2 添加导航、向 v4 添加账户能力，或把 v5 账户工作流混进 v6/v7。v1–v5 不能声明 `strategy.run`，v1–v6 不能声明 `trade.protect` 或 `trade.amend`。旧宿主没有相应运行时就应拒绝，而不是忽略未知字段或降级执行。

所有清单语义都进入内容指纹，包括元数据、贡献顺序、动作、导航目标、模块字节、能力、默认输入及参数元数据。只修改清单 JSON 排版或结构对象键顺序不改变身份；`defaultInput` 的字符串内容本身属于字段值，改写其中 JSON 文本不是仅调整清单排版。修改语义产生不同内容身份，不能继承旧内容的启用和授权。原始文件不等于已导入副本，版本号更高也不会自动安装或覆盖。操作流程见[导入、身份与分发](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Lifecycle-and-Distribution)。

## 相关页面与来源

- [Wasm ABI 与沙箱](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Wasm-ABI)、[交易动作](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Trading-Actions)、[示例与验证](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Examples-and-Validation)。
- 源文件：[清单校验](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/src-tauri/src/plugin/manifest.rs)、[命令与参数](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/src-tauri/src/plugin/contribution.rs)、[计算参数](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/src-tauri/src/plugin/compute.rs)、[计算执行版本门禁](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/src-tauri/src/plugin/registry/compute.rs)、[工作流能力](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/src-tauri/src/plugin/workflow/contract.rs)、[策略声明依赖](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/src-tauri/src/plugin/strategy/contract.rs)、[策略运行授权校验](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/src-tauri/src/plugin/strategy/types.rs)。
