---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前几项练习中，你让 Copilot 云智能体处理了三个不同任务，以改进用户体验并添加功能。云智能体能够异步自主工作，但监控这些任务仍然很重要。

你可以使用多种工具管理分配给云智能体的任务，包括 GitHub.com 上的[智能体页面][agents-page]。在这个 mission control 中，可以查看所有包含未关闭拉取请求 (PR) 的智能体任务。你可以探索智能体执行的操作，还可以引导正在运行的会话。

本课将介绍如何：

- 浏览智能体页面，监控云智能体任务。
- 引导正在进行的会话，请求添加其他功能。

## 场景

团队已将创建高对比度模式的任务分配给智能体，随后发现添加浅色模式也是个好机会。既然正在更新网站样式并添加切换功能，就可以一并实现。你将引导智能体的工作，确保它同时添加浅色模式和高对比度模式。

## 审查 Copilot 云智能体任务

查看分配给 Copilot 云智能体的所有任务的当前状态。

1. 转到 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 查看主面板和左侧面板中的任务列表。列表中应包含你分配给 Copilot 的任务，例如：
   - 更新代码文档。
   - 为修改游戏生成 API。
   - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 已执行的操作，包括：
   - 从仓库检出代码。
   - 为 Copilot 创建工作环境。
   - 设置 MCP 服务器。
   - 执行完成任务所需的各项步骤。

> [!NOTE]
> 具体显示的步骤因 Copilot 工作进度和采用的方案而异。

4. 同时留意右侧显示的拉取请求 (PR) 面板。在这里可以查看 PR 和更改的文件，以便进一步监控。

## 引导云智能体

现在你已查看正在进行的任务，可以在智能体处理高对比度模式时要求它也添加浅色模式。

1. 选择与添加高对比度模式相关的会话。会话标题因 Copilot 采用的名称和当前工作状态而异。

   ![mission control 中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到会话显示已完成设置并开始工作。此时会出现类似下方的消息。
3. 在 **Steer active session while Copilot is working** 对话框中，添加以下提示：

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![智能体页面中的云智能体任务，突出显示 Steer active session while Copilot is working 对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 注意 Copilot 会确认收到提示，并将其纳入工作流程。

## 让 Copilot 执行任务

与之前一样，Copilot 会继续处理更新后的任务！它会在完成你发送消息时正在执行的特定步骤后，将新请求加入工作流程。

同样，这需要几分钟。你可以利用这段时间暂停一下，回顾至今所学和探索的内容。

## 总结和后续步骤

本课介绍了 Copilot 智能体页面，它是监控和引导 GitHub Copilot 云智能体任务的中心位置。你可以使用此 mission control 跟踪所有正在进行和已完成的任务、审查工作内容，甚至重定向正在处理的任务以调整范围或提供更多指导。

本课介绍了以下概念：

- 使用 mission control 和智能体页面监控云智能体任务。
- 重定向正在进行的会话，请求添加其他功能。

Copilot 正在完成无障碍功能。接下来[迭代 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
