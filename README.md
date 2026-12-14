# OpenSync 公测版下载 · Beta downloads

> 产品正式名称确定前，暂用代号 **OpenSync**。这里只提供安装包，用于内测和公测。
> Pre-release builds for testers. The product's final name is still being decided.

**像网盘一样简单的私有多端文件夹同步**：文件只在你自己的电脑之间点对点传输，不经过任何第三方云。

## 下载（最新版本见右侧 Releases）

| 系统 | 下载哪个文件 |
|---|---|
| macOS（Apple 芯片：M1/M2/M3/M4） | `OpenSync-版本-mac-arm64.dmg` |
| macOS（Intel 芯片） | `OpenSync-版本-mac-amd64.dmg` |
| Windows 10/11 | `OpenSync-版本-windows-amd64-setup.exe`（便携版：`…-portable.zip`） |
| Windows（ARM 设备） | `OpenSync-版本-windows-arm64-setup.exe` |
| Ubuntu / Debian | `opensync_版本_amd64.deb`（ARM：`_arm64.deb`） |
| 其它 Linux | `OpenSync-版本-linux-amd64.tar.gz`，解压后运行 `./install.sh` |
| 服务器（Hub） | `opensync-hub-linux-amd64` 等，或使用 `install-hub.sh` |

## 第一次打开时的安全提示（测试版还没有签名）

- **macOS**：如果提示“无法验证开发者”，在应用上**右键 →「打开」→「打开」**；或到「系统设置 → 隐私与安全性」底部点「仍要打开」。
- **Windows**：如果出现“Windows 已保护你的电脑”，点**「更多信息」→「仍要运行」**。
- **Linux 桌面**：需要 GTK4 和 WebKitGTK 6.0：`sudo apt install libgtk-4-1 libwebkitgtk-6.0-4`。

## 怎么开始

1. 打开管理员发给你的**连接链接**（形如 `https://服务器地址/j/XXXXXXXX`），按系统下载并安装。
2. 打开 OpenSync：它会自动读出剪贴板里的链接，点「连接」即可。
3. 把文件夹拖进窗口，你的其它电脑会自动同步。已经在用 Syncthing 的话，可以在首页「一键迁移」。

## 反馈问题

请在本仓库的 **[Issues](../../issues)** 里提交，尽量写清楚：

- 系统和版本（例如 macOS 15 / Windows 11）
- 做了什么、看到了什么、期望看到什么
- 截图，以及日志文件 `opensync.log`。它所在的配置目录：macOS 是 `~/Library/Application Support/OpenSync/`，Windows 是 `%APPDATA%\OpenSync\`，Linux 是 `~/.config/OpenSync/`

请不要在 Issues 里贴出你的连接链接、密码或服务器地址。

---

**English:** download the installer for your system from **Releases**. Builds are not code-signed yet: on macOS right-click → Open; on Windows click "More info → Run anyway". Open the connection link your admin sent you, launch the app and click Connect. Please report problems in **Issues** (without links, passwords or server addresses).

The sync engine is [Syncthing](https://syncthing.net) (MPL-2.0), shipped unmodified.
