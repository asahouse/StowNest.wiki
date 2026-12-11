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
- **唯一例外（窄口径，三条同时成立）**：① diff 不可能执行到失败的那个 job（如 docs/test-only 的 PR）；② 失败被证明是基础设施错误（零用例执行、空产物、重跑原样复现），不是用例/断言失败；③ 有独立 issue 作闭合条件，修好后**该 job 本身**在 `master` 上连续 3 次 `success`（job 粒度，不是整个 workflow 绿三次）后，例外条款作废重审。
  - **已闭合（2026-12-10）**：`e2e-visual-golden` 在 master 上连续 4 次 + 第 5 次 job 级 success（`7293a1b`/`8e88f66`/`52b9592`/`62ca305`/`ca3a1c2`，全部自然推送、无重跑无空推），每次均自证 `captured=18/18 skipped=0`；先例 PR #11 的例外条款自此作废，后续一律按「CI 全绿才可合」执行，如需再开例外须重新立据。**「有用例真的跑了并失败」的 PR 一律不适用。** 例外必须在 PR 上留评论记录（先例：PR #11 / issue #13）。
- 合入由 PO 在 GitHub 执行（squash 或 merge commit 由 PO 定）；角色不自合 PR。

## 发布

- 里程碑合入 `master` 后打 tag（`v0.x.0`）并发 GitHub Release，附「变更摘要 + 验证证据 + 已知遗留」。
- Android 内测包随 Release 附 APK 校验值与构建信息（APK 本身不入 git，见端侧测试页）。
