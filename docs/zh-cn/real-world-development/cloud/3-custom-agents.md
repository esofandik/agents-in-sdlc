---
title: "练习 3 - 自定义智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义智能体？

[自定义智能体][custom-agents-concept]允许你创建专门针对开发工作流中特定任务或领域的 AI助手。通过在存储库的 `.github/agents`文件夹中定义 Markdown文件，可以为 Copilot提供明确指令、最佳实践、编码模式和领域知识，引导它更有效地执行特定类型的工作。团队可将专业经验编入可复用智能体，例如强制遵守 [WCAG][wcag]合规性的无障碍智能体、遵循安全编码实践的安全智能体或维护一致测试模式的测试智能体。

自定义智能体由项目 `.github/agents`文件夹中的 Markdown文件或全局 `~/.copilot/agents`中的文件定义。每个文件至少包含 `name`和 `description`的 YAMLfrontmatter，后接定义智能体行为、专长和指令的 Markdown提示。

### 自定义智能体与智能体技能的区别

[自定义智能体][custom-agents-concept]和[智能体技能][agent-skills-concept]存在一定重叠：两者主要由 Markdown文件定义，并告知 AI如何执行操作。最清晰的区分是：**自定义智能体是执行者，技能是工具**。

自定义智能体拥有独立上下文窗口，可编排技能乃至其他智能体以完成工作。本实验中的无障碍自定义智能体会依据无障碍准则审查并更新站点，过程中可能调用拉取请求工作流技能或运行和管理测试的技能。

> [!NOTE]
> 编写自定义智能体没有唯一正确方式。与所有 AI工作一样，应在实际环境和场景中测试并迭代。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

你将探索：

- 自定义智能体的定义方式。
- 将任务分配给自定义智能体。

## 场景

Tailspin Toys致力于确保众筹平台对所有用户无障碍，不论视力能力或偏好如何。近期反馈指出，一些用户发现当前深色主题的文字与背景对比度不足，难以阅读。为解决此问题，设计团队要求实现可开关的高对比度模式。

由于无障碍性至关重要，应尽快实现该功能。下面使用自定义智能体生成实现。

## 审查无障碍自定义智能体

实验已为无障碍场景创建了自定义智能体。审查其内容以了解它如何引导 Copilot。

返回 codespace并审查无障碍自定义智能体文件：

1. 打开 `.github/agents/accessibility.md`。
2. 注意包含 `name`和 `description`字段的 YAMLfrontmatter。

> [!CAUTION]
> 自定义智能体要求 frontmatter包含 `name`和 `description`。

3. 浏览后续部分：
   - 为无障碍网站生成代码时的核心职责。
   - 无障碍最佳实践。
   - HTML、CSS和 JavaScript代码示例。
   - 常见陷阱和错误列表。

## 创建并分配议题

Mission Control是管理环境中所有智能体任务的中心位置。可将任务分配给 Copilot cloud agent、监控任务，甚至重定向并提供更多指导。下面分配创建高对比度模式的任务。

1. 导航到存储库。
2. 选择 **Issues**选项卡。
3. 选择 **New issue**打开新议题对话框。
4. 选择 **Blank issue**创建议题。
5. 标题设为 `Add high contrast mode to website`。
6. 说明设为：

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

7. 选择 **Create**创建议题。
8. 在右侧选择 **Assign to Copilot**打开分配对话框。
9. 在自定义智能体列表中选择 **Accessibility agent**。

   ![Cloud agent分配界面，突出显示自定义智能体和 Accessibility](../../../_images/ex5-select-custom-agent.png)

10. 选择 **Assign**。
11. Copilot随即在后台处理任务！

## 总结与后续步骤

本课探索了 GitHub Copilot中的[自定义智能体][custom-agents]：为特定任务和领域量身定制的专业 AI助手。通过自定义智能体，可将团队专长和标准编入可复用智能体，引导 Copilot执行特定类型的工作。

你探索了：

- 自定义智能体的定义方式。
- 将任务分配给自定义智能体。

Copilot正在实现高对比度模式，现在可以转向[从 Mission Control监控和引导智能体会话][next-lesson]。

## 资源

- [关于自定义智能体][custom-agents]
- [为组织准备自定义智能体][org-custom-agents]
- [为企业准备自定义智能体][enterprise-custom-agents]

---

| [← 上一课：GitHub Copilot cloud agent][previous-lesson] | [下一课：监控和管理智能体 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
