---
name: startup-audit
description: 开机慢 / 风扇常转，查启动项 + 计划任务 + 服务
trigger:
  - "开机慢"
  - "启动项"
  - "fan loud"
  - "风扇狂转"
  - "后台占用"
risk: 🟡
---

# startup-audit

## Windows

### 工具（推荐）
- **Autoruns**（Sysinternals 出品，最全）→ 查启动项 / 计划任务 / 服务 / 驱动
- 任务管理器 → 启动 选项卡（入门够用）

### 常见可关（🟢）
- Adobe Update / Google Update / Epic Online Services
- 各大"游戏平台"开机自启（Steam/Epic/Origin 可手动开）
- 某 60 / 某管家（开了反而拖）

### 谨慎（🟡）
- 声卡/显卡控制面板（关了可能快捷键没了）
- OneDrive（关了同步停，但可不自启）
- Windows Security 相关 — 不动

### 不动（🔴）
- 带 Microsoft / Windows 前缀不明项
- 驱动相关（AMD/NVIDIA 某些服务）

### 计划任务也得看
任务计划程序 → Microsoft → Windows → 一堆自动维护，可禁用"Idle Maintenance"

## macOS

```bash
# 登录项
系统设置 → 通用 → 登录项

# launchd 级（进阶）
launchctl list | grep -v apple
```

常见可关：Spotify、Slack、Discord、Steam 开机自启。

## 预期收益
开机从 90s → 30s 级别，idle 内存降 1–4G，风扇安静。
