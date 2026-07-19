---
name: uninstall-residual
description: 卸了软件还留几 G，清残留
trigger:
  - "卸载残留"
  - "Program Files 还有"
  - "注册表残留"
risk: 🟡
---

# uninstall-residual

## Windows

### 标准卸载
设置 → 应用 → 已安装的应用 → 搜 → 卸载（优先用软件自带卸载器）

### 卸载后查这些地方
- `C:\Program Files` / `Program Files (x86)` — 剩的文件夹手动删
- `C:\Users\<你>\AppData\Local` + `AppData\Roaming` — 对应厂商名文件夹
- `C:\ProgramData` — 全局配置残留

### 注册表（🟡 谨慎）
```
regedit → HKEY_CURRENT_USER\Software
regedit → HKEY_LOCAL_MACHINE\SOFTWARE
```
卸载完搜厂商名删，删前导出备份（`文件 → 导出`）。

### 懒人法
Revo Uninstaller / Geek Uninstaller — 卸载时顺手扫残留，比手挖稳。

## macOS

```bash
# 应用本体
rm -rf /Applications/XXX.app

# 残留（对应 bundle id 搜）
~/Library/Application Support/XXX
~/Library/Preferences/com.xxx.*
~/Library/Caches/XXX
~/Library/Containers/XXX
```

进阶：`brew uninstall --cask xxx && brew cleanup`，Homebrew 装的用这个最干净。

## 预期收益
Adobe / Autodesk / 游戏平台 卸完不清残留常留 2–10G。
