---
title: "练习 5：迭代 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

## 审查工作成果

在本实验中，你已使用 GitHub Copilot处理多项改进用户体验和添加功能的任务。你要求 Copilot为代码添加文档、构建设计团队可迭代的相关游戏功能，并实现高对比度和浅色模式等无障碍功能。下面探索代码更改，并在必要时向 Copilot提供反馈以改进工作。

### 场景

多次强调过：生成式 AI不会改变软件设计和 DevOps的基本原理。始终应审查生成的代码，并按正常 DevOps流程工作。下面审查 GitHub Copilot生成的文档、相关游戏和无障碍功能建议，再邀请团队成员审查。

## 安全性与 GitHub Copilot cloud agent

由于 Copilot cloud agent异步且无需监督地执行任务，因此设置了安全约束：

- Copilot对存储库只有读取权限，仅对其用于编写代码的分支有写入权限。
- cloud agent运行在 GitHub Actions中，并在其中创建独立的一次性环境。
- 所有 GitHub Actions工作流都必须由人工批准才能运行。
- 默认限制对外部资源的访问，包括 MCP服务器。[了解防火墙详情](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)。

## 审查生成的文档

先探索 GitHub Copilot cloud agent生成的第一个拉取请求 (PR)：向代码添加文档。使用 GitHub.com上的标准 PR界面完成此任务。

> [!NOTE]
> 浏览 PR时可能看到 Copilot被防火墙阻止的警告。这是预期行为，因为默认情况下 Copilot对外部资源（包括 MCP服务器）的访问受限。如需，可[自定义或禁用 cloud agent防火墙][agent-firewall]。

1. 返回存储库的 github.com。
2. 选择 **Pull Requests**打开 PR列表。
3. 打开标题类似 **Add missing documentation**或更完善描述的 PR。

> [!NOTE]
> 如果 Copilot仍在处理任务，PR会包含 **[WIP]**标志。此时请等待任务完成，可能需要几分钟。

4. 准备就绪后，选择 **Files changed**选项卡审查更改。

   ![Files changed选项卡](../../../_images/shared-pr-files-changed.png)

5. 浏览新更新的代码，包括新创建的 TSDoc文档注释和其他文档；确切更改可能有所不同。审查时注意 TSDoc注释、TypeScript约定和注释头，这些来自练习 2开始时审查的自定义指令文件。
6. 更新符合要求后，返回 **Conversation**选项卡并向下滚动。
7. 应看到一些工作流正在等待批准。
8. 如工作流等待批准，选择 **Approve and run workflows**。

   ![批准并运行工作流](../../../_images/shared-approve-workflows.png)

9. 工作流会进入 PR检查队列。正常情况下，单个 Astro应用的项目检查会通过，可能需要几分钟。

## 向 GitHub Copilot请求更改

与 Copilot在 PR上的协作是双向的。可在 PR评论或代码内联评论中像标记团队成员一样标记 Copilot，它会启动新的会话处理评论。由于结果具有非确定性，不能提供固定的必选文本。可以请求例如：

- 在每个代码文件顶部添加简要说明用途的注释头。
- 为 TypeScript和 Astro文件添加 TSDoc文档注释。
- 创建 README，说明 Astro应用结构。

1. 在评论中请求更改、标记 **@copilot**，可以使用上述建议，也可提出其他文档改进。
2. 选择 **View Session**查看 Copilot执行更新。
3. 可选择 **Back to pull request**返回 PR。

   ![返回拉取请求](../../../_images/ex7-back-to-pr.png)

4. Copilot完成更改后，PR会出现新提交。
5. 选择 **Files changed**审查更改。

可继续迭代，直到满意。满意后，将草稿 PR转换为可审查状态并合并到 main。

![将 PR转换为可审查状态](../../../_images/ex7-ready-for-review.png)

## 审查相关游戏功能

返回 Copilot为解决相关游戏议题创建的 PR。

1. 在 github.com上返回存储库。
2. 选择 **Pull Requests**选项卡。
3. 选择标题类似 **Show related games on the game details page**的 PR。
4. 选择 **Files changed**审查生成的代码。
5. 确信更新符合要求后，返回 **Conversation**选项卡并向下滚动。
6. 应看到工作流正在等待批准。
7. 如需批准，选择 **Approve and run workflows**。

   ![批准并运行工作流](../../../_images/shared-approve-workflows.png)

8. 工作流进入检查队列；正常情况下，单个 Astro应用的项目检查会通过。
9. **可选：**可切换到 Codespace中的此分支，手动测试相关游戏功能。导航到 Codespace，打开终端并运行以下命令（将 `<branch-name>`替换为 Copilot创建的分支名，例如 `copilot/fix-8`）：

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Copilot已构建相关游戏功能！与之前一样，可迭代请求更新，例如调整显示数量，或确保添加注释头和 TSDoc文档注释（请注意，此任务是在更新自定义指令前分配的）。与之前一样，可在 **Conversation**选项卡发表评论以请求更改。

## 审查无障碍功能

最后审查由无障碍自定义智能体实现的功能。此 PR应同时包含练习 3分配的高对比度模式，以及练习 4在 Mission Control中请求的浅色模式。

1. 返回存储库的 github.com。
2. 选择 **Pull Requests**选项卡。
3. 选择标题类似 **Add high contrast mode to website**的 PR。

> [!NOTE]
> 如果 Copilot仍在处理任务，PR会包含 **[WIP]**标志，请稍等片刻。

4. 选择 **Files changed**审查生成的代码。
5. 审查实现时重点关注：
   - 用于切换模式的切换 UI组件。
   - 使用 local storage持久化用户偏好的方式。
   - 高对比度和浅色模式的 CSS或样式修改。
   - 无障碍属性（ARIA标签、键盘导航等）。
   - 管理模式切换的 JavaScript/TypeScript代码。
6. 更新符合要求后，返回 **Conversation**选项卡并向下滚动。
7. 应看到工作流正在等待批准。
8. 如需批准，选择 **Approve and run workflows**。
9. 工作流进入检查队列；正常情况下，项目检查会通过，可能需要几分钟。
10. **可选：**可切换到 Codespace中的分支，手动测试无障碍功能：

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

   然后启动应用，在浏览器中测试高对比度和浅色模式切换，确认操作正确且重新加载页面后仍保持偏好。

无障碍自定义智能体帮助 Copilot按照无障碍最佳实践实现这些功能。如发现无障碍问题或改进点，可在评论中标记 **@copilot**请求更新。

## 可选练习：继续委派

可将真实积压工作交给 cloud agent并转向其他事项。可在存储库中创建更多议题并分配给 Copilot，例如：

- 在游戏详情页创建支持者兴趣表。
- 在游戏列表页实现分页。
- 为数据访问辅助函数添加输入验证和错误处理。

## 总结

你已完成 Cloud agent harness。通过这些课程，你：

- **检查了此存储库附带的自定义指令文件**，以便稍后观察其在 cloud agent输出中的效果。
- **将议题分配给 Copilot cloud agent**，并观察其设置环境、规划和异步执行。
- **创建并使用无障碍自定义智能体**，添加高对比度和浅色模式切换。
- **使用 Copilot智能体页面作为 Mission Control**监控并在进行中引导无障碍会话。
- **审查并迭代 cloud agent的拉取请求**，通过标记 `@copilot`请求更改并批准工作流。

## 审查与后续步骤

已完成 Cloud agent harness。如需继续探索，其他 harness可补充此处所学：

- 🖥️ **[VS Code harness](../../vscode/)** — 在 IDE中探索 Copilot Chat智能体模式和 MCP集成。
- 💻 **[CLI harness](../../cli/)** — 在终端交付两个经过审查的更改：使用 Plan和 Autopilot模式、智能体技能、自定义 QA智能体、Playwright MCP、Agent Merge，并可选通过 `/delegate`委派给 cloud agent。

在自己的存储库中，可尝试：

- 将重构或测试覆盖率议题分配给 cloud agent。
- 为其他领域创建自定义智能体。
- 为不同技术栈设置 `copilot-setup-steps.yml`。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot 智能体][copilot-agents]
- [将 GitHub议题分配给 Copilot][assign-issue]
- [Copilot cloud agent设置工作流最佳实践][cloud-agent-best-practices]
- [配置 Copilot cloud agent防火墙][agent-firewall]

---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
