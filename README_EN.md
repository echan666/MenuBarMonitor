# MenuBarMonitor v1.3.0

🌐 [简体中文](https://github.com/echan666/MenuBarMonitor#readme) | **English**

> 1.78 MB native menu bar monitor at 0.0% idle CPU: AppleSMC fan control, dual-page popover, one-click app quit, and passwordless memory purge

## 📥 Download Latest Release

- **Latest Version**: `v1.3.0` · 1.78 MB (Apple Silicon M1–M6 · macOS 14.0+ · 100% Native Swift)
- **Direct Installer (.dmg)**: [MenuBarMonitor v1.3.0 (.dmg)](https://github.com/echan666/MenuBarMonitor/releases/download/v1.3.0/MenuBarMonitor-v1.3.0-macOS.dmg)
- **Global Mirror (jsDelivr CDN)**: [MenuBarMonitor v1.3.0 (.dmg)](https://cdn.jsdelivr.net/gh/echan666/ecmacstudio-releases@main/MenuBarMonitor-v1.3.0-macOS.dmg)
- **All Releases**: [GitHub Releases](https://github.com/echan666/MenuBarMonitor/releases/latest)
- **Feedback & Discussions**: [Feedback & Release Thread (#1)](https://github.com/echan666/MenuBarMonitor/issues/1)

## 🎬 Live Demo

https://github.com/user-attachments/assets/ef112f62-8631-4ef4-80fe-e6d2ddfaf19e

## ✨ Key Highlights

- **Native AppleSMC Fan Control**: Real-time RPM monitoring with Auto, Cool, and Max presets, a 100 RPM custom slider, one-time helper daemon authorization (v1.3.0-r2) with one-click uninstall, and automatic hiding on fanless Macs.
- **Sustained High-RPM Stability**: Fixed asynchronous M6 F0Tg propagation and socket O_NONBLOCK race conditions, with automatic fallback to system control on .critical temperatures or app exit.
- **Refined Popover Contrast**: Improved floating capsule legibility (Monitor, Settings, Quit, Back) on dark backgrounds while keeping a borderless Apple Graphite dark appearance.
- **Lightweight Apple Silicon Build**: 1.78 MB arm64-apple-macos14.0 binary (Mach-O minos 14.0) supporting macOS 14/15/26/27 at 0.0% idle CPU.

## 🖼️ Screenshots & Overview

![MenuBarMonitor Dark Mode Dashboard](https://github.com/user-attachments/assets/def52ab6-fdb5-438d-9c74-942e76b30258)

![MenuBarMonitor Menu Bar Optical Thermal Tiers](https://github.com/user-attachments/assets/b445e225-de39-4678-8548-fa4aac306aca)

![MenuBarMonitor Light Mode Dashboard](https://github.com/user-attachments/assets/0b784951-acbd-46ab-a4e6-38ffd2d5f9b0)

![MenuBarMonitor Screenshot 4](https://github.com/user-attachments/assets/7bfe95e7-72b9-4e65-a1e6-35d8a43d779f)

## 📦 Release Notes (v1.3.0)

- **Version**: `v1.3.0`
- **What's New**: MenuBarMonitor v1.3.0 (1.78 MB · Apple Silicon · macOS 14.0+):
- Added native AppleSMC fan speed monitoring and one-time authorized fan control (Auto / Cool / Max presets plus a 100 RPM step custom slider). Requires administrator authorization once to install the local helper daemon (v1.3.0-r2), with passwordless control afterward and one-click uninstall in Settings; automatically hidden on fanless Macs.
- Fixed a 2-second fallback regression caused by asynchronous M6 F0Tg propagation and a socket O_NONBLOCK race condition, maintaining sustained high-RPM stability, with built-in .critical high-temperature and exit auto-restore to system control.
- Improved contrast for floating capsule controls (Monitor / Settings / Quit / Back) against dark backgrounds in both light and dark popovers, preserving the borderless Apple Graphite style in dark mode.
- Maintains arm64-apple-macos14.0 (Mach-O minos 14.0) compatibility across macOS 14/15/26/27 with 0.0% idle CPU usage.
- **Package**: `MenuBarMonitor-v1.3.0-macOS.dmg` (1.78 MB)
- **SHA-256**: `5f8c166c99e742a276a3841c4b3322bdf4f2a6615d754a149817107821dca8d7`

## 💬 Feedback & Updates

- **Feedback & Release Thread**: [Leave a comment on Issue #1](https://github.com/echan666/MenuBarMonitor/issues/1)
- **Bug Reports & Feature Requests**: [Open a New Issue](https://github.com/echan666/MenuBarMonitor/issues)

Every new release is published directly to GitHub Releases and synced here automatically. Star or Watch this repo to stay updated.

---

Made by **ECMacStudio** ([All macOS Apps](https://github.com/echan666/ecmacstudio-releases/blob/main/README_EN.md))
