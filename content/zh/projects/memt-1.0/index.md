---
title: "MemT-1.0"
date: 2026-10-19
summary: "技术顾问、强化学习组负责人 · MemT-1.0 Nano 与 Flash 支持跨会话记忆，两个模型开源首周合计下载超过 10 万次。"
tags:
  - Agent Memory
  - Foundation Models
links:
  - type: site
    url: https://huggingface.co/MemTensor/MemT-1.0-Nano
  - type: code
    url: https://github.com/MemTensor/MemT-1.0
---

🧠 **记忆张量技术顾问，负责 Nano 与 Flash 的强化学习**

[![Stars](https://img.shields.io/github/stars/MemTensor/MemT-1.0?style=social)](https://github.com/MemTensor/MemT-1.0) · `开源首周下载 10 万+`

我负责 [MemT-1.0-Nano](https://huggingface.co/MemTensor/MemT-1.0-Nano)（36B-A3B）和 [MemT-1.0-Flash](https://huggingface.co/MemTensor/MemT-1.0-Flash)（288B-A17B）的强化学习。两个模型将动态局部记忆与可训练的超记忆结合，把过往交互保存在固定大小的记忆状态中。新会话可以直接利用这些信息，无需重读全部对话。

**记忆与推理效率**

- 在[技术报告](https://arxiv.org/abs/2610.26825)的实验中，处理 128K 词元的历史信息时，Nano 的端到端推理速度约为完整上下文 KV 缓存方案的 1.86 倍，持久化存储用量约为其 1/66。
- 2026 年 10 月开源后，Nano 与 Flash 在 Hugging Face 上的首周合计下载量超过 10 万次。截至 2026 年 12 月，MemT-1.0 仓库获得了 490 多个星标。

<!--more-->
