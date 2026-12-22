---
title: "练习 2 - 使用 Copilot 智能体模式添加新功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

应用中最简单的更新通常也需要修改多个文件并执行测试。开发人员的流程通常包括查找全部相关文件、修改、运行测试、调试、发现遗漏的文件，再次更新……如此循环。

这正是 Copilot 智能体模式发挥作用的地方。

Copilot 智能体模式在 IDE中更自主地执行任务。它的行为类似开发人员：先探索现有项目结构，执行必要更新，运行测试，并自动修复发现的问题。下面探索如何使用智能体模式向站点引入新功能。

> [!NOTE]
> 虽然名称相似，智能体模式和 cloud agent面向两种不同体验。智能体模式在 IDE中执行任务，可快速获得反馈并交互；cloud agent是异构任务中的结对程序员，通过议题和拉取请求异步协作。

在本练习中，你将了解：

- Copilot 智能体模式如何探索项目、定位相关文件并协调修改。
- GitHub Copilot智能体模式如何跨 UI和数据层实现新功能。
- 合并前如何审查 Copilot智能体模式生成的更改和测试。

## 场景

随着游戏数量增加，希望用户可以按类别和发行商筛选。上一练习已添加发布者辅助函数，现在将使用 Copilot智能体模式完成剩余的数据层、UI和测试工作。

## 运行 Tailspin Toys网站

先探索 Tailspin Toys网站，了解当前功能。

该网站是面向开发者主题的桌游众筹平台，用户可浏览游戏并查看详情。网站是一个单体 Astro应用，在构建时将页面渲染为静态 HTML。页面通过 Drizzle ORM直接在 frontmatter中查询本地 SQLite数据库，没有独立后端 API或客户端 UI框架。可复用数据访问辅助函数位于 `src/lib/`中，交互通过使用标准 DOM API的少量 scoped Astro `<script>`添加。

### 启动网站

可运行提供的 `npm run dev`任务启动单个 Astro开发服务器：

1. 返回 codespace。完成上一练习后应已回到 `main`。
2. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）在 Codespace中打开新终端。
3. 为筛选工作创建并切换到新分支：

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 运行：

   ```bash
   npm run dev
   ```

   Astro开发服务器就绪后，应看到类似以下的横幅：

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> 如果打开提示浏览器窗口的对话框，请选择 **x**关闭。

5. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux）并选择终端中的 Astro服务器地址 `http://localhost:4321`，打开网站。

> [!NOTE]
> 使用 codespace时，从终端选择 localhost URL会自动重定向到 `https://<your-codespace-name>-4321.app.github.dev/`。这是指向当前 web服务器的私有隧道。

### 浏览网站

网站运行后，可浏览主要功能：

- **Home Page**：显示带标题、图片和说明的桌游列表。
- **Game Details Page**：选择游戏后，会进入包含标题、说明、发行商和类别等详情的页面。

## 使用 Copilot探索待办事项

> [!TIP]
> **打开 Copilot Chat**
>
> 开始下面练习前，返回 codespace，打开 Copilot Chat面板并选择 **New Chat**启动干净对话。

初始实现已可用，但希望添加新能力。先审查待办事项。项目模板已自动创建议题待办事项，请 GitHub Copilot展示这些条目。

1. 在 Chat视图智能体下拉菜单中选择 **Agent**。智能体会自主规划并跨文件实现更改、运行终端命令和调用工具。

   ![Chat视图中的智能体选择器截图](../../../_images/shared-chat-mode-selector.png)

2. 从可用模型列表中选择 **Claude Sonnet 4.5**。

> [!CAUTION]
> 工作坊作者并未表示偏好某一模型。编写工作坊时使用 Claude Sonnet 4.5，因此示例包含该模型。期望所得代码建议相对一致，但由于 LLM具有概率性，结果可能与工作坊描述不同。

> [!NOTE]
> 由于 LLM具有概率性，Copilot可能使用其他 MCP命令，但仍应能完成任务。

3. 发送提示词让 Copilot查看 GitHub存储库待办事项：

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. 选择 **Continue**运行列出议题的命令。
5. 审查生成的议题列表。

注意 Copilot已根据对用户的价值对事项排序。

## 审查指令文件

开始让智能体生成代码前，可审查将用于提供上下文的指令文件。这里使用 [UI指令](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)，其中包含向网站添加功能的方法。

1. 在 codespace中导航到 `.github/instructions/ui.instructions.md`。
2. 注意整体指导，包括：
   - 架构概述。
   - 组件设计、可测试性和无障碍原则。
   - 指向 Astro、Tailwind CSS和 Drizzle等文件类型指令的链接。

> [!TIP]
> 指令文件可引用其他指令文件及项目中的文件。路径相对于指令文件，可实现复用并拆分复杂指令。

## 实现筛选功能

完成筛选至少需要三项更新：

- 在数据层（`src/lib/`）添加或完善筛选逻辑。
- 添加或更新筛选行为测试。
- 更新游戏列表页以引入筛选 UI。

合并前还需运行测试并确保通过。Copilot智能体模式可完成这些任务！

1. 可继续使用当前对话，或选择 **New Chat**。
2. 选择 **Add Context**、**Instructions**，再选择 **ui**指令文件。

   ![选择 UI指令文件的示例截图](../../../_images/ex3-select-instructions-file.png)

3. 确保智能体下拉菜单仍选择 **Agent**。
4. 确信仍选择 **Claude Sonnet 4.5**。
5. 根据待办事项中的相关议题发送提示词：

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. 观察 Copilot先探索项目、定位所需文件，再修改文件并运行测试。

   ![Copilot探索项目文件的截图](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot会探索项目、修改文件并运行测试，可能需要几分钟。编辑器中可能出现 **Keep**和 **Undo**按钮。任务完成后，会看到全部更改对应的操作，无需在工作进行时逐一选择。

7. 收到提示时选择 **Continue**运行测试。

   ![Copilot Chat请求运行测试的对话框截图](../../../_images/ex3-agent-mode-run-tests.png)

8. 过程中可能暂停，甚至看到测试失败。没关系！Copilot会在代码生成和测试之间迭代，直到任务完成且未检测到错误。

   ![Copilot 智能体模式完整 Chat会话截图](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 浏览生成的代码，检查潜在问题。

> [!CAUTION]
> 始终应审查 Copilot或其他 AI工具生成的代码。

10. 返回正在运行的网站浏览器，探索新功能！
11. 确信一切正常并审查代码后，在 Copilot Chat窗口选择 **Keep**。

## 总结与后续步骤

恭喜！本练习探索了如何使用 GitHub Copilot智能体模式为 Tailspin Toys网站添加新能力。你了解了：

- Copilot智能体模式如何跨 UI和数据层实现新功能。
- 智能体模式如何探索项目、定位相关文件并协调修改。
- 合并前如何审查生成的更改和测试。

现在，[使用 Playwright MCP服务器测试功能][next-lesson]并为它创建拉取请求。

### Bonus探索练习：实现分页

随着游戏数量增加，需要启用分页。使用本练习学到的技能，提示 Copilot更新站点以实现分页：

- 遵循现有最佳实践，包括使用现有指令文件。
- 确信分页实现方式，例如允许用户选择页面大小或固定大小。
- 提供足够指导，以便 Copilot按你期望的方式实现。
- 可能需要迭代，向 Copilot请求更改并提供上下文。这是与 Copilot协作的正常流程。

## 资源

- [Copilot ask、edit 和 agent modes：用途及使用时机][choose-mode]
- [VS Code中的智能体模式][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
