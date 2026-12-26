# ADR-0003: README 合并冲突自动解决

- 日期：2026-12-26
- 状态：Accepted
- 范围：Sync 合并上游 `main` 时 `README.md` / `README_CN.md` 的冲突
- 词汇：见 [GLOSSARY.md](../../GLOSSARY.md)
- 相关：[ADR-0001 镜像发布架构](0001-arch-mirror-releases.md)、[ADR-0002 Fork 保留自己的 workflow 文件](0002-workflow-files-stay-with-the-fork.md)

## Status

Accepted（已接受）。本 ADR 细化 ADR-0001 第 1 节中 Sync 的合并冲突处理，不改变“只使用默认 `GITHUB_TOKEN`”的约束。

## Context

fork 按 ADR-0001 在中英文 README 中增加 `## Arch Linux` 章节，向 Arch 用户说明安装与更新方式。

上游会频繁改写 `README.md` / `README_CN.md`（例如 2026-11-22 的整篇重写，以及之后的 Requirements、文档链接、代码签名政策与二维码更新）。fork 之前还直接改过 Requirements 列表与文档链接行，并在 Requirements 与 Building from source 之间插入 Arch 章节，因此每次上游改到同一区域，每日 Sync 都会在 `README.md` 和 `README_CN.md` 上冲突。

从 2026-11-23 起，每日 `arch-mirror` 运行都在 `sync` 的 `git merge` 上失败并退出，`prepare` / `build` / `publish` 全部跳过：上游已发布到 v2.0.18，本 fork 的 Mirror release 仍停在 v2.0.4，应用内更新因此收不到新版本。工作流当时尝试创建的 `[arch] 上游合并冲突` issue 也因仓库缺少 `ready-for-human` 标签而失败，没有留下通知。

## Decision

Sync 合并上游 `main` 时，以下路径的冲突视为可自动解决，不再让运行失败：

- `.github/workflows/*`：按 ADR-0002，恢复为 fork 在 `origin/main` 的版本。
- `README.md`、`README_CN.md`：取上游最新的 README 文本（`refs/remotes/upstream/main`），再把 fork 在 `origin/main` 上 README 中从 `## Arch Linux` 标题到文件末尾的章节追加到末尾。

fork 的 README 相对上游的改动因此只有文件末尾的 `## Arch Linux` 章节：

- 不在上游的 Requirements 列表、文档链接等行上做修改；
- 该章节只追加在文件末尾，冲突时由工作流按上面的规则重建。

其余路径的冲突仍按 ADR-0001：`git merge --abort`，打开或评论去重的 `[arch] 上游合并冲突` issue（标签 `ready-for-human`），并让运行失败，绝不推送冲突状态。

## Consequences

**正面影响**

- 上游重写 README 不再阻塞每日同步与镜像发布。
- 冲突解决结果确定：上游文本 + fork 的 Arch 章节，不产生重复或残缺的 Markdown。
- fork 对上游 README 的修改面缩到最小，正常情况下不再产生冲突。

**代价与限制**

- 自动解决只在冲突文件仅包含 `.github/workflows/*`、`README.md`、`README_CN.md` 时生效；若同一次合并还冲突了其他文件，仍会整体回滚并通知人工处理。
- README 的 Arch 章节必须保持 `## Arch Linux` 标题并位于文件末尾；若被改名或移走，工作流在冲突时会丢弃该章节并输出 warning。
- 上游 README 若自带 `## Arch Linux` 章节，提取会同时取出上游章节；目前上游没有该章节。
