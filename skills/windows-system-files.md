---
name: windows-system-files
description: Windows 专属大户：hiberfil / pagefile / WinSxS / 更新缓存
trigger:
  - "hiberfil"
  - "休眠文件"
  - "WinSxS"
  - "更新缓存"
  - "C盘怎么这么大"
risk: 🟡→🔴
---

# windows-system-files

> ⚠️ 这一档动的是系统文件，每步先问用户"要不要做"，默认不做。

## 1️⃣ 休眠文件 hiberfil.sys

- 路径：`C:\hiberfil.sys`
- 大小 ≈ 物理内存的 40–75%（16G 内存 ≈ 6–12G）
- 关休眠（**不用笔记本睡眠 / 不按电源键睡眠的可以关**）：
  ```cmd
  powercfg -h off
  ```
- 回退：`powercfg -h on`
- 🟡 风险：关了之后"休眠"功能没了，但"睡眠"还在；笔记本用户如果用合盖休眠就别关。

## 2️⃣ 虚拟内存 pagefile.sys

- 路径：`C:\pagefile.sys`
- 一般别关（会崩大程序）。可以挪去 D 盘：
  - 此电脑 → 属性 → 高级系统设置 → 性能 → 高级 → 虚拟内存
  - 取消"C 盘自动管理" → 设 D 盘 → 重启
- 🔴 风险：16G 以下内存不建议关，只建议挪。

## 3️⃣ WinSxS（组件存储）

- **绝不手动删**，只用 DISM：
  ```cmd
  Dism /Online /Cleanup-Image /StartComponentCleanup
  ```
  更狠一点（清被取代版本）：
  ```cmd
  Dism /Online /Cleanup-Image /StartComponentCleanup /ResetBase
  ```
  ⚠️ `/ResetBase` 之后不能再卸载已装更新，慎点。
- 预期：≈ 1–5 GB
- 🟡 风险

## 4️⃣ Windows 更新缓存

- 路径：`C:\Windows\SoftwareDistribution\Download`
- 步骤：
  ```cmd
  net stop wuauserv
  net stop bits
  del /q /s C:\Windows\SoftwareDistribution\Download\*
  net start wuauserv
  net start bits
  ```
- 预期：≈ 0.5–4 GB
- 🟡 风险

## 5️⃣ 系统还原点

- 此电脑 → 属性 → 系统保护 → 配置 → 删还原点 / 调最大占用百分比
- 老机器常被吃掉 10–20G
- 🟡 风险：删了就没回滚点了，先确认最近没在折腾驱动再动

## 预期收益
hiberfil(6–12G) + pagefile 挪(腾 C 盘) + WinSxS(1–5G) + 更新缓存(0.5–4G) + 还原点(可达 20G)，组合拳视机器年龄 5–30G 不等。
