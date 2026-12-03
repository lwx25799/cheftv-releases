# ChefTV Changelog

## v0.1.0

- 基于 BeefTV v2.7.0 基线构建首个 ChefTV 独立桌面版本，支持 Windows x64 与 macOS Apple Silicon。
- 默认采用单机本地优先模式，关闭官方托管登录与出网探测；项目、画布、素材与加密后的模型密钥仅保存在本机目录，升级时自动沿用已有非空 `BeefTV` 数据目录。
- 接入 `lwx25799/cheftv-releases` 公开 GitHub Releases 签名更新源，支持应用内检查更新、断点续传、增量差量包升级与失败自动回滚。
- 随包提供 `cheftv` CLI 与 `cheftv mcp serve` 本地接入网关，内置 `plugin-packages/` 扩展插件与离线创作技能支持。
