# ci-gate 规格

## ADDED Requirements

### Requirement: CI 在 Node 版本矩阵上运行
CI SHALL 在 Node 20 与 Node 22 两个版本上并行执行全部检查步骤（安装依赖、构建、类型检查）。

#### Scenario: PR 提交触发矩阵
- **WHEN** 向仓库提交 PR
- **THEN** 产生 `ci (20)` 与 `ci (22)` 两个并行 job，任一失败则 CI 整体失败

### Requirement: 纯文档变更跳过 CI 构建
CI SHALL 在 PR 仅修改 docs/、`**.md`、.github/ 路径时跳过构建类检查。

#### Scenario: 仅改文档的 PR
- **WHEN** PR 只包含 docs/** 或 markdown 文件变更
- **THEN** CI 不执行 build 与类型检查步骤，不产生失败状态

### Requirement: 同一 PR 的新推送取消旧运行
CI SHALL 为同一 ref 的新 push 取消仍在运行的旧 run。

#### Scenario: 连续推送
- **WHEN** 同一 PR 在旧 run 未结束时又推送新 commit
- **THEN** 旧 run 被取消，仅新 run 继续执行

### Requirement: CI 失败打标并诚实评论
CI SHALL 在失败时给 PR 添加 `ci-failed` 标签并评论，评论 SHALL 说明需要维护者介入，SHALL NOT 声称存在自动修复 agent。

#### Scenario: CI 失败
- **WHEN** 任一矩阵 job 失败
- **THEN** PR 被打上 `ci-failed` 标签，评论包含失败 run 链接且措辞为需人工/维护者处理

### Requirement: CI 成功清理失败标签
CI SHALL 在成功时移除 PR 上残留的 `ci-failed` 标签；标签不存在时 SHALL 静默跳过。

#### Scenario: 修复后 CI 转绿
- **WHEN** 此前失败的 PR 新推送使 CI 通过
- **THEN** `ci-failed` 标签被移除，PR 状态不再残留失败信号
