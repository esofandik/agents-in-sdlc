---
title: "练习 1 - 自定义指令（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：智能体模式 →][next-lesson]

使用生成式 AI时，上下文至关重要。如果任务需要以特定方式完成，或者 Copilot需要了解背景信息，就应确保这些上下文可访问。向 Copilot共享特定上下文的方法有多种，其中关键方式是[指令文件][instruction-files]，它用于提供代码生成指导。

在本练习中，你将：

- 探索项目级上下文、编码准则和文档标准如何通过存储库自定义指令及路径范围指令文件传递给 Copilot。
- 使用当前指令生成第一个筛选数据切片（发布者辅助函数）。
- 向 `.github/copilot-instructions.md`添加新的存储库级标准。
- 再次运行相同提示词，观察生成代码采用新标准。
- 将指令更新和筛选切片提交到 `main`，供下一练习使用。

> [!CAUTION]
> 生成的代码可能偏离所设标准。Copilot具有非确定性。本练习的重点是观察更新指令后行为趋势的变化，而不是逐字符匹配输出。

## 指令文件

### 场景

作为优秀的开发团队，Tailspin Toys针对开发实践制定了一组准则和要求，其中包括：

- 数据层始终需要单元测试。
- UI应采用深色模式并具有现代感。
- 应通过 TSDoc文档注释向代码添加文档。
- 应在每个文件开头添加注释块，说明文件用途。

通过指令文件，可以确保 Copilot获得符合这些实践所需的信息。

### 自定义指令

自定义指令可向 Copilot提供上下文和偏好，使其更好地理解你的编码风格与要求。它可帮助你获得更相关的建议和代码片段。可以指定首选编码约定、库以及希望包含的注释类型。指令既可用于整个存储库，也可针对特定文件类型提供任务级上下文。

指令文件分为两类：

- `.github/copilot-instructions.md`：每次针对存储库的请求都会发送给 Copilot的单个指令文件。它应包含项目级信息，例如技术栈、正在构建的内容概述、最佳实践和全局指导。
- `.github/instructions/*.instructions.md`：可为特定任务或文件类型创建，用于为特定语言（如 TypeScript或 Astro）或任务提供准则。

> [!NOTE]
> 在 IDE中工作时，指令文件仅用于 Copilot Chat中的代码生成，不用于代码补全或下一编辑建议。
>
> Copilot Chat、Copilot CLI和 Copilot cloud agent在生成代码时都会使用存储库级指令和带 `applyTo`frontmatter的 `*.instructions.md`文件。
>
> Copilot还[支持使用其他标准的指令文件][custom-instructions-support]，包括 AGENTS.md和 CLAUDE.md。

### 管理指令文件的最佳实践

本工作坊不会深入讨论创建指令文件的完整流程，但示例项目展示了代表性方法。总体而言：

- 让 `copilot-instructions.md`专注于项目级指导，例如构建内容、项目结构和全局编码标准。
- 使用 `*.instructions.md`为文件类型（单元测试、Astro组件、数据层）或任务提供具体指令。
- 使用自然语言保持指导清晰，并提供代码应当和不应当是什么样子的示例。

创建指令文件没有唯一方式，使用 AI也没有唯一方式。通过实验，你会找到最适合项目的方法。

> [!TIP]
> 每个使用 GitHub Copilot的项目都应维护完善的指令文件集合。探索此项目时，可以发现 [UI更新][ui-instructions]和 [Astro][astro-instructions]等任务类型的文件。
>
> Copilot也可帮助生成指令文件。各界面公开方式不同，例如 VS Code中的 **Configure Chat → Generate Agent Instructions**或 Copilot CLI中的 `/init`。
>
> 需要模板或起点？可探索 [awesome-copilot][awesome-copilot]，其中包含指令文件、自定义智能体和其他资源。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 探索此项目中的自定义指令文件

花一点时间阅读项目附带的指令文件：一个核心 `copilot-instructions.md`和一组面向各种任务的 `*.instructions.md`文件。在编辑器或 GitHub Web UI中打开它们。

1. 打开 `.github/copilot-instructions.md`。
2. 浏览该文件，注意项目简要说明，以及 **Agent notes**、**Code standards**、**Scripts**和 **Repository Structure**等部分。在 **Code standards**下注意嵌套的 **GitHub Actions Workflows**指导。
3. 打开 `.github/instructions`文件夹并浏览其中的文件。注意其中包含 Astro文件、Drizzle数据层、测试等方面的指令。
4. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo`字段，该相对于存储库根目录的 glob确定指令适用的文件。例如，匹配 `**/*.test.ts`的 TypeScript测试文件会应用这些指令。
5. 阅读项目创建单元测试的具体指令。
6. 最后打开 `.github/instructions/drizzle.instructions.md`并滚动到底部。注意其中指向其他指令文件（如 `unit-tests.instructions.md`）及现有项目文件的链接。（其中路径相对于指令文件，而不是存储库根目录。）

> [!NOTE]
> `copilot-instructions.md`中的 **Code formatting requirements**说明了项目编码标准，但尚未要求代码内文档。下一步将添加 TSDoc文档注释和文件注释头规则。

## 为更改创建分支

下面创建分支，遵循良好实践。

1. 返回上一练习使用的 codespace。
2. 按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）打开新终端。
3. 创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions
   ```

## 更新指令前使用 Copilot Chat

> [!TIP]
> **打开 Copilot Chat**
>
> 开始下面练习前，请返回 codespace，打开 Copilot Chat面板并选择 **New Chat**启动干净对话。模式和模型选择因练习而异，后续步骤会说明。

要查看自定义指令的影响，请先在当前指令文件生效时发送提示词。稍后更新指令并再次发送相同提示词，以观察差异。

1. 关闭上一练习打开的编辑器标签页，让 Copilot只获取所需上下文。
2. 打开 `src/lib/publishers.ts`，让 Copilot知道辅助函数应放在哪里。
3. 在 Chat视图的智能体下拉菜单中选择 **Agent**，让 Copilot应用文件更改。

   ![Chat视图中的智能体选择器截图](../../../_images/shared-chat-mode-selector.png)

4. 发送以下提示词：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot探索项目并应用代码更新，通常会涉及辅助函数及其测试。
6. 注意提议的辅助函数是接受 `db`客户端作为第一个参数并返回发布者类型数组的类型化函数，这是来自 `.github/instructions/drizzle.instructions.md`的约定。
7. 注意提议的代码**缺少** TSDoc文档注释和文件级注释头。

> [!CAUTION]
> Copilot具有非确定性，因此即使没有明确要求，它也可能添加文档注释。如果发生这种情况，仍应重点观察更新指令后的一致性改进。

## 添加新的存储库标准

如前所述，`.github/copilot-instructions.md`用于向 Copilot提供项目级信息。下面将项目编码标准文档化，以改进代码建议。

1. 再次打开 `.github/copilot-instructions.md`。
2. 找到约第 27 行附近的 **Code formatting requirements**。注意它记录了项目编码标准，但没有规定代码内文档，这正是生成的辅助函数没有文档注释的原因。
3. 在现有标准下方添加：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 与上一课一样，指令文件可在存储库级创建，也可为特定语言、文件类型或任务创建为 `*.instructions.md`。项目级标准应放在存储库级文件中。

## 再次运行提示词并观察变化

1. 返回 Copilot Chat并选择 **New Chat**清空对话。
2. 再次打开 `src/lib/publishers.ts`，让 Copilot聚焦正确文件。
3. 发送**相同提示词**：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 注意提议的文件现在以类似注释块开头：

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 注意提议的函数现在包含类似 TSDoc注释：

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

你已引导 Copilot遵循新的项目标准，并将它应用于下一练习将依赖的真实代码。

## 提交指令并推送分支

与其他存储库资产一样，指令文件也应采用标准源代码管理流程。下面提交并推送分支。

1. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）打开新终端窗口。
2. 运行以下命令确认指令更新和辅助函数更改已存在：

   ```bash
   git status
   ```

3. 暂存并提交指令更新以及 Copilot为辅助函数基础修改的全部文件：

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # 如果 git status显示其他支持性更新（例如测试），也添加这些文件。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. 推送分支：

   ```bash
   git push -u origin custom-instructions
   ```

## 创建并合并拉取请求

分支推送后，应创建拉取请求并将它关联到待办事项中的文档标准议题。可让 Copilot使用项目已连接的 GitHub工具完成查找、创建 PR和合并。

> [!NOTE]
> 这是 Copilot第一次替你操作 GitHub的练习。项目模板已在工作区连接 GitHub工具；首次使用时，VS Code可能提示登录 GitHub并授权。

1. 在 codespace中打开 Copilot Chat。
2. 按 <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd>（Windows/Linux）打开 Copilot Chat，并确保智能体选择器中选择了 **Agent**。
3. 要求 Copilot查找更新指令文件相关议题，并根据当前分支创建 PR：

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot开始查找议题并创建 PR。
5. 收到提示时，审查命令并在适当情况下选择 **Allow**。
6. PR创建后，要求 Copilot合并 PR并将本地分支切回 main：

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. 收到提示时，审查并允许 Copilot执行 GitHub操作及 shell命令。

你已在 GitHub Copilot的帮助下创建并合并了拉取请求！

## 总结与后续步骤

你探索了 Copilot如何从项目指令文件获取上下文，并使用 VS Code中的 Copilot Chat：

- 发送代码生成提示词，并观察现有指令下的输出。
- 向 `.github/copilot-instructions.md`添加新的存储库级标准。
- 再次运行相同提示词，并观察代码采用新标准。
- 将指令更新和辅助函数基础提交到 `main`，供下一练习使用。

接下来，在[智能体模式][next-lesson]中应用这些指令，让 Copilot跨代码库添加新功能。

## 资源

- [GitHub Copilot自定义指令文件][instruction-files]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [编写更好自定义指令的 5 个技巧][copilot-instructions-five-tips]
- [GitHub Copilot个人自定义指令][personal-instructions]
- [Awesome Copilot：指令文件及其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
