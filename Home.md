# EasiFlux 插件开发文档

这套文档面向希望为 EasiFlux Desktop 编写本地工具、账户工作流和自动交易策略的开发者。先运行仓库中的示例，再修改可审阅源码、生成清单，最后通过应用导入并验证。

**文档核对日期：2026-10-18。** 内容以 main 提交 [`f12feae`](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/commit/f12feae30e9ee2478ca86fde6e050b83bc66e6f2) 为基准，覆盖 Manifest v1–v7。这里的 v7 是插件清单协议版本，不是应用版本号。

截至核对日，最新安装包 [v0.7.0](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/releases/tag/easiflux-desktop-tauri-v0.7.0) 对应提交 `8f81ed3`，包含 v6 策略运行时，未包含 PR #43 的 v7 改单和附带止盈止损。运行 v7 示例需要包含上述 main 提交的应用构建。应用会拒绝未知清单版本；不能通过降低清单版本号来启用新功能。

## 从哪里开始

| 你想完成的事 | 建议阅读 |
| --- | --- |
| 写第一个插件并在应用中看到结果 | [快速入门](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Quickstart) |
| 理解包结构、版本和命令声明 | [清单与版本](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Manifest) |
| 读取账户、余额、持仓、普通活动订单或行情 | [权限与数据](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Capabilities-and-Data) |
| 计算用户输入的一组数字 | [数值计算插件](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Compute) |
| 生成需要用户逐次确认的交易提案 | [账户工作流](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Account-Workflow) |
| 编写明确启动后持续执行的交易策略 | [自动交易策略](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Automatic-Strategy) |
| 查看下单、撤单、改单和附带保护的准确格式 | [交易动作](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Trading-Actions) |
| 实现 Wasm 导出、内存和 JSON 交互 | [Wasm ABI 与资源限制](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Wasm-ABI) |
| 修改源码、重建清单、验证真实来宾 | [示例与验证](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Examples-and-Validation) |
| 导入、停用、移除或更换本地版本 | [生命周期与分发](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Lifecycle-and-Distribution) |
| 处理清单拒绝、权限失效、运行失败或未知回执 | [排错与常见问题](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Troubleshooting) |

## 自动交易开发者的推荐路线

1. 用 v2 纯文本插件走通“导入 → 启用 → 执行命令”。
2. 学习权限与账户快照，确认自己需要的数据确实已开放。
3. 用 v5 工作流理解交易参数规范化和独立确认。
4. 阅读 v6/v7 策略的状态、回执和预算模型。
5. 从 [threshold-strategy v6](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/tree/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/examples/plugins/threshold-strategy) 或 [managed-entry v7](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/tree/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/examples/plugins/managed-entry) 修改源码，并执行配套离线检查。

这些示例演示接口与状态处理，不是可直接用于任意行情的交易策略。测试使用合成数据和注入宿主；通过测试不表示已经完成真实交易所验收。

## 当前框架提供什么

插件包入口是严格 JSON 清单。轻量命令由宿主解释；计算、工作流和策略可携带一个按固定 ABI 运行的无导入 WebAssembly 模块。当前没有通用 JavaScript/npm、Python、WASI 或原生动态库加载接口，也没有可安装任意第三方 SDK 的插件进程。

| 清单 | 能力概览 | 执行时机 |
| --- | --- | --- |
| v1 | 元数据与启用偏好 | 无插件命令 |
| v2 | 显示普通文本 | 用户点击 |
| v3 | 增加固定宿主页面入口 | 用户点击 |
| v4 | 增加有限数值序列计算 | 用户提交计算表单 |
| v5 | 授权账户快照、生成下单或撤单提案 | Run 只准备提案；每笔交易另行确认 |
| v6 | 原生监督的自动下单与自有订单撤单 | 用户明确授权并启动自动交易后 |
| v7 | 增加自有限价单改单、新开仓单附带 TP/SL | 受相同监督与显式能力授权约束 |

启用插件不等于授予交易权限。权限声明、当前用户授权、交易所 API Key 已有权限和宿主交易检查共同决定动作能否执行；插件不会获得 API Key 或 Secret。

## 编写交易策略前必须理解的语义

- `accepted` 表示请求被受理，不表示成交、撤单终态、最终改单状态或止盈止损已经生效。
- `unknown` 表示结果不能确认。宿主保留原动作身份并要求只读核对，不自动重发。
- 停止策略只阻止新的动作准入，不会自动撤销已有挂单或平仓。
- 自动策略依赖桌面进程运行和电脑保持唤醒；重启后需要明确恢复授权。
- 一个运行只交易所选的一个交易对，每账户最多一个活动运行。决策间隔为 5–60 秒，最长运行期限为 24 小时，并受动作和数量预算限制。

## 全仓/逐仓、合仓/分仓的当前边界

`positionIdx: 1/2` 表示多空方向，不表示合仓/分仓。当前插件快照没有 `margin_mode`、`is_separate_mode` 和 `pz_link_id`，交易动作也不提供模式切换或指定某笔分仓的字段。

下单沿用交易所当前模式。现有普通持仓路径按“交易对 + 持仓索引”识别持仓，同方向多笔分仓存在去重覆盖问题；插件不能据当前快照可靠指定某一笔分仓平仓。下单面板的固定“全仓”文字也不是实际模式确认。这些是当前实现限制，不能把多空索引或界面文字当作模式识别结果。

仓位级 TP/SL 修改、杠杆与保证金/模式变更、历史行情/指标 SDK、多交易对协调、任意网络和文件访问、在线签名市场、覆盖更新与回滚尚未通过插件接口开放。

## 文档与源码

Wiki 提供中文阅读路径；字段和行为以对应基准提交的原生校验为准。每篇页面均链接相关契约、类型或示例。宿主 IPC、UI 确认令牌和内部管理文件属于应用实现，不是供插件自行调用的扩展 API。

- [仓库插件作者指南](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/docs/plugin-authoring.md)
- [原生策略契约](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/docs/plugin-strategy-runtime.md)
- [示例目录](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/tree/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/examples/plugins)

下一步：[快速入门](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Quickstart)。
