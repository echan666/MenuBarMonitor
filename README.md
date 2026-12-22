# MenuBarMonitor · 极简菜单栏监控

🌐 **简体中文** | [English](./README_EN.md)

> 1.81MB 稳态 0.0% CPU 原生菜单栏监控：冰蓝→火红温控监测 + AppleSMC 风扇调速 + 应用一键关闭 + 免密释放内存

## 📥 最新版本下载

- **当前版本**：`v1.3.1` · 1.81 MB（Apple Silicon M1–M6 · macOS 14.0+ 纯原生 Swift）
- **国内高速直链（免梯 CDN）**：[MenuBarMonitor v1.3.1 (.dmg)](https://cdn.jsdelivr.net/gh/echan666/ecmacstudio-releases@main/MenuBarMonitor-v1.3.1-macOS.dmg)
- **GitHub Releases 下载**：[MenuBarMonitor v1.3.1 (.dmg)](https://github.com/echan666/MenuBarMonitor/releases/download/v1.3.1/MenuBarMonitor-v1.3.1-macOS.dmg)
- **全部历史版本**：[查看 Releases](https://github.com/echan666/MenuBarMonitor/releases/latest)
- **国内网盘备用**：[夸克网盘下载](https://pan.quark.cn/s/db4e101a833c)
- **使用反馈与留言**：[前往版本更新与反馈专贴 (#1)](https://github.com/echan666/MenuBarMonitor/issues/1)

## 🎬 实机演示

https://github.com/user-attachments/assets/b6d7e312-ece1-43ae-bd4a-c143dd6a3099

## ✨ 核心特性

- **按需采样机制**：未勾选指标后台零轮询；运行应用多进程统计仅在弹窗展开时异步执行，收起即停。
- **免提权、免输密码**：启动时通过只读 `AppleSMC` 动态发现本机温度键（兼容 M1–M6+ 与 Intel，无硬编码芯片表，笔记本自动回退电池温度），分桶限流采样保障 `0.0%` 稳态 CPU。
- **监控页「温度」Bento 卡片**：位于风扇卡片上方，实时显示 CPU 均温、状态胶囊（`正常 / 偏暖 / 偏高 / 过热`）、全宽锚定 5 段渐变热力条，以及 `峰值 / GPU / SSD`（笔记本含 `电池`）读数。
- **冰蓝 → 火红五档专用温标**：`<50°C` 冰蓝 → `50–65°C` 晴蓝 → `65–80°C` 暖金 → `80–92°C` 烈橙 → `≥92°C` 火红，菜单栏可选开启 `TMP` 微胶囊。
- **高温防抖提醒**：设置页新增 `高温提醒`（`关 / 85° / 90° / 95°`，默认 `90°`），超阈值弹出无焦点火红温度警报（内置 `5°C` 滞回与 `30s` 冷却防刷屏）。

## 🖼️ 界面与功能预览

![MenuBarMonitor · Apple27主视觉横幅](https://github.com/user-attachments/assets/28b8d28c-9ba6-4a97-9a44-6362a36f54c1)

![MenuBarMonitor · 实机Bento拆解](https://github.com/user-attachments/assets/fb47d824-8b0b-40cb-8ba8-f7099dabdf74)

![MenuBarMonitor 主视觉总览](https://github.com/user-attachments/assets/f52b611d-ad89-4fb2-9878-13833316a912)

![MenuBarMonitor 深色界面实机](https://github.com/user-attachments/assets/e3e0d788-58fb-46fe-9abc-de8daf876e02)

## 📦 版本更新说明（v1.3.1）

- **版本号**：`v1.3.1`
- **更新说明**：v1.3.1 新增免提权 AppleSMC 多传感器温控监测：
- 动态发现并采样 CPU 均温、峰值、GPU、SSD 与电池温度（笔记本自动回退），无风扇机型同样可用
- 采用「冰蓝 → 晴蓝 → 暖金 → 烈橙 → 火红」五档专用温标与全宽锚定 5 段渐变进度条
- 菜单栏可选开启 TMP 微胶囊，设置页「显示项」优化为对称双行排版
- 新增高温提醒（关 / 85° / 90° / 95°，带 5°C 滞回与 30 秒冷却防刷屏）
- 风扇助手维持 v1.3.0-r2 不变，升级后无需重新授权（1.81 MB，arm64-apple-macos14.0 全兼容 macOS 14–27）
- **安装包**：`MenuBarMonitor-v1.3.1-macOS.dmg`（1.81 MB）
- **SHA-256**：`7eeec1815ebfa29253fa13b6cf57200a230239f2c9c244f7af088f8cced4287a`

## 💬 使用反馈与更新动态

- **版本更新与反馈专贴**：[点击前往专贴直接评论留言](https://github.com/echan666/MenuBarMonitor/issues/1)
- **问题排查与功能建议**：[提交新 Issue](https://github.com/echan666/MenuBarMonitor/issues)

每次发布新版本都会第一时间上传至本仓库 Releases 并自动同步更新本页与专贴，欢迎 Watch / Star 追踪更新。

---

Made by **ECMacStudio**（[全部应用索引](https://github.com/echan666/ecmacstudio-releases)）
