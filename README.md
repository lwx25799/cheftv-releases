<div align="center">

<img src="docs/assets/banner.png" alt="ChefTV" width="100%" />

<p>
  面向 AI 影视与短剧的本地无限画布桌面工作台，把分镜脚本、多模态生成、本地 FFmpeg 后期和 MCP 自动化放进同一个单机应用。
</p>

<p>
  <a href="CHEF_VERSION"><img src="https://img.shields.io/badge/ChefTV-v0.1.0-C85A2B?style=flat-square&amp;labelColor=141413" alt="ChefTV v0.1.0" /></a>
  <a href="https://github.com/lwx25799/cheftv-releases/releases/latest"><img src="https://img.shields.io/badge/Releases-Windows%20x64%20%7C%20macOS%20ARM64-2B5B47?style=flat-square&amp;labelColor=141413" alt="Releases Windows x64 and macOS ARM64" /></a>
  <a href="#系统架构"><img src="https://img.shields.io/badge/Stack-Go%201.26%20%7C%20React%2019%20%7C%20SQLite-575752?style=flat-square&amp;labelColor=141413" alt="Stack Go 1.26 React 19 SQLite" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Source%20Available%20%2F%20MIT-575752?style=flat-square&amp;labelColor=141413" alt="License" /></a>
</p>

<p>
  <a href="README.en.md">English</a> ·
  <a href="#核心能力">核心能力</a> ·
  <a href="#相对上游的优化与改动">上游优化对比</a> ·
  <a href="#系统架构">系统架构</a> ·
  <a href="#快速开始">快速开始</a> ·
  <a href="#配置与扩展">配置与扩展</a> ·
  <a href="#许可与归属">许可与归属</a>
</p>

</div>

## 为什么做 ChefTV

做 AI 视频往往要在网页标签、提示词文档、剪辑软件和网盘之间来回切换，素材引用容易断，密钥和工程也会锁死在单个云平台里。ChefTV 基于 [glanderness/BeefTV](https://github.com/glanderness/BeefTV)（已同步至上游 `v2.7.0`）独立演进，版本号单独维护在 [CHEF_VERSION](CHEF_VERSION)。应用默认关闭官方托管账号登录与外链，工程、画布、素材和加密后的渠道密钥都只存在本机 SQLite 与磁盘目录里。

## 核心能力

- 无限画布与多模态编排：前端基于 React 19 和 Leafer UI，通过 Wails 打包为跨平台桌面应用，在同一块画布上串联文本、图像、视频和音频节点并按实体增量保存。上游基础能力见 [功能清单](docs/content/docs/overview/features.mdx)。
- 单机本地存储：项目元数据、画布状态、媒体文件和加密后的渠道密钥只存放在本地 SQLite 与本机目录，免登录打开即用，不依赖远端数据库或托管同步服务。
- 内置助手与外部 Agent 接入：内置助手运行在 Pi SDK（Durable SQLite）之上，支持对话内审批与 Skills 执行；外部工具可通过 `cheftv` CLI 与 `cheftv mcp serve` 接入 Claude Code、Codex、Claude Desktop 或 Cursor，详见 [外部 Agent 接入](docs/content/docs/backend/external-agents.mdx) 与 [命令行指南](docs/content/docs/backend/beeftv-cli.mdx)。
- 协议插件化扩展：宿主只保留通用工作区与画布内核，第三方模型和本机推理服务按 `beeftv.plugin/v2` 清单扩展。当前仓库共包含 82 个协议与扩展包。

## 相对上游的优化与改动

相对上游 [glanderness/BeefTV](https://github.com/glanderness/BeefTV)（当前基线见 [VERSION](VERSION) `v2.7.0`）：

| 方向 | 相对上游的具体优化与扩展 |
| --- | --- |
| 独立发行与零托管出网 | 维护独立版本 [CHEF_VERSION](CHEF_VERSION)、更新日志与桌面应用标识，默认停用官方账号登录、托管计费、远端模型目录、托管轮询和多余外链，并保留 `CHEFTV_MANAGED_ORIGIN` 与 `VITE_CHEFTV_*` 按需接入自有服务。桌面端直接连接公开产物仓库 [lwx25799/cheftv-releases](https://github.com/lwx25799/cheftv-releases/releases/latest) 的 Ed25519 签名清单完成应用内更新与增量升级（拦截跨产品版本覆盖），侧栏 GitHub 入口默认指向该公开仓库，升级时自动沿用已有的非空旧版 `BeefTV` 数据目录。CLI 与 MCP 网关切为 `cheftv`（暴露 `cheftv.discover` 与 `cheftv.call`），同时兼容旧版 `beeftv://`、`BEEFTV_*` 与 `X-BeefTV-MCP`。 |
| 工作流编排与画布并发 | 新增表单视图（App Mode）、脱敏便携工作流 `.beeftv-workflow.json` 导入导出，以及表格驱动的批量扇出与预算控制。画布并发写入按读取基准合并独立节点改动，Agent 可直接读写模型插件面板参数并用于生成。 |
| 本地后期、音频与剪辑导出 | 新增本地 FFmpeg 智能拆镜节点、BGM 自动闪避、视频 Extend、图像抠图与扩图、角色音色继承、`video.lip_sync` 能力槽，以及插件驱动的 2x 成片超分（带分段报价与幂等取回）。调色节点扩展色温、色调、高光、阴影和 `.cube` 3D LUT（前端预览与后端渲染一致），时间线支持导出 OTIO、FCPXML 与剪映工程及片段 Relink。 |
| 离线审片、助手与可靠性 | 新增离线 HTML 审片包导出与 `review-notes.json` 回导，画布节点直接显示通过或返修角标与时间码并支持返修项一键入队；媒体节点支持 `Alt + 点击` 局部归一化坐标标注，自动复查限制重试次数并支持开销封顶 `maxExtraCost`。内置助手补齐整片与 60 秒区间多模态审片、按模型开放推理档位滑轨、运行中改向与提问选项、展示工具操作回执、断流恢复与长对话分页；生成前展示插件实时报价，支持参考图按渠道约束生成复用副本与统一批量取消结算。 |
| 专属扩展、技能与发版维护 | 在 `plugin-packages/` 额外维护 6 个扩展插件（本机 ComfyUI API JSON 自动端口解析、APIMart、302.AI 音频与侧栏音色库、秘塔 H3、vgenv 与 Krill 审片），并在 `private-bundles/` 提供 AI 角色替换插件与 21 个离线创作技能包（私有安装包首次启动按清单校验导入，见 [私有扩展说明](private-bundles/README.md)）。发版工作流聚焦 Windows x64 与 macOS Apple Silicon 双平台构建并跨仓发布到公开产物仓；上游通过 [sync_upstream.py](scripts/sync_upstream.py) 按需同步并运行本地门禁，同时回退约 138 个上游无功能变化的机械拆分文件。 |

## 系统架构

![ChefTV System Architecture](docs/assets/architecture.png)

桌面端用单个 Wails 进程承载 WebView 前端和仅监听 `127.0.0.1` 的 Go 服务。内置助手（`agent-host/`）与外部 MCP 客户端（`cheftv mcp serve`）共用同一套 `/api/*` 和 `/ops/*` 本地接口。项目、画布、任务状态与媒体文件全部落在本地 SQLite 和 `<UserConfigDir>/ChefTV/`（已有非空旧版 `BeefTV` 目录会自动沿用），只有运行你配置的模型渠道或本机 ComfyUI 时才会发请求。详见 [本地优先架构说明](docs/local-first-architecture.md)。

## 快速开始

### 本地前后端联调

前置要求：Go 1.26+（含编译 `go-sqlite3` 所需的 CGO/GCC）、Bun、Node.js（用于 `agent-host/`）。

1. 启动后端本地调试服务（使用隔离数据目录，不写入 `backend/data`）：

```bash
cd backend
CANVAS_BACKEND_DATA_DIR=../.local/project-workbench-debug go run ./cmd/server
```

2. 启动前端 Vite 开发服务器：

```bash
cd web
bun install
bun run dev
```

3. 打开 `http://localhost:3000`，直接进入免登录本地工作区。需要桌面壳与浏览器共用同一个后端热更新时，运行 `./scripts/beeftv-shared-dev.sh`。

### Docker 单机运行

```bash
docker compose up -d --build
```

默认只在宿主机暴露前端 `http://localhost:3000`，Go 后端 `8080` 留在容器内网。桌面安装包构建方式见 [快速开始](QUICKSTART.md) 与 [桌面发布文档](docs/desktop-release.md)，完整本地调试步骤见 [本地桌面开发与验收](docs/desktop-local-development.md)。

## 配置与扩展

### 命令行与外部 MCP 示例

在侧栏「MCP 接入」页面生成只读或读写客户端凭据后，外部 Agent 或终端脚本可直接操作本机工作区：

```bash
export CHEFTV_CLIENT_ID="<your-client-id>"
export CHEFTV_CLIENT_TOKEN="<your-client-token>"

# 以 stdio 模式启动只读 MCP 网关（暴露 cheftv.discover 与 cheftv.call）
cheftv mcp serve --read-only
```

<details>
<summary>环境变量与品牌接入配置（默认零托管出网）</summary>

| 变量 | 作用 | 默认值 |
| --- | --- | --- |
| `CANVAS_DESKTOP_DATA_DIR` | 桌面端隔离工作区数据目录 | `<UserConfigDir>/ChefTV`（保留已有非空 `BeefTV` 目录） |
| `CANVAS_BACKEND_DATA_DIR` | 独立服务端数据目录 | `data`（宿主机调试建议用 `../.local/project-workbench-debug`） |
| `CHEFTV_BASE_URL` | 覆盖 `cheftv` CLI / MCP 目标工作区地址（兼容 `BEEFTV_BASE_URL`） | 自动发现运行中的桌面实例 |
| `CHEFTV_CLIENT_ID` / `CHEFTV_CLIENT_TOKEN` | CLI / MCP 客户端凭据（兼容 `BEEFTV_*`） | 空 |
| `CHEFTV_MANAGED_ORIGIN` | 可选：后端自有托管服务地址（设置后启用托管接口） | 空（默认停用，零出网） |
| `VITE_CHEFTV_MANAGED_SERVICE` | 可选：设为 `true` 时前端恢复账号与官方渠道界面 | 未设置（隐藏） |
| `VITE_CHEFTV_GITHUB_URL` | 可选：覆盖侧栏 GitHub 仓库入口 | `https://github.com/lwx25799/cheftv-releases` |
| `VITE_CHEFTV_DOCS_URL` / `VITE_CHEFTV_WEBSITE_URL` / `VITE_CHEFTV_X_URL` / `VITE_CHEFTV_WECHAT_QR_URL` / `VITE_CHEFTV_PLUGIN_DOCS_BASE_URL` | 可选：侧栏与插件文档自定义外链 | 全部留空（隐藏） |

</details>

<details>
<summary>随包维护的专属扩展插件（plugin-packages/）</summary>

除 76 个上游兼容的模型协议包外，仓库在 `plugin-packages/` 中维护以下 6 个专属扩展：

| 插件包 | 能力范围 | 清单 |
| --- | --- | --- |
| `beeftv-plugin-302ai-audio` | 通过 302.AI 或阿里云百炼提供音色设计、配音、音乐/音效、转写与视频审片 | [package.json](plugin-packages/beeftv-plugin-302ai-audio/package.json) |
| `beeftv-plugin-apimart` | APIMart 多模态文本、图像、视频与音频渠道 | [package.json](plugin-packages/beeftv-plugin-apimart/package.json) |
| `beeftv-plugin-krill-review` | 通过现有 Krill 渠道调用 Gemini 4 Hydrogen 做画面与原声审片 | [package.json](plugin-packages/beeftv-plugin-krill-review/package.json) |
| `beeftv-plugin-metaso-h3` | 秘塔 API 的 MiniMax H3 / Seedance 视频与 MiniMax H3 生图渠道 | [package.json](plugin-packages/beeftv-plugin-metaso-h3/package.json) |
| `beeftv-plugin-vgenv` | vgenv V3 视频生成与画布 2x 视频超分节点 | [package.json](plugin-packages/beeftv-plugin-vgenv/package.json) |
| `beeftv-plugin-local-comfyui` | 连接本机或局域网 ComfyUI（默认 `http://127.0.0.1:8188`），自动解析 Save (API Format) 端口 | [package.json](plugin-packages/beeftv-plugin-local-comfyui/package.json) |

</details>

<details>
<summary>上游同步策略与本地质量门禁</summary>

桌面发版通过工作流跨仓构建 Windows x64 与 macOS Apple Silicon 安装包及签名更新清单并推送到 [lwx25799/cheftv-releases](https://github.com/lwx25799/cheftv-releases/releases)；平时通过本地手动合并或 [sync_upstream.py](scripts/sync_upstream.py) 按需同步 `glanderness/BeefTV`（`main`），同步时固定保留本仓库的 [CHEF_VERSION](CHEF_VERSION)、[CHEF_CHANGELOG.md](CHEF_CHANGELOG.md)、[README.md](README.md) 与 [README.en.md](README.en.md)。

提交或合入前在本地运行以下门禁：

```bash
node scripts/structure-budget.mjs
node scripts/deadcode-budget.mjs
./scripts/audit-public-docs.sh
```

历史版本记录见 [CHEF_CHANGELOG.md](CHEF_CHANGELOG.md) 与 [CHANGELOG.md](CHANGELOG.md)。

</details>

## 许可与归属

本仓库采用分范围许可：自引入新条款的提交起，符合条件的新增原创内容适用 [`BeefTV Source Available License 1.0`](LICENSE)（Part A）；此前按 MIT 发布的历史代码沿用同文件 Part B 的 MIT 许可；上游与第三方依赖保留各自许可。详细边界见 [许可说明](docs/content/docs/overview/licensing.mdx)，参与开发请阅读 [贡献指南](CONTRIBUTING.md) 与 [工程约定](AGENTS.md)。

完整版权与依赖清单见 [`NOTICE`](NOTICE) 与 [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)。本项目基于并致谢以下开源项目：

- [BeefTV](https://github.com/glanderness/BeefTV)：上游基线工作台。
- [影策 Open AI Canvas](https://github.com/ddcat-ai/open-ai-canvas)：AI 影视画布工作流、协议架构与任务模型基础。
- [infinite-canvas](https://github.com/basketikun/infinite-canvas)：无限画布交互、连线与缩放参考。
- [Open Storyboard Canvas](https://github.com/ganbo-gab/open-storyboard-canvas)（致谢 [Storyboard-Copilot](https://github.com/henjicc/Storyboard-Copilot)）：镜头提示词库来源。
- [Pi (Pi Agent)](https://github.com/earendil-works/pi)：内置创作助手的会话循环与工具调用运行时。
