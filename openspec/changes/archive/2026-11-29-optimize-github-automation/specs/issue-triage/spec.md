# issue-triage 规格

## ADDED Requirements

### Requirement: 中英双语关键词分类
分诊 workflow SHALL 使用中英文关键词匹配 issue 标题与正文，覆盖 bug/question/enhancement/documentation 四类。

#### Scenario: 中文 bug 报告
- **WHEN** 新 issue 标题或正文包含"报错"、"错误"、"无法"、"失效"等中文关键词
- **THEN** 被分类为 bug 类标签

#### Scenario: 英文 bug 报告
- **WHEN** 新 issue 包含 bug/broken/error/not working 等英文关键词
- **THEN** 被分类为 bug 类标签

### Requirement: 多类命中时按优先级仲裁
当 issue 同时命中多类时，SHALL 仅打优先级最高的一个标签，优先级为 bug > question > enhancement > documentation。

#### Scenario: 复合语义 issue
- **WHEN** issue 正文同时包含"如何修复报错"（bug+question 语义）
- **THEN** 仅打 `bug` 标签

### Requirement: 未命中时兜底打标
所有类别均未命中时，SHALL 打 `needs-triage` 标签等待人工。

#### Scenario: 语义不明的 issue
- **WHEN** 新 issue 不含任何已定义关键词
- **THEN** 打 `needs-triage` 标签

### Requirement: 分诊后自动评论
分诊完成 SHALL 在 issue 下发布欢迎评论，包含已打标签与补充信息指引（复现步骤/使用场景/文档链接）。

#### Scenario: 任何新 issue
- **WHEN** 分诊 workflow 执行完毕
- **THEN** issue 下出现包含标签说明与文档链接的评论
