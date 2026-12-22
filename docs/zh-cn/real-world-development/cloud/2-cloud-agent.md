---
title: "练习 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义指令][previous-lesson] |
|:--|

几乎没有组织不承受技术债务的困扰：可能有未解决的安全问题、需要更新的遗留代码，也可能是因为没有时间而长期搁置的功能请求。GitHub Copilot cloud agent可以自主更新代码、添加功能。任务完成后，它会生成一个供人类开发人员审查的草稿拉取请求。这样可以卸载琐碎任务，加快开发过程，并让开发人员专注于更重要的工作。

你将通过 Copilot cloud agent探索：

- 自定义生成代码的环境。
- 确信操作安全执行。
- 明确限定议题范围的重要性。
- 将议题分配给 Copilot。

## 场景

Tailspin Toys希望处理一些技术债务。最初创建网站的承包商留下了不理想的文档，实际上文档几乎完全缺失。团队希望先在应用所有导出函数中添加 TSDoc文档注释。

设计团队还希望改进游戏发现体验：在每款游戏的详情页中显示相关游戏，即同一类别下的其他作品，以便访客继续浏览。团队只需要一个可用于验收测试 UX的原型，不要求完整美化。这是当前阻塞项，但还有其他议题优先级更高。

这些任务很容易长期被降级优先级，适合分配给 Copilot cloud agent。cloud agent会异步处理，开发人员可以继续处理其他任务，稍后再审查其工作并确认符合预期。

## 介绍 GitHub Copilot cloud agent

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)可在后台执行任务，方式与人类开发人员类似。可通过多种方式使用，包括[将 GitHub议题分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)。分配后，Copilot会创建草稿拉取请求跟踪进度、设置环境并开始工作。任务进行中或完成后都可查看会话；准备接受审查时，它会在拉取请求中标记你。

## 明确限定指令范围的重要性

GitHub Copilot没有魔法，也不能跳过思考。即使看似直接的操作，在深入分析后仍可能很复杂，因此在限定 Copilot cloud agent任务范围时要[保持谨慎][cloud-agent-best-practices]。应像对待 AI结对程序员一样分阶段工作、学习、实验和调整。增加生成式 AI不会改变软件开发的基本原理。

## 此存储库中的自定义指令

前面的练习介绍了自定义指令及其如何引导 Copilot。如果已完成自定义指令实践，应已看到 `.github/copilot-instructions.md`的作用；如果没有，现在可快速查看。分配任务给 Copilot cloud agent前，请只读地查看存储库已有的指令文件，以便稍后发现其效果。

在存储库的 GitHub Web UI或已运行的 codespace中打开：

- `.github/copilot-instructions.md` - 审查 **Code standards**部分，尤其是 TypeScript约定和 TSDoc文档注释要求。
- `.github/instructions/unit-tests.instructions.md` - 注意其将指令限定到 `**/*.test.ts`文件的 `applyTo`frontmatter。

下一节分配 `Code lacks documentation`议题时，请关注结果拉取请求中的 TSDoc文档注释、TypeScript约定和注释头；这些都来自指令文件，稍后审查 PR时会再次说明。

## 为 Copilot cloud agent设置开发环境

无论谁参与，创建代码通常都需要特定环境和设置脚本。分配任务给 Copilot时也如此；它会以类似软件工程师的方式完成任务。

cloud agent使用 [GitHub Actions][github-actions]作为工作环境。可通过创建在 `.github/workflows/copilot-setup-steps.yml`中的[专用设置工作流][setup-workflow]来自定义环境，在 Copilot开始工作前运行。这样可确保其能够使用所需开发工具和依赖项。实验已预先配置此工作流，以保证 Copilot可访问 Node.js、项目依赖项、端到端测试所需浏览器，以及供单个 Astro应用使用的已迁移并填充的 SQLite数据库：

```yaml
name: "Copilot Setup Steps"

on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"
      - name: Install JavaScript dependencies
        run: npm ci
      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium
      - name: Set up the database
        run: npm run db:setup
```

该文件看起来像其他工作流，但有几个关键点：

- 它包含名为 `copilot-setup-steps`的单个作业。Copilot开始处理拉取请求前，GitHub Actions会执行此作业。
- `workflow_dispatch`触发器允许在存储库的 **Actions**选项卡中手动运行工作流。可借此测试工作流是否成功运行，而不必等待 Copilot运行。

## 添加文档

每个人都理解文档的重要性，但大多数项目要么文档过时，要么完全缺失。这类技术债务常常得不到处理，降低生产力，也会增加维护代码库或引入新开发人员的难度。Copilot擅长生成文档，这正是适合分配给 Copilot cloud agent的议题。它会在后台生成所需文档，后续练习再审查结果。

1. 在新浏览器标签页中导航到你的存储库。
2. 选择 **Issues**选项卡。
3. 选择 **New issue**打开新议题对话框。
4. 选择 **Blank issue**创建议题。
5. 标题设为 `Code lacks documentation`。
6. 说明设为：

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. 选择 **Create**创建议题。
8. 在右侧选择 **Assign to Copilot**打开分配对话框。

   ![将 Copilot分配给议题](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

10. 选择 **Pull Requests**选项卡。
11. 打开标题类似 `[WIP]: Code lacks documentation`的新 PR。若列表中没有新 PR，请稍等片刻并刷新。
12. 几分钟后，应看到 Copilot创建了待办事项列表。

> [!NOTE]
> Copilot的待办事项可能需要几分钟才会在 PR中出现。此时它正在创建环境、运行前述工作流、分析项目并确定解决方案。

13. 审查列表及将完成的任务。
14. 向下滚动拉取请求时间线，应看到 Copilot已开始处理议题的更新。
15. 选择 **View session**。

   ![Copilot会话视图](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 如未看到最新状态，可能需要刷新窗口。

16. 可以滚动实时会话，了解 Copilot如何探索代码、理解状态、暂停思考并创建代码。

该过程可能需要几分钟。Copilot cloud agent的主要目标之一是异步执行任务，让你专注于其他工作。下面利用这一特性，同时分配另一个任务给 cloud agent，并编写代码为应用添加功能。

## 在游戏详情页添加相关游戏部分

再将相关游戏部分分配给 Copilot cloud agent，以便并行处理。

1. 返回 github.com上的存储库。
2. 选择 **Issues**选项卡。
3. 选择 **New issue**。
4. 选择 **Blank issue**。
5. 标题设为 `Show related games on the game details page`。
6. 说明设为：

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. 选择 **Create**。
8. 在右侧选择 **Assign to Copilot**并分配。

短时间后，议题首条评论会出现一组 👀，表示 Copilot正在工作。

![Copilot使用眼睛 emoji表示正在工作](../../../_images/ex4-issue-eyes-emoji.png)

Copilot现在已开始处理第二个请求。与软件工程师工作方式相似，你无需主动监控，等它完成后再审查即可。下面转向创建和使用自定义智能体。

## 总结与后续步骤

本课探索了 [GitHub Copilot cloud agent][copilot-agents]。通过 cloud agent可异步分配议题，处理技术债务、创建新功能或迁移框架。

你探索了：

- 自定义生成代码的环境。
- 确信操作安全执行。
- 明确限定议题范围的重要性。
- 将议题分配给 Copilot。

cloud agent在后台工作时，可以转向创建并使用自定义智能体。[cloud agent也可使用 MCP服务器][cloud-agent-mcp]，并能读取先前练习中的自定义指令。

## 资源

- [关于 Copilot cloud agent][copilot-agents]
- [将 GitHub议题分配给 Copilot][assign-issue]
- [Copilot cloud agent设置工作流最佳实践][cloud-agent-best-practices]

| [下一课：自定义智能体 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
