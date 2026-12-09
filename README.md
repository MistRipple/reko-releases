# Reko

**简体中文** | [English](#english)

100% 纯 Rust 编写的轻量级原生 macOS 剪贴板历史与瞬时召回工具（零 Electron / WebView / Swift 运行时，支持 macOS 26+ Liquid Glass 原生毛玻璃、离线 Vision 图片 OCR 搜字、双语切换与自动深浅色模式）。

## 核心特性

- **零权限开箱即用**：基于 macOS Carbon `RegisterEventHotKey` 全局热键与 `NSPasteboard` 自适应低功耗轮询，核心历史采集、检索与 OCR 搜字无需任何隐私权限；可选开启辅助功能权限启用「选中后自动粘贴 `⌘V`」（ad-hoc 更新失效时优雅降级不卡死）。
- **离线 Vision 图片 OCR 搜字**：按需动态加载 macOS 原生 `Vision.framework`，后台低优先级离线识别截图中的中英文文字，搜索关键词直接命中历史截图，支持一键提取图中文字。
- **全能内容识别与去重**：支持纯文本、富文本（RTF）、图片（TIFF 自动无损转 PNG + 320px 缩略图 + SHA-256 磁盘去重）、文件/文件夹（含路径失效提示）、链接与颜色值（`#Hex` / `rgb()` / `hsl()` 实时色块）。
- **FTS5 全文 + 原生拼音检索**：基于系统 `libsqlite3`（WAL + FTS5 `trigram` + 短词回退）与 CoreFoundation 原生拼音/首字母索引，无需切输入法秒搜中文历史。
- **效率进阶全套**：双布局浮窗（垂直双栏/紧凑单栏/底部横向大卡片）、自定义分组收藏夹（Pinboards）、条目备注、在线编辑、12 项文本快捷加工、连续粘贴队列（Paste Stack）、浮窗拖拽输出、密码管理器自动过滤与本地加密备份导入导出。
- **双语 & 自动深浅色**：原生支持 简体中文 / English 实时切换，以及 跟随系统 / 浅色 / 深色 外观模式。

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

## 安装方式

### 方式一：Homebrew 7+（推荐）

```bash
brew tap MistRipple/tap
brew trust --cask mistripple/tap/reko
brew install --cask MistRipple/tap/reko
xattr -dr com.apple.quarantine /Applications/Reko.app
```

> 说明：Reko 当前为免费本地签名（暂未接入 Apple 公证），首次安装或升级后需执行 `xattr -dr com.apple.quarantine /Applications/Reko.app` 清除隔离标记。

### 方式二：手动下载 DMG

前往 [Releases 页面](https://github.com/MistRipple/reko-releases/releases/latest) 下载最新的 `Reko-v*-arm64.dmg`，将 `Reko.app` 拖入「应用程序」文件夹后执行：

```bash
xattr -dr com.apple.quarantine /Applications/Reko.app
```

## 升级与卸载

```bash
# 升级
brew upgrade --cask reko && xattr -dr com.apple.quarantine /Applications/Reko.app

# 卸载（如需一并清理历史与设置，可加 --zap）
brew uninstall --cask reko
```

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

### Install via Homebrew (Homebrew 7+)

```bash
brew tap MistRipple/tap
brew trust --cask mistripple/tap/reko
brew install --cask MistRipple/tap/reko
xattr -dr com.apple.quarantine /Applications/Reko.app
```

Or download the latest `.dmg` from [GitHub Releases](https://github.com/MistRipple/reko-releases/releases/latest).
