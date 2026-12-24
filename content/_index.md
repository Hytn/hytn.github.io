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
      username: me
      text: ''
      headings:
        about: 'Biography'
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
      username: me
    design:
      date_format: 'January 2006'
      is_education_first: false
  - block: markdown
    content:
      title: '🔬 Research'
      subtitle: ''
      text: |-
        🧪 **AI for research** — I build agents that search the literature, propose hypotheses, run experiments and interpret results. In [RD-Agent](/projects/rd-agent/), each result helps the agent decide which experiment to run next.

        🤖 **Autonomous agents** — I study how agents break down long tasks, choose tools and change course when a tool returns unexpected results. [AgentCPM-Explore](/projects/agentcpm-explore/) brings this approach to a 4B model.

        🧠 **Agent memory** — What should an agent remember after finishing a task? I study how to update memory in [AtomMem](/publications/emnlp2026-atommem/) and how to carry experience across sessions in [MemT-1.0](/projects/memt-1.0/).

        🏗️ **LLM post-training** — I develop reinforcement learning methods and [training infrastructure](/projects/agentrl/) for long interactions. My work on [MiniCPM5](/projects/minicpm5/) focuses on teaching small, on-device models to use tools and handle multi-turn tasks.
    design:
      columns: '1'
  - block: collection
    id: papers
    content:
      title: 📄 Featured Publications
      text: |-
        Recently accepted — [CLEAR](/publications/aaai2027-clear/) at **AAAI 2027** and [Inducing Process Supervision from Outcome-Only Reinforcement Learning](/publications/iclr2027-tips/) at **ICLR 2027**.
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
      title: 📚 All Publications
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
      title: 💻 Open-Source Projects
      text: |-
        I led development of AgentRL, AgentCPM-Explore, MiniCPM4-MCP and RD-Agent. My work on **MiniCPM5** focused on agent capabilities. The 1B and 2B models passed **10 million combined Hugging Face downloads** by December 2026. At MemTensor, I led reinforcement learning for **MemT-1.0** Nano and Flash, which together passed **100,000 downloads in their first week**. [Other contributions](/projects/#applications)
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
      title: '🎓 Teaching & Academic Service'
      subtitle: ''
      text: |-
        **Mentoring** — I have co-supervised 7 undergraduates and 6 PhD students working on LLM agents, and supervised 5 master’s students in data mining.

        **Area Chair** — ACL and ACM Multimedia 2027.

        **Reviewing** — I review for NeurIPS, ICLR, EMNLP, KDD, WWW and COLING, and for journals including IEEE TKDE, Pattern Recognition, Science China and AI Open.

        **Professional service** — I am a member of the CCF Technical Committee on Theoretical Computer Science.

        **Teaching** — In 2026, SJTU selected our project on integrating domestic computing platforms into AI courses as a university-level key teaching reform project.

        **Invited talks**

        - *Challenges and Opportunities of LLM-based Agents* — SJTU and Huawei ICT symposium on telecommunications agents
        - *Reinforcement Learning Methods for Agents on Long-Horizon Complex Tasks* — RLChina 2026
        - *Post-Training Methods for On-Device Agents on Long-Horizon, Challenging Tasks* — SMP 2026
        - *Efficient Post-Training Methods for Agents* — Huawei Intelligent Automotive Solution Expert Lecture Series
        - *Autonomous Agents and Tool Learning with Large Language Models* — RLChina 2025
        - *LLM-Driven Autonomous Agents* — Huawei OpenHarmony AI Agent TSG

        **Research funding** — I lead an NSFC Young Scientists Fund project (Category C), a sub-project under the National Science and Technology Major Project on New-Generation AI, and a sub-task under the National Key R&D Program of China. [Research projects and awards](/experience/#funding)
    design:
      columns: '1'
  - block: markdown
    id: contact
    content:
      title: '📬 Contact'
      subtitle: ''
      text: |-
        Feel free to reach out if you would like to discuss research ideas, collaborations, or open-source projects.

        ✉️ **Email**　[haotian.chen@163.com](mailto:haotian.chen@163.com) / [ht1ian.chen@gmail.com](mailto:ht1ian.chen@gmail.com)

        🐙 **GitHub**　[github.com/Hytn](https://github.com/Hytn)

        ✖️ **X**　[@HytnChen](https://x.com/HytnChen)

        🎓 **Academic profiles**　[Google Scholar](https://scholar.google.com/citations?user=nwU3FhUAAAAJ&hl=en) · [ORCID](https://orcid.org/0009-0008-5035-8672) · [OpenReview](https://openreview.net/profile?id=~Haotian_Chen1) · [ACL Anthology](https://aclanthology.org/people/haotian-chen/)
    design:
      columns: '1'
---
