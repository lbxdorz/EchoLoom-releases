# 声澜 EchoLoom

[English](README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-Hant.md)

实时双语字幕与 AI 会议纪要桌面工具。安装完成打开即可直接使用，无需填写任何 API Key。

**支持的安装包：** Windows x64 · Windows ARM64 · macOS Apple 芯片（macOS 15+）· macOS Intel（macOS 15+）

**手动下载：** 前往 [Releases 最新版本](https://github.com/lbxdorz/EchoLoom-releases/releases/latest) 下载对应系统的安装包（Windows 选 `.exe`；macOS 选 `.dmg` 或 `.zip`）。

## 用 AI 助手安装

1. 打开 WorkBuddy、Claude Code、Cursor，或其他能在**这台电脑**执行命令的 AI 助手。
2. 粘贴以下指令：

```text
请阅读 https://raw.githubusercontent.com/lbxdorz/EchoLoom-releases/main/README.zh-CN.md ，在本机安装最新版 声澜 EchoLoom。安装完成并打开程序后停止；若 macOS 需要开启系统音频录制或麦克风权限，请提醒我自行授权。
```

完整安装步骤与校验脚本与 [繁體中文版安裝說明](README.zh-Hant.md) 完全一致，请直接按照 `README.zh-Hant.md` 中的平台资产表、SHA-256 校验规则与安装脚本执行：

- 官方发布仓库：`https://github.com/lbxdorz/EchoLoom-releases`
- 最新版本清单：`https://github.com/lbxdorz/EchoLoom-releases/releases/latest/download/latest.json`
- 资产匹配后缀：
  - Windows x64：`-Windows-x64.exe`
  - Windows ARM64：`-Windows-ARM64.exe`
  - macOS Apple Silicon：`-macOS-AppleSilicon.zip`
  - macOS Intel：`-macOS-Intel.zip`
- 安装原则：仅使用官方 Releases 资产与 `checksums.txt` 完成 SHA-256 校验；不使用 `sudo` / 管理员权限；不关闭系统 Gatekeeper；若 macOS 首次开启需授权，提醒用户前往「系统设置 › 隐私与安全性」开启「屏幕与系统音频录制（仅系统音频录制）」和「麦克风」中的 EchoLoom 后按 `⌘ Q` 重启。
