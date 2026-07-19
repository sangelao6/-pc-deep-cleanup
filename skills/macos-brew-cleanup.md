---
name: macos-brew-cleanup
description: Homebrew 深度清理——Cellar 老版本 / 下载缓存 / 孤儿公式 / 开发机大户
trigger:
  - "brew cleanup"
  - "Homebrew 占用"
  - "Cellar 太大"
  - "brew cache"
  - "孤儿公式"
  - "开发机 空间"
risk: 🟢→🟡
---

# macos-brew-cleanup

> 📌 典型场景：ML/数据/前端开发机，Cellar + cache 吃 20–50G 很常见。`brew upgrade` 默认**保留旧版本**，半年不清就堆。

## Step 1：先看 brew 占了多大

```bash
# brew 自家统计（公式数 + 占用）
brew info
# 或直看目录
du -sh $(brew --cellar)
du -sh $(brew --cache)
```

常见分布：
- `$(brew --cellar)` → 已装版本（含老版本）
- `$(brew --cache)` → 下载的 `.tar.gz` / bottle，清了无害
- `$(brew --repo)/Library/Caches/` → 公式索引缓存

## Step 2：标准清法（🟢，日常够用）

```bash
# 清所有公式的老版本，保留当前版
brew cleanup --prune=all
```

默认 `--prune=all` 会：
- 删 Cellar 里**不是当前链接版本**的老版（如 python@3.11 留了 3.11.6 + 3.11.7，砍旧的）
- 清 download cache
- 清旧公式源码

预期：普通用户 ≈ 1–5G；开发机（node/python/postgresql@多个大版本）≈ 10–30G

## Step 3：cache 单独清（🟢，最稳）

```bash
brew cleanup --cache
# 或暴力
rm -rf $(brew --cache)/*
```

cache 清了下次 `brew install` 会重新下 bottle，没别的副作用。

## Step 4：孤儿公式（🟡，清前先看）

孤儿 = 曾经被装过、现在没有任何公式依赖它、你也没 `brew install` 主动装它

```bash
# 看哪些可能被 orphan
brew autoremove --dry-run
# 确认无误再真删
brew autoremove
```

⚠️ `autoremove` 有时会误伤"你手动装但其实没被别的公式依赖"的工具（比如你装了 `ffmpeg` 自己用，没别的依赖它，它也会被列 orphan）。**dry-run 先过一遍，确认认识每个名字再真跑**。

## Step 5：极端情况——bundle dump 重装法（🟡，开发机大扫除用）

适合：Cellar 乱装了三年，依赖图一团糟，想"重来但保留清单"。

```bash
# 1. 导出当前显式安装的公式列表（不含依赖）
brew bundle dump --file=~/.Brewfile
# 2. 卸光（含依赖）
brew remove --force $(brew list --formula)
brew remove --cask --force $(brew list --cask)
# 3. 清残余
brew cleanup --prune=all
rm -rf $(brew --cache)/*
# 4. 按 Brewfile 重装（只装显式项，依赖自动拉）
brew bundle install --file=~/.Brewfile
```

好处：依赖图重新算一遍，orphan 全清，Cellar 最瘦。
坏处：重装耗时（bottle 下得快，源码编的慢），cask 的 GUI 应用要重链。

## Step 6：cask 专用坑

`brew --cask` 装的 GUI 应用（Chrome / VS Code / Docker / Slack）：
- 本体在 `/Applications/XXX.app`，**不在 Cellar**，所以 `brew cleanup` 对 cask 空间帮助不大
- cask 的 cache 在 `$(brew --cache)/downloads/` 里，`.dmg`/`.zip` 可以清
- cask 老版本：cask 不像 formula 会多版本并存，**cask 升级是直接覆盖**，所以 cask 侧老版本问题不大

唯一例外：`brew install --cask android-studio` / `unity` / `xamarin` 这种**自带几个 G 的 SDK/引擎**的，空间在 `/Applications` 里，不在 brew 管，要单独看。

## 🎯 推荐节奏

| 用户类型 | 推荐 |
|---|---|
| 普通 Mac 用户（装过 node/python/ffmpeg） | `brew cleanup --prune=all` 每季度一次 🟢 |
| 开发机（ML / 前端 / 后端全栈） | cleanup + autoremove --dry-run，每月 🟡 |
| 折腾党（三年没清过 Cellar） | bundle dump 重装法，一次归零 🟡 |

预期收益：
- 轻度 ≈ 1–3G
- 开发机（python@3.9/3.10/3.11 + node 多版 + postgresql 多版）≈ 15–40G
- ML 机（pytorch/tensorflow 通过 brew 装过又换 conda 的）orphan + cache 能到 50G+

## 相邻坑（conda/nvm/poetry）

如果空间还没找够，且你是开发机，brew 清完去看这几个：

```bash
# conda
conda clean -a   # 清缓存 + 未用的包 + tarball，≈ 5–20G 常见
# nvm
du -sh ~/.nvm/.cache ~/.nvm/versions/node
# poetry
poetry cache clear --all pypi
```

这几个比 brew 更能吃，尤其 conda 的 `pkgs/` 目录，半年不清 30G 起。
