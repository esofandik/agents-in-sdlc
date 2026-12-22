---
title: "第 2 课 - 添加星级评分：快速上手"
description: "使用 Copilot CLI 对游戏卡片进行小幅更改，在转发的浏览器中审查，并通过第一个拉取请求合并。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

现在你已安装 Copilot CLI 并尝试了对话，可以开始对项目进行第一次更改。此次改动保持在较小范围：游戏数据中已有星级评分，但主页上的游戏卡片尚未显示。你将要求智能体呈现该评分、审查更改，并通过第一个拉取请求合并。

在本课中，你将：

- 在功能分支上启动一次范围明确的 Copilot 对话。
- 要求智能体对项目进行小幅修改。
- 使用 `/diff` 审查更改。
- 在转发的浏览器中运行应用并确认更改。
- 打开并合并第一个拉取请求。

## 场景

Tailspin Toys 中的每款游戏都可以有星级评分，该评分已显示在游戏详情页上。但主页上的游戏卡片只显示标题、类别、发行商和说明。作为热身，你将让智能体在每张卡片上显示现有评分——这是一个非常适合首次会话的小型独立更改。

## 对话的组成

**对话**是你与 Copilot CLI 协作完成任务的地方。与 Copilot app 不同，普通 CLI 对话使用终端中当前检出的存储库和 Git 分支，不会创建专用工作树。保存的对话可以让你稍后继续同一讨论，而文件和分支仍是磁盘上的普通 Git 状态。

在对话中，你会看到：提示词和智能体的回复、智能体探索并编辑文件时的工具活动，以及可使用 `/diff` 检查的更改。

## 启动对话并请求更改

先启动新的对话，实现该功能。

1. 返回 Codespace。
2. 如果终端尚未打开，按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
3. 如果尚未启动 Copilot，请运行：

   ```bash
   copilot --yolo
   ```

4. 使用斜杠命令 `/new` 并按 <kbd>Enter</kbd>，确保已启动新会话。
5. 使用以下提示词请求更改：

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot 会探索项目、定位用于显示游戏详情的文件，并创建必要代码。现在你已使用 Copilot CLI 添加了一个新功能！

## 审查差异

所有 AI 生成的更改在合并前都应审查，即使改动很小。现在，在 Copilot CLI 中探索更改。

1. 输入 `/diff` 并检查每个已更改的文件。
2. 确信评分存在时卡片会显示数字，`starRating` 为 `null` 时会显示 `No rating yet`。
3. 确信测试覆盖了这两种状态。
4. 审查 Copilot 运行的检查结果，并要求它修复任何失败项。
5. 审查完成后，按 <kbd>Esc</kbd> 退出差异界面。

> [!NOTE]
> Copilot 与所有生成式 AI 工具一样具有概率性，而非确定性，因此实际代码可能不同。应审查行为，而不是期待某一种准确实现。

## 检查更改

当然，不能只阅读代码就假定它能正常运行。下面要求 Copilot 启动网站，以便通过 Codespaces 转发的浏览器检查更新后的用户界面 (UI)。

1. 要求 Copilot 启动应用：

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces 报告端口 `4321` 可用后，选择 **Open in Browser**。
3. 确信游戏卡片显示满分为五分的评分。
4. 返回 Copilot，并要求它停止已启动的服务器：

   ```plaintext
   Stop the development server you started.
   ```

## 打开并合并第一个拉取请求

功能已完成，现在创建拉取请求 (PR)，将新代码合并到项目中。

1. 要求默认智能体提交更改：

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. 输入 `/pr create`。Copilot CLI 会在创建 PR 时推送现有提交，并显示 PR URL。
3. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），选择 Copilot CLI 显示的 URL，以打开 PR。
4. 审查已更改的文件和检查项。
5. 准备就绪后，选择 **Merge pull request**，再确认合并。
6. 返回 Codespace，并使用 `/exit`退出 Copilot CLI。
7. 更新本地 `main`：

   ```bash
   git checkout main
   git pull
   ```

## 总结与后续步骤

恭喜！你已使用 GitHub Copilot CLI 完成了第一次更改！具体而言，你：

- 在功能分支上启动了一次范围明确的 Copilot 对话。
- 指示智能体对游戏卡片进行小幅修改。
- 使用 `/diff` 审查了更改。
- 在转发的浏览器中运行应用并确认了星级评分。
- 打开并合并了第一个拉取请求。

接下来，你将[从筛选议题出发，并使用 Plan 与 Autopilot 模式][next-lesson]构建一项更大的功能。

## 资源

- [关于 GitHub Copilot CLI][about-copilot-cli]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
