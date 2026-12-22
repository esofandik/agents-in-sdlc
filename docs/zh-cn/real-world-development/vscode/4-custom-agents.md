---
title: "练习 4 - 自定义智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义智能体？

[自定义智能体][custom-agents-concept]允许你创建专门针对开发工作流中特定任务或领域的 AI助手。通过在存储库的 `.github/agents`文件夹中定义 Markdown文件，可以为 Copilot提供明确指令、最佳实践、编码模式和领域知识。团队可将专业经验编入可复用智能体，例如强制遵守 [WCAG][wcag]合规性的无障碍智能体、遵循安全编码实践的安全智能体或维护一致测试模式的测试智能体。

自定义智能体由项目 `.github/agents`文件夹中的 Markdown文件或全局 `~/.copilot/agents`中的文件定义。每个文件至少包含 `name`和 `description`的 YAMLfrontmatter，后接定义智能体行为、专长和指令的 Markdown提示。

### 自定义智能体与智能体技能的区别

自定义智能体和[智能体技能][agent-skills-concept]存在重叠，两者主要由 Markdown文件定义，并告知 AI如何执行操作。最清晰的区分是：**自定义智能体是执行者，技能是工具**。

自定义智能体拥有独立上下文窗口，可编排技能乃至其他智能体。本实验中的无障碍自定义智能体会依据无障碍准则审查并更新站点，并可能调用拉取请求工作流技能或运行和管理测试的技能。

> [!NOTE]
> 编写自定义智能体没有唯一正确方式。应通过测试和迭代寻找适合环境和场景的方法。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## 场景

Tailspin Toys致力于确保众筹平台对所有用户无障碍，不论视力能力或偏好如何。近期反馈指出，一些用户发现当前深色主题的文字与背景对比度不足，难以阅读。设计团队希望实现可开关的高对比度模式。

由于无障碍性至关重要，应尽快实现。下面使用自定义智能体生成功能。

在本练习中，你将：

- 审查现有无障碍自定义智能体。
- 在 Copilot Chat中使用无障碍智能体实现高对比度模式。

## 审查无障碍自定义智能体

实验已为无障碍场景创建了自定义智能体。审查其内容以了解它如何引导 Copilot。

返回 codespace，打开终端并从 `main`创建全新分支，以便筛选 PR（练习 3）保持独立：

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. 打开 `.github/agents/accessibility.md`。
2. 注意包含 `name`和 `description`字段的 YAMLfrontmatter。

> [!CAUTION]
> 自定义智能体要求 frontmatter包含 `name`和 `description`。

3. 浏览后续部分：
   - 为无障碍网站生成代码时的核心职责。
   - 无障碍最佳实践。
   - HTML、CSS和 JavaScript代码示例。
   - 常见陷阱和错误列表。

## 在 Copilot Chat中使用自定义智能体

VS Code会在 Copilot Chat视图底部的智能体下拉菜单中显示 `.github/agents`中定义的每个自定义智能体。可选择一个智能体，将 Chat会话限定在该智能体指令和工具范围内。

> [!TIP]
> **打开 Copilot Chat**
>
> 开始下面练习前，返回 codespace，打开 Copilot Chat面板并选择 **New Chat**启动干净对话。

1. 如果尚未选择 **Agent**，请在 Chat视图智能体下拉菜单中选择它。

   ![Chat视图中的智能体选择器截图](../../../_images/shared-chat-mode-selector.png)

2. 选择 Chat视图底部的智能体下拉菜单（默认显示活动智能体 **default**）。
3. 从可用智能体列表中选择 **Accessibility agent**。
4. 向无障碍智能体发送：

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

5. Copilot Chat开始工作：探索代码库、提议更改并编辑项目文件。每次编辑会在 Chat中以内联差异和文件路径显示。
6. 编辑落地时，**Files changed**指示器会更新，以展示智能体已修改的工作集。

> [!NOTE]
> 此过程可能需要几分钟。Copilot会实际修改存储库，可能会编辑 Astro组件、CSS及相关测试。

在下一练习中审查并引导正在进行的工作。

## 总结与后续步骤

本课探索了 GitHub Copilot中的[自定义智能体][custom-agents]：为特定任务和领域量身定制的专业 AI助手。通过自定义智能体，可将团队专长和标准编入可复用智能体。

你探索了：

- 自定义智能体的定义方式。
- 在 Copilot Chat智能体模式中使用自定义智能体。

接下来，[监控并引导智能体工作][next-lesson]，审查实时更改，并向相同会话添加浅色模式切换。

## 资源

- [关于自定义智能体][custom-agents]
- [在 IDE中创建自定义智能体][creating-custom-agents-ide]
- [VS Code中的自定义智能体][custom-agents-vscode]
- [自定义智能体配置][custom-agents-config]
- [awesome-copilot中的自定义智能体][awesome-copilot-agents]

---

| [← 上一课：使用 Playwright MCP服务器测试功能][previous-lesson] | [下一课：监控和管理智能体 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
