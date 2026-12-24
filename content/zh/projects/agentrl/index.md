---
title: "AgentRL"
date: 2026-01-01
summary: "项目负责人 · AgentCPM 系列的异步强化学习训练与推理框架，配套工具沙箱和评测平台覆盖 100 多个工具、20 多个基准。"
tags:
  - Reinforcement Learning
  - Infrastructure
links:
  - type: site
    url: https://github.com/OpenBMB/AgentCPM
---

🏆 **项目负责人**

`100+ 工具` · `20+ 评测基准` · `实时可视化`

我主导了 AgentCPM 系列强化学习框架 [AgentRL](https://github.com/OpenBMB/AgentCPM/tree/main/AgentCPM-Explore/AgentRL) 的研发。不同任务需要的交互轮数差异很大。采样端可以随时把已完成的交互轨迹写入数据库，训练端则持续读取轨迹并更新策略。

**训练与评测**

- 多个任务可并行采样，完整记录每轮交互中的工具调用与返回结果。
- 配套沙箱通过模型上下文协议（MCP）统一管理 100 多个工具。
- 配套评测平台支持一键运行 20 多个基准。研究者可以在运行时查看日志，逐步检查智能体的决策。

<!--more-->
