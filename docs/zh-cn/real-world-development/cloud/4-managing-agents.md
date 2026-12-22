---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在最近几节练习中，你要求 Copilot cloud agent处理三个独立任务，分别用于改进用户体验和添加功能。尽管 cloud agent能够异步自主运行，监控这些任务仍然很重要。

GitHub.com上的[智能体页面][agents-page]等工具可用于管理分配给 cloud agent的任务。通过 Mission Control可查看所有开放拉取请求的智能体任务、探索已执行操作，甚至引导进行中的会话。

在本课中，你将：

- 使用智能体页面监控 cloud agent任务。
- 引导进行中的会话，要求新增功能。

## 场景

分配智能体创建高对比度模式后，团队认为此时也应添加浅色模式。由于网站样式和切换功能正在更新，顺便添加浅色模式很合理。你希望引导智能体，要求同时添加浅色模式和高对比度模式。

## 查看 Copilot cloud agent任务

下面查看所有分配给 Copilot cloud agent的任务状态。

1. 导航到 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 注意主面板和左侧面板中的任务列表。应能看到已分配的任务，包括：
   - 更新代码库文档。
   - 生成用于修改游戏的 API。
   - 为网站添加高对比度模式。
3. 选择一个正在运行的任务。审查 Copilot执行的任务，可能包括：
   - 从存储库检出代码。
   - 为 Copilot创建环境。
   - 设置 MCP服务器。
   - 完成分配任务所需的各个步骤。

> [!NOTE]
> 所列具体步骤会因 Copilot工作状态和采用的方法而异。

4. 注意右侧出现的拉取请求 (PR)面板，可用于查看 PR及其更改文件，以便进一步监控。

## 引导 cloud agent

既然已了解活动任务，下面在高对比度模式处理中要求 Copilot同时添加浅色模式。

1. 选择与添加高对比度模式有关的会话。确切标题会因 Copilot使用的名称和工作状态而异。

   ![Mission Control中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到看到已完成设置并开始工作。此时通常会看到类似以下的消息。
3. 在 **Steer active session while Copilot is working**对话框中输入：

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![智能体页面中突出显示引导对话框的截图](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd>发送提示词。
5. 注意 Copilot确认提示并将其纳入工作流程。

## 让 Copilot继续工作

与之前一样，Copilot会处理更新后的任务，并在完成发送消息时正在执行的步骤后纳入新请求。

与之前一样，此过程需要几分钟，是暂停并回顾已学内容的好时机。

## 总结与后续步骤

本课探索了 Copilot 智能体页面，即监控和引导 GitHub Copilot cloud agent任务的中心。通过 Mission Control可跟踪活动和已完成任务、审查正在执行的工作，甚至重定向进行中的任务以调整范围或提供更多指导。

你探索了：

- 使用 Mission Control和智能体页面监控 cloud agent任务。
- 重定向进行中的会话以要求新增功能。

Copilot完成无障碍功能后，可以转向[在其创建的拉取请求上迭代][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
