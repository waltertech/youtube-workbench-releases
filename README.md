# YouTube 工作台下载

[下载最新正式版和 SHA256SUMS](https://github.com/waltertech/youtube-workbench-releases/releases/latest)

## 首次安装

- **Windows 10 或更新版本，x64**。下载文件名以 `Windows-x64-Setup.exe` 结尾的安装包，按提示为当前用户安装。安装包尚未签名。扫描媒体需要在 PATH 中配置 FFmpeg 和 FFprobe。Windows 版暂不支持剪辑导出和 Mac 原生封面执行器。
- **Apple Silicon Mac，macOS 26 或更新版本**。下载文件名以 `macOS-arm64.dmg` 结尾的安装包，将「YouTube 工作台」拖入 Applications。Mac 版内置 Python、FFmpeg、NumPy、Codex CLI、OCR 与封面组件。安装包尚未完成 Apple Developer ID 签名与公证。

## 更新

Windows 旧版请先手动安装 0.8.49。此后 Windows 和 Mac 均可点击右上角下载图标或「本机设置 → 检查更新」，查看更新说明并下载安装包，无需登录 GitHub。下载完成后，点击「打开安装包」。安装前请等待任务结束并退出工作台。

应用会校验 SHA-256。手动下载时，可用同一版本的 `SHA256SUMS` 核对文件完整性。校验值不能替代系统代码签名。

用户数据和素材位于应用外。旧开发版 Mac 用户可在首次检测页面选择「沿用旧版工作空间」，指向原来的 `.runtime` 目录，保留历史记录。

本仓库用于分发安装产物和更新清单。业务代码仓库保持私有。应用内含第三方声明，随附开源组件的对应源码、构建配方及许可证见相关版本的 `YouTubeWorkbench-corresponding-sources.tar.gz`。
