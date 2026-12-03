<div align="center">

# LocPilot

**点一下地图，改变 iPhone 定位。**

为 macOS 设计的 iPhone 模拟定位工具。连接手机，选择地点，即可发送位置。

[下载 Mac 版](https://github.com/RichardHuang0001/locpilot-macos15/releases/download/v1.0.2-macos15/LocPilot-1.0.2-macOS15-arm64.dmg) · [查看发行版](https://github.com/RichardHuang0001/locpilot-macos15/releases/tag/v1.0.2-macos15)

macOS 15 或更高版本 · Apple Silicon · 无需越狱

</div>

![LocPilot：点一下地图，改变 iPhone 定位](docs/images/locpilot-cover.png)

<sub>实际应用界面截图，使用模拟设备展示连接与选点状态。</sub>

## 简单选点，即刻出发

- **点击地图**：选择位置后自动发送到已连接的 iPhone。
- **搜索地点**：用系统地图搜索地址、地标和商家，选中结果即可定位。
- **一键恢复**：随时清除模拟位置，恢复真实定位。
- **为日常使用优化**：自动连接、会话失效后重试，并在设备状态中显示连接错误。

## 安装

1. [下载 LocPilot](https://github.com/RichardHuang0001/locpilot-macos15/releases/download/v1.0.2-macos15/LocPilot-1.0.2-macOS15-arm64.dmg)，打开 DMG，将 LocPilot 拖入「应用程序」。
2. 首次打开时，如 macOS 阻止运行，请右键点击 App，选择「打开」，再按系统提示确认。本版本使用临时签名，尚未经过 Apple 公证。
3. 在 App 菜单选择 **引擎 → 安装 / 修复定位引擎…**，完成后重启 App。首次安装需要联网；安装包不包含 Python 定位引擎。

## 使用

1. 用数据线连接 iPhone，解锁手机并选择「信任此电脑」。在手机的「设置 → 隐私与安全性 → 开发者模式」中开启开发者模式，按提示重启。
2. 打开 LocPilot，右上角手机图标变绿表示设备已连接。点击图标可查看连接状态及错误信息。
3. 点击地图上的位置，或按 **⌘F** 搜索并选择地点，LocPilot 会将所选位置发送到手机。
4. 点击右上角红色回转箭头，或按 **⌘⇧C**，恢复真实定位。

> 设备和系统版本可能影响连接及定位。本项目已验证 iOS 27.3 的连接和定位服务建立，但尚未完成该版本下发位置后的端到端验证。

## 从源码构建

需要 Apple Silicon Mac、macOS 15+、Command Line Tools 或 Xcode，以及 Python 3.10+。

```bash
git clone https://github.com/RichardHuang0001/locpilot-macos15.git
cd locpilot-macos15
bash scripts/setup-engine.sh
bash macos/build.sh
```

构建后的 App 位于 `macos/build/LocPilot.app`。更多检查与打包命令可参阅 [`macos/build.sh`](macos/build.sh) 和 [`macos/dist.sh`](macos/dist.sh)。

## 开源与致谢

LocPilot 基于 [Sein-Ding/locpilot](https://github.com/Sein-Ding/locpilot) 开发，感谢原作者及贡献者。本版本针对 macOS 15 进行了适配，并优化了地点搜索、设备连接和使用体验。

项目遵循 [GPL-3.0](LICENSE) 协议；第三方组件说明见 [NOTICE.md](NOTICE.md)。上游文档保留在 [中文](docs/upstream-README.md) / [English](docs/upstream-README.en.md)。
