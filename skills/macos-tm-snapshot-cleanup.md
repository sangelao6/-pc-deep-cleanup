---
name: macos-tm-snapshot-cleanup
description: 清 macOS 本地 Time Machine 快照，解"空间明明够却红 / 关于本机系统占用几十G"
trigger:
  - "TM 快照"
  - "Time Machine 占用"
  - "关于本机 系统 几十G"
  - "APFS 空间不对"
  - "tmutil"
risk: 🟢 诊断 / 🟡 清快照
---

# macos-tm-snapshot-cleanup

> 📌 经典坑：Mac 插过一次移动硬盘开过 TM，之后即使硬盘不在，本地还会留快照（`com.apple.TimeMachine.DeepHistory`），APFS 报告里叫"可清除空间"，但有时候清不掉，关于本机看"系统"吃掉 50–200G。

## Step 1：先看是不是这个锅

```bash
# 看本地快照列表
tmutil listlocalsnapshots /
```

如果输出一堆 `com.apple.TimeMachine.DeepHistory.xxxxxx`，就是它。

再用 `df -h /` 看：
- `disk usage` 和"关于本机 → 存储空间"差很多 → 基本就是快照占着

## Step 2：让系统自己吐（首选，最稳）

```bash
# 触发 TM 自动瘦身（APFS 的 purgeable 空间会被 reclaim）
sudo tmutil thinLocalsnapshots / 1000000000 1
```

参数 `1000000000` = 1GB 级别，可改 `100000000000` 想狠一点。**这命令只是"建议"，APFS 不一定全给**。

## Step 3：手动删指定快照（🟡）

```bash
# 删单个
sudo tmutil deletelocalsnapshots 2024-01-15-123456
# 懒人：全清（⚠️ 会慢，且下次 backupd 又会慢慢攒）
tmutil listlocalsnapshots / | grep -o '20.*' | while read s; do sudo tmutil deletelocaps "$s"; done
```

更狠——**直接停 TM 服务再清**（临时救急用）：

```bash
sudo tmutil disable
sudo tmutil deletelocalsnapshots /
sudo tmutil enable   # 想恢复再 enable
```

## Step 4：根治（不想再被吃）

1. **彻底关自动备份**：
   - 系统设置 → 通用 → 时间机器 → 关"自动备份"
   - 或 `sudo tmutil disable`
2. **或者**：只备份到外接盘，且拔掉盘时不让本地攒快照：
   - 这其实做不到 100%——APFS 默认会在外接盘离线时写本地快照，这是设计行为
   - 真根治 = 平时不插 TM 盘，要备份再插（大多数人的用法）

## 验证清完没

```bash
tmutil listlocalsnapshots /   # 应该空
df -h /                       # 可用空间应回升
```

关于本机 → 存储空间 那栏"系统"可能不会立刻掉（有缓存），重启一次 Finder 或等几小时再看。

## 预期收益
清掉本地快照 ≈ 20–100G 不等，取决于上次 TM 盘多大、多久没插回去了。拔掉 TM 移动硬盘超过 1 个月的 Mac 几乎必中这个坑。
