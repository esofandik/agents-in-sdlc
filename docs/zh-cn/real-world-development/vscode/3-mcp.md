---
title: "练习 3 - 使用 Playwright MCP服务器测试功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：智能体模式][previous-lesson] · [下一课：自定义智能体 →][next-lesson]

你刚使用智能体模式构建了筛选功能。打开拉取请求前，应确认它在浏览器中确实有效。与其自己逐项操作，不如连接 **Playwright MCP服务器**，让 Copilot操控真实浏览器测试功能，然后发布分支并打开 PR。

在本练习中，你将：

- 了解模型上下文协议 (MCP)及 MCP服务器如何为 Copilot扩展工具。
- 将 Playwright MCP服务器添加到工作区。
- 要求 Copilot使用它在浏览器中手动测试筛选功能。
- 发布分支并为筛选工作打开拉取请求。

## 什么是模型上下文协议 (MCP)？

智能体模式能够接触编辑器外部工具后会更强大。模型上下文协议 (MCP)正是 Copilot使用的方式——它是智能体与外部工具和服务通信的标准方法。

![显示智能体模式内部工作方式及其如何与上下文、LLM和工具（包括 MCP服务器及 VS Code扩展提供的工具）交互的图](../../../_images/ex1-mcp-diagram.png)

[模型上下文协议 (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/)为 AI智能体提供了与外部工具和服务通信的方式。通过 MCP，AI智能体可实时通信、访问最新信息，并代表你执行操作。

这些工具和资源通过 MCP服务器访问。MCP服务器负责管理 AI智能体与外部工具（如现有 API或本地工具）之间的通信。每个 MCP服务器代表一组不同的工具和资源。

常见 MCP服务器包括：

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**：提供用于管理 GitHub存储库的 API，可创建、更新存储库及管理议题和拉取请求。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**：使用 Playwright提供浏览器自动化能力，可导航网页、填写表单和选择按钮。

GitHub托管了 [MCP registry](https://github.com/mcp)，以提高生态系统的可发现性并促进贡献。

> [!CAUTION]
> MCP服务器应像项目中的任何依赖项一样对待。使用前仔细审查源代码、验证发布者并考虑安全影响。只使用可信服务器，并谨慎授予敏感资源或操作的访问权限。

## 审查 MCP配置

`.vscode/mcp.json`配置此 VS Code工作区可用的 MCP服务器。

1. 在 codespace中打开 `.vscode/mcp.json`。
2. 应看到已配置的 `github`服务器：

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

此 `github`条目由项目模板提供，这也是 Copilot能够读取上一练习待办事项的原因。[远程 GitHub MCP服务器][remote-github-mcp-server]无需本地安装，VS Code通过 HTTP连接；首次使用工具时需通过 GitHub身份验证。

## 添加 Playwright MCP服务器

现在添加第二个服务器。[Playwright MCP服务器][playwright-mcp-server]为 Copilot提供可控制的浏览器，正是测试功能所需。

1. 在 `.vscode/mcp.json`中，将 `playwright`条目添加到 `github`旁边：

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       },
       "playwright": {
         "command": "npx",
         "args": ["@playwright/mcp@latest", "--headless"]
       }
     }
   }
   ```

2. 保存文件。

与远程 `github`服务器不同，`playwright`是**本地**服务器：VS Code通过运行 `npx @playwright/mcp@latest`在机器上启动它。`--headless`要求 Playwright在没有可见窗口的情况下运行，因为 codespace没有桌面。

> [!NOTE]
> Tailspin Toys项目已使用 Playwright进行端到端测试，因此所需浏览器通常已安装。如果 Copilot报告缺少浏览器，请让它运行 `npx playwright install chromium`再重试。

## 启动并信任服务器

VS Code按需启动 MCP服务器：首次需要服务器工具时，VS Code会启动并询问是否信任。

1. 在 `.vscode/mcp.json`中，`playwright`条目上方会出现 **Start**操作。选择它启动服务器并确认配置正确。
2. 若 VS Code询问是否信任服务器，请审查配置并选择信任。

手动启动为可选操作；跳过后，Copilot下一步首次使用工具时会启动服务器并提示信任。

## 测试筛选功能

[Playwright MCP服务器][playwright-mcp-server]为 Copilot提供真实浏览器。智能体可打开页面、导航、应用筛选并读取结果，不必由你逐项操作。它是无需离开对话即可确认功能符合预期的最快方式。

Playwright MCP服务器依据页面的[无障碍树][playwright-mcp-server]工作，而非截图。这意味着智能体会像辅助技术一样处理结构化、有标签的元素（按钮、链接、列表项）。快速功能检查也可兼作轻量无障碍检查。

服务器已连接且应用正在运行后，要求 Copilot执行筛选功能：

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot将通过 Playwright MCP服务器启动浏览器、逐步操作并报告结果。请将摘要与议题验收标准对照；若发现异常，可提出后续问题或要求修复代码，再创建拉取请求。

> [!NOTE]
> 测试要求应用运行在 `http://localhost:4321`。如果已停止开发服务器，请先重新启动再发送提示词。首次使用 Playwright MCP服务器时可能需要下载浏览器；如报告缺少浏览器，可运行 `npx playwright install chromium`。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## 发布分支并创建拉取请求

功能已确认可用，现在可以打开拉取请求 (PR)供团队审查。第一步是发布 `filtering-vscode`分支。

1. 在 codespace中打开 **Source Control**面板并审查 Copilot所做更改。
2. 选择 **+**图标暂存更改。
3. 使用 **Sparkle**按钮生成提交消息。

   ![Source Control面板中更改内容的截图](../../../_images/ex3-source-control-changes.png)

4. 选择 **Publish**将分支推送到存储库。

## 创建拉取请求

可通过 github.com或 GitHub命令行界面 (CLI)创建拉取请求。既然已在使用 GitHub Copilot，就让它创建 PR：它可以查找相关议题并建立关联。

1. 打开 Copilot Chat面板并选择 **New Chat**。
2. 确信智能体下拉菜单选择了 **Agent**，以便 Copilot使用 GitHub工具。
3. 要求 Copilot创建 PR：

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 根据需要选择 **Continue**，允许 Copilot获取信息并执行操作。首次使用 GitHub工具时可能提示进行身份验证。
5. 注意 Copilot搜索议题、找到正确议题并创建 PR。
6. 选择 Copilot生成的链接审查拉取请求，此时**不要合并**。

## 总结与后续步骤

恭喜！本练习中，你：

- 了解了模型上下文协议 (MCP)及 MCP服务器如何为 Copilot扩展工具。
- 将 Playwright MCP服务器添加到工作区。
- 使用它在浏览器中手动测试筛选功能。
- 发布分支并打开筛选工作的拉取请求。

你使用 MCP服务器**测试**了功能，但 MCP只是扩展 Copilot的一种方式。接下来，[创建自定义智能体][next-lesson]以简化无障碍审查等专注任务。

## 资源

- [MCP 是什么，为什么每个人都在谈论它？][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Code中的 MCP服务器][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
