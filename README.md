# Tend Releases

Tend 的公开更新清单、发行说明和安装包。源码仓库保持私有；本仓库不包含源码。

## 最新版本

见 [Releases](https://github.com/likx-likx/Tend-Releases/releases/latest)。

- 首次安装：下载 latest release 的 `Tend-<版本>.zip`，解压后把 `Tend.app` 拖到「应用程序」或 `~/Applications` 再打开。
- 之后：Tend 通过 Sparkle 自动检查更新；也可以打开 设置 → 更新 手动点「检查更新」。
- 自动更新 feed：`https://github.com/likx-likx/Tend-Releases/releases/latest/download/appcast.xml`
- 当前最新：1.0.2（构建 103）。这是给 1.0.1 用户的在线更新，修复 DeepSeek 思考模式占满输出预算的问题。

## 注意

- 要求 Apple Silicon，macOS 15+。
- 目前是 ad-hoc 签名，没有 Apple Developer ID 公证；首次打开可能需要右键 → 打开。
- 公开后任何拿到本仓库链接的人都可以下载安装包；源码仍保持私有。
- EdDSA 私钥只保存在发布机登录钥匙串，不在本仓库。
- 公开的更新 ZIP 会用 EdDSA 签名，App 内置公钥验签；校验失败不会安装。
