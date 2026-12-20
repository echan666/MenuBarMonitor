# MenuBarMonitor · 极简菜单栏监控

🌐 **简体中文** | [English](./README_EN.md)

> 1.78MB 稳态 0.0% CPU 原生菜单栏监控：AppleSMC 风扇调速 + 双页弹窗 + 运行应用一键关闭 + 免密一键释放内存

## 📥 最新版本下载

- **当前版本**：`v1.3.0` · 1.78 MB（Apple Silicon M1–M6 · macOS 14.0+ 纯原生 Swift）
- **国内高速直链（免梯 CDN）**：[MenuBarMonitor v1.3.0 (.dmg)](https://cdn.jsdelivr.net/gh/echan666/ecmacstudio-releases@main/MenuBarMonitor-v1.3.0-macOS.dmg)
- **GitHub Releases 下载**：[MenuBarMonitor v1.3.0 (.dmg)](https://github.com/echan666/MenuBarMonitor/releases/download/v1.3.0/MenuBarMonitor-v1.3.0-macOS.dmg)
- **全部历史版本**：[查看 Releases](https://github.com/echan666/MenuBarMonitor/releases/latest)
- **国内网盘备用**：[夸克网盘下载](https://pan.quark.cn/s/b313475df816)
- **使用反馈与留言**：[前往版本更新与反馈专贴 (#1)](https://github.com/echan666/MenuBarMonitor/issues/1)

## 🎬 实机演示

https://github.com/user-attachments/assets/ef112f62-8631-4ef4-80fe-e6d2ddfaf19e

## ✨ 核心特性

- **按需采样机制**：未勾选指标后台零轮询；运行应用多进程统计仅在弹窗展开时异步执行，收起即停。
- **实时转速与三档预设**：带风扇机型（`FNum >= 1`）在监控页新增「风扇」Bento 卡片，实时显示转速，提供 **`自动 | 清凉 | 全速`** 三档切换与 100 RPM 步进无刻度自定义滑块，并支持可选菜单栏「风扇」微胶囊（默认不勾选，不拉宽顶栏）。
- **一次性最小权限守护助手**：首次切换手动转速时弹出一次管理员密码框安装 `MBMFanHelper`（仅链接 `Foundation` + `IOKit`，无手动覆盖时零轮询），后续调速免密；设置页提供一键 `卸载`。
- **硬件级安全护栏**：针对 M6 异步 SMC 传播与 `O_NONBLOCK` 做了 `v1.3.0-r2` 稳态防回落加固；内置 `.critical` 高温自动交还系统、主进程退出自动恢复与看门狗保护；无风扇机型（如 MacBook Air）自动隐藏风扇卡片与菜单栏选项。
- **运行应用实时监控与一键关闭**：主监控页下方直接展示当前所有前台运行应用（自动排除 `Finder` 与自身），聚合统计 Chrome / 抖音 / Electron / WebKit 等多进程 Helper 的真实总内存与 CPU 占用，支持 `内存 | CPU` 排序切换。

## 🖼️ 界面与功能预览

![MenuBarMonitor · Apple27主视觉横幅](https://github.com/user-attachments/assets/28b8d28c-9ba6-4a97-9a44-6362a36f54c1)

![MenuBarMonitor · 实机Bento拆解](https://github.com/user-attachments/assets/fb47d824-8b0b-40cb-8ba8-f7099dabdf74)

![MenuBarMonitor 主视觉总览](https://github.com/user-attachments/assets/f52b611d-ad89-4fb2-9878-13833316a912)

![MenuBarMonitor 深色界面实机](https://github.com/user-attachments/assets/def52ab6-fdb5-438d-9c74-942e76b30258)

## 📦 版本更新说明（v1.3.0）

- **版本号**：`v1.3.0`
- **更新说明**：MenuBarMonitor v1.3.0（1.78 MB · Apple Silicon · macOS 14.0+）：
- 新增原生 AppleSMC 风扇转速监控与一次性授权调速（自动 / 清凉 / 全速三档与 100 RPM 步进自定义滑块），首次切换需管理员密码授权本地守护助手（v1.3.0-r2），后续免密，设置页支持一键卸载；无风扇机型自动隐藏。
- 修正 M6 异步 F0Tg 传播导致的 2 秒误回落与 socket O_NONBLOCK 竞态，保持长时高转速稳态运行；内置高温 .critical 与退出自动恢复系统控制逻辑。
- 优化浅色与深色弹窗悬浮胶囊（监视器 / 设置 / 退出 / 返回）在深色背景上的对比度，深色模式维持无边框 Apple Graphite 风格。
- 继续保持 arm64-apple-macos14.0（Mach-O minos 14.0）兼容 macOS 14/15/26/27 与稳态 0.0% CPU。
- **安装包**：`MenuBarMonitor-v1.3.0-macOS.dmg`（1.78 MB）
- **SHA-256**：`5f8c166c99e742a276a3841c4b3322bdf4f2a6615d754a149817107821dca8d7`

## 💬 使用反馈与更新动态

- **版本更新与反馈专贴**：[点击前往专贴直接评论留言](https://github.com/echan666/MenuBarMonitor/issues/1)
- **问题排查与功能建议**：[提交新 Issue](https://github.com/echan666/MenuBarMonitor/issues)

每次发布新版本都会第一时间上传至本仓库 Releases 并自动同步更新本页与专贴，欢迎 Watch / Star 追踪更新。

---

Made by **ECMacStudio**（[全部应用索引](https://github.com/echan666/ecmacstudio-releases)）
