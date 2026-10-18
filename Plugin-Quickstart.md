# 第一个本地插件

本页带你用一份完整的 v2 清单完成导入、启用、执行和停用，再选择可审阅的真实 Wasm 示例。入门步骤不连接账户、不申请权限，也不提交交易。

[返回文档首页](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Home)

本文按 2026-10-18 核对的 `main` 提交 `f12feae30e9ee2478ca86fde6e050b83bc66e6f2` 编写。最新安装包 v0.7.0 包含 v6 策略，但不包含该提交中的 v7 交易管理；需要 v7 时必须使用包含相应实现的构建。不要仅修改 `schemaVersion` 来绕过旧宿主的拒绝。

## 1. 保存完整清单

把下面内容保存为一个普通的 UTF-8 JSON 文件，例如 `hello-plugin.json`。这是完整且可直接导入的最小单命令 v2 清单，没有 Base64 占位符，不需要编译器、API Key 或 SDK。

```json
{
  "schemaVersion": 2,
  "id": "com.example.hello-plugin",
  "publisherId": "com.example",
  "publisher": "示例作者",
  "name": "我的第一个插件",
  "description": "用一条只读命令检查本地插件导入与启用流程。",
  "version": "1.0.0",
  "contributions": [
    {
      "kind": "command",
      "contributionId": "hello.info",
      "title": "显示问候",
      "actionId": "host.showInfo",
      "params": {
        "title": "你好，插件作者",
        "text": "这段纯文本由本地插件提供。导入和启用不会自动执行命令。"
      }
    }
  ],
  "requestedCapabilities": []
}
```

`id` 是插件身份，`contributionId` 是该插件内的命令身份；上例均符合至少两段的小写反向域名格式。若相同插件 ID 已存在，宿主不会覆盖它：请先查看同 ID 比较，或为独立实验使用不同 ID。`publisher` 与 `publisherId` 都是作者自填信息，不是认证标志。

想先使用仓库原样示例，也可以下载 [workspace-guide/manifest.json](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/examples/plugins/workspace-guide/manifest.json)，它包含两条只读命令。

## 2. 从应用导入

1. 打开原生桌面应用，选择左侧一级导航「插件」，再选择「已安装插件」。也可进入「插件管理」。
2. 点击页头「导入本地清单」，选择刚保存的 JSON 文件。不要选择目录、ZIP 或网页地址；「插件市场」没有这个导入入口。
3. 在预览中核对名称、ID、版本、发布者信息，以及「显示问候」对应的 `host.showInfo` 动作。上例不应出现账户权限、Wasm 代码或交易动作。
4. 点击「确认导入」。预期结果是导入后的插件卡片出现，状态为停用；此时不会显示问候，也不会执行任何插件代码。

导入保存的是应用管理的副本，不会修改原文件；之后编辑 `hello-plugin.json` 也不会自动改变已导入内容。预览准备完成 300 秒后失效，需要重新选择文件；若显示结果尚未确认，先点击「重新扫描本地插件」确认状态，不要连续重新导入。

## 3. 明确启用并执行

1. 在插件卡片打开「启用插件」。启用只使当前内容可用，不会自动点击命令。
2. 在卡片找到「显示问候」对应的显示信息按钮并点击。也可在「已安装插件」切到「命令工作台」，搜索「显示问候」、`hello.info` 或 `com.example.hello-plugin`，核对插件身份后点击对应按钮。
3. 预期看到标题「你好，插件作者」和清单中的正文。它们按普通文本显示；HTML、Markdown 和 URL 不会被解释或激活，也不代表宿主背书。
4. 关闭「启用插件」以停用。预期命令不再可执行，已经显示的信息也被撤销。重新启用后必须再次点击，宿主不会重放旧命令。

加载、重新扫描、启停、导入、移除或操作结果未确认期间，命令可能暂时不可执行。卡片仍可见不等于动作仍获准执行。「命令工作台」位于插件页内，不是全局快捷键命令面板。

若要清理本次实验，先停用，再在应用中选择「移除本地包」并核对确认面板。它只移除符合所有权检查的受管副本，不删除你的原始 JSON。外部放置包和内置包不能通过该按钮删除。

## 4. 转向真实 Wasm 示例

v2 没有来宾代码。需要计算、账户工作流或自动策略时，从下表的生成好清单与同目录源码开始，不要把任意语言的编译产物直接塞入 `moduleBase64`。

| 目标 | 可直接导入的仓库清单 | 应审阅的同目录源码与下一步 |
| --- | --- | --- |
| v3 固定页面入口 | [workspace-shortcuts/manifest.json](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/examples/plugins/workspace-shortcuts/manifest.json) | 阅读同目录 `README.md`；点击只打开宿主白名单页面，不向插件返回页面数据 |
| v4 简单移动平均 | [series-sma/manifest.json](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/examples/plugins/series-sma/manifest.json) | 审阅 `plugin.wat`；输入 `1,2,3,4,5`，Period 为 `3`，明确点击 Run 后预期为 `4` |
| v5 账户快照与逐次确认提案 | [account-workflow/manifest.json](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/examples/plugins/account-workflow/manifest.json) | 审阅 `balance.wat`、`place.wat`、`cancel.wat`；Run 只准备结果或提案，每次真实下单/撤单都需另行确认 |
| v6 原生监督自动策略 | [threshold-strategy/manifest.json](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/examples/plugins/threshold-strategy/manifest.json) | 审阅 `strategy.wat`；先使用合成数据验证，再阅读启动授权与强制限制，不能把它当收益策略 |
| v7 附带保护开仓与改单 | [managed-entry/manifest.json](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/examples/plugins/managed-entry/manifest.json) | 审阅 `strategy.wat`；需要包含 v7 的构建，v0.7.0 不支持 |

已取得仓库且锁定 Rust 依赖可用时，在仓库根目录验证最简单的计算示例：

```powershell
node examples/plugins/series-sma/build.mjs --check
```

该命令核对已提交 Base64 是否由固定路径的 `plugin.wat` 生成，不连接账户、不实例化来宾，也不会修改清单。生成器只接受固定示例路径，不是任意源码编译 CLI；完整验证与其他示例命令见[示例与验证](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Examples-and-Validation)。本页没有声称这些命令已在你的环境运行通过。

所有 Wasm 来宾均无 import/WASI、文件访问、任意网络、密钥或第三方 SDK；解码后的单模块最多 8,192 字节，完整清单最多 16,384 字节。Node/浏览器可实例化不等于原生沙箱兼容，最终以真实原生沙箱检查为准。

v6/v7 的启动与 v5 不同：必须明确选择账户、能力、交易对、参数及全部强制限制，再确认真实自动交易；启动后不逐单确认。`accepted` 不是成交、撤单终态、最终改单状态或 TP/SL 生效承诺，`unknown` 不应自动重试，停止不撤单或平仓，重启不自动恢复交易权限。请在启动前完整阅读[自动策略](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Automatic-Strategy)。

## 相关页面与来源

- [清单版本与字段](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Manifest)、[导入、身份与分发](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Lifecycle-and-Distribution)、[故障排查](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/wiki/Plugin-Troubleshooting)。
- 源文件：[作者指南](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/docs/plugin-authoring.md)、[本地清单](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/docs/plugin-local-manifests.md)、[插件导航配置](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/src/components/layout/sidebarSections.ts)、[导入与命令工作台界面](https://github.com/Akiyy-dev/EasiFlux-Desktop-Tauri/blob/f12feae30e9ee2478ca86fde6e050b83bc66e6f2/src/components/plugins/PluginMarketplacePage.vue)。
