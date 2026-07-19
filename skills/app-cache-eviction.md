---
name: app-cache-eviction
description: 微信/QQ/Steam/Chrome/Edge 等应用缓存清理（不走"电脑管家"）
trigger:
  - "微信缓存"
  - "Steam"
  - "浏览器缓存"
  - "QQ文件"
  - "应用缓存"
risk: 🟢
---

# app-cache-eviction

> 原则：走官方路径清，不装"XX 电脑管家""XX 大师"。

## 微信（Windows）

- 路径：`C:\Users\<你>\Documents\WeChat Files\<wxid>\FileStorage`
- 大头在 `FileStorage\Cache` + `FileStorage\Video` + `FileStorage\Msg`
- 清 Cache/Video 基本安全（聊天记录还在 Msg 里）
- 想清 Msg → 微信里"设置 → 通用 → 存储空间"官方清法

## QQ / TIM

- `C:\Users\<你>\Documents\Tencent Files\<qq号>\FileRecv` + `Image` + `Video`
- 同上，Cache 类可清

## Steam

- `Steam\steamapps\downloading`（下载中停了的残骸，可删）
- `Steam\steamapps\shadercache`（着色器缓存，清了下次进游戏重编，可删）
- `Steam\steamapps\compatdata`（Proton 前缀，双系统用户才碰）

## Chrome / Edge

- 设置 → 隐私和安全 → 删除浏览数据（勾"缓存的图片和文件"）
- 别勾"Cookie"和"历史记录"除非你想重新登录

## Spotify / Discord / Slack

- 基本都在 `AppData\Local\<app>\Cache`，可清

## 预期收益
微信重度用户清 Video/Cache ≈ 5–30 GB；Steam shadercache ≈ 2–10 GB。
