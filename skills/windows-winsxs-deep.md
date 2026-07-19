---
name: windows-winsxs-deep
description: WinSxS 组件存储深度清理——DISM / ResetBase / 被取代更新 / .NET NGEN / 功能按需
trigger:
  - "WinSxS 太大"
  - "组件存储"
  - "C:\Windows\WinSxS"
  - "DISM Cleanup"
  - "ResetBase"
  - ".NET NGEN"
  - "功能按需"
risk: 🟡→🔴
---

# windows-winsxs-deep

> ⚠️ 铁律：**WinSxS 永远不要手动删文件**。只能走 DISM / 系统工具。手动删 = 下次开机进不了系统 or SFC 修不好。

先确认 WinSxS 到底吃了多少：

```cmd
# 管理员 PowerShell 或 cmd
Dism /Online /Cleanup-Image /AnalyzeComponentStore
```

输出最后几行会告诉你：
- 组件存储实际大小
- 是否是"建议清理"（`建议: 是` / `否`）

## 1️⃣ 标准清法（🟡，最常用）

```cmd
Dism /Online /Cleanup-Image /StartComponentCleanup
```

做什么：
- 删**已被取代**的组件版本（旧累积更新留下的尸体）
- 不碰当前生效版本
- 之后还能卸载已装更新（回滚仍在）

预期：≈ 1–5 GB，老机器（1809→22H2 一路滚上来的）能到 10G+。

## 2️⃣ 狠法：ResetBase（🔴，慎用）

```cmd
Dism /Online /Cleanup-Image /StartComponentCleanup /ResetBase
```

区别：
- 把所有"当前生效版本"之外的全砍，包括被取代的旧版 + 当前版之前的 delta
- `/ResetBase` 之后 → **已装更新不能再卸载**（`appwiz.cpl` 里"卸载更新"会变灰或失败，SFC / 修复安装仍可用）
- 对新装完、确定近期不滚驱动的机器划算；对日常在用机，建议只用第 1 种

预期：比标准法再多 0.5–2 GB。

> 💡 经验口：Win10/11 家用机，**只用 `/StartComponentCleanup` 就够了**，ResetBase 留给"刚装完系统 + 打完所有更新 + 确定稳定"的节点。

## 3️⃣ 被取代更新为什么会堆

Windows 累积更新逻辑：
- 每月一个 CU（如 KB5034441），里面含当月 + 修补
- 旧 CU 的组件**默认不删**，WinSxS 留着供卸载
- 滚了 2–3 年没清过 → WinSxS 8–15G 很常见

清完后再看大小：
```cmd
Dism /Online /Cleanup-Image /AnalyzeComponentStore
```

## 4️⃣ .NET NGEN 残留（容易被忽略）

.NET Framework 的 NGen 镜像也落 WinSxS 侧，清完累积更新可以顺手跑一次：

```cmd
# 32 位
C:\Windows\Microsoft.NET\Framework\v4.0.30319\ngen.exe executequeueditems
# 64 位
C:\Windows\Microsoft.NET\Framework64\v4.0.30319\ngen.exe executequeueditems
```

作用：把挂起的 NGen 编译跑完，顺便回收无效镜像。老机器跑一次 2–5 分钟。

## 5️⃣ 功能按需（Features on Demand）吃空间

WinSxS 里另一块大户是"可选功能"的 payload——比如：
- 打印服务器、IIS、Hyper-V 部分组件
- 旧版 DirectPlay、TFTP、TelnetClient
- "Windows 功能"里勾过又忘关的

查：
```powershell
Get-WindowsOptionalFeature -Online | Where-Object State -eq "Enabled"
```

关掉不用的（例：从来不打印的台式机可以关 PrintService 相关，但别关 Print-Services 里的 PDF 那项，Edge 打印靠它）：
```powershell
Disable-WindowsOptionalFeature -Online -FeatureName "Printing-PrintToPDFServices-Package"  # 举例，别瞎跑
```

⚠️ 不确定的功能先 Google 一下再关，IIS/Hyper-V/WSL 相关除非你用否则可以关。

## 6️⃣ 图形入口备选：cleanmgr

```cmd
cleanmgr /sageset:999
cleanmgr /sagerun:999
```

`sageset:999` 会弹框让你勾"Windows 更新清理 / 临时文件 / 回收站 / 缩略图"等，勾完存成 999 号配置，`sagerun:999` 一键跑。内部的"Windows 更新清理"本质上就是调 DISM。

## 🎯 决策树

```
WinSxS > 8G？
├─ 机器稳定、不想操心 → Dism /StartComponentCleanup 就够了 🟡
├─ 刚装完 + 打满更新 + 确定不回滚 → 加 /ResetBase 🔴
└─ 还想再抠 → 查 OptionalFeature + NGen 顺手跑
```

预期总收益：老机器一次性 3–10G，主要是清掉 1–2 年累积更新的 delta 和被取代版本。
