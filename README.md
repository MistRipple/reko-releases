# Reko

**简体中文** | [English](#english)

100% 纯 Rust 编写的轻量级原生 macOS 剪贴板历史与瞬时召回工具（零 Electron / WebView / Swift 运行时，支持 macOS 26+ Liquid Glass 原生毛玻璃、离线 Vision 图片 OCR 搜字、双语切换与自动深浅色模式）。

![Reko 深色液态玻璃双栏主浮窗](screenshots/01-vertical-split-dark.jpg)

## 核心特性

- **零权限开箱即用**：基于 macOS Carbon `RegisterEventHotKey` 全局热键与 `NSPasteboard` 自适应低功耗轮询，核心历史采集、检索与 OCR 搜字无需任何隐私权限；可选开启辅助功能权限启用「选中后自动粘贴 `⌘V`」（ad-hoc 更新失效时优雅降级不卡死）。
- **离线 Vision 图片 OCR 搜字**：按需动态加载 macOS 原生 `Vision.framework`，后台低优先级离线识别截图中的中英文文字，搜索关键词直接命中历史截图，支持一键提取图中文字。
- **全能内容识别与去重**：支持纯文本、富文本（RTF）、图片（TIFF 自动无损转 PNG + 320px 缩略图 + SHA-256 磁盘去重）、文件/文件夹（含路径失效提示）、链接与颜色值（`#Hex` / `rgb()` / `hsl()` 实时色块）。
- **FTS5 全文 + 原生拼音检索**：基于系统 `libsqlite3`（WAL + FTS5 `trigram` + 短词回退）与 CoreFoundation 原生拼音/首字母索引，无需切输入法秒搜中文历史。
- **效率进阶全套**：双布局浮窗（垂直双栏/紧凑单栏/底部横向大卡片）、自定义分组收藏夹（Pinboards）、条目备注、在线编辑、12 项文本快捷加工、连续粘贴队列（Paste Stack）、浮窗拖拽输出、密码管理器自动过滤与本地加密备份导入导出。
- **双语 & 自动深浅色**：原生支持 简体中文 / English 实时切换，以及 跟随系统 / 浅色 / 深色 外观模式。

## 界面预览

### 离线 Vision 图片 OCR 搜字与一键提取

复制截图后自动在后台低优先级离线识别中英文文字，输入图中关键词即可直接命中历史图片，右侧实时呈现大图与可框选的 OCR 文本，按 `⌘O` 或点击按钮即可一键提取。

![Reko 离线 Vision 图片 OCR 搜字](screenshots/02-image-ocr-search.jpg)

### Paste 风格底部横向卡片栏与连续粘贴队列

一键切换底部横向大卡片布局，直观浏览图片缩略图、色块、代码片段与链接卡片；开启连续粘贴队列（Paste Stack）后可按顺序/倒序连续出队粘贴。

![Reko 浅色底部横向卡片栏与粘贴队列](screenshots/03-bottom-horizontal-bar.jpg)

### 浅色模式与实时内联编辑

完整适配浅色/深色/跟随系统外观模式；按 `⌘E` 可在预览区直接编辑历史文本并一键「保存并粘贴」，支持钉住浮窗持续参考。

![Reko 浅色模式与实时内联编辑](screenshots/04-inline-edit-light.jpg)

### 原生 6 标签设置中心与自定义热键

支持界面语言实时切换、深浅色外观、默认浮窗形态与弹出位置配置，以及零权限全局快捷键自定义录制器与可选自动粘贴增强开关。

![Reko 原生设置面板常规与外观](screenshots/05-settings-general-dark.jpg)

![Reko 快捷键录制器与自动粘贴设置](screenshots/06-settings-shortcuts-light.jpg)

## 常用快捷键

| 快捷键 | 功能 |
| :--- | :--- |
| `⌥V`（可自定义） | 全局唤起 / 收起 Reko 浮窗 |
| `⌃⌥V`（可自定义） | 开启连续粘贴队列 / 依次出队粘贴下一项 |
| `↑` / `↓`（横栏 `←` / `→`） | 切换选中条目并联动预览 |
| `⏎` / 双击 | 粘贴或复制当前条目（`⇧⏎` 切换纯文本/富文本） |
| `⌘1` – `⌘9` | 瞬选前 9 条历史 |
| `⌘P` / `⌘E` / `⌘O` / `⌘S` | 置顶 / 在线编辑 / 提取图中 OCR 文字 / 图片另存为 |
| `⌘,` | 打开设置与快捷键面板 |

## 安装与升级

**macOS 13 及以上 · Apple Silicon 和 Intel**

[下载 Reko 0.1.6 通用安装包](https://github.com/MistRipple/reko-releases/releases/download/v0.1.6/Reko-v0.1.6-universal.dmg) · [版本说明与校验和](https://github.com/MistRipple/reko-releases/releases/tag/v0.1.6) · [查看最新版](https://github.com/MistRipple/reko-releases/releases/latest)

两种芯片共用一个 Universal 2 安装包，macOS 会自动选择原生版本。打开 DMG，将 `Reko.app` 拖入「应用程序」。从旧版 arm64 安装包首次升级时，请先退出应用，再使用新版 DMG 或 Homebrew。此版本使用 MistRipple 自签名，未经 Apple 公证。macOS 可能限制首次启动。

**使用 Homebrew 安装**

```bash
brew tap MistRipple/tap
brew trust --cask mistripple/tap/reko
brew install --cask mistripple/tap/reko
```

升级用 `brew upgrade --cask mistripple/tap/reko`，卸载用 `brew uninstall --cask mistripple/tap/reko`。

## 问题反馈与建议

欢迎在 [Issues](https://github.com/MistRipple/reko-releases/issues/new/choose) 提交 Bug 反馈或功能建议。

---

<a id="english"></a>

## English

**Reko** is an ultra-lightweight, 100% pure-Rust native macOS clipboard history & instant recall utility with macOS 26+ Liquid Glass aesthetics, zero-permission core usage, offline Apple Vision image OCR search, bilingual UI (Chinese / English), and automatic Light/Dark appearance.

### Highlights

- **Zero-Permission Core + Optional Auto-Paste**: Uses Carbon `RegisterEventHotKey` and adaptive low-power `NSPasteboard` polling with zero required privacy permissions; optional Accessibility auto-paste degrades gracefully to copy-only with HUD feedback.
- **Offline Vision Image OCR**: On-demand `dlopen` `Vision.framework` recognizes Chinese & English text inside copied screenshots offline—search screenshots by their text or extract OCR text with one click (`⌘O`).
- **Rich Formats & Deduplication**: Text, RTF, Images (TIFF→PNG + 320px thumbnail + SHA-256 CAS), Files, Links, and Color swatches (`#Hex` / `rgb()` / `hsl()`).
- **Power Features**: Vertical Split / Compact / Bottom Horizontal layouts, Pinboards, Item Notes, Inline Text Editing, 12 Quick Actions, Paste Stack (FIFO/LIFO), Drag-and-Drop Out, password manager privacy filtering, and encrypted local backup/restore.

### Screenshots

| Vertical Split (Dark) | Offline Vision OCR Search |
| :---: | :---: |
| ![Vertical Split Dark](screenshots/01-vertical-split-dark.jpg) | ![Offline Vision OCR Search](screenshots/02-image-ocr-search.jpg) |

| Bottom Horizontal Bar & Paste Stack | Light Mode & Inline Editing |
| :---: | :---: |
| ![Bottom Horizontal Bar](screenshots/03-bottom-horizontal-bar.jpg) | ![Light Mode Inline Editing](screenshots/04-inline-edit-light.jpg) |

| Native Settings (General) | Custom Hotkeys & Auto-Paste |
| :---: | :---: |
| ![Settings General](screenshots/05-settings-general-dark.jpg) | ![Settings Shortcuts](screenshots/06-settings-shortcuts-light.jpg) |

### Installation

[Download Reko 0.1.6 for macOS](https://github.com/MistRipple/reko-releases/releases/download/v0.1.6/Reko-v0.1.6-universal.dmg) · [Release notes and checksums](https://github.com/MistRipple/reko-releases/releases/tag/v0.1.6) · [Latest release](https://github.com/MistRipple/reko-releases/releases/latest)

The Universal 2 DMG runs natively on Apple Silicon and Intel Macs with macOS 13 or later. Open the disk image and drag `Reko.app` to Applications. To upgrade from the arm64-only version, quit the app and use the new DMG or Homebrew. This release is self-signed by MistRipple and has not been notarized by Apple. macOS may restrict first launch.

```bash
brew tap MistRipple/tap
brew trust --cask mistripple/tap/reko
brew install --cask mistripple/tap/reko
```

To upgrade, run `brew upgrade --cask mistripple/tap/reko`. To uninstall, run `brew uninstall --cask mistripple/tap/reko`.
