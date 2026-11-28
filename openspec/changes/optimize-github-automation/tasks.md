# Tasks: optimize-github-automation

## 1. CI 门禁补强（ci.yml）

- [x] 1.1 添加 `concurrency`（group 按 `github.ref`，cancel-in-progress: true）
- [x] 1.2 添加 `paths-ignore`（docs/**、**.md、.github/**）到 pull_request 触发条件
- [x] 1.3 job 改为 `strategy.matrix`，node-version: [20, 22]
- [x] 1.4 失败步骤评论措辞改为"maintainers will review"，删除自动修复 agent 承诺
- [x] 1.5 新增成功步骤：PR 上下文中移除 `ci-failed` 标签，try/catch 静默处理标签不存在

## 2. Release 修正（release.yml）

- [x] 2.1 触发条件新增 `push: tags: ['v*']`，保留 workflow_dispatch
- [x] 2.2 publish 命令追加 `--provenance` 参数

## 3. Issue 分诊中文化（issue-triage.yml）

- [x] 3.1 四类正则各补中文关键词（bug: 报错/错误/无法/失效；question: 怎么/如何；enhancement: 建议/功能/支持；documentation: 文档/说明）
- [x] 3.2 改为优先级仲裁：命中多类时只打 bug > question > enhancement > documentation 中最高一个，未命中打 needs-triage

## 4. 治理标准件（.github 新增）

- [x] 4.1 新增 `.github/CODEOWNERS`（`* @xiguan-wuge`）
- [x] 4.2 新增 `.github/SECURITY.md`（私下披露渠道 + 响应预期，不引导走公开 issue）
- [x] 4.3 新增 `.github/workflows/dependabot-auto-merge.yml`：严格判断 author 为 `dependabot[bot]`，等 CI 通过后合并 minor/patch，major 不合并

## 5. 文档同步与清理

- [x] 5.1 CLAUDE.md 的 CI/Release 描述修正：release 触发方式（tag + 手动）、CI 失败处理措辞与 ci.yml 对齐
- [x] 5.2 删除根目录空的 `test-results/` 目录
- [x] 5.3 确认依赖的 issue 标签：bug/documentation/enhancement/question 已存在；needs-triage、ci-failed 已通过 API 创建并复核

## 6. 验证

- [ ] 6.1 用 `workflow_dispatch` 手动触发 CI，确认矩阵与整体流程通过
- [x] 6.1 用 `workflow_dispatch` 手动触发 CI：run 46164720882 全部通过，`ci (20)` / `ci (22)` 双 job success，notify job 正确 skipped（非 PR 上下文）
- [x] 6.2 运行 `pnpm release:dry-run` 确认 release 链路未破坏（两包 0.2.0 -> 0.3.0 计划正常输出）
- [x] 6.3 本地模拟分诊正则：10 用例全部通过（含复合语义仲裁；过程中修复"错误"误触 bug，改为"出错"）
- [ ] 6.4 提示用户在 GitHub settings 配置分支保护（required checks: ci (20), ci (22)），此项为仓库设置操作，非文件变更
