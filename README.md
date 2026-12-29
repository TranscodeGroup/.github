# TranscodeGroup 工作流

## 共享工作流

- [Claude 自动审查](.github/workflows/claude-auto-code-review.yml) · 自动审查 PR，也可通过 `/code-review` 评论手动触发。
- [Release Please](.github/workflows/release-please.yml) · 创建或更新发布 PR，合并后生成版本标签和 GitHub Release。

## 工作流模板

- [自动加入项目](workflow-templates/add-issue-to-project.yml) · 将新建的 Issue 和 PR 添加到组织项目 #20。
- [自动分配 PR](workflow-templates/auto-author-assign.yml) · 将新建的 PR 分配给作者本人。
