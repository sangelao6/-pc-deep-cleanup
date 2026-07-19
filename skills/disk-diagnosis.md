---
name: disk-diagnosis
description: 快速定位"空间去哪了"，输出 Top5 占用目录
trigger:
  - "C盘红了"
  - "空间不足"
  - "disk full"
  - "哪占的空间"
  - "存储空间"
risk: 🟢
---

# disk-diagnosis

## 输入
- 系统（Windows / macOS）
- C 盘（或 /）剩余空间
- 用户是否愿意装一个小工具（WizTree / DaisyDisk）

## 执行流程

### Windows
1. 首选让用户体验 **WizTree**（免费，Treemap 视图最快）——比 Explorer 准
2. 不愿装软件 → `cmd` 里 `dir C:\ /s | find "字节"` 粗扫，或 PowerShell（注：C:\ 根递归较慢，仅粗定位用，首选 WizTree）：
   ```powershell
   # C:\ 根递归扫较慢（30s~几分钟），仅作粗定位，首选 WizTree
   Get-ChildItem C:\ -Directory -ErrorAction SilentlyContinue |
     Sort-Object @{e={($_.GetFiles('*','AllDirectories') | Measure-Object Length -Sum).Sum}} -Desc |
     Select-Object -First 10
   ```
3. 重点看：
   - `C:\Windows\WinSxS`
   - `C:\Users\<user>\AppData\Local\Temp`
   - `C:\Users\<user>\AppData\Local\Microsoft\Windows\INetCache`
   - `C:\ProgramData\Microsoft\Windows\WlanReport`
   - `C:\hiberfil.sys` / `C:\pagefile.sys`
   - `C:\Users\<user>\WeChat Files` / `Steam\steamapps`

### macOS
1. 苹果菜单 > 关于本机 > 存储空间（先看官方口径）
2. 终端 `ncdu ~` 或 `du -sh ~/Library/* | sort -h`（需 `brew install ncdu`）
3. 重点看：
   - `~/Library/Caches`
   - `~/Library/Containers`
   - `~/Library/Developer`（Xcode 用户巨坑）
   - `~/Library/Application Support/MobileSync/Backup`（iPhone 备份）
   - 本地 Time Machine 快照：`tmutil listlocalsnapshots /`

## 输出
给 Top5 占用项，每项标 🟢 可清 / 🟡 要看 / 🔴 别动，并预估"清掉能腾多少"。
