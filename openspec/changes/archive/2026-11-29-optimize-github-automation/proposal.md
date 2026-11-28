# Proposal: optimize-github-automation

## Why

`.github` 自动化完成度约 65/100，存在空头承诺与文档漂移：CI 失败评论承诺"自动修复 agent 会介入"但仓库中不存在该 workflow；`ci-failed` 标签在 CI 通过后不移除，状态永久污染；release.yml 实际为纯手动触发但 CLAUDE.md 声称按 tag 触发；issue 自动分诊正则全是英文关键词，中文 issue 全部落入 needs-triage；缺少 CODEOWNERS、SECURITY.md 等标准件。仓库为 ~500 行源码的个人发布型项目，优化按此体量裁剪，不引入与其不匹配的重型工具链（eslint/vitest 暂缓，见 design.md 决策记录）。

## What Changes

- **ci.yml 门禁降级版补强**：Node 版本矩阵（20/22）、路径过滤（纯 docs/README 变更跳过构建）、concurrency 取消同 PR 旧 run
- **标签状态闭环**：CI 成功时自动移除 `ci-failed` 标签；失败评论措辞从"automated fix agent will attempt"改为"maintainers will review"（决策：砍掉空头承诺，不做 auto-fix agent，本地 cron 协议保留在 CLAUDE.md）
- **release.yml 修正**：新增 `push: tags: ['v*']` 触发（保留 workflow_dispatch）；npm publish 加 `--provenance`（利用已有的 `id-token: write`）
- **issue-triage.yml 中文分诊**：正则补中文关键词（报错/错误/修复/建议/功能/文档/怎么/如何等）；标签按 bug > question > enhancement > documentation 优先级仲裁，只打最高优先级，未命中打 `needs-triage`
- **标准件补齐**：新增 CODEOWNERS、SECURITY.md、dependabot auto-merge workflow（CI 绿即合并 minor/patch）
- **文档同步与清理**：CLAUDE.md 的 `release.yml (tags)` 描述修正；删除根目录空的 `test-results/` 残留目录

## Capabilities

### New Capabilities
- `ci-gate`: CI 门禁行为——触发范围、Node 矩阵、路径过滤、concurrency、失败/成功时的标签与评论行为
- `release-automation`: 发布自动化——触发条件（tag + 手动）、provenance 签名、无变更跳过行为
- `issue-triage`: issue 自动分诊——中英文关键词分类、标签优先级仲裁、欢迎评论
- `repo-governance`: 仓库治理标准件——CODEOWNERS、SECURITY.md、dependabot auto-merge

### Modified Capabilities

（仓库尚无 openspec/specs/ 目录，全部为新增能力）

## Impact

- 受影响文件：`.github/workflows/ci.yml`、`.github/workflows/release.yml`、`.github/workflows/issue-triage.yml`、`.github/workflows/`（新增 auto-merge workflow）、`.github/CODEOWNERS`（新增）、`.github/SECURITY.md`（新增）、`CLAUDE.md`、根目录 `test-results/`
- 不涉及 packages/ 应用代码，零运行时风险
- 依赖 GitHub secrets：无新增（不引入 ANTHROPIC_API_KEY）
- 分支保护为 GitHub settings 配置，不在本变更文件范围内，需在仓库设置中手动确认
