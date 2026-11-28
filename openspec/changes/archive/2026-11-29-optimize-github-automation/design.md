# Design: optimize-github-automation

## Context

仓库为 Vue3 + pnpm monorepo，packages 源码约 490 行，单人维护，无外部 contributor。现有 5 个 GitHub Actions workflow（ci/release/docs/issue-triage/stale）+ dependabot + issue 表单模板。已评估完成度 65/100，主要缺口：CI 承诺的 auto-fix 不存在、`ci-failed` 标签无清理、release 触发与文档不符、分诊正则不支持中文、缺治理标准件。仓库无 eslint/prettier/vitest 配置——本次按项目体量刻意不引入。

## Goals / Non-Goals

**Goals:**
- CI 标签与评论诚实且闭环（失败可追踪，成功不留污染）
- release 可由 tag 推送触发，npm 发布带 provenance
- 中英双语 issue 都能被自动分类
- 补齐单人仓库最低限度的治理标准件

**Non-Goals:**
- 不实现 auto-fix agent workflow（决策见 D1）
- 不引入 eslint/prettier/vitest（延后到首个外部 contributor 或代码超 1000 行）
- 不配置分支保护（GitHub settings 操作，不在文件变更范围，实施后手动确认）
- 不做 docs PR preview 部署、release-drafter

## Decisions

### D1: auto-fix 选择"砍掉承诺"而非真落地
**选择**：修改 ci.yml 评论措辞为"maintainers will review"，CLAUDE.md 保留本地 cron 协议（本地会话开着时仍有效）。
**理由**：500 行项目 CI 失败频率低，为它引入 ANTHROPIC_API_KEY + agent 链路的维护成本与 token 成本远超收益；agent 自动 push 修复 commit 还带来审查负担。
**备选**：方案 A（真落地 auto-fix workflow）——等代码量/协作者增长后可升级。

### D2: CI 用路径过滤 + concurrency，不加 lint/test
**选择**：Node 矩阵 `[20, 22]`；`paths-ignore: ['docs/**', '**.md', '.github/**']` 过滤；`concurrency: group: ci-${{ github.ref }}` 取消旧 run。
**理由**：vue-tsc 已是当前唯一有价值的类型闸门；lint/test 在此体量下配置维护成本 > 拦截收益。
**备选**：完整 lint+vitest 门禁——挂"代码超 1000 行或首个 contributor"触发条件。

### D3: 标签闭环用"成功即清理"模式
**选择**：CI 成功步骤（`if: success()` 且在 PR 上下文中）移除 `ci-failed` 标签；失败步骤保留现有打标逻辑，措辞改为诚实版本。
**理由**：标签是 auto-fix 协议的信号源，残留标签会让下游（无论人或脚本）误判状态。
**注意**：移除标签需处理"标签不存在"的 404，用 try/catch 静默跳过。

### D4: release 双触发 + provenance
**选择**：`on: push: tags: ['v*']` + 保留 `workflow_dispatch`；publish 命令追加 `--provenance`。
**理由**：`id-token: write` 权限已申请却未使用，加 `--provenance` 零成本提升发布可审计性；tag 触发使 `git tag vX && git push --tags` 即可发版，与 CLAUDE.md 描述对齐。
**备选**：仅保留手动 dispatch——维持现状，不做。

### D5: 分诊改为优先级仲裁制
**选择**：正则同时含中英文关键词；匹配后按 bug > question > enhancement > documentation 取最高优先级打一个标签，全未命中打 `needs-triage`。
**理由**：现状一条 issue 可同时命中多个标签（"How do I fix this error"→bug+question），标签组合反而降低可操作性；单一主标签 + 模板引导补充信息更可控。

### D6: dependabot auto-merge 用官方 composite 姿势
**选择**：新增 `dependabot-auto-merge.yml`，监听 `pull_request_target`（依赖 `github.event.pull_request.user.login == 'dependabot[bot]'` 严格判断），CI 通过后合并 minor/patch。
**理由**：dependabot 的 PR 跑的就是本仓库 CI（PR checks），无需重复构建；严格判断 actor 防止伪造 `dependabot[bot]` 名称的注入。
**风险控制**：仅 minor/patch 自动合并；major 升级留给人工。

## Risks / Trade-offs

- [tag 推送触发 release，误 tag 即触发发布流程] → manifest 无变更即跳过的既有防线保留；release 脚本已有 `--dry-run` 可预演
- [provenance 依赖 CI 环境 OIDC token] → `id-token: write` 已在 workflow 级声明，无需额外改动
- [路径过滤使 .github 自身变更不触发 CI] → 改 workflow 文件时用 workflow_dispatch 手动跑一次验证
- [中文正则误分类]（如"怎么修复文档"同时含修复+文档）→ 优先级仲裁保证稳定输出 bug，标签可人工改，纠错成本低
- [auto-merge 误合并破坏性变更] → 仅 minor/patch + CI 绿双条件；npm 发布有 manifest 门禁兜底

## Migration Plan

1. 全部为 `.github` 与文档层配置，无运行时迁移
2. 实施后：手动 `workflow_dispatch` 跑一次 CI 验证矩阵与过滤；用 `pnpm release:dry-run` 验证 release 链路
3. 回滚策略：建议单 commit 提交，revert 即完全回滚

## Open Questions

- 分支保护 required checks 具体勾选哪些 job 名（Node 矩阵后 job 名带后缀 `ci (20)` / `ci (22)`）——实施后在 GitHub settings 确认
