# 分支与 PR 规范

## 分支

- 命名：`asahouse/<阶段>-<包>-<主题>`，如 `asahouse/stage3-pkg-02-household`；QA 复验用 `asahouse/stage3-qa-<包>-verify`。
- 每个研发/测试角色在**独立 worktree** 工作，不直接改 `master` 工作区。
- 禁止 `force-push` 公共分支、禁止 rebase 已推送的历史。

## 提交

- 原子提交：一个提交一件事，信息写清「为什么」；本地没发现的问题要在提交信息里说明为什么没发现。
- 提交信息前缀：`feat(api)` / `feat(mobile)` / `fix(...)` / `test(...)` / `ci(...)` / `docs(...)`。

## PR

- 每个包一个 PR；草稿先行，CI 绿后再转正式。
- PR 描述必须含：范围、验证命令与计数、遗留风险、关联 issue（`Closes #n`）。
- **CI 全绿才可合入**；任何 job 因仓库设置失败，写明需要谁在哪个页面开什么，**不得删扫描步骤换绿**。
- 合入由 PO 在 GitHub 执行（squash 或 merge commit 由 PO 定）；角色不自合 PR。

## 发布

- 里程碑合入 `master` 后打 tag（`v0.x.0`）并发 GitHub Release，附「变更摘要 + 验证证据 + 已知遗留」。
- Android 内测包随 Release 附 APK 校验值与构建信息（APK 本身不入 git，见端侧测试页）。
