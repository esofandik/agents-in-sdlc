---
title: "第 10 课 - 总结与后续步骤"
description: "回顾 Copilot CLI 工作流、两个拉取请求、可复用自定义项及更多资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你在一套连续的 Tailspin Toys 工作流中使用了 GitHub Copilot CLI。你：

- 准备了 Codespace、安装 Copilot CLI、探索了项目并找到了已设定的筛选议题。
- 添加星级评分，在转发的浏览器中审查结果，并手动合并了第一个拉取请求 (PR)。
- 从筛选议题开始，在 Plan 模式中确定方案，在 Autopilot 模式中构建，并在 Interactive 模式中审查。
- 使用自定义指令引导智能体，自定义现有的 `quality-checks` 技能，并用它运行单元测试、lint 和类型检查。
- 添加 Playwright 模型上下文协议 (MCP)服务器，并用它在真实浏览器中探索筛选功能。
- 创建并选择质量保证 (QA)自定义智能体，以评估需求、覆盖情况、技能脚本结果和浏览器证据。
- 审查完整筛选更改，并为筛选 PR授权 Agent Merge。
- 探索了用于上下文、模型、共享及可选云委派的斜杠命令。

## 交付的内容

研讨会包含两个 PR里程碑，每个里程碑都位于更新后的 `main` 上的独立分支：

1. **星级评分**：在游戏卡片上显示现有的 `starRating`及明确的未评分状态。
2. **筛选与质量工作流**：实现筛选功能、更新指令并应用于功能、自定义 `quality-checks`报告、创建 QA配置并包含相关测试。

从规划筛选功能到打开其 PR，你始终使用同一个对话和分支。为简化研讨会，这些工作合并到一个 PR中。

## 不同类型的验证

你通过多种方式检查代码：自动化测试、自己的浏览器检查，以及 Copilot通过 MCP进行的浏览器探索。`quality-checks`技能运行单元测试、lint和类型检查，并采用新格式报告结果。QA将这些结果与需求审查和测试覆盖情况一起汇总，再打开 PR。

新增测试应填补真正的缺口；无需新增测试的 QA运行也可能正确。合并前应审查代码和证据，并在改动后刷新受影响的证据。

## 最佳实践

提供给 Copilot 的上下文和工具会影响其工作。此研讨会中，你更新了指令、自定义了技能、创建了 QA配置，并配置了 MCP服务器。可在不同对话中复用这些自定义项，并根据团队需求调整。指令设定标准，技能描述可重复任务，自定义智能体定义专业角色，MCP服务器连接外部工具。审查实际更改和工具结果，而不只看智能体摘要。

让**模式和模型**匹配任务。使用 **Plan**在构建前思考方案，使用 **Interactive**在范围明确的更改上保持参与，使用 **Autopilot**处理范围清晰的任务。日常编辑选择更快的模型，复杂工作选择能力更强的模型。

基础设施之外，上下文仍然至关重要。清楚说明要构建*什么*、*为什么*以及*如何*构建，会显著改变输出。

## 更多探索内容

你已覆盖核心工作流。还有一些值得了解的 CLI功能：

- `/review`要求代码审查智能体分析更改。
- `/rubber-duck`用于讨论问题并获得另一种视角。
- `/fleet`编排独立子任务并行运行。
- `/worktree`隔离独立任务。
- `/delegate`将任务发送给 Copilot cloud agent。

## 后续步骤

熟练使用任何工具的最好方式，就是持续使用。可将它用于生产代码、业余项目，或那个构思多年却始终未动手的小应用。与团队分享经验，也向团队学习。并且一如既往地探索文档。

若想从终端扩展 Tailspin Toys，请继续阅读可选的 [Foundry Backer Concierge 系列][foundry]。若要比较其他环境，请探索 [VS Code 工作坊][vscode]、[GitHub Copilot app 工作坊][app]或 [Copilot cloud agent 工作坊][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
