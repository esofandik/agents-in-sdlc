---
title: "练习 5 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义智能体][previous-lesson] |
|:--|

将 GitHub Copilot置于智能体模式后，它会自主探索代码库、提议更改、编辑文件并运行命令。由于工作实时在本机进行，VS Code中的 Copilot Chat会以运行视图展示每次工具调用和文件编辑。可在代码中审查差异、接受或拒绝单个更改，并通过后续提示继续引导对话。

在本练习中，你将：

- 实时监控无障碍智能体的工作。
- 审查并接受提议的文件编辑。
- 在会话中途引导智能体添加高对比度旁的浅色模式切换。

## 场景

你在[练习 4][previous-lesson]使用的无障碍自定义智能体正在实现高对比度模式。工作进行时，设计团队提出了额外请求：希望为默认主题偏暗的用户提供浅色模式切换。无需从头开始新对话，可引导现有会话扩展工作。

## 监控 Copilot进度

Copilot Chat视图会显示智能体执行的每一步，包括读取文件、运行命令和提议编辑。每次文件编辑都会以内联差异及 **Keep**/**Undo**控件显示。

1. 返回练习 4中的 Copilot Chat视图。
2. 智能体工作时，滚动 Chat查看每次工具调用：会看到文件读取、文件编辑及要求运行的终端命令。
3. 智能体提议编辑时，差异会内联显示：
   - 选择 **Keep**接受更改。
   - 选择 **Undo**撤销更改，让智能体重新处理。
4. 可在 Chat顶部打开 **Files changed**指示器，查看本次会话修改的完整工作集。

> [!NOTE]
> 如果工具调用请求权限（例如运行终端命令），智能体会暂停并显示 **Allow**提示。只批准你认为合适的命令。

5. 等待智能体完成高对比度模式实现，应看到最终消息总结所做更改。

## 引导智能体添加浅色模式

高对比度模式已就位，现在继续同一对话添加浅色模式切换。由于会话上下文保持不变，智能体保留了先前工作中涉及的组件、使用的样式方式和 local-storage模式。

1. 在 Copilot Chat输入框发送以下后续提示词：

   ```plaintext
   Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
   ```

2. 智能体将从现有工作继续，探索已做更改并提议浅色模式添加。
3. 对照高对比度模式审查每个新编辑，使用差异中的 **Keep**或 **Undo**。
4. 如果智能体朝你不希望的方向执行，例如重构切换 UI，可选择聊天输入框旁的 **Stop**停止，再发送澄清提示。

> [!TIP]
> 引导进行中的会话比重新开始更快。可使用后续提示调整（“简化 CSS，使用 CSS变量，不要重复选择器”）、纠正方向（“不要添加第三个切换，将浅色模式集成到现有设置面板”）或扩展范围（“为两个切换添加键盘快捷键”）。

## 审查工作集

提交前，快速检查智能体触及的全部内容。

1. 在 VS Code中打开 **Source Control**视图。
2. 审查完整已更改文件列表。应看到对 Astro组件、样式及相关测试的更新。
3. 打开几个已更改文件并逐一审查差异。确认自定义智能体的无障碍模式已落实，包括 ARIA属性、键盘导航、语义化 HTML及 local-storage持久化。
4. 确信无误后，在 Source Control面板暂存并提交更改。将在[下一课][next-lesson]发布。

## 总结与后续步骤

你使用 Copilot Chat智能体模式监控并引导进行中的会话：审查每个文件编辑、接受或拒绝更改，并发送后续提示在不丢失上下文的情况下扩展工作。

本课中，你探索了：

- 实时监控智能体工作。
- 接受和拒绝单个文件编辑。
- 使用后续提示在会话进行中引导方向。

在[下一课][next-lesson]中，将无障碍工作作为拉取请求发布，并审查本实验中本地自定义智能体产生的更改。

## 资源

- [VS Code中的 Copilot Chat][copilot-chat-vscode]
- [使用智能体模式][agent-mode]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
