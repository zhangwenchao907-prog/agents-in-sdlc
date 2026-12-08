---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前两节练习中，你让 Copilot 云智能体处理了三项独立任务，用于改善用户体验和添加功能。云智能体虽然可以异步、自主地工作，但监控这些任务仍然很重要。

你可以使用多种工具管理分配给云智能体的任务，包括 GitHub.com 上的[智能体页面][agents-page]。在这个控制中心，你可以查看所有具有未关闭拉取请求 (PR) 的智能体任务，了解它们执行的操作，甚至引导进行中的会话。

本课将学习如何：

- 查看智能体页面并监控云智能体任务；
- 引导正在进行的会话，请求添加其他功能。

## 场景

将任务分配给智能体以实现高对比度模式后，团队意识到正好可以同时添加浅色模式。既然已经开始更新网站样式并添加切换功能，将其纳入同一任务也很合理。现在需要引导智能体，确保它同时添加浅色模式和高对比度模式。

## 查看 Copilot 云智能体任务

查看当前分配给 Copilot 云智能体的所有任务的状态。

1. 打开 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 查看主面板和左侧面板中的任务列表。列表中应该包含你分配给 Copilot 的任务，例如：
   - 更新代码文档；
   - 为修改游戏生成 API；
   - 为网站添加高对比度模式。
3. 选择一项正在运行的任务，查看 Copilot 已执行的工作。这些操作可能包括：
   - 从存储库检出代码；
   - 为 Copilot 创建工作环境；
   - 设置 MCP 服务器；
   - 执行完成所分配任务所需的各项步骤。

> [!NOTE]
> 显示的具体步骤会根据 Copilot 的工作状态和采用的方案而变化。

4. 留意右侧出现的拉取请求 (PR) 面板。你可以在这里查看 PR 和已更改的文件，以便进一步监控。

## 引导云智能体

查看正在运行的任务后，现在请 Copilot 在实现高对比度模式的同时，也添加浅色模式切换功能。

1. 选择负责添加高对比度模式的会话。确切标题会因 Copilot 使用的名称和当前工作状态而异。

   ![Mission control 中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到它完成环境设置并开始工作。你会看到类似以下内容的消息。
3. 在 **Steer active session while Copilot is working** 对话框中，添加以下提示：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![智能体页面中云智能体任务的截图，突出显示 Steer active session while copilot is working 对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 留意 Copilot 如何确认提示并将其纳入工作流程。

## 让 Copilot 完成工作

与之前一样，Copilot 会继续处理更新后的任务！发送消息时，它可能正在执行某个步骤；完成该步骤后，它会将新请求纳入工作流程。

这可能需要几分钟。等待期间，可以暂停一下，回顾至今学到和探索的内容。

## 总结和后续步骤

本课介绍了 Copilot 智能体页面，这是监控和引导 GitHub Copilot 云智能体任务的中心位置。使用此控制中心，你可以跟踪所有正在进行和已完成的任务、审查工作内容，甚至重定向进行中的任务以调整范围或提供更多指导。

本课介绍了以下概念：

- 使用 Mission control 和智能体页面监控云智能体任务；
- 重定向正在进行的会话，请求添加其他功能。

Copilot 正在完成无障碍功能，接下来可以[迭代改进 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代改进 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
