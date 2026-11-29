<div align="center">

# ⚡ iosdm

**轻量、简洁的原生 iOS / iPadOS 多线程断点续传下载器**  
**支持 iOS / iPadOS 15.0+ 至最新系统 · 海外网盘直链解析 · 自动跟随代理分流 · 空闲零耗电**

[![GitHub Stars](https://img.shields.io/github/stars/amiamii1983/iosdm?style=for-the-badge&logo=github&color=f59e0b)](https://github.com/amiamii1983/iosdm/stargazers)
[![GitHub Release](https://img.shields.io/github/v/release/amiamii1983/iosdm?style=for-the-badge&color=0ea5e9)](https://github.com/amiamii1983/iosdm/releases)
[![Downloads](https://img.shields.io/github/downloads/amiamii1983/iosdm/total?style=for-the-badge&color=10b981)](https://github.com/amiamii1983/iosdm/releases)
[![Platform](https://img.shields.io/badge/平台-iOS%20%7C%20iPadOS%2015.0%2B-6366f1?style=for-the-badge)](#📥-下载安装包)
[![Free](https://img.shields.io/badge/完全免费-无广告-22c55e?style=for-the-badge)](#✨-功能特点)

👉 **[点击这里前往 Releases 下载最新 `.ipa` 安装包](https://github.com/amiamii1983/iosdm/releases)** 👈

*如果 iosdm 帮你在 iPhone / iPad 上顺畅下载了大文件，欢迎点亮右上角 **⭐ Star** 支持一下！*

</div>

---

## ✨ 功能特点

- **HTTP / HTTPS 多线程断点续传**：多线程分片加速、随时暂停恢复、重启 App 不丢进度。
- **海外网盘直链解析**：内置支持 **MediaFire、Google Drive、Dropbox、Pixeldrain、Gofile、OneDrive、GitHub**，自动拦截误下 HTML 网页。
- **智能代理与国内外分流**：支持自动跟随系统 / VPN 代理软件（Shadowrocket 小火箭、Surge、Quantumult X、Loon、Clash 等），也支持手动配置 HTTP / SOCKS5 与国内直连分流。
- **轻量省电 & 导出方便**：纯原生实现，空闲零后台耗电；下载完成后可直接在 App 内预览、一键保存到「文件」App 或分享给其他应用。

---

## 📥 下载安装包

前往 [**GitHub Releases**](https://github.com/amiamii1983/iosdm/releases) 下载未签名 `.ipa`：
- **`iosdm-iPhone.ipa`**：iPhone 手机专用版
- **`iosdm.ipa`**：iPhone + iPad 通用版

---

## 🛠️ 安装方式

### 方式一：LiveContainer + SideStore 稳定版（推荐）

1. 电脑端用 **iLoader** 连接设备安装 **LiveContainer + SideStore 稳定版**，并在设备「设置 -> 通用 -> VPN 与设备管理」信任证书（按需开启开发者模式）。
2. 设备安装 **LocalDevVPN**，配置并开启连接：
   - **通道 IP**：`10.7.0.0/24`
   - **装置 IP**：`10.7.0.255/24`
3. 在 SideStore / LiveContainer 中完成登录与刷新后，导入 `iosdm.ipa` 或 `iosdm-iPhone.ipa` 即可使用。
4. 刷新完毕后，下载国外网盘时切回常用代理软件并保持 iosdm 默认「自动代理」即可。

### 方式二：其他方式

- **TrollStore（巨魔商店）**：直接导入 `.ipa` 免签永久安装。
- **其他工具**：使用 Sideloadly、AltStore、爱思助手或 Xcode 签名安装。

---

## 🔧 本地构建

```bash
chmod +x scripts/build_ipa.sh
./scripts/build_ipa.sh
```

---

## 🌟 作者的其他精选项目

如果你喜欢简洁实用的免费工具，也欢迎逛逛我的另外两个项目，觉得好用欢迎顺手点个 ⭐ **Star**：

| 项目 | 简介 | 支持平台 |
| :--- | :--- | :--- |
| 🛡️ **[PurityChecker](https://github.com/amiamii1983/PurityChecker)** | **节点纯净度与测速工作台** — 本地批量检测代理 IP 纯净分（原生/住宅/广播/CF 漂移预警）、克制测速、一键导出至 v2rayN / v2rayNG / 小火箭及节点格式互转 | Win / Mac / Android / iOS |
| ⚡ **[iosdm](https://github.com/amiamii1983/iosdm)** | **原生 iOS / iPadOS 多线程断点续传下载器（本项目）** — 海外网盘直链解析、自动跟随代理分流 | iOS / iPadOS |
| 🐟 **[Fish-Puzzle](https://github.com/amiamii1983/Fish-Puzzle)** | **小鱼方块** — 完全免费无广告的经典「街霸方块」复刻，支持竖横屏与本地双人 Wi-Fi 联机对战 | Android / iOS / Chrome / Edge |

---

## ❤️ 支持作者

本项目完全免费、无广告，业余时间持续维护与优化。  
如果 `iosdm` 帮到了你，欢迎点亮右上角 **⭐ Star** 收藏支持；如果愿意请作者喝杯咖啡，将是我持续迭代更多实用工具的最大动力，非常感谢！

<div align="center">
  <img width="240" alt="赞赏码" src="https://github.com/user-attachments/assets/112d50c3-323b-47da-b5c9-3787c4e6e36c" />
  <br /><sub><b>微信 / 支付宝赞赏支持，感谢您的每一份鼓励 ❤️</b></sub>
</div>
