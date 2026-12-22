---
title: "练习 1 - 自定义指令（Cloud agent）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：Copilot cloud agent →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务需要以特定方式完成，或者 Copilot需要了解背景信息，就应确保这些上下文可被访问。[指令文件][instruction-files]是提供此类指导的方式，让 Copilot不仅理解要做*什么*，也理解要如何完成。

在本练习中，你将：

- 探索项目级上下文、编码准则和文档标准如何通过存储库自定义指令及路径范围指令文件传递给 Copilot。
- 向 `.github/copilot-instructions.md`添加一项新的存储库级标准。

> [!NOTE]
> 与 VS Code 和 CLI harness 不同，此处不会运行前后对比提示词；Copilot cloud agent 通过 GitHub议题异步工作，难以实时并排展示影响。稍后审查 cloud agent 生成的拉取请求时，会看到指令文件的影响。

## 指令文件

### 场景

作为优秀的开发团队，Tailspin Toys 针对开发实践制定了一组准则和要求，其中包括：

- 数据层始终需要单元测试。
- UI应采用深色模式并具有现代感。
- 应通过 TSDoc文档注释向代码添加文档。
- 应在每个文件开头添加注释块，说明文件用途。

通过指令文件，可以确保 Copilot获得符合这些实践所需的信息。

### 自定义指令

自定义指令可向 Copilot提供上下文和偏好，使其更好地理解你的编码风格与要求。它可帮助你获得更相关的建议和代码片段。你可以指定首选编码约定、库，以及希望包含的注释类型。指令既可用于整个存储库，也可针对特定文件类型提供任务级上下文。

指令文件分为两类：

- `.github/copilot-instructions.md`：每次针对存储库的请求都会发送给 Copilot的单个指令文件。它应包含项目级信息，例如技术栈、正在构建的内容概述、最佳实践和全局指导。
- `.github/instructions/*.instructions.md`：可为特定任务或文件类型创建，用于为特定语言（如 TypeScript或 Astro）或创建 UI组件、新单元测试等任务提供准则。

> [!NOTE]
> 在 IDE中工作时，指令文件仅用于 Copilot Chat中的代码生成，不用于代码补全或下一编辑建议。
>
> Copilot Chat、Copilot CLI和 Copilot cloud agent在生成代码时都会使用存储库级指令和带 `applyTo`front matter的 `*.instructions.md`文件。
>
> 此外，Copilot还[支持使用其他标准的指令文件][custom-instructions-support]，包括 AGENTS.md和 CLAUDE.md。

### 管理指令文件的最佳实践

本工作坊不会深入讨论创建指令文件的完整流程，但示例项目展示了代表性方法。总体而言：

- 保持 `copilot-instructions.md`专注于项目级指导，例如构建内容、项目结构和全局编码标准。
- 使用 `*.instructions.md`为文件类型（单元测试、Astro组件、数据层）或特定任务提供具体指令。
- 使用自然语言，保持指导清晰，并提供代码应当和不应当是什么样子的示例。

创建指令文件没有唯一方式，使用 AI也没有唯一方式。通过实验，你会找到最适合项目的方法。

> [!TIP]
> 每个使用 GitHub Copilot的项目都应维护完善的指令文件集合。探索此项目的指令时，可以发现大量任务类型的文件，包括 [UI更新][ui-instructions]和 [Astro][astro-instructions]。
>
> Copilot也可帮助生成指令文件。每个界面公开方式不同，例如在 VS Code中选择 **Configure Chat → Generate Agent Instructions**，或在 Copilot CLI中运行 `/init`；本课所处界面会在相关位置说明。
>
> 需要模板或起点？可探索 [awesome-copilot][awesome-copilot]，其中包含指令文件、自定义智能体和其他资源。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 探索此项目中的自定义指令文件

花一点时间阅读此存储库附带的指令文件：一个核心 `copilot-instructions.md`和一组面向各种任务的 `*.instructions.md`文件。在编辑器或 GitHub Web UI中打开它们。

1. 打开 `.github/copilot-instructions.md`。
2. 浏览该文件，注意项目简要说明，以及 **Agent notes**、**Code standards**、**Scripts**和 **Repository Structure**等部分。在 **Code standards**下注意嵌套的 **GitHub Actions Workflows**指导。这些内容适用于所有 Copilot交互。
3. 打开 `.github/instructions`文件夹并浏览其中的文件。注意其中包含 Astro文件、Drizzle数据层、测试等方面的指令。
4. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo`字段，该相对于存储库根目录的 glob确定指令适用的文件。例如，所有匹配 `**/*.test.ts`的 TypeScript测试文件都会应用这些指令。
5. 阅读项目创建单元测试的具体指令。
6. 最后打开 `.github/instructions/drizzle.instructions.md`并滚动到底部。注意其中指向其他指令文件（例如 `unit-tests.instructions.md`）及项目现有文件的链接。这样可以拆分大型指令集，并让 Copilot在生成代码时参考示例。（其中的路径相对于指令文件，而不是存储库根目录。）

> [!NOTE]
> `copilot-instructions.md`中的 **Code formatting requirements**说明了项目编码标准，但尚未要求代码内文档。下一步将添加 TSDoc文档注释和文件注释头规则。

## 添加新的存储库标准

下一步是唯一需要在此处编辑的操作：添加项目级规则，要求文档以 TSDoc文档注释和文件级注释头形式保留在代码中。稍后分配议题时，cloud agent会读取此规则。

编辑前请先创建分支（cloud agent会根据议题目标分支读取指令，但仍应整洁提交更改）：

1. 在 codespace终端中创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions-cloud
   ```

如前所述，`.github/copilot-instructions.md`用于向 Copilot提供项目级信息。下面确保将存储库编码标准文档化，以改进代码建议。

1. 再次打开 `.github/copilot-instructions.md`。
2. 找到约第 27 行附近的 **Code formatting requirements**。注意它记录了项目编码标准，但尚未规定代码内文档，这正是先前生成的辅助代码没有文档注释的原因。
3. 在现有标准下方添加以下 Markdown：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 与上一课一样，指令文件可在存储库级创建（`.github/copilot-instructions.md`），也可创建为面向特定语言、文件类型或任务的 `*.instructions.md`。项目级标准（如文档注释规则）应放在存储库级文件中。

## 提交、推送并合并指令更新

cloud agent会读取议题目标分支中的指令文件。下一练习向 Copilot分配议题时，Copilot会从 `main`创建分支，因此指令更改必须进入 `main`才能生效。

1. 暂存并提交：

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. 推送分支：

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. 在 github.com 上创建从 `custom-instructions-cloud`到 `main`的拉取请求并合并。cloud agent随后会在处理下一练习分配的议题时读取这些指令。

> [!TIP]
> 若希望在本工作坊直接在 `main`上操作，也可跳过分支并直接提交到 `main`。此处保留分支步骤，是为了让工作坊接近真实项目的处理方式。

## 总结与后续步骤

你探索了 Copilot如何从此项目的指令文件获取上下文，并向 `.github/copilot-instructions.md`添加了新的存储库级标准。后续此 harness生成的拉取请求会体现这一标准。

接下来，你将[把第一个议题分配给 Copilot cloud agent][next-lesson]。

## 资源

- [GitHub Copilot自定义指令文件][instruction-files]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [编写更好的自定义指令的 5 个技巧][copilot-instructions-five-tips]
- [Awesome Copilot：指令文件及其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
