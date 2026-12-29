# MoreInfo 1.0.12

- 修复通过 LeviLauncher 新版商店（Resource Hub → LeviMC）安装 `.mcmod` 时因 `manifest.json` 的 `name` 字段含空格导致 `ERR_PACKAGE_INSTALL_FAILED` 失败的问题，并将 `name` 规范为 `MoreInfo`。
- 更新安装包内 `manifest.json` 的中英文功能简介，并优化 `lip.toml` 配置。
- Fixes `ERR_PACKAGE_INSTALL_FAILED` when installing `.mcmod` from LeviLauncher's Resource Hub (LeviMC) by normalizing `manifest.json`'s `name` field to `MoreInfo` (matching `[A-Za-z0-9][A-Za-z0-9._-]*`).
- Updates the in-package `manifest.json` description and simplifies `lip.toml` for smoother LeviMC discovery.
