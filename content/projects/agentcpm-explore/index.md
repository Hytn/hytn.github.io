---
title: "AgentCPM-Explore"
date: 2026-03-20
summary: "Project lead · A 4B agent that can explore a question over 100+ turns, check sources and change course as evidence arrives."
tags:
  - Autonomous Agents
  - Reinforcement Learning
links:
  - type: site
    url: https://github.com/OpenBMB/AgentCPM
---

🏆 **Project lead**

[![Stars](https://img.shields.io/github/stars/OpenBMB/AgentCPM?style=social)](https://github.com/OpenBMB/AgentCPM) · OpenBMB/AgentCPM

I led the development and release of AgentCPM-Explore. We trained this 4B model with end-to-end reinforcement learning to solve tasks that require many rounds of tool use. It can compare sources, revisit earlier findings and revise its search strategy after a failed attempt.

**Long-horizon exploration**

- The agent supports more than 100 consecutive turns. We evaluated it on eight benchmarks, including GAIA, HLE and BrowseComp.
- We released the model, training and inference code, and the tool sandbox together. The shared AgentCPM repository passed 830 stars by December 2026.

[Read the paper](https://arxiv.org/abs/2602.06485) · [Explore the code](https://github.com/OpenBMB/AgentCPM/tree/main/AgentCPM-Explore)

<!--more-->
