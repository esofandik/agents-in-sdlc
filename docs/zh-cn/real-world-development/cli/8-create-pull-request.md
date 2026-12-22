---
title: "第 8 课 - 创建并合并功能 PR"
description: "一起审查筛选功能、指令、技能更新、QA 配置和测试，然后创建 PR并使用 Agent Merge。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

筛选实现、指令更新、技能更新、质量保证 (QA)配置和测试已保存在同一分支上。现在将一起审查它们并打开拉取请求。星级评分拉取请求 (PR)由你手动合并；这次让 **Agent Merge** 管理流程。

> [!NOTE]
> 通常应将功能、指令更新、技能更新和 QA 智能体拆分成几个独立 PR。为简化研讨会，这里将完整筛选与质量工作流保留在同一对话和分支中，全部纳入此 PR。

在本课中，你将：

- 了解 Agent Merge及其如何自动执行合并生命周期。
- 检查完整功能更改和验证证据。
- 创建筛选 PR。
- 审查并确认准备就绪后启用 Agent Merge，并确认 PR 已合并。

## 场景

在整个筛选工作流中，你已使用 Copilot规划、实现并验证功能。Tailspin Toys 希望自动化剩余 PR 工作，同时由开发人员控制合并授权。

## Agent Merge 简介

**Agent Merge** 自动执行将拉取请求合并所需的剩余工作。启用后，Copilot 会处理阻塞 PR 的问题，包括修复失败的持续集成 (CI)检查、响应审查意见，以及在需要时变基，然后在存储库允许时启用 GitHub 自动合并。

此前，你一直自行选择 **Merge pull request**。Agent Merge 可以承担该职责；先审查工作并确定它已准备就绪，再启用 Agent Merge。

## 使用 Agent Merge 管理 PR

所有代码已创建，现在一起审查、创建 PR，并让 Agent Merge 管理剩余流程。

1. 返回 Codespace。
2. 输入 `/agent`打开智能体对话框。
3. 在选项列表中选择 **Default**，再按 <kbd>Enter</kbd>。
4. 使用 `/pr create`创建新 PR。
5. 使用 `/pr agentmerge`启用 Agent Merge。
6. Copilot 会监视 PR上的持续集成流程。全部成功后，它会执行合并。
7. 确认看到类似于“PR #14 was squash-merged successfully.”的 Copilot消息。

> [!IMPORTANT]
> Agent Merge不会绕过必需批准、分支保护、合并队列、存储库设置或缺失权限。如果受阻，请阅读报告原因，并在存储库允许时手动完成审查合并。

## 总结与后续步骤

你已自动化开发流程中的多个环节，包括生成代码、测试验证代码以及拉取请求流程。你：

- 了解了 Agent Merge及其如何自动执行合并生命周期。
- 检查了完整功能更改及验证证据。
- 创建了筛选 PR。
- 仅在审查后启用 Agent Merge，并确认 PR 已合并。

接下来，你将[探索更多有用的 Copilot CLI斜杠命令][next-lesson]，包括上下文、模型、会话共享及可选的云委派。

## 资源

- [使用 Copilot CLI 管理拉取请求][manage-prs]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
