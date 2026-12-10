# MenuBarMonitor · 极简菜单栏监控

🌐 **简体中文** | [English](./README_EN.md)

> 1.8MB 稳态 0% CPU 原生菜单栏监控：双页弹窗 + 运行应用一键关闭 + 独立设置页 + 免密一键释放内存

## 📥 最新版本下载

- **当前版本**：`v1.2.1` · 1.86 MB（Apple Silicon M1–M6 · macOS 14.0+ 纯原生 Swift）
- **国内高速直链（免梯 CDN）**：[MenuBarMonitor v1.2.1 (.dmg)](https://cdn.jsdelivr.net/gh/echan666/ecmacstudio-releases@main/MenuBarMonitor-v1.2.1-macOS.dmg)
- **GitHub Releases 下载**：[MenuBarMonitor v1.2.1 (.dmg)](https://github.com/echan666/MenuBarMonitor/releases/download/v1.2.1/MenuBarMonitor-v1.2.1-macOS.dmg)
- **全部历史版本**：[查看 Releases](https://github.com/echan666/MenuBarMonitor/releases/latest)
- **国内网盘备用**：[夸克网盘下载](https://pan.quark.cn/s/75690b9fccb6)
- **使用反馈与留言**：[前往版本更新与反馈专贴 (#1)](https://github.com/echan666/MenuBarMonitor/issues/1)

## 🎬 实机演示

https://github.com/user-attachments/assets/ef112f62-8631-4ef4-80fe-e6d2ddfaf19e

## ✨ 核心特性

- **按需采样机制**：未勾选指标后台零轮询；运行应用多进程统计仅在弹窗展开时异步执行，收起即停。
- **运行应用实时监控与一键关闭**：主监控页下方直接展示当前所有前台运行应用（自动排除 `Finder` 与自身），聚合统计 Chrome / 抖音 / Electron / WebKit 等多进程 Helper 的真实总内存与 CPU 占用，支持 `内存 | CPU` 排序切换。
- **优雅退出 + 无响应自动强退**：每行右侧点击 **`关闭`** 即可原地退出应用且弹窗保持打开（方便连续清理多个高耗能应用）；若应用 2 秒内未响应，按钮自动切换为 **`强退`**（也支持按住 `Option` 点击直接强退），退出后顶部 CPU / 内存卡片实时回落。
- **独立 Apple 27 Bento 设置页**：底部设置全部迁入独立 `设置` 页（点底栏 `设置` 或右键状态栏图标直达），分组收纳 `显示项（全部/精简/仅图标）`、`布局/单位/频率`、`负载变色/负载提醒/开机启动` 与 `授权/检查更新`。
- **5 档光学热感色阶**（`0%–25%` 翠青 → `25%–50%` 钴蓝 → `50%–75%` 靛紫 → `75%–95%` 琥珀 → `≥95%` 绯红）+ `>95%` 3 秒无焦点毛玻璃警报胶囊。

## 🖼️ 界面与功能预览

![MenuBarMonitor · Apple27主视觉横幅](https://github.com/user-attachments/assets/28b8d28c-9ba6-4a97-9a44-6362a36f54c1)

![MenuBarMonitor · 实机Bento拆解](https://github.com/user-attachments/assets/fb47d824-8b0b-40cb-8ba8-f7099dabdf74)

![MenuBarMonitor 主视觉总览](https://github.com/user-attachments/assets/f52b611d-ad89-4fb2-9878-13833316a912)

![MenuBarMonitor 深色界面实机](https://github.com/user-attachments/assets/4379da0a-ae1e-4f43-9aa8-4e9aaab00100)

## 📦 版本更新说明（v1.2.1）

- **版本号**：`v1.2.1`
- **更新说明**：v1.2.1 紧急兼容性修复：显式锁定编译部署目标为 arm64-apple-macos14.0（Mach-O LC_BUILD_VERSION minos 14.0），彻底修复 macOS 14 Sonoma / macOS 15 Sequoia（如 M1 15.8.3）无法启动的问题，同时保留 v1.2.0 独立设置页与运行应用一键关闭。
- **安装包**：`MenuBarMonitor-v1.2.1-macOS.dmg`（1.86 MB）
- **SHA-256**：`fb7aee0eed8857956fec45f4284ab272eb60a375c5bad7dc26775ff02570d5f5`

## 💬 使用反馈与更新动态

- **版本更新与反馈专贴**：[点击前往专贴直接评论留言](https://github.com/echan666/MenuBarMonitor/issues/1)
- **问题排查与功能建议**：[提交新 Issue](https://github.com/echan666/MenuBarMonitor/issues)

每次发布新版本都会第一时间上传至本仓库 Releases 并自动同步更新本页与专贴，欢迎 Watch / Star 追踪更新。

---

Made by **ECMacStudio**（[全部应用索引](https://github.com/echan666/ecmacstudio-releases)）
