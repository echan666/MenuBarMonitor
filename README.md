# MenuBarMonitor · 极简菜单栏监控

🌐 **简体中文** | [English](./README_EN.md)

> 1.5MB 稳态 0% CPU 原生顶部菜单栏监控：Apple 27 Bento 面板 + 5档光学热感变色 + 免密一键释放内存

## 📥 最新版本下载

- **当前版本**：`v1.1.2` · 1.64 MB（Apple Silicon M1–M6 · macOS 14.0+ 纯原生 Swift）
- **GitHub Releases 下载**：[MenuBarMonitor v1.1.2 (.dmg)](https://github.com/echan666/MenuBarMonitor/releases/download/v1.1.2/MenuBarMonitor-v1.1.2-macOS.dmg)
- **全部历史版本**：[查看 Releases](https://github.com/echan666/MenuBarMonitor/releases/latest)
- **国内网盘备用**：[夸克网盘下载](https://pan.quark.cn/s/188b7b341ab0)
- **使用反馈与留言**：[前往版本更新与反馈专贴 (#1)](https://github.com/echan666/MenuBarMonitor/issues/1)

## 🎬 实机演示

https://github.com/user-attachments/assets/1ffe7a68-5458-42cb-8764-0a07dcffa5af

## ✨ 核心特性

- **按需采样机制**：未勾选的指标后台零轮询，Top 进程仅在下拉面板展开时异步抓取，收起即停。
- **三重安全护栏**：内置 `1.5s` 硬超时、监测 `kern.memorystatus_vm_pressure_level` 触及预警即停（高压状态绝不强推）、Swap 增量超 `64 MB` 立刻中止并 `defer munmap` 全量归还，零误杀、零卡顿。
- **高负载 3 秒自动毛玻璃警报**：CPU / 内存 / GPU 任一项突破 `95%` 时，菜单栏正下方滑出极简无焦点毛玻璃胶囊（`CPU 负载过高`），3 秒后自动淡出，不抢当前窗口输入焦点，并带滞回防刷屏冷却。
- **实时联动反馈**：在卡片内直点 `释放` 时菜单保持展开，用户可亲眼看到内存数字与进度条实时回落，按钮以翠青色短闪 `✓ 1.5G`；从菜单项触发则弹出翠青色 3 秒成功胶囊提示。

## 🖼️ 界面与功能预览

![MenuBarMonitor · Apple27主视觉横幅](https://github.com/user-attachments/assets/1a4e8fb4-e9e8-4774-bcb1-c89819f01850)

![MenuBarMonitor · 实机Bento拆解](https://github.com/user-attachments/assets/19cca905-bdf1-4f7f-a7bd-88143431b648)

![MenuBarMonitor 主视觉总览](https://github.com/user-attachments/assets/f52b611d-ad89-4fb2-9878-13833316a912)

![MenuBarMonitor 深色界面实机](https://github.com/user-attachments/assets/9b85456a-e612-46a8-9d6a-3a6d874bbc97)

## 📦 版本更新说明（v1.1.2）

- **版本号**：`v1.1.2`
- **更新说明**：1.5MB 稳态 0% CPU 原生顶部菜单栏监控：Apple 27 Bento 面板 + 5档光学热感变色 + 免密一键释放内存
- **安装包**：`MenuBarMonitor-v1.1.2-macOS.dmg`（1.64 MB）
- **SHA-256**：`499320ed23854350d58838d08bc028b139c617f767ba8827952d9e8cf837a9f5`

## 💬 使用反馈与更新动态

- **版本更新与反馈专贴**：[点击前往专贴直接评论留言](https://github.com/echan666/MenuBarMonitor/issues/1)
- **问题排查与功能建议**：[提交新 Issue](https://github.com/echan666/MenuBarMonitor/issues)

每次发布新版本都会第一时间上传至本仓库 Releases 并自动同步更新本页与专贴，欢迎 Watch / Star 追踪更新。

---

Made by **ECMacStudio**（[全部应用索引](https://github.com/echan666/ecmacstudio-releases)）
