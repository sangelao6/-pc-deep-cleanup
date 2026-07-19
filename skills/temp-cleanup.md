---
name: temp-cleanup
description: 清临时文件，最安全的一档
trigger:
  - "清缓存"
  - "temp清理"
  - "垃圾文件"
  - "临时文件"
risk: 🟢
---

# temp-cleanup

> ⚠️ 清之前先关浏览器、微信、游戏大厅，否则会报"文件被占用"，正常现象。

## Windows

### 用户级 temp
```
Win + R → %temp% → Ctrl+A → Shift+Delete
```
（跳过的删不掉的那几个，是正在用的）

### 系统级 temp
```
C:\Windows\Temp
```
管理员身份进，全选删，跳过错过的。

### 回收站
右键回收站 → 清空（或用 `cmd /c "echo y | powershell -Command Clear-RecycleBin -Confirm:$false"`）

### 存储感知（长期开着省心）
设置 → 系统 → 存储 → 存储感知 → 开，配置"每周 / 30 天以上回收站自动清"

## macOS

```bash
# 用户缓存
rm -rf ~/Library/Caches/*
# 系统级 tmp（需 sudo，谨慎）
sudo rm -rf /private/var/tmp/*
```

⚠️ Safari / Chrome 开着会锁一部分 Cache，重启浏览器再跑一次就行。

## 预期收益
普通用户 ≈ 0.5–3 GB；开发者 / 设计师可能 5–10 GB（主要是 PS/AI/Xcode 缓存）。
