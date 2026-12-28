# dsh-tool-everything

DSH（DeepSeek Harness）的 Everything 搜索工具插件。给 DSH Agent 注册
`everything_search` 工具：通过 [Everything](https://www.voidtools.com)
索引按文件名**全盘秒搜** Windows 文件系统。

> 🚀 **零配置**：无需启用 Everything HTTP 服务器，无需 es.exe，不改
> Everything 的任何设置。只要 Everything 在运行，装完插件就能用。

## ✨ 特性

- ⚡ **极速**：直接调用 Everything SDK（koffi FFI），走 IPC 通道——毫秒级响应
- 🔍 **完整语法**：通配符 `*.pdf`、`path:C:\code`、`ext:zip`、`size:>10mb`、`regex:`、`|` 或、`!` 非
- 🎯 **结构化结果**：返回路径 + 文件大小 + 是否文件夹，UI 自动渲染搜索卡片
- 📦 **零依赖安装**：自带 `Everything64.dll`，无需系统安装任何额外组件
- 🔥 **DSH 原生**：Cordis 插件，支持 HMR 热重载，无需重启 DSH

## 📋 前提

- Windows 系统
- [Everything](https://www.voidtools.com/Everything-Download) **正在运行**
- DeepSeek Harness（DSH）**0.1.0-rc.6 ~ 0.4.x**（含 `0.2.1-rc.2`、`0.3.0-rc.1`、`0.4.0-rc.1`；`koffi` 由 DSH 自带）

## 🛠️ 安装

```powershell
dsh plugin --profile web add "github:Luoning77/dsh-tool-everything"
```

装完**硬刷新浏览器**（`Ctrl+Shift+R`），**新开会话**即可使用。

> ⚠️ 请确认安装的是 **0.2.3 及以上**版本。0.2.0 的 `peerDependencies`
> 只声明了 `^0.1.0-rc.6`，会被 DSH 0.2.x 的兼容性检查判为不兼容并拒绝安装
> （报错 `incompatible-version`）。0.2.1 改用 `engines.dsh` 声明兼容范围，
> 但上限 `<0.3.0-0` 会把 `0.3.0-rc.1` 这类 0.3.0 预发布版排除在外，在
> DSH 0.3.x 启动时会被拒绝加载；0.2.2 把上限放宽到 `<0.4.0-0`，
> 仍不包含 DSH 0.4.x；0.2.3 把上限放宽到 `<0.5.0-0`。

### 从旧版本升级

```powershell
dsh plugin --profile web add "github:Luoning77/dsh-tool-everything"
```

若之前装过 0.2.0、0.2.1 或 0.2.2，重新执行上面的 `add` 即可覆盖。若 profile 里残留了
0.2.0 的版本豁免（`compatibility.json`），升级后可以删掉，不再需要。

## ⚙️ 配置

| 字段 | 默认 | 说明 |
| --- | --- | --- |
| `maxResults` | `100` | 单次返回结果上限 |
| `timeoutMs` | `30000` | 工具超时预算（ms） |
| `everythingDllPath` | 包内 `native/` | 自定义 Everything64.dll 路径（一般不用） |

## ❌ 错误码

| code | 含义 |
| --- | --- |
| `EVERYTHING_SDK_LOAD_FAILED` | 找不到或无法加载 `Everything64.dll` |
| `EVERYTHING_NOT_RUNNING` | Everything 未运行 |
| `SEARCH_ABORTED` | 工具被超时/用户取消终止 |

## 🧩 技术细节

```
┌─────────────────────────────────────────────┐
│  DSH Agent (你)                              │
│  调用 everything_search("npm", max=10)       │
├─────────────────────────────────────────────┤
│  dsh-tool-everything (本插件)                │
│  koffi FFI → Everything64.dll               │
├─────────────────────────────────────────────┤
│  Everything SDK (IPC 通道)                   │
├─────────────────────────────────────────────┤
│  Everything.exe (全盘 NTFS 索引引擎)         │
└─────────────────────────────────────────────┘
```

- `Everything64.dll` 来自官方 [Everything SDK](https://www.voidtools.com/support/everything/sdk/)（[Everything-SDK.zip](https://www.voidtools.com/Everything-SDK.zip)，SDK 2.x，供 Everything 1.4 使用，并与 Everything 1.5 兼容）。
  已于 2026-12-28 与官网最新包（Last-Modified 2026-08-14 10:26 UTC+8）逐字节比对，SHA-256 一致：
  `81b5be18126acd2c2b913f8f4a821e476b18393cdd3debd03387c50afd8db88f`。
  Everything 1.5 的 SDK3（`Everything3_x64.dll`）是另一套命名管道 API，与本插件调用的 `Everything_*` 接口不兼容，因此不替换
- FFI 通过 [koffi](https://koffi.dev) 实现（DSH 自带）
- 插件单文件 `lib/index.js`，ESM 模块，Cordis 插件规范
- 版本兼容：`engines.dsh` 声明 `>=0.1.0-rc.6 <0.5.0-0`，同时保留
  `peerDependencies` 的 `^0.1.0-rc.6 || >=0.2.0-rc.1 <0.5.0-0` 双区间，
  让 0.1.x ~ 0.4.x 各代运行时都能通过 DSH 的兼容性检查
- 提示词说明仍通过 `ctx.systemPrompt.section()` 注册，而不是工具定义的
  `guidance` 字段：`guidance` 从 DSH 0.2.3-alpha.3 才开始支持，改用它会失去
  0.1.x ~ 0.2.2 的兼容性；`systemPrompt.section()` 在 0.4.0-rc.1 中仍然可用

## 📄 License

[MIT + No Capture License (MITNC-1.1)](LICENSE)，全文来自 [the-shop/mitnc](https://github.com/the-shop/mitnc)。
这里的 NC 指 No Capture，不是 Creative Commons 的 NonCommercial：未被排除的个人、公司都可以自由使用、修改、分发和商用；
只有符合许可证第 2 条排除条件的 AI 实验室及其关联方不获得授权。该许可证是 source-available，不是 OSI 认可的开源许可证。

随包附带的 `native/Everything64.dll` 属于 Everything SDK，仍按其自带的
[MIT 许可](native/LICENSE)（Copyright (C) 2016 David Carpenter）分发。

## 🙏 致谢

- [voidtools](https://www.voidtools.com) — Everything 文件搜索引擎
- [koffi](https://koffi.dev) — Node.js FFI 库
- [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) — DSH Agent 框架
