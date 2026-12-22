---
title: "第 3 课 - 智能体模式：Plan 与 Autopilot"
description: "使用 Plan 达成方案共识，使用 Autopilot 根据议题构建筛选功能，并在 Interactive 模式中审查结果。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

我们已在项目中添加了一项小功能，但更大的更改需要更完善的流程。GitHub Copilot CLI 能与组织现有的流程配合，确保我们以正确方式构建所需功能。本课是典型智能体驱动开发流程中的第一课：先使用议题生成新功能，确认代码有效且行为符合预期，最终成功合并到项目中。

> [!NOTE]
> 继续完成功能工作流时，请沿用同一个对话和分支。通常，不同文件类型会使用不同分支或 PR，但这里采用简化方式，以便专注于核心概念。

本课开头，你将：

- 从 GitHub议题启动新的 Copilot 对话。
- 在 Plan 模式中定义需求。
- 使用 Autopilot 模式实现新功能。
- 审查代码。
- 在转发的浏览器中手动验证功能。

继续完成功能后，你将更新存储库指令、自定义现有的 `quality-checks` 技能、添加 MCP 验证、创建 QA 智能体并打开功能 PR。

## 场景

Tailspin Toys 的目录不断扩大，访客需要按类别和发行商缩小游戏范围。待办议题描述了该功能，但类别组合方式等细节需要在编码前达成共识。你将使用 Plan 模式解决这些决策，再使用 Autopilot 在明确范围内实现。

## 背景

在开发流程中引入 AI 编码智能体不会改变基本原则，反而会让这些原则更重要。大多数开发人员遵循的流程与以下步骤相似：

1. 从已提交的议题开始，议题说明需要完成的工作。
2. 制定需要构建的计划。
3. 构建并审查代码。
4. 运行测试验证代码。
5. 手动验证新功能。
6. 创建拉取请求 (PR)。
7. 审查代码且持续集成流程成功后，合并代码。

> [!NOTE]
> 确切流程会因团队和组织而异，但大多数流程都是上述流程的变体。

坚持这一标准方法，可以确保 AI 生成的代码符合要求，并经过与手写代码相同的审查流程。

## 对话模式

**对话模式**控制智能体的自主程度。按 <kbd>Shift</kbd>+<kbd>Tab</kbd>可切换模式：

- **Interactive**：你与智能体协同工作。智能体提出更改并等待输入后再继续。
- **Plan**：智能体先创建计划，并禁止编辑项目文件。
- **Autopilot**：智能体自主工作，包括编写代码、运行测试并迭代，直到任务完成。

先进入 Plan 模式，审查计划，再使用 Autopilot 实现。

## 从议题开始

开始筛选功能前，返回 Codespace，并确认存储库和终端已准备就绪。

1. 返回 Codespace。若它已停止，请先重启再继续。
2. 确信星级评分 PR 已合并。
3. 如果终端未打开，按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
4. 更新 `main`，再为筛选工作创建分支：

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. 启动 Copilot CLI：

   ```bash
   copilot --yolo
   ```

6. 按 <kbd>Tab</kbd> 两次打开 **Issues**选项卡。
7. 按 <kbd>A</kbd> 显示全部议题。
8. 使用方向键选中标题为 **Allow users to filter games by category and publisher** 的议题。
9. 按 <kbd>C</kbd> 将议题添加到提示词，并返回 **Session**选项卡。

此时提示词会以 `#7`（或相近编号）开头。`#` 可将 GitHub议题或拉取请求 (PR) 引入上下文。

## 规划筛选功能

规划让你有机会在交给 Copilot 前确定功能实现方案或任务方法。对于复杂工作，花一点时间制定计划始终值得。下面切换到 Plan 模式，并请 Copilot 创建计划。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd>切换到 Plan 模式。确认提示词下方的模式指示器显示 **Plan**。
2. 在上一步添加的议题引用后输入以下提示词：

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot 将开始创建计划：先探索项目，再确定最佳方案。

3. 此过程中，Copilot 可能询问筛选能力应如何工作。根据你的偏好回答；此处没有唯一正确答案！
4. 计划完成后，按 <kbd>Control</kbd>+<kbd>E</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>E</kbd>（Windows/Linux）展开计划。
5. 上下滚动并审查计划。
6. 如果计划中有不符合你决策的部分，请要求 Copilot 修改。

## 批准 Autopilot

计划已写好并经过审查，现在可以实现它了！让 Copilot 使用 Autopilot 完成工作。

Autopilot 会持续迭代问题，直到它认为任务已完成。

1. 选择 **Accept plan and build on autopilot (recommended)**，或当前已安装版本中标注类似的选项。
2. 确信提示词下方的模式指示器显示 **Autopilot**。
3. 观察 Copilot 按既定计划迭代、生成代码并运行测试。

> [!NOTE]
> 批准可能立即开始实现，因此应先审查计划。如果 Copilot 报告缺少依赖项或端口冲突，请先解决设置问题，再将检查视为已完成。

## 审查并验证实现

与其他代码一样，生成的代码也需要合并前审查。下面一并审查代码并运行站点，确认一切正常。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd>进入 Interactive 模式。确认模式指示器不再显示 **Plan** 或 **Autopilot**。
2. 输入 `/diff` 并检查筛选实现及测试。
3. 对照议题以及规划期间作出的决策核对结果。
4. 审查代码后，按 <kbd>Esc</kbd>退出差异视图。
5. 审查项目检查的输出，并要求 Copilot解决任何失败项。

## 探索新功能

代码看起来没问题，但能否运行？像之前一样启动应用，并通过 Codespaces 转发端口打开站点。

1. 要求 Copilot 启动应用：

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces 报告端口 `4321` 可用后，选择 **Open in Browser**。
3. 尝试类别筛选、发行商筛选以及你在计划中约定的组合。
4. 确信重置及无结果行为符合议题和决策。
5. 返回 Codespace，并要求 Copilot停止其启动的开发服务器。

## 总结与后续步骤

你使用了不同的对话模式来构建并审查功能。本课中，你：

- 从 GitHub议题启动了新的 Copilot 对话。
- 在 Plan 模式中定义了需求。
- 使用 Autopilot 模式实现了新功能。
- 审查了代码。
- 在转发的浏览器中手动验证了功能。

接下来进一步了解代码生成方式，确保它遵循文档化的实践：[使用自定义指令][next-lesson]。

## 资源

- [GitHub Copilot CLI 中的 Autopilot][autopilot]
- [Copilot CLI 命令参考][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
