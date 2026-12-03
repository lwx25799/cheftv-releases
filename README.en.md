<div align="center">

<img src="docs/assets/banner.png" alt="ChefTV" width="100%" />

<p>
  Local-first infinite canvas desktop app for AI filmmaking: storyboards, multimodal generation, local FFmpeg post-production, and MCP automation on top of a single SQLite database.
</p>

<p>
  <a href="CHEF_VERSION"><img src="https://img.shields.io/badge/ChefTV-v0.1.0-C85A2B?style=flat-square&amp;labelColor=141413" alt="ChefTV v0.1.0" /></a>
  <a href="https://github.com/lwx25799/cheftv-releases/releases/latest"><img src="https://img.shields.io/badge/Releases-Windows%20x64%20%7C%20macOS%20ARM64-2B5B47?style=flat-square&amp;labelColor=141413" alt="Releases Windows x64 and macOS ARM64" /></a>
  <a href="#architecture"><img src="https://img.shields.io/badge/Stack-Go%201.26%20%7C%20React%2019%20%7C%20SQLite-575752?style=flat-square&amp;labelColor=141413" alt="Stack Go 1.26 React 19 SQLite" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Source%20Available%20%2F%20MIT-575752?style=flat-square&amp;labelColor=141413" alt="License" /></a>
</p>

<p>
  <a href="README.md">简体中文</a> ·
  <a href="#core-capabilities">Core capabilities</a> ·
  <a href="#changes-over-upstream">Changes over upstream</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#configuration-and-extensions">Configuration &amp; extensions</a> ·
  <a href="#license-and-attributions">License &amp; attributions</a>
</p>

</div>

## Why ChefTV

AI video work usually ends up split across browser tabs, prompt notes, NLE projects, and cloud drives. Asset references break easily, and project history gets locked inside a single cloud service. ChefTV builds on [glanderness/BeefTV](https://github.com/glanderness/BeefTV) (synced through upstream `v2.7.0`) under its own release version in [CHEF_VERSION](CHEF_VERSION). Managed account login and external brand links are off by default, so projects, canvases, media files, and encrypted provider keys stay in local SQLite and disk directories.

## Core capabilities

- Infinite canvas and multimodal graphs: Cross-platform Wails desktop app built with React 19 and Leafer UI. Text, image, video, and audio nodes live on one canvas with incremental entity saves. See the [feature list](docs/content/docs/overview/features.mdx) (Chinese) for baseline details.
- Local-only storage: Projects, canvas state, media assets, and encrypted provider keys stay in local SQLite and disk directories. The workspace opens directly with no sign-in or remote sync server.
- Built-in assistant and external MCP gateway: The built-in assistant (`agent-host/`) runs on Pi SDK with Durable SQLite sessions, Skills, and in-chat approval. External tools connect through `cheftv` CLI and `cheftv mcp serve` for Claude Code, Codex, Claude Desktop, and Cursor; see [External Agent Integration](docs/content/docs/backend/external-agents.mdx) and [CLI guide](docs/content/docs/backend/beeftv-cli.mdx) (Chinese).
- Pluginized model protocols: The host handles workspace and canvas basics while cloud and local model adapters extend via `beeftv.plugin/v2` manifests. The repository ships 82 protocol and extension packages.

## Changes over upstream

Baseline: [glanderness/BeefTV](https://github.com/glanderness/BeefTV) `v2.7.0` ([VERSION](VERSION)).

| Area | Optimizations and additions over upstream |
| --- | --- |
| Independent distribution and zero managed traffic | Tracks its own version in [CHEF_VERSION](CHEF_VERSION), changelog, and desktop app identity. Official login, managed billing, remote model catalogs, polling, and extra external links stay off by default, while `CHEFTV_MANAGED_ORIGIN` and `VITE_CHEFTV_*` remain available for self-hosted services. The desktop updater reads Ed25519-signed manifests from [lwx25799/cheftv-releases](https://github.com/lwx25799/cheftv-releases/releases/latest) for in-app delta/full updates with cross-product version guards, points the sidebar GitHub action there by default, and preserves populated legacy `BeefTV/` data directories on upgrade. CLI and MCP switch to `cheftv` (`cheftv.discover` and `cheftv.call`), keeping compatibility with `beeftv://`, `BEEFTV_*`, and `X-BeefTV-MCP`. |
| Workflow orchestration and canvas concurrency | Includes a form-based App Mode, scrubbed portable `.beeftv-workflow.json` import/export, and table-driven batch fan-out with budget controls. Concurrent canvas updates merge independent node writes against the read base, and agents can read and write model plugin panel parameters before generation. |
| Local post-production, audio, and NLE export | Local FFmpeg powers smart scene-splitting nodes, automatic BGM ducking, video Extend, image cutout/outpaint, character voice inheritance, a `video.lip_sync` slot, and plugin-driven 2x video upscaling with segmented quotes and idempotent recovery. The color-grade node adds temperature, tint, highlights, shadows, and `.cube` 3D LUTs matched across preview and backend render; timelines export to OTIO, FCPXML, and Jianying with clip relinking. |
| Offline review, assistant, and task reliability | Exports standalone offline HTML review packs and re-imports `review-notes.json` with pass/rework badges, timecodes, and one-click rework queueing. `Alt + Click` pins normalized coordinates on media nodes, and auto-review enforces retry caps plus an optional `maxExtraCost` limit. The built-in assistant supports full-clip and 60s-window multimodal review, per-model reasoning sliders, mid-run steering and prompt cards, visible tool receipts, disconnect recovery, and paginated history; generation shows live plugin quotes before execution, creates provider-constrained reference copies, and settles batch cancellations uniformly. |
| Dedicated extensions, offline skills, and release upkeep | Maintains 6 additional plugins in `plugin-packages/` (local ComfyUI with automatic Save (API Format) port parsing, APIMart, 302.AI audio with a sidebar voice library, Metaso H3, vgenv, and Krill review) plus a character-replacement plugin and 21 offline skill archives in `private-bundles/` verified on first launch in private builds (see [private bundles guide](private-bundles/README.md), Chinese). Desktop release automation builds Windows x64 and macOS Apple Silicon artifacts and publishes signed assets cross-repo; upstream updates from `glanderness/BeefTV` sync on demand via [sync_upstream.py](scripts/sync_upstream.py) with local budget/doc gates, reverting about 138 mechanical upstream file splits that added no functionality. |

## Architecture

![ChefTV System Architecture](docs/assets/architecture.png)

One Wails desktop process hosts the React WebView and a loopback Go server bound to `127.0.0.1`. Both the built-in Pi assistant (`agent-host/`) and external MCP clients (`cheftv mcp serve`) call the same `/api/*` and `/ops/*` local APIs. SQLite and `<UserConfigDir>/ChefTV/` (preserving populated legacy `BeefTV/` directories) are the only source of truth; outbound requests run only when you invoke configured model providers or a local ComfyUI server. See [local-first architecture](docs/local-first-architecture.md) (Chinese) for runtime boundaries.

## Quick start

### Local host development

Requirements: Go 1.26+ (with CGO/GCC for `go-sqlite3`), Bun, and Node.js (for `agent-host/`).

1. Start the local Go backend with an isolated data directory:

```bash
cd backend
CANVAS_BACKEND_DATA_DIR=../.local/project-workbench-debug go run ./cmd/server
```

2. Start the Vite frontend development server:

```bash
cd web
bun install
bun run dev
```

3. Open `http://localhost:3000` to enter the local workspace with no login step. To run browser preview and the Wails shell against one backend, run `./scripts/beeftv-shared-dev.sh`.

### Single-host Docker stack

```bash
docker compose up -d --build
```

Docker exposes only the frontend on `http://localhost:3000` and keeps the Go backend on internal port `8080`. For desktop builds and local verification, see [Quick Start](QUICKSTART.md), [Desktop Release Guide](docs/desktop-release.md), and [Local Desktop Development](docs/desktop-local-development.md) (Chinese).

## Configuration and extensions

### CLI and external MCP example

Create a read-only or read-write client token in the sidebar MCP panel, then launch the stdio MCP server or run scripts against the local workspace:

```bash
export CHEFTV_CLIENT_ID="<your-client-id>"
export CHEFTV_CLIENT_TOKEN="<your-client-token>"

# Start a read-only stdio MCP gateway exposing cheftv.discover and cheftv.call
cheftv mcp serve --read-only
```

<details>
<summary>Environment variables and optional brand endpoints (zero managed traffic by default)</summary>

| Variable | Purpose | Default |
| --- | --- | --- |
| `CANVAS_DESKTOP_DATA_DIR` | Isolated desktop workspace data directory | `<UserConfigDir>/ChefTV` (keeps populated legacy `BeefTV/`) |
| `CANVAS_BACKEND_DATA_DIR` | Standalone server data directory | `data` (use `../.local/project-workbench-debug` in local dev) |
| `CHEFTV_BASE_URL` | Override target workspace URL for `cheftv` CLI / MCP (`BEEFTV_BASE_URL` compatible) | Auto-discovers running desktop runtime |
| `CHEFTV_CLIENT_ID` / `CHEFTV_CLIENT_TOKEN` | CLI / MCP client credentials (`BEEFTV_*` compatible) | Unset |
| `CHEFTV_MANAGED_ORIGIN` | Optional custom managed backend origin (enables managed endpoints when set) | Unset (disabled, zero outbound requests) |
| `VITE_CHEFTV_MANAGED_SERVICE` | Set to `true` to re-enable managed account and official channel UI | Unset (hidden) |
| `VITE_CHEFTV_GITHUB_URL` | Optional override for sidebar GitHub repository link | `https://github.com/lwx25799/cheftv-releases` |
| `VITE_CHEFTV_DOCS_URL` / `VITE_CHEFTV_WEBSITE_URL` / `VITE_CHEFTV_X_URL` / `VITE_CHEFTV_WECHAT_QR_URL` / `VITE_CHEFTV_PLUGIN_DOCS_BASE_URL` | Optional custom external links for sidebar and plugin guides | Empty (hidden) |

</details>

<details>
<summary>Dedicated plugins maintained in plugin-packages/</summary>

Alongside 76 upstream-compatible protocol adapters, this repository maintains 6 dedicated plugins under `plugin-packages/`:

| Package | Scope | Manifest |
| --- | --- | --- |
| `beeftv-plugin-302ai-audio` | Voice design, TTS, music/SFX, transcription, and video review via 302.AI or DashScope | [package.json](plugin-packages/beeftv-plugin-302ai-audio/package.json) |
| `beeftv-plugin-apimart` | APIMart multimodal provider covering text, image, video, and audio | [package.json](plugin-packages/beeftv-plugin-apimart/package.json) |
| `beeftv-plugin-krill-review` | Visual and audio review via Gemini 4 Hydrogen over an existing Krill channel | [package.json](plugin-packages/beeftv-plugin-krill-review/package.json) |
| `beeftv-plugin-metaso-h3` | Metaso API provider for MiniMax H3 / Seedance video and MiniMax H3 image models | [package.json](plugin-packages/beeftv-plugin-metaso-h3/package.json) |
| `beeftv-plugin-vgenv` | vgenv V3 video generation and 2x canvas video upscale node | [package.json](plugin-packages/beeftv-plugin-vgenv/package.json) |
| `beeftv-plugin-local-comfyui` | Local or LAN ComfyUI runner (default `http://127.0.0.1:8188`) with automatic Save (API Format) port parsing | [package.json](plugin-packages/beeftv-plugin-local-comfyui/package.json) |

</details>

<details>
<summary>Upstream sync policy and local quality gates</summary>

Desktop release automation builds Windows x64 and macOS Apple Silicon installers plus signed update manifests and publishes them to [lwx25799/cheftv-releases](https://github.com/lwx25799/cheftv-releases/releases). Upstream updates from `glanderness/BeefTV` (`main`) are merged locally on demand (manually or via [sync_upstream.py](scripts/sync_upstream.py)), preserving [CHEF_VERSION](CHEF_VERSION), [CHEF_CHANGELOG.md](CHEF_CHANGELOG.md), [README.md](README.md), and [README.en.md](README.en.md).

Run the repository gates locally before merging:

```bash
node scripts/structure-budget.mjs
node scripts/deadcode-budget.mjs
./scripts/audit-public-docs.sh
```

See [CHEF_CHANGELOG.md](CHEF_CHANGELOG.md) and [CHANGELOG.md](CHANGELOG.md) for release history.

</details>

## License and attributions

This repository uses scoped licensing: eligible original additions from the commit introducing the new terms are under [`BeefTV Source Available License 1.0`](LICENSE) (Part A), historical MIT-licensed code keeps the MIT terms in Part B of `LICENSE`, and upstream or third-party components keep their own licenses. See the [license guide](docs/content/docs/overview/licensing.mdx) (Chinese), [Contributing](CONTRIBUTING.md), and [AGENTS.md](AGENTS.md).

Full copyright notices and third-party terms are in [`NOTICE`](NOTICE) and [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md). ChefTV builds on and acknowledges:

- [BeefTV](https://github.com/glanderness/BeefTV): Upstream baseline workspace.
- [影策 Open AI Canvas](https://github.com/ddcat-ai/open-ai-canvas): AI filmmaking canvas workflows, protocol architecture, and asset/task model.
- [infinite-canvas](https://github.com/basketikun/infinite-canvas): Infinite canvas interaction, connections, and zoom foundations.
- [Open Storyboard Canvas](https://github.com/ganbo-gab/open-storyboard-canvas) (acknowledging [Storyboard-Copilot](https://github.com/henjicc/Storyboard-Copilot)): Camera and lens prompt library.
- [Pi (Pi Agent)](https://github.com/earendil-works/pi): Agent execution loop and tool-calling runtime for the built-in assistant.
