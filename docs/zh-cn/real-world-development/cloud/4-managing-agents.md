---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前两节练习中，你让 Copilot 云智能体处理了三项任务，旨在改进用户体验并添加功能。云智能体虽然能够异步自主工作，但监控这些任务仍然很重要。

你可以使用多种工具管理分配给云智能体的任务，包括 GitHub.com 上的[智能体页面][agents-page]。在这个 Mission Control 中，可以查看所有带有未关闭拉取请求（PR）的智能体任务。你可以探索已执行的操作，也可以指导正在进行的会话。

本课将：

- 浏览智能体页面，监控云智能体任务；
- 引导正在进行的会话，请求添加其他功能。

## 场景

将任务分配给智能体实现高对比度模式后，团队意识到也应该添加浅色模式。网站正在更新样式并增加主题切换功能，因此这是顺理成章的扩展。你将引导智能体，确保它同时添加浅色模式和高对比度模式。

## 查看 Copilot 云智能体任务

查看当前分配给 Copilot 云智能体的所有任务的状态。

1. 打开 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 留意主面板和左侧面板中的任务列表。你应该能看到分配给 Copilot 的任务，包括：
    - 更新代码文档；
    - 生成用于修改游戏的 API；
    - 为网站添加高对比度模式。
3. 选择一项正在运行的任务，查看 Copilot 已执行的工作。这些操作可能包括：
    - 检出存储库代码；
    - 为 Copilot 创建环境；
    - 设置 MCP 服务器；
    - 执行完成分配任务所需的各种步骤。

> [!NOTE]
> 列出的具体步骤会根据 Copilot 的工作状态和采用的方法而有所不同。

4. 留意右侧出现的拉取请求（PR）面板。它可以让你查看 PR 和更改的文件，以便进一步监控。

## 引导云智能体

你已查看正在进行的任务，现在让 Copilot 在实现高对比度模式时也添加浅色模式切换开关。

1. 选择与添加高对比度模式有关的会话。确切标题会根据 Copilot 使用的名称和当前工作状态而有所不同。

    ![Mission Control 中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到它显示设置已完成并开始工作。你会看到类似以下内容的消息。
3. 在 **Steer active session while Copilot is working** 对话框中，添加以下提示词：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![智能体页面中突出显示 Steer active session while Copilot is working 对话框的截图](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示词。
5. 留意 Copilot 如何确认提示词，并将它加入工作流程。

## 让 Copilot 继续工作

和之前一样，Copilot 会继续处理更新后的任务！它完成你发送消息时正在执行的特定步骤后，就会将新请求加入工作流程。

这通常需要几分钟，不妨趁此机会回顾目前学到和探索的内容。

## 总结与后续步骤

本课介绍了 Copilot 智能体页面，也就是监控和引导 GitHub Copilot 云智能体任务的中心位置。在这个 Mission Control 中，你可以跟踪所有进行中和已完成的任务、审查正在执行的工作，甚至重定向正在运行的任务，调整范围或补充指导。

本课介绍了以下内容：

- 浏览 Mission Control 和智能体页面，监控云智能体任务；
- 重定向正在进行的会话，请求添加其他功能。

Copilot 正在完成无障碍功能，接下来可以[迭代改进它创建的拉取请求][next-lesson]。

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
