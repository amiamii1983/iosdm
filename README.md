<div align="center">

# ⚡ iosdm

**轻量、简洁的原生 iOS / iPadOS 多线程断点续传下载器**  
**支持 iOS / iPadOS 15.0+ 至最新系统 · 海外网盘直链解析 · 自动跟随代理分流 · 空闲零耗电**

[![GitHub Stars](https://img.shields.io/github/stars/amiamii1983/iosdm?style=for-the-badge&logo=github&color=f59e0b)](https://github.com/amiamii1983/iosdm/stargazers)
[![GitHub Release](https://img.shields.io/github/v/release/amiamii1983/iosdm?style=for-the-badge&color=0ea5e9)](https://github.com/amiamii1983/iosdm/releases)
[![Downloads](https://img.shields.io/github/downloads/amiamii1983/iosdm/total?style=for-the-badge&color=10b981)](https://github.com/amiamii1983/iosdm/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-3b82f6?style=for-the-badge)](LICENSE)
[![Platform](https://img.shields.io/badge/平台-iOS%20%7C%20iPadOS%2015.0%2B-6366f1?style=for-the-badge)](#📥-下载安装包)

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

本项目基于 Swift 原生开发，全部源码完整开源，遵循 [MIT License](LICENSE)：

```bash
chmod +x scripts/build_ipa.sh
./scripts/build_ipa.sh
```

---

## 🌐 社区认可与友链

- **[LINUX DO](https://linux.do/)** — 真诚、友善、团结、专业，共建你我引以为荣之社区。感谢社区佬友的交流与支持，欢迎在社区或 GitHub Issues 提出建议与反馈！

---

## ❤️ 支持作者

本项目完全开源免费、无广告，业余时间持续维护与优化。  
如果 `iosdm` 帮到了你，欢迎点亮右上角 **⭐ Star** 收藏支持；如果愿意请作者喝杯咖啡（完全自愿），将是我持续迭代的最大动力，非常感谢！

<div align="center">
  <img width="240" alt="赞赏码" src="https://github.com/user-attachments/assets/112d50c3-323b-47da-b5c9-3787c4e6e36c" />
  <br /><sub><b>微信 / 支付宝赞赏支持，感谢您的每一份鼓励 ❤️</b></sub>
</div>
