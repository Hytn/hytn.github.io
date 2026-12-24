---
title: "MemT-1.0"
date: 2026-10-19
summary: "Technical advisor and RL lead · MemT-1.0 Nano and Flash retain information across sessions. The two models passed 100K downloads in their first week."
tags:
  - Agent Memory
  - Foundation Models
links:
  - type: site
    url: https://huggingface.co/MemTensor/MemT-1.0-Nano
  - type: code
    url: https://github.com/MemTensor/MemT-1.0
---

🧠 **Technical advisor to MemTensor and reinforcement learning lead for Nano and Flash**

[![Stars](https://img.shields.io/github/stars/MemTensor/MemT-1.0?style=social)](https://github.com/MemTensor/MemT-1.0) · `100K+ downloads in the first week`

I led reinforcement learning for [MemT-1.0-Nano](https://huggingface.co/MemTensor/MemT-1.0-Nano) (36B-A3B) and [MemT-1.0-Flash](https://huggingface.co/MemTensor/MemT-1.0-Flash) (288B-A17B). Both models combine dynamic local memory with a trainable hyper-memory. They retain a fixed-size state across sessions, so they can use earlier information without rereading the entire conversation.

**Memory and inference**

- With 128K tokens of history, Nano ran about 1.86× as fast end to end and needed about 1/66 of the persistent storage of a full-context KV cache in our [technical report](https://arxiv.org/abs/2610.26825).
- Nano and Flash together passed 100,000 Hugging Face downloads within a week of their October 2026 release. The MemT-1.0 repository passed 490 stars by December 2026.

<!--more-->
