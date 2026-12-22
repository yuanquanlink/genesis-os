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
