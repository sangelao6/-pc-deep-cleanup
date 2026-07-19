---
name: disk-health-check
description: 不是清理，是"该换盘了吗"——SMART / 寿命 / 异常卡顿
trigger:
  - "卡顿但不是空间问题"
  - "SMART"
  - "SSD寿命"
  - "硬盘异响"
  - "该换盘吗"
risk: 🟢 诊断 / 🔴 换盘需备份
---

# disk-health-check

## Windows

### CrystalDiskInfo（首选，免费）
- 看"健康状态"：蓝（良好）/ 黄（警告）/ 红（赶紧备份）
- 重点看：
  - 通电时间（小时）
  - 主机读取量总计（SSD 看写入量估寿命）
  - "媒体与数据完整性错误检查"=05/C5/C6 任一非零 → 盘快挂

### 命令行粗看
```powershell
Get-PhysicalDisk | select DeviceId, MediaType, OperationalStatus, HealthStatus
```

## macOS

```bash
# 看磁盘列表
diskutil list
# SMART 状态（USB 盘不一定显示）
smartctl -a disk0   # 需 brew install smartmontools
```

## 判断口径

| 现象 | 建议 |
|---|---|
| SSD 健康 < 80% / 通电 > 3 万小时 | 开始备替换盘，别等挂 |
| HDD 出现 05/C5/C6（重映射/待映射） | 立刻备份，随时挂 |
| 卡顿 + SMART 正常 + 空间够 | 回 `startup-audit` / `temp-cleanup` 继续查 |

## 换盘前必做
- 文档 / 桌面 / 浏览器书签 / SSH key / 微信记录 → 至少两份备份（一份云一份移动硬盘）
- BitLocker / FileVault 记得先挂起或记密码

## 预期收益
不是腾空间，是避免"某天开机蓝屏 / 文件夹全问号"的数据灾难。
