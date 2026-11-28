# release-automation 规格

## ADDED Requirements

### Requirement: release 支持 tag 推送触发
release workflow SHALL 在推送匹配 `v*` 的 tag 时自动触发，SHALL 保留 workflow_dispatch 手动触发能力。

#### Scenario: 推送发版 tag
- **WHEN** 推送 `v1.0.0` 形式的 tag 到远端
- **THEN** release workflow 自动运行

### Requirement: npm 发布携带 provenance
release workflow 的 npm publish 步骤 SHALL 启用 `--provenance`，利用已声明的 `id-token: write` 权限。

#### Scenario: 发布成功
- **WHEN** manifest 中有变更包且 publish 完成
- **THEN** npm 上的发布记录包含 provenance 签名信息

### Requirement: 无变更时不发布
当 release manifest 标记无包变更时，workflow SHALL 跳过构建与发布步骤。

#### Scenario: 无变更的触发
- **WHEN** tag 触发 release 且 `release:ci` 输出 `changed != 'true'`
- **THEN** 不执行 build、npm publish，workflow 正常结束
