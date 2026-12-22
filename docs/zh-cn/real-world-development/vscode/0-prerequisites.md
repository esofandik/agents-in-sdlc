---
title: "练习 0：先决条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

开始 VS Code练习前，需要准备环境。你将创建自己的 Tailspin Toys存储库副本，启动用于工作的 [codespace][codespaces]，并确认编辑器中的 GitHub Copilot Chat已启动。

## 设置实验存储库

要为将创建的代码建立存储库副本，请从[模板][template-repository]创建实例。新实例包含实验所需的全部文件，你将在练习中使用它。

1. 在新浏览器窗口中导航到 [Tailspin Toys模板][tailspin-template]。
2. 在实验存储库页面选择 **Use this template**，再选择 **Create a new repository**，创建自己的存储库副本。

   ![Use this template按钮](../../../_images/ex0-use-template.png)

3. 如果正在参加由 GitHub或 Microsoft主办的活动，请遵循导师提供的说明。否则，请在可使用 GitHub Copilot的组织中创建存储库。

   ![输入存储库模板设置](../../../_images/ex0-repository-settings.png)

4. 记下所创建的存储库路径（**organization-or-user-name/repository-name**），后续实验会用到它。

> [!NOTE]
> **待办事项已准备就绪**
>
> 从模板创建存储库时，会自动创建一份 GitHub议题待办事项。整个工作坊都会使用这些议题，无需自行创建。

## 创建 codespace

接下来使用 codespace完成实验练习。

[GitHub Codespaces][codespaces]是一种云开发环境，可让你直接在浏览器中编写、运行和调试代码。它提供功能完整的集成开发环境，支持多种编程语言、扩展和工具。

1. 导航到新创建的存储库。
2. 选择绿色的 **Code**按钮。

   ![选择 Code按钮](../../../_images/ex0-code-button.png)

3. 选择 **Codespaces**选项卡，再选择 **+**按钮创建新的 Codespace。

   ![创建新的 codespace](../../../_images/ex0-create-codespace.png)

codespace的创建可能需要几分钟，但仍比手动安装全部服务快得多！趁此机会可以探索 GitHub Copilot的其他功能。

> [!CAUTION]
> 后续练习会返回此 codespace。目前请在浏览器标签页中保持它打开。

> [!NOTE]
> 本工作坊可在 codespace或本地 [dev container][dev-containers]中运行。两者都能确保环境具备顺利完成实验所需的全部先决条件。如果希望在本地运行，请在 VS Code中打开克隆的存储库，并在收到提示时选择 **Reopen in Container**。VS Code会构建与 codespace相同的 dev container。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## 使用 GitHub Copilot Chat 和智能体模式

要访问 GitHub Copilot Chat智能体模式，需要在 IDE中安装 GitHub Copilot Chat扩展。使用 GitHub Codespace时通常已安装。

> [!TIP]
> 如果尚未安装 GitHub Copilot Chat扩展，可从 [Visual Studio Code Marketplace][copilot-chat-extension]安装。也可打开 Extensions视图，搜索 **GitHub Copilot Chat**，再选择 **Install**。

安装扩展后，可能需要使用 GitHub账户进行身份验证。

1. 返回 codespace。
2. 如果编辑器右侧未看到 Copilot Chat，请选择 codespace顶部的 **Copilot Chat**图标。
3. 在 Copilot Chat窗口输入 “Hello world”等消息并按 Enter。此操作会激活 Copilot Chat。
4. 如果尚未认证，系统会提示登录 GitHub账户。按照说明完成身份验证。

   ![Copilot Chat身份验证提示示例](../../../_images/ex1-copilot-authentication.png)

5. 身份验证后，应看到 Copilot Chat窗口。

## 总结

恭喜，你已创建实验存储库副本，并开始创建用于编写代码的 codespace！

## 下一步

下面让 Copilot开始工作。继续阅读 [练习 1 - 自定义指令][next-lesson]，向 Copilot传授项目约定。

## 资源

- [GitHub Codespaces 概述][codespaces]
- [从模板创建存储库][template-repository]
- [开始使用 Codespaces][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
