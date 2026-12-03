# exIncognitor

**Agent 工程与后端开发** · 把工具执行、状态恢复和结果验收做进应用。

### 代表项目

| 项目 | 解决的问题 | 可以直接看什么 |
| :--- | :--- | :--- |
| [**DSHRSI**](https://github.com/exIncognitor/DSHRSI) | Agent 如何将失败经验变成可验证、可复用的工具？ | [12 组新任务配对与六组消融](https://github.com/exIncognitor/DSHRSI/blob/main/docs/EVALUATION.md) |
| [**ResolveDesk**](https://github.com/exIncognitor/ResolveDesk) | 企业 IT 助手如何引用手册、执行工具，并在审批后恢复？ | [项目设计与运行示例](https://github.com/exIncognitor/ResolveDesk#readme) |

### 最近在做 · DSHRSI

在 DeepSeek Harness 中，把 Actor 写出的提示词和 JavaScript 函数作为一个版本发布。模型生成的工具可以调用旧工具，父子版本先在相同输入上配对验收。后续会话通过首步检索加载已发布的能力。

**12 个表格批量回执任务**　同一模型、相同工具库、每题最多四步。正确交付从 **1/12** 提升到 **12/12**，模型请求从 **45 次**降到 **13 次**。[读源码](https://github.com/exIncognitor/DSHRSI/tree/main/src) · [复算逐题结果](https://github.com/exIncognitor/DSHRSI/blob/main/bench/check_panel.py)
