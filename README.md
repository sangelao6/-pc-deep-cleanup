# pc-deep-cleanup v1.0

电脑深度清理专家 — 给 AI agent 用的 workspace skill 包，覆盖 Windows / macOS 空间诊断 + 深度清理 + 性能审计。

## 结构

- `skill.md` — host prompt（主入口：角色 + 安全边界 + 子 skill 调度规则）
- `skills/*.md` — 11 个子 skill，各自独立可调用

## 子 skill 索引

| # | skill | 平台 | risk |
|---|---|---|---|
| 1 | disk-diagnosis | 跨 | 🟢 |
| 2 | temp-cleanup | 跨 | 🟢 |
| 3 | windows-system-files | Win | 🟡→🔴 |
| 4 | windows-winsxs-deep | Win | 🟡→🔴 |
| 5 | startup-audit | 跨 | 🟡 |
| 6 | app-cache-eviction | 跨 | 🟢 |
| 7 | uninstall-residual | 跨 | 🟡 |
| 8 | disk-health-check | 跨 | 🟢 诊断 / 🔴 换盘 |
| 9 | gaming-library-mover | Win | 🟡 |
| 10 | macos-tm-snapshot-cleanup | macOS | 🟢→🟡 |
| 11 | macos-brew-cleanup | macOS | 🟢→🟡 |

## Trigger 词（部分）
`C盘红了` `空间不足` `系统卡顿` `开机慢` `风扇狂转` `disk full` `清缓存` `WinSxS` `TM 快照` `brew cleanup` `Steam 挪盘`

## 使用方式

把 `pc-deep-cleanup-skill/` 整个丢进 skills 仓库（如 `skills/pc-deep-cleanup/`），agent 命中 trigger 自动加载 `skill.md` 作为 host，再按症状派子 skill。

## v1.0 scope

✅ 覆盖：空间诊断 → temp → Windows 系统大户 → WinSxS 深挖 → 启动项 → 应用缓存 → 卸载残留 → 磁盘健康 → 游戏库挪盘 → Mac TM 快照 → Homebrew 清理
❌ 未覆盖（留 v1.1）：Windows FOD / 语言包、Mac Xcode DerivedData、hiberfil+fast startup 联动、conda/nvm/poetry 深挖
