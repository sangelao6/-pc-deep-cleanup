---
name: gaming-library-mover
description: Steam / Epic 游戏库挪盘，解决 C 盘被 100G+ 大作撑爆
trigger:
  - "Steam 库"
  - "Epic"
  - "游戏挪盘"
  - "C盘被游戏占满"
  - "library folder"
risk: 🟡
---

# gaming-library-mover

> ⚠️ 别手动剪切 `steamapps\common` 里的文件夹——Manifest (.acf) 对不上会让你重下。

## Steam（最稳：用客户端内置"移动安装"）

适用：Steam 客户端较新版本（2019 之后都有）

1. **先建目标库**（如果 D 盘还没有）：
   - Steam → 设置 → 存储 → （右上 "+"）→ 选 D 盘路径，比如 `D:\SteamLibrary`
2. **挪游戏**：
   - Steam → 库 → 右键游戏 → 属性 → 已安装文件 → "移动安装文件夹" → 选 D:\SteamLibrary
   - Steam 自己搬，进度条走完自动改 acf，不会坏
3. **纯手动备选**（不推荐，但老版本 Steam 没"移动"按钮时用）：
   - 把 `steamapps\common\游戏名` 剪到 `D:\SteamLibrary\steamapps\common\`
   - 把 `steamapps\appmanifest_123456.acf` 剪到 `D:\SteamLibrary\steamapps\`
   - 重启 Steam，验证完整性

预期：单游戏 30–150G 不等，C 盘瞬间喘气。

## Steam 挪完验证
- 库里游戏图标还在、能启动 → 成功
- 若提示"未安装" → acf 没剪对，回到原位置重来

## Epic Games

Epic 没"移动"按钮，两种办法：

### 法 A：改库路径 + 重新指向（官方向）
1. Epic → 设置 → 把"安装位置"改成 D 盘新目录（如 `D:\EpicGames`）
2. 已有的游戏：把 `EpicGames\游戏名` 整个剪到 `D:\EpicGames\`
3. 回 Epic 库 → 点"安装" → 选 D 盘同路径 → Epic 会扫已存在文件 → 补差异（大部分不用重下）
   - 🟡 少数游戏会全盘重验，耗时但不重下

### 法 B：符号链接（不想重验时用）
```cmd
mklink /J "C:\Program Files\Epic Games\游戏名" "D:\EpicGames\游戏名"
```
先把游戏文件夹移到 D，再在原位建 junction。Epic 以为还在 C，实际在 D。
- 🟡 风险：Epic 大版本更新有时会拆 junction，能认出来就行

## Xbox Game Pass (PC)

- Xbox App → 设置 → 安装选项 → 改"游戏安装位置"到 D 盘新卷
- 已装的：得卸了重装到新卷（Xbox 没挪移功能，坑）
- 替代：Windows 设置 → 应用 → 已安装应用 → 搜游戏 → "移动"按钮（部分 UWP 可以，Win32 版 Gaming 不一定有）

## 避坑

- 🔴 挪之前确认目标盘 **NTFS**、剩余空间够，且不是 exFAT（Steam 验证会炸）
- 🟡 挪完第一次进游戏会"着色器重编"（Steam/DX12 游戏），正常
- 🟡 云存档不用担心，Steam/Epic 都云端同步，挪盘不影响

## 预期收益
单大作 50–120G，C 盘红 → 绿的常见解法。
