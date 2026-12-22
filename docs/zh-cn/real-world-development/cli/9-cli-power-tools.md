---
title: "第 9 课 - GitHub Copilot CLI 中的斜杠命令"
description: "探索用于管理上下文、选择模型、共享会话和可选云委派的斜杠命令。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

与优秀的 CLI 工具一样，GitHub Copilot CLI 提供了许多斜杠命令用于交互。这些命令会公开高级功能、后台信息及其他配置选项。你已使用过 `/diff`、`/mcp`、`/skills`、`/agent`和 `/pr`等命令。下面探索其他几种实用命令。

在本课中，你将：

- 使用 `/context`和 `/compact`了解 Copilot 如何管理对话上下文。
- 使用 `/model`探索可用模型。
- 了解 `/share`如何导出或共享会话。
- 探索用于并行工作、工作树及委派给云智能体的可选命令。

## 场景

核心 CLI 工作流已完成。现在查看更多功能，包括上下文管理、切换模型、共享会话，以及可选地委派任务给 [Copilot cloud agent][about-cloud-agent]。

## 探索 Copilot CLI 上下文

处理更大或更复杂的任务时，可能会触及模型的最大上下文窗口。Copilot CLI 会在需要时自动压缩对话，也可通过斜杠命令检查或主动压缩。

1. 返回 Codespace，并在存储库根目录启动 Copilot CLI（如果尚未打开）。
2. 输入：

   ```plaintext
   /context
   ```

3. 注意模型、当前令牌使用量，以及上下文如何分配给系统指令、工具、消息和剩余空间。
4. 压缩对话：

   ```plaintext
   /compact
   ```

5. 再次输入 `/context`并比较结果。如果对话本来较短，变化可能不明显。

> [!NOTE]
> 上下文窗口填满时，Copilot CLI 会自动压缩。希望自行控制压缩时机时使用 `/compact`。切换到无关任务并希望重新开始时，使用 `/clear`或 `/new`。

## 选择模型

不同模型各有优势，开发人员也可能有不同偏好。Copilot CLI允许列出并选择模型。

1. 输入：

   ```plaintext
   /model
   ```

2. 浏览可用模型及用量信息。
3. 保持当前模型、选择其他模型，或按 <kbd>Esc</kbd>关闭列表。

## 共享会话

团队协作和分享经验有助于每个人改进 AI 工具的使用方式。`/share`可以将会话导出为 Markdown 或 HTML 文件、创建可共享链接，或发布 GitHub gist。

1. 输入 `/help`并查看当前已安装版本的 `/share`选项。
2. 如需共享会话，请选择适合的目标，例如使用 `/share file`导出本地 Markdown 文件。
3. 将内容发送给他人或发布前，先审查导出的内容。会话导出可能包含提示词、回复和项目详情。

发布链接或 gist 为可选操作。不要发布团队无意共享的存储库或对话内容。

## 可选：扩展或委派

核心研讨会已完成。Copilot CLI还提供适用于大型任务的命令：

- `/fleet`可将独立子任务分配给多个子智能体并行运行。
- `/worktree`可为其他任务创建隔离的 Git 工作树。
- `/delegate`可将任务发送给 Copilot cloud agent；该智能体异步工作，并可能打开拉取请求。

这些命令为可选操作，因为它们可能创建额外工作树或远程工作。尝试前，请先启动一个新且范围明确的任务，并通过常规工作流审查结果。如需深入了解异步智能体工作，请继续阅读 [cloud agent 工作坊][cloud-workshop]。

## 总结与后续步骤

Copilot CLI 中的斜杠命令允许你配置工具、共享会话并查看后台运行情况。本课中，你：

- 使用 `/context`和 `/compact`探索了 Copilot 如何管理对话上下文。
- 使用 `/model`探索了可用模型。
- 了解了 `/share`如何导出或共享会话。
- 探索了用于并行工作、工作树及委派到云智能体的可选命令。

Copilot CLI 还有更多斜杠命令可供探索！现在，接着[回顾所学内容][next-lesson]并了解继续学习的下一步。

## 资源

- [Copilot CLI 命令参考][cli-reference]
- [Copilot CLI 上下文管理][context-management]
- [关于 Copilot cloud agent][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
