> **The One 系列**：本仓库为 The One 体系成员，相关仓库：[the-one-life](https://github.com/yuanquanlink/the-one-life) · [the-one-mobile](https://github.com/yuanquanlink/the-one-mobile) · [the-one-dsh-plugins](https://github.com/yuanquanlink/the-one-dsh-plugins) · [agent-hub](https://github.com/yuanquanlink/agent-hub)。

# Genesis OS

**一个面向个人 AI 工作流、能力校验与本地知识库（Vault）的操作系统式工作台原型。**

> **Status: Archived (2026-10-08)** — 保存了两个开发阶段源码快照，运行状态需在恢复开发时核对。

## 源码快照

| 快照目录 | 文件数 | 说明 |
| --- | --- | --- |
| `snapshots/copy-01/` | 546 | 完整工程副本（含开发、构建、测试、验收与知识库导入脚本） |
| `snapshots/copy-02/` | 330 | 另一审查阶段副本，保留用于差异核对 |

文件校验值与来源记录见 `ARCHIVE-MANIFEST.json`。

## 工程脚本一览（`copy-01`）

从 `package.json` 整理的主要脚本包括：

- **开发与质量**：`dev`, `build`, `start`, `lint`, `typecheck`, `test`, `test:watch`, `test:e2e`, `format`
- **安全与就绪检查**：`bootstrap`, `capability:check`, `secret:scan`, `production:check`
- **数据与知识库**：`db:migrate`, `db:seed`, `data:cleanup`, `knowledge:scan-vault`, `knowledge:import-vault`
- **AI 与体验验收**：`ai:verify`, `ai:acceptance`, `context:acceptance`, `growth:acceptance`, `evidence:acceptance`, `runner:setup`

## 恢复开发

1. 进入 `snapshots/copy-01/`（或先对比 `copy-02/` 的差异）。
2. 按 `package.json` 与锁文件安装依赖，补齐本地环境变量后执行 `dev` 或 `typecheck` / `test`。

## 开发历程

Genesis OS 从 2026-08-03 的个人记忆系统起步，经过学习 Agent、v0.1 至 v0.3、Beta 验证、能力宪法与掌握真实性契约，到 08-12 的中文优先设计系统。归档之后，10-23 又做了一次日常使用入口优化。

仓库 `snapshots/` 里已经保存了各阶段报告。下面这些文档补充仓库里没有的内容：原始 43 次提交的时间线、08-09 的深度审计，以及 10-23 的日常入口改动。

- [开发历程](docs/development-history.md)
- 设计：[设计约定与 10-23 可读性调整](docs/design/readability-adjustment-2026-10-23.md)
- 验收：[深度审计摘要（08-09）](docs/verification/deep-audit-2026-08-09.md) · [日常使用入口优化验收摘要（10-23）](docs/verification/daily-workspace-2026-10-23.md)
- 小部分：[今日工作区三个入口](docs/parts/today-workspace.md) · [掌握真实性契约](docs/parts/mastery-truth-contract.md) · [Genesis AI Orb 悬浮助手](docs/parts/genesis-orb.md)
- 当时的截图：[`docs/history-assets/`](docs/history-assets/)

> 这些新增文档和截图放在仓库根目录的 `docs/` 下，位于 `snapshots/copy-01/` 和 `snapshots/copy-02/` 之外，不改动快照内的任何文件，因此不会影响 `ARCHIVE-MANIFEST.json` 中记录的快照文件校验值。
