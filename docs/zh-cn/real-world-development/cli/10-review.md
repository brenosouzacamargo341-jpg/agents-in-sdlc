---
title: "练习 10 - 总结与后续步骤"
description: "回顾 Copilot CLI 工作流、两个拉取请求、可复用的自定义项和更多资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你使用 GitHub Copilot CLI 完成了 Tailspin Toys 的连续工作流。你：

- 准备了 Codespace、安装了 Copilot CLI、探索了项目，并找到了预先创建的筛选议题；
- 添加了星级评分，在转发浏览器中审查结果，并手动合并了第一个拉取请求（PR）；
- 从筛选议题开始，在 Plan 模式下确定方案，在 Autopilot 模式下构建，并在 Interactive 模式下审查；
- 使用自定义说明引导智能体，随后自定义现有的 `quality-checks` 技能，并用它运行单元测试、lint 和类型检查；
- 添加了 Playwright Model Context Protocol（MCP）服务器，并在真实浏览器中探索筛选功能；
- 创建并选择质量保证（QA）自定义智能体，评估需求、覆盖率、技能结果和浏览器证据；
- 审查了完整的筛选功能更改，并授权 Agent Merge 处理筛选 PR；
- 探索了用于管理上下文、模型、共享和可选云委派的斜杠命令。

## 交付内容

本研讨会包含两个 PR 里程碑，每个里程碑都从更新后的 `main` 分支创建独立分支：

1. **星级评分：**在游戏卡片上显示现有的 `starRating`，并明确显示未评分状态。
2. **筛选功能和质量工作流：**实现筛选、更新说明并将其应用到功能、定制 `quality-checks` 报告、创建 QA 配置文件，并加入相关测试。

从规划筛选功能到创建 PR，你一直使用同一个对话和分支。为了简化研讨会，我们将这些工作合并到一个 PR 中。

## 不同类型的验证

你通过多种方式检查代码：自动化测试、亲自在浏览器中检查，以及使用 MCP 让 Copilot 在浏览器中探索。`quality-checks` 技能运行了单元测试、lint 和类型检查，并按新增格式报告结果。QA 综合检查了这些结果、需求和测试覆盖率，然后再创建 PR。

新增测试应解决实际覆盖缺口；QA 运行后不需要添加测试也可能是正确结果。授权合并之前，请审查代码和证据，并在更改后重新检查受影响的证据。

## 最佳实践

提供给 Copilot 的上下文和工具会影响它的工作。在本研讨会中，你更新了说明、自定义了技能、创建了 QA 配置文件并配置了 MCP 服务器。可以在多个对话中重复使用这些自定义项，并根据团队需求调整。说明用于设定标准，技能描述可重复执行的任务，自定义智能体定义专用角色，MCP 服务器则连接外部工具。请检查实际更改和工具结果，而不只是阅读智能体的总结。

根据任务选择合适的**模式和模型**。使用 **Plan** 先思考实现方案，使用 **Interactive** 处理需要持续协作的聚焦更改，使用 **Autopilot** 处理范围明确的任务。常规编辑可选择更快的模型，复杂工作则可选择能力更强的模型。

基础设施固然重要，但上下文同样关键。清楚说明你希望构建*什么*、*为什么*构建以及*如何*构建，会显著影响输出。

## 继续探索

你已掌握核心工作流。还可以继续了解一些 CLI 功能：

- `/review`：让代码审查智能体分析更改；
- `/rubber-duck`：讨论问题并获取另一种看法；
- `/fleet`：并行协调独立子任务；
- `/worktree`：隔离单独任务；
- `/delegate`：将任务交给 Copilot 云智能体。

## 后续步骤

提升工具使用能力的最好方法就是持续使用它！将它用于生产代码、个人项目，或者那个想了很多年却一直没开始实现的小应用。把经验分享给团队，也从团队中学习。并且，一如既往地查阅文档。

若要从终端继续扩展 Tailspin Toys，可以继续学习可选的 [Foundry Backer Concierge 系列课程][foundry]。若想比较其他工作环境，可以探索 [VS Code 研讨会][vscode]、[GitHub Copilot app 研讨会][app]或 [Copilot 云智能体研讨会][cloud]。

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
