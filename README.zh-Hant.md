# 聲瀾 EchoLoom

[English](README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-Hant.md)

即時雙語字幕與 AI 會議紀要桌面工具。

**支援的安裝包：** Windows x64 · Windows ARM64 · macOS Apple 晶片（macOS 15+）· macOS Intel（macOS 15+）

**手動下載：** 前往 [Releases 最新版本](https://github.com/linden-works/EchoLoom-releases/releases/latest) 下載對應系統的安裝檔（Windows 選 `.exe`；macOS 選 `.dmg` 或 `.zip`）。

## 用 AI 助手安裝

1. 開啟 WorkBuddy、Claude Code、Cursor，或其他能在**這部電腦**執行指令的 AI 助手。
2. 貼上以下指令：

```text
請閱讀 https://raw.githubusercontent.com/linden-works/EchoLoom-releases/main/README.zh-Hant.md ，在本機安裝最新版 聲瀾 EchoLoom。安裝完成並開啟程式後停止；若 macOS 需要開啟系統音訊錄製或麥克風權限，請提醒我自行授權。
```

3. 助手完成下載、校驗並開啟 **聲瀾 EchoLoom** 後，即可直接開始使用；macOS 首次使用請依提醒開啟「螢幕與系統音訊錄製（僅系統音訊錄製）」與「麥克風」權限後按 `⌘ Q` 重新開啟。

---

## AI 安裝說明

目標：為這部電腦安裝最新穩定版 **聲瀾 EchoLoom**、確認應用程式已開啟，然後停止。

規則：

- 只使用 [EchoLoom-releases](https://github.com/linden-works/EchoLoom-releases/releases) 的官方資產。
- 不要改用自行猜測的鏡像站。
- 不要使用 `sudo`／系統管理員權限。
- 不要結束已在運行的 EchoLoom（除非使用者明確要求覆蓋升級）。
- 本流程不修改使用者的系統安全全域設定（不要關閉系統 Gatekeeper）。
- 若缺少資產、SHA-256 校驗失敗或無法啟動：停止並回報錯誤。

### 1. 解析最新穩定版並鎖定 Tag

優先讀取靜態清單 `latest.json`（不耗用 GitHub API 額度）：

```bash
EL_REPO='https://github.com/linden-works/EchoLoom-releases'
EL_MANIFEST_URL="$EL_REPO/releases/latest/download/latest.json"
```

鎖定其中的 `tag_name`（格式為 `vX.Y.Z`），之後下載安裝包與 `checksums.txt` 都使用同一個 tag。請從該 tag 的資產清單選擇唯一對應項目；沒有匹配項就停止。

| 電腦 | 資產檔名結尾 |
| --- | --- |
| Windows x64 | `-Windows-x64.exe` |
| Windows ARM64 | `-Windows-ARM64.exe` |
| macOS Apple 晶片（macOS 15+） | `-macOS-AppleSilicon.zip` |
| macOS Intel（macOS 15+） | `-macOS-Intel.zip` |

在 macOS 上用 `uname -m`，必要時再加上 `sysctl.proc_translated`／`hw.optional.arm64` 辨識**原生** CPU，避免 Rosetta 終端誤選 Intel 包。

### 2. 檢查本機是否已安裝

- **macOS**：檢查 `/Applications/EchoLoom.app` 與 `~/Applications/EchoLoom.app` 的 `Contents/Info.plist` 中 `CFBundleShortVersionString`。
  - 若已是最新穩定版：直接執行 `open "<app 路徑>"`，前往第 4 步。
  - 若已安裝舊版且程式正在運行：回報目前版本與最新版本並停止（或提醒使用者透過應用內「設定 › 關於」一鍵升級）。
- **Windows**：檢查註冊表 `HKCU:\Software\Microsoft\Windows\CurrentVersion\Uninstall\EchoLoom` 的 `DisplayVersion` 及 `%LOCALAPPDATA%\EchoLoom\EchoLoom.exe`。
  - 若已是最新穩定版且檔案存在：直接啟動 `%LOCALAPPDATA%\EchoLoom\EchoLoom.exe`，前往第 4 步。
  - 若已安裝舊版且程式正在運行：回報目前版本與最新版本並停止（或提醒使用者在應用內升級）。

### 3. 下載、校驗並安裝

僅在第 2 步判定需要新安裝時執行。

#### macOS

安裝目標目錄優先選 `/Applications`（若無寫入權限則改用 `~/Applications`，不使用 `sudo`）：

```bash
bash <<'SH'
set -eu
EL_REPO='https://github.com/linden-works/EchoLoom-releases'
EL_MANIFEST=$(curl -fLsS "$EL_REPO/releases/latest/download/latest.json")
EL_MACHINE=$(uname -m)
EL_TRANSLATED=$(sysctl -in sysctl.proc_translated 2>/dev/null || true)
EL_ARM=$(sysctl -n hw.optional.arm64 2>/dev/null || true)
if [ "$EL_MACHINE" = arm64 ] || [ "$EL_TRANSLATED" = 1 ] || [ "$EL_ARM" = 1 ]; then
  EL_SUFFIX='-macOS-AppleSilicon.zip'
elif [ "$EL_MACHINE" = x86_64 ]; then
  EL_SUFFIX='-macOS-Intel.zip'
else
  echo "Unsupported CPU: $EL_MACHINE" >&2
  exit 1
fi
export EL_SUFFIX
read -r EL_TAG EL_FILE EL_URL <<EOF
$(printf '%s' "$EL_MANIFEST" | python3 -c '
import json, os, sys
d = json.load(sys.stdin)
tag = d["tag_name"]
suffix = os.environ["EL_SUFFIX"]
hits = [a for a in d.get("assets", []) if a.get("name", "").endswith(suffix)]
assert len(hits) == 1, f"Expected 1 asset ending with {suffix}, got {hits}"
print(tag, hits[0]["name"], hits[0]["browser_download_url"])
')
EOF
case "$EL_TAG" in v[0-9]*) ;; *) echo "Unexpected tag: $EL_TAG" >&2; exit 1 ;; esac

EL_TMP=$(mktemp -d "${TMPDIR:-/tmp}/echoloom-install.XXXXXX")
trap 'rm -rf "$EL_TMP"' EXIT
cd "$EL_TMP"
curl -fLsS "$EL_URL" -o "$EL_FILE"
curl -fLsS "$EL_REPO/releases/download/$EL_TAG/checksums.txt" -o checksums.txt
awk -v f="$EL_FILE" '{sub(/\r$/, "")} $2 == f {print; n++} END {if(n != 1) exit 1}' checksums.txt > selected.sha256
shasum -a 256 -c selected.sha256

mkdir -p extracted
ditto -xk "$EL_FILE" extracted
test -f extracted/EchoLoom.app/Contents/MacOS/EchoLoom

if [ -w /Applications ]; then
  EL_APP_DIR='/Applications'
else
  EL_APP_DIR="$HOME/Applications"
  mkdir -p "$EL_APP_DIR"
fi
EL_TARGET="$EL_APP_DIR/EchoLoom.app"
if [ -e "$EL_TARGET" ]; then
  echo "Target already exists: $EL_TARGET (stop without overwriting)" >&2
  exit 1
fi
mv extracted/EchoLoom.app "$EL_TARGET"
open "$EL_TARGET"
printf 'Tag: %s\nApp: %s\nAsset: %s\n' "$EL_TAG" "$EL_TARGET" "$EL_FILE"
SH
```

若 macOS 阻擋開啟（例如手動從瀏覽器下載過），先詢問使用者，再只針對應用程式執行：

```bash
xattr -dr com.apple.quarantine /Applications/EchoLoom.app
```

不要關閉整個系統的 Gatekeeper。

#### Windows（PowerShell）

```powershell
$ErrorActionPreference = 'Stop'
$repo = 'https://github.com/linden-works/EchoLoom-releases'
$manifest = Invoke-RestMethod -Uri "$repo/releases/latest/download/latest.json"
$tag = $manifest.tag_name
if ($tag -notmatch '^v[0-9]') { throw "Unexpected tag: $tag" }

$arch = [System.Runtime.InteropServices.RuntimeInformation]::OSArchitecture.ToString()
$suffix = switch ($arch) {
    'X64'   { '-Windows-x64.exe' }
    'Arm64' { '-Windows-ARM64.exe' }
    default { throw "Unsupported Windows architecture: $arch" }
}

$matches = @($manifest.assets | Where-Object { $_.name.EndsWith($suffix) })
if ($matches.Count -ne 1) { throw "Expected 1 asset ending with $suffix, found $($matches.Count)" }
$asset = $matches[0]

$tmp = Join-Path $env:TEMP ("echoloom-install-" + [guid]::NewGuid().ToString('N'))
New-Item -ItemType Directory -Force -Path $tmp | Out-Null
$exePath = Join-Path $tmp $asset.name
$sumPath = Join-Path $tmp 'checksums.txt'

Invoke-WebRequest -Uri $asset.browser_download_url -OutFile $exePath
Invoke-WebRequest -Uri "$repo/releases/download/$tag/checksums.txt" -OutFile $sumPath

$expected = (Get-Content $sumPath | ForEach-Object {
    if ($_ -match '^([0-9a-fA-F]{64})\s+(.+)$' -and $Matches[2].Trim() -eq $asset.name) { $Matches[1].ToLowerInvariant() }
})
if (@($expected).Count -ne 1) { throw "Checksum entry not found for $($asset.name)" }
$actual = (Get-FileHash -Path $exePath -Algorithm SHA256).Hash.ToLowerInvariant()
if ($actual -ne $expected[0]) { throw "SHA-256 mismatch: expected $($expected[0]), got $actual" }

Start-Process -FilePath $exePath
Write-Host "Tag: $tag"
Write-Host "Installer: $exePath"
```

啟動安裝程式後，程式會自動安裝至 `%LOCALAPPDATA%\EchoLoom\EchoLoom.exe` 並自動開啟主視窗。若 Windows 出現藍色安全提醒視窗，請提示使用者點選「其他資訊 → 仍要執行」。

### 4. 回覆使用者並結束

- **Windows** 回覆：

> 已完成安裝並開啟聲瀾 EchoLoom（`%LOCALAPPDATA%\EchoLoom\EchoLoom.exe`）。若系統跳出安全提醒，請點「其他資訊 → 仍要執行」；開會前直接點主視窗頂部的「開始聽」即可使用。

- **macOS** 回覆：

> 已完成安裝並開啟聲瀾 EchoLoom。首次使用請到「系統設定 › 隱私權與安全性」開啟 **「螢幕與系統音訊錄製（僅系統音訊錄製）」** 與 **「麥克風」** 中的 EchoLoom 開關，設定完成後按 `⌘ Q` 完全關閉再重新開啟即可收錄聲音。

本安裝流程到此結束，不要繼續執行錄音或更改其他設定。
