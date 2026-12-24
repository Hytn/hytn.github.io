---
title: "AgentRL"
date: 2026-01-01
summary: "Project lead · Asynchronous training and inference for AgentCPM. The sandbox and evaluation platform support 100+ tools and 20+ benchmarks."
tags:
  - Reinforcement Learning
  - Infrastructure
links:
  - type: site
    url: https://github.com/OpenBMB/AgentCPM
---

🏆 **Project lead**

`100+ tools` · `20+ benchmarks` · `Live visualization`

I led development of [AgentRL](https://github.com/OpenBMB/AgentCPM/tree/main/AgentCPM-Explore/AgentRL), the reinforcement learning framework behind AgentCPM. Different tasks can take very different numbers of turns. AgentRL lets each worker save completed interactions to a database while the trainer reads them continuously and updates the policy.

**Training and evaluation**

- Workers sample multiple tasks in parallel and store complete trajectories, including tool calls and responses.
- The accompanying sandbox manages more than 100 tools through the Model Context Protocol (MCP).
- The evaluation platform runs more than 20 benchmarks. Live logs let researchers inspect individual decisions during a run.

<!--more-->
