# Tend Releases

Tend 的公开更新清单、发行说明和安装包。源码仓库保持私有；本仓库不包含源码。

## 最新版本

**[下载 Tend.dmg](https://github.com/likx-likx/Tend-Releases/releases/latest/download/Tend.dmg)** · Apple Silicon · macOS 15+

双击打开磁盘映像，将左侧 Tend 拖到右侧「应用程序」，复制完成后推出磁盘映像，从「应用程序」启动 Tend。

[查看最新版、更新记录和备用 ZIP](https://github.com/likx-likx/Tend-Releases/releases/latest)。文件名含 `-update.zip` 的包供应用内自动更新使用。

- 之后：Tend 通过 Sparkle 自动检查更新；也可以打开 设置 → 更新 手动点「检查更新」。
- 自动更新 feed：`https://github.com/likx-likx/Tend-Releases/releases/latest/download/appcast.xml`

## 注意

- 要求 Apple Silicon，macOS 15+。
- 目前是 ad-hoc 签名，没有 Apple Developer ID 公证；首次打开时 macOS 可能显示安全提示。
- 公开后任何拿到本仓库链接的人都可以下载安装包；源码仍保持私有。
- EdDSA 私钥只保存在发布机登录钥匙串，不在本仓库。
- 公开的更新 ZIP 会用 EdDSA 签名，App 内置公钥验签；校验失败不会安装。
