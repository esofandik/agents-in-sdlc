---
slug: zh-cn/real-world-development/cloud
title: "GitHub Copilot 云智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

**[GitHub Copilot 云智能体](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent)** 可以让 GitHub Copilot 在云中异步工作。开发者在 GitHub 上分配工作后，云智能体将在后台获取任务、探索存储库、进行更改并创建拉取请求，开发者则可以继续处理其他事项。

完成这些练习后，开发者将添加云智能体遵循的自定义指令，分配一个 GitHub 议题并让智能体实现相关工作，还将审查并使用自定义智能体塑造其处理方式，在智能体仪表板中监控和引导会话，最后审查其拉取请求并迭代结果。

## 练习

| 练习 | 主题 | 描述 |
|----------|-------|-------------|
| [0. 先决条件][ex0] | 设置 | 创建存储库和 codespace |
| [1. 自定义指令][ex1] | 上下文 | 添加云智能体遵循的自定义指令 |
| [2. 云智能体][ex2] | 异步智能体 | 将议题分配给 Copilot 云智能体 |
| [3. 自定义智能体][ex3] | 专用智能体 | 审查并使用自定义智能体 |
| [4. 管理智能体][ex4] | 监控 | 监控和引导智能体会话 |
| [5. 迭代][ex5] | 审查 | 审查 PR，迭代 Copilot 的工作并选择后续步骤 |

## 先决条件

参加此研讨会前，请确保具备以下条件：

- [ ] 已注册 GitHub，并已启用有效的 **Copilot Student、Pro、Pro+、Business 或 Enterprise** 计划
- [ ] 已为当前账户或组织启用 Copilot 云智能体

> [!TIP]
> 没有付费计划？经验证的学生可以通过 [GitHub Education][callout-student-plan-education] 免费获取 GitHub Copilot。**Copilot Student** 计划包含智能体、MCP、代码审查和 Copilot CLI 功能，可完成此研讨会中的所有工作。

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> Copilot Student、Pro、Pro+、Business 和 Enterprise 均可使用云智能体；只有 Copilot Free 不包含此功能。对于 Copilot Business 或 Enterprise，组织管理员必须启用该功能。

> [!NOTE]
> 此工作区不涵盖 MCP。如需了解如何在 Copilot 中使用 MCP 服务器，请参阅 [CLI 工作区](../cli/)或 [VS Code 工作区](../vscode/)。

## 开始

**[从练习 0：先决条件开始 →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-cloud-agent/
[ex3]: 3-custom-agents/
[ex4]: 4-managing-agents/
[ex5]: 5-iterating/
