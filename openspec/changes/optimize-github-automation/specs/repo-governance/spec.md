# repo-governance 规格

## ADDED Requirements

### Requirement: CODEOWNERS 声明默认所有者
仓库 SHALL 包含 `.github/CODEOWNERS`，将全部路径指向仓库所有者，使 PR 自动请求审查。

#### Scenario: 新建 PR
- **WHEN** 任何 PR 创建
- **THEN** 仓库所有者被自动加入 reviewer

### Requirement: SECURITY.md 提供安全披露渠道
仓库 SHALL 包含 `.github/SECURITY.md`，声明安全问题报告渠道与响应预期，SHALL NOT 引导安全问题走公开 issue。

#### Scenario: 用户发现安全问题
- **WHEN** 访问仓库 Security 页或 SECURITY.md
- **THEN** 能看到私下披露的具体渠道

### Requirement: dependabot minor/patch 自动合并
仓库 SHALL 提供 auto-merge workflow：当 PR 作者严格为 `dependabot[bot]`、版本为 minor/patch 且 CI 通过时自动合并；major 升级 SHALL 留给人工。

#### Scenario: minor 升级 CI 绿
- **WHEN** dependabot 提交 minor 依赖升级且全部 check 通过
- **THEN** PR 被自动合并

#### Scenario: major 升级
- **WHEN** dependabot 提交 major 版本升级
- **THEN** PR 不被自动合并，等待人工审查

#### Scenario: 伪造 dependabot 身份
- **WHEN** 非 `dependabot[bot]` 账号提交 PR
- **THEN** auto-merge workflow 不执行任何合并动作
