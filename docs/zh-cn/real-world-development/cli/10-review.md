---
title: "课程 10 - 总结和后续步骤"
description: "回顾 Copilot CLI 工作流、两个拉取请求、可复用自定义项和更多资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你使用 GitHub Copilot CLI 完成了 Tailspin Toys 的连续工作流。你：

- 准备了 Codespace、安装了 Copilot CLI、探索了项目并找到了预置的筛选议题；
- 添加了星级评分，在转发的浏览器中检查结果，并手动合并了第一个拉取请求 (PR)；
- 从筛选议题开始，在 Plan 模式中确定方案，在 Autopilot 模式中构建功能，然后在 Interactive 模式中审查结果；
- 使用自定义说明引导智能体，随后自定义现有的 `quality-checks` 技能，并使用它运行单元测试、lint 和类型检查；
- 添加了 Playwright Model Context Protocol (MCP) 服务器，并使用它在真实浏览器中体验筛选功能；
- 创建并选择质量保证 (QA) 自定义智能体，检查需求、测试覆盖率、技能结果和浏览器证据；
- 审查了完整的筛选更改，并授权 Agent Merge 合并筛选功能 PR；
- 探索了用于上下文、模型、共享和可选云端委派的斜杠命令。

## 你交付的内容

本研讨会包含两个 PR 里程碑，每个里程碑都从已更新的 `main` 分支创建独立分支：

1. **星级评分**：在游戏卡片上显示现有的 `starRating`，并明确显示尚未评分的状态。
2. **筛选功能和质量工作流**：实现筛选功能、更新说明并将其应用到功能中、自定义 `quality-checks` 报告、创建 QA 配置，并加入相关测试。

从规划筛选功能到创建 PR，你一直使用同一对话和分支。为了简化研讨会流程，这些工作都包含在一个 PR 中。

## 不同类型的验证

你通过多种方式检查代码：自动化测试、亲自在浏览器中检查，以及使用 MCP 让 Copilot 在浏览器中体验功能。`quality-checks` 技能运行了单元测试、lint 和类型检查，并按新格式报告结果。QA 智能体在 PR 创建之前汇总这些结果，并审查需求和测试覆盖率。

新增测试应解决真实的覆盖缺口；QA 运行后无需添加新测试也可能是正确结果。授权合并前，请审查代码和证据；更改代码后，应重新生成受影响的验证证据。

## 最佳实践

提供给 Copilot 的上下文和工具会影响它的工作。在本研讨会中，你更新了说明、自定义了技能、创建了 QA 配置并设置了 MCP 服务器。可以在不同对话中复用这些自定义项，并根据团队需求调整。说明用于设定标准，技能用于描述可重复任务，自定义智能体定义专用角色，MCP 服务器则连接外部工具。请检查实际更改和工具结果，而不只是智能体的总结。

根据任务选择合适的**模式和模型**。使用 **Plan** 在构建前确定方案，使用 **Interactive** 对专注范围内的更改保持参与，使用 **Autopilot** 处理范围明确的任务。日常编辑可以选择响应更快的模型，复杂任务则可以选择能力更强的模型。

上下文仍然和基础设施同样重要。清晰说明要构建*什么*、*为什么*构建以及*如何*实现，会显著影响输出。

## 更多可探索内容

你已经完成核心工作流。还可以了解以下 CLI 功能：

- `/review`：请代码审查智能体分析更改；
- `/rubber-duck`：通过讨论问题获得其他视角；
- `/fleet`：并行协调独立子任务；
- `/worktree`：隔离单独任务；
- `/delegate`：将任务发送给 Copilot 云智能体。

## 后续步骤

持续使用工具是提升技能的最佳方式！可以用它编写生产代码、兴趣项目代码，或实现你多年来一直想做却未着手的小应用。与团队分享经验，也向其他人学习。和往常一样，记得探索文档。

如果想继续通过终端扩展 Tailspin Toys，可以学习可选的 [Foundry Backer Concierge 系列][foundry]。要比较其他工作环境，可以探索 [VS Code 研讨会][vscode]、[GitHub Copilot app 研讨会][app]或 [Copilot 云智能体研讨会][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [使用 Copilot CLI 管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
