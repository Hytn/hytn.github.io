---
title: ''
summary: ''
date: 2026-12-23
type: landing

design:
  spacing: '3rem'

sections:
  - block: resume-biography-3
    content:
      username: me_zh
      text: ''
      headings:
        about: '个人简介'
        education: ''
        interests: ''
    design:
      background:
        gradient_mesh:
          enable: false
      name:
        size: md
      avatar:
        size: medium
        shape: circle
  - block: resume-experience
    id: experience
    content:
      username: me_zh
    design:
      date_format: '2006年1月'
      is_education_first: false
  - block: markdown
    content:
      title: '🔬 研究方向'
      subtitle: ''
      text: |-
        🧪 **科研智能**　我研究如何让智能体检索文献、提出假设、设计实验并分析结果。在 [RD-Agent](/zh/projects/rd-agent/) 中，智能体根据上一轮实验结果决定下一步验证什么。

        🤖 **自主智能体**　我研究智能体如何拆解长程任务、选择工具，以及在工具返回意外结果时调整计划。[AgentCPM-Explore](/zh/projects/agentcpm-explore/) 将这些能力带到了 4B 规模的模型上。

        🧠 **智能体记忆**　完成任务后，智能体应该记住什么？我在 [AtomMem](/zh/publications/emnlp2026-atommem/) 中研究记忆的动态更新，在 [MemT-1.0](/zh/projects/memt-1.0/) 中探索如何跨会话积累和复用经验。

        🏗️ **大模型后训练**　我研究面向长程交互的强化学习方法与[训练基础设施](/zh/projects/agentrl/)，并在 [MiniCPM5](/zh/projects/minicpm5/) 中训练端侧小模型使用工具、完成多轮交互任务。
    design:
      columns: '1'
  - block: collection
    id: papers
    content:
      title: '📄 代表性论文'
      text: |-
        近期录用　[CLEAR](/zh/publications/aaai2027-clear/) 获 **AAAI 2027** 录用，[Inducing Process Supervision from Outcome-Only Reinforcement Learning](/zh/publications/iclr2027-tips/) 获 **ICLR 2027** 录用。
      count: 6
      filters:
        folders:
          - publications
        featured_only: true
    design:
      view: article-grid
      columns: 2
      fill_image: false
      show_date: false
      show_read_time: false
      show_read_more: false
  - block: collection
    content:
      title: '📚 全部论文'
      text: ''
      count: 0
      filters:
        folders:
          - publications
        exclude_featured: false
    design:
      view: citation
  - block: collection
    id: projects
    content:
      title: '💻 开源项目'
      text: |-
        我主导了 AgentRL、AgentCPM-Explore、MiniCPM4-MCP 和 RD-Agent 的研发，并负责 **MiniCPM5** 的智能体能力建设。截至 2026 年 12 月，MiniCPM5 的 1B 和 2B 系列在 Hugging Face 上累计下载超过 **1,000 万次**。我还负责 **MemT-1.0** 的强化学习工作，Nano 和 Flash 两款模型开源首周合计下载超过 **10 万次**。[其他贡献](/zh/projects/#applications)
      count: 0
      filters:
        folders:
          - projects
    design:
      view: article-grid
      columns: 3
      fill_image: false
      show_date: false
      show_read_time: false
  - block: markdown
    id: service
    content:
      title: '🎓 教学与学术服务'
      subtitle: ''
      text: |-
        **学生指导**　我在大模型智能体方向联合指导 7 名本科生和 6 名博士生，在数据挖掘方向指导 5 名硕士生。

        **领域主席**　ACL、ACM MM 2027。

        **学术审稿**　会议包括 NeurIPS、ICLR、EMNLP、KDD、WWW 和 COLING，期刊包括 IEEE TKDE、Pattern Recognition、Science China 和 AI Open。

        **学术兼职**　中国计算机学会（CCF）理论计算机科学专业委员会委员。

        **教学改革**　2026 年，《人工智能系列课程的系统化国产算力引入与生态培育》入选上海交通大学校级重点教改项目。

        **邀请报告**

        - 《大语言模型智能体的挑战与机遇》 · 上海交大与华为 ICT 跨界技术 Meetup，通信领域智能体系统专题研讨会
        - 《面向长程复杂任务的智能体强化学习方法》 · RLChina 2026
        - 《面向长难任务的端侧智能体后训练方法》 · SMP 2026 全国社会媒体处理大会
        - 《智能体高效后训练方法》 · 华为智能汽车解决方案专家大讲堂
        - 《大模型自主智能体与工具学习》 · RLChina 2025
        - 《大模型驱动的自主智能体》 · 华为 OpenHarmony AI Agent TSG 会议

        **科研项目**　我主持国家自然科学基金青年科学基金项目（C 类），担任新一代人工智能国家科技重大专项课题负责人、国家重点研发计划子课题负责人。[查看科研项目与荣誉](/zh/experience/#funding)
    design:
      columns: '1'
  - block: markdown
    id: contact
    content:
      title: '📬 联系方式'
      subtitle: ''
      text: |-
        欢迎就研究问题、合作想法或开源项目与我联系。

        ✉️ **邮箱**　[haotian.chen@163.com](mailto:haotian.chen@163.com) / [ht1ian.chen@gmail.com](mailto:ht1ian.chen@gmail.com)

        🐙 **GitHub**　[github.com/Hytn](https://github.com/Hytn)

        ✖️ **X**　[@HytnChen](https://x.com/HytnChen)

        🎓 **学术档案**　[Google Scholar](https://scholar.google.com/citations?user=nwU3FhUAAAAJ&hl=zh-CN) · [ORCID](https://orcid.org/0009-0008-5035-8672) · [OpenReview](https://openreview.net/profile?id=~Haotian_Chen1) · [ACL Anthology](https://aclanthology.org/people/haotian-chen/)
    design:
      columns: '1'
---
