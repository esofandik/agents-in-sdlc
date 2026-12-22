---
title: "练习 0：先决条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

开始 Copilot cloud agent 练习前，需要准备好环境。你将创建自己的 Tailspin Toys 存储库副本，并启动一个可用于编辑指令文件、审查 cloud agent 工作成果的 [codespace][codespaces]。

## 设置实验存储库

要为将创建的代码建立存储库副本，请从[模板][template-repository]创建实例。新实例包含实验所需的全部文件，你将在练习中使用它。

1. 在新浏览器窗口中，导航到 [Tailspin Toys 模板][tailspin-template]。
2. 在实验存储库页面选择 **Use this template** 按钮，再选择 **Create a new repository**，创建自己的存储库副本。

   ![Use this template 按钮](../../../_images/ex0-use-template.png)

3. 如果你正在参加由 GitHub 或 Microsoft 主持的活动，请遵循导师提供的说明。否则，请在可使用 GitHub Copilot 的组织中创建新存储库。

   ![输入存储库模板设置](../../../_images/ex0-repository-settings.png)

4. 记下所创建的存储库路径（**organization-or-user-name/repository-name**），后续练习会用到它。

## 创建 codespace

接下来使用 codespace 完成实验练习。

[GitHub Codespaces][codespaces]是一种云开发环境，可让你直接在浏览器中编写、运行和调试代码。它提供功能完整的集成开发环境，支持多种编程语言、扩展和工具。

1. 导航到新创建的存储库。
2. 选择绿色的 **Code** 按钮。

   ![选择 Code 按钮](../../../_images/ex0-code-button.png)

3. 选择 **Codespaces**选项卡，再选择 **+** 按钮创建新的 Codespace。

   ![创建新的 codespace](../../../_images/ex0-create-codespace.png)

codespace 的创建可能需要几分钟，但仍比手动安装全部服务快得多！趁此机会可以探索 GitHub Copilot 的其他功能，下一步会将注意力转向它们。

> [!CAUTION]
> 后续练习会返回此 codespace。目前请在浏览器标签页中保持它打开。

> [!NOTE]
> 本工作坊可在 codespace 或本地 [dev container][dev-containers]中运行。两者都能确保环境具备顺利完成实验所需的全部先决条件。如果希望在本地运行，请在 VS Code 中打开克隆的存储库，并在收到提示时选择 **Reopen in Container**。VS Code 会构建与 codespace 相同的 dev container。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## 总结

恭喜，你已创建实验存储库的副本！codespace 的创建过程也已开始，接下来与 Copilot cloud agent 协作时会使用它。

## 下一步

下面添加 cloud agent 要遵循的自定义指令。继续阅读 [练习 1 - 自定义指令][next-lesson]。

## 资源

- [GitHub Codespaces 概述][codespaces]
- [从模板创建存储库][template-repository]
- [开始使用 Codespaces][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-custom-instructions/
