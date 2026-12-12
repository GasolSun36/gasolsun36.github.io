---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

I am a first-year Ph.D. student in Computer Science at **University of Illinois Urbana-Champaign (UIUC)**, under the supervision of [Prof. Jiawei Han](http://hanj.cs.illinois.edu/). 

Before this, I received my Bachelor’s degree (2017-2021, computer science), Master's degree (2021-2024, computer science) from **Shandong University** and **Xiamen University**, respectively. I also worked as researcher at **DAMO Academy, Alibaba Group** from August, 2024 to April, 2025.

🤔 Currently, my research focuses on **post-training of LLMs**, with an emphasis on how models can keep improving with less and less human supervision:

* **Post-Training**: Developing reinforcement learning and on-policy distillation methods that make LLMs and LLM agents stronger reasoners and more reliable decision-makers, with a focus on training efficiency, stability, and long-horizon tasks.
* **Synthetic Data**: Rather than relying on fixed, human-curated datasets, I study how models can learn to generate their own training data: deciding *what* to ask, *which* problems are most informative, and *how* to turn a teacher's knowledge into targeted supervision for the student.
* **Self-Evolving LLMs**: Building models that improve themselves from zero external data, generating, solving, and learning from their own tasks in a closed loop, toward systems that can eventually go beyond the limits of human-provided knowledge.

I believe these three directions are closely connected: as high-quality human data becomes scarce, the ability of models to create their own learning signal will be central to the next stage of LLM progress.

🤝 **Looking for collaboration! If you are interested in working with me with any topics, please drop me an email.**

🙌🏻 **I am actively seeking Summer 2027 Full-time Internship!**

# 🔥 News
- *2026.05*: &nbsp;🎉🎉 Start as a student researcher at Google Deepmind! If you at Mountain View, we can have a coffee chat!
- *2026.05*: &nbsp;🎉🎉 One paper ([BAR-RAG](https://arxiv.org/pdf/2602.03689)) is accepted by ICML 2026! See you in Seoul!
- *2026.01*: &nbsp;🎉🎉 One paper ([GRACE](https://arxiv.org/pdf/2510.04506)) is accepted by ICLR 2026! See you in Brazil!
- *2025.07*: &nbsp;🎉🎉 One paper ([DynamicRAG](https://www.arxiv.org/abs/2505.07233)) is accepted by NeurIPS 2025! See you in San Diego!
- *2025.08*: &nbsp;🎉🎉 Join UIUC!
- *2025.07*: &nbsp;🎉🎉 One paper ([CaReVL](https://dl.acm.org/doi/10.1145/3746027.3755697)) is accepted by ACMM 2025!
- *2025.06*: &nbsp;🎉🎉 One paper ([Multimodal Textbook](https://www.arxiv.org/pdf/2501.00958)) is accepted by ICCV 2025!
- *2024.11*: &nbsp;🎉🎉 One paper ([MVP](https://arxiv.org/pdf/2408.17150)) is accepted by COLING 2025!
- *2024.09*: &nbsp;🎉🎉 One paper ([ConflictBank](https://arxiv.org/pdf/2408.12076)) is accepted by NeurIPS 2024 Track Datasets and Benchmarks! 
- *2024.09*: &nbsp;🎉🎉 One paper ([SURf](https://arxiv.org/abs/2409.14083#:~:text=Large%20Vision-Language%20Models%20(LVLMs)%20have%20become%20pivotal%20at)) is accepted by EMNLP 2024! 
- *2024.08*: &nbsp;🎉🎉 Starting a new position as Research Engineer at DAMO Academy, Alibaba Group!
- *2024.03*: &nbsp;🎉🎉 Two papers ([Iter-CoT](https://arxiv.org/abs/2304.11657), [Guide-Align](https://arxiv.org/pdf/2403.11838.pdf)) are accepted by NAACL 2024!
- *2024.02*: &nbsp;🎉🎉 One paper ([APOLLO](https://arxiv.org/abs/2212.07249)) is accepted by COLING 2024! 
- *2024.02*: &nbsp;🎉🎉 One paper ([Think-on-Graph](https://arxiv.org/abs/2307.07697)) is accepted by ICLR 2024! 

# 📝 Publications <a href='https://scholar.google.com/citations?user=JCUiEM4AAAAJ'><img src="https://img.shields.io/endpoint?url={{ url | url_encode }}&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=citations"></a>

1. ``Submission to ICML 2027`` [Ask to Distill: Learning to Synthesize Data for On-Policy Distillation](https://arxiv.org/abs/2610.27450), **Jiashuo Sun**, Hao Zhang, Xueqiang Xu, Heng Wang, Yixuan Xie, Pengcheng Jiang, Zhenrui Yue, Jiajun Fan, Peiran Li, Ge Liu, Shaowen Wang, Jiawei Han

2. ``Submission to ICML 2027`` [Zero-Data On-Policy Self-Evolution of Large Language Models](https://arxiv.org/abs/2612.00577), **Jiashuo Sun**, Xueqiang Xu, Hao Zhang, Chengsong Huang, Shaokun Zhang, Yixuan Xie, Heng Wang, Pengcheng Jiang, Tao Feng, Jiaxuan You, Jiaxin Huang, Shaowen Wang, Jiawei Han

3. ``Submission to ICML 2027`` [Replay, Don't Resample: Off-Policy Consolidation of Long-Horizon RL Experts](https://arxiv.org/abs/2611.24059), Zhenrui Yue, Gongxiaohui Chen, Huimin Zeng, Honglei Zhuang, **Jiashuo Sun**, Zhen Han, Dong Wang

4. ``Submission to ICML 2027`` [MemComposer: Learning to Assemble Memories for LLM Agents via Reinforcement Learning](https://arxiv.org/abs/2610.21091), Yixuan Xie, Xueqiang Xu, Xinyi Fan, Xinxi Lyu, Tao Feng, Xing Fan, Chenlei Guo, Jie Hao, Shaowen Wang, **Jiashuo Sun (Corresponding Author)**, Jiawei Han

5. ``KDD 2026 Tutorial`` [Structure Shapes the Future of Data×LLM Systems: Retrieval, Structuring, and Reasoning]([YOUR_LINK](https://dl.acm.org/doi/10.1145/3770855.3816461)), Pengcheng Jiang, **Jiashuo Sun**, Wonbin Kweon, Jiawei Han

6. ``Submission to ICLR 2027`` [Harness-1: Reinforcement Learning for Search Agents with State-Externalizing Harnesses](https://arxiv.org/abs/2606.02373), Pengcheng Jiang, Zhiyi Shi, Kelly Hong, Xueqiang Xu, **Jiashuo Sun**, Jimeng Sun, Hammad Bashir, Jiawei Han

7. ``Submission to AAAI 2027`` [EnSI-RAG: Entity-Structure-Indexed Retrieval-Augmented Generation for Long-Document Question Answering](https://arxiv.org/abs/2608.21252), Xuanyu Meng, **Jiashuo Sun**, Jash Rajesh Parekh, Jiawei Han

8. ``Submission to ICLR 2027`` [Retrieval is Cheap, Show Me the Code: Executable Multi-Hop Reasoning for Retrieval-Augmented Generation](https://arxiv.org/pdf/2605.12975), **Jiashuo Sun**, Jimeng Shi, Yixuan Xie, Saizhuo Wang, Jash Rajesh Parekh, Pengcheng Jiang, Zhiyi Shi, Jiajun Fan, Qinglong Zheng, Peiran Li, Shaowen Wang, Ge Liu, Jiawei Han

9. ``Submission to ICLR 2027`` [Let the Abyss Stare Back: Adaptive Falsification for Autonomous Scientific Discovery](https://arxiv.org/abs/2603.27146), Peiran Li, Fangzhou Lin, Shuo Xing, **Jiashuo Sun**, Dylan Zhang, Siyuan Yang, Chaoqun Ni, Zhengzhong Tu

10. ``EMNLP 2026`` [Learning to Predict Future-Aligned Research Proposals with Language Models](https://arxiv.org/abs/2603.27146), Heng Wang, Pengcheng Jiang, **Jiashuo Sun**, Zhiyi Shi, Haofei Yu, Jiawei Han, Heng Ji

11. ``Submission to ICLR 2027`` [Traversal-as-Policy: Log-Distilled Gated Behavior Trees as Externalized, Verifiable Policies for Safe, Robust, and Efficient Agents](https://arxiv.org/abs/2603.05517), Peiran Li, **Jiashuo Sun**, Fangzhou Lin, Shuo Xing, Tianfu Fu, Suofei Feng, Chaoqun Ni, Zhengzhong Tu

12. ``Submission to ICLR 2027`` [BibAgent: An Agentic Framework for Traceable Miscitation Detection in Scientific Literature](https://arxiv.org/abs/2601.16993), Peiran Li, Fangzhou Lin, Shuo Xing, Xiang Zheng, Xi Hong, Siyuan Yang, **Jiashuo Sun**, Zhengzhong Tu, Chaoqun Ni

13. ``Submission to NAACL 2027`` [TaSR-RAG: Taxonomy-guided Structured Reasoning for Retrieval-Augmented Generation](https://arxiv.org/pdf/2603.09341), **Jiashuo Sun**, Yixuan Xie, Jimeng Shi, Shaowen Wang, Jiawei Han

14. ``Submission to ICLR 2027`` [Steer2Adapt: Dynamically Composing Steering Vectors Elicits Efficient Adaptation of LLMs](https://arxiv.org/pdf/2602.07276), Pengrui Han, Xueqiang Xu, Keyang Xuan, Peiyang Song, Siru Ouyang, Runchu Tian, Yuqing Jiang, Cheng Qian, Pengcheng Jiang, **Jiashuo Sun**, Junxia Cui, Ming Zhong, Ge Liu, Jiawei Han, Jiaxuan You

15. ``Agent Survey`` [Adaptation of Agentic AI](https://arxiv.org/pdf/2512.16301), Pengcheng Jiang, Jiacheng Lin, Zhiyi Shi,..., **Jiashuo Sun**, Chaoqi Yang, Kun Qian, Tian Wang,..., Jimeng Sun, Jiawei Han

16. ``ICML 2026`` [Rethinking the Reranker: Boundary-Aware Evidence Selection for Robust Retrieval-Augmented Generation](https://arxiv.org/pdf/2602.03689), **Jiashuo Sun**, Pengcheng Jiang, Saizhuo Wang, Jiajun Fan,..., Jiaxin Huang, Ge Liu, Heng Ji, Jiawei Han

17. ``Submission to AAAI 2027`` [Structure-R1: Dynamically Leveraging Structural Knowledge in LLM Reasoning through Reinforcement Learning](https://arxiv.org/abs/2510.15191), Junlin Wu, Xianrui Zhong, **Jiashuo Sun**, Bolian Li, Bowen Jin, Jiawei Han, Qingkai Zeng

18. ``NeurIPS 2026 Track Datasets and Benchmarks`` [Benchmarking Multimodal Mathematical Reasoning with Explicit Visual Dependency](https://arxiv.org/abs/2504.18589), Zhikai Wang\*, **Jiashuo Sun**\*, Wenqi Zhang, Zhiqiang Hu, Xin Li, Fan Wang, Deli Zhao

19. ``ICLR 2026`` [GRACE: Generative Representation Learning via Contrastive Policy Optimization](https://arxiv.org/pdf/2510.04506), **Jiashuo Sun**, Shixuan Liu, Zhaochen Su, Xianrui Zhong, Pengcheng Jiang, Bowen Jin, Peiran Li, Weijia Shi, Jiawei Han

20. ``NeurIPS 2025`` [DynamicRAG: Leveraging Outputs of Large Language Model as Feedback for Dynamic Reranking in Retrieval-Augmented Generation](https://www.arxiv.org/abs/2505.07233), **Jiashuo Sun**, Xianrui Zhong, Sizhe Zhou, Jiawei Han

21. ``ACMM 2025`` [From Captions to Rewards (CaReVL): Leveraging Large Language Model Experts for Enhanced Reward Modeling in Large Vision-Language Models](https://arxiv.org/abs/2503.06260), Muzhi Dai, **Jiashuo Sun**, Zhiyuan Zhao, Shixuan Liu, Rui Li, Junyu Gao, Xuelong Li

22. ``ICCV 2025`` [2.5 Years in Class: A Multimodal Textbook for Vision-Language Pretraining](https://www.arxiv.org/pdf/2501.00958), Wenqi Zhang, Hang Zhang, Xin Li, **Jiashuo Sun**, Yongliang Shen, Weiming Lu, Deli Zhao, Yueting Zhuang, Lidong Bing

23. ``TOMM 2025`` [Alleviating Hallucination in Large Vision-Language Models with Active Retrieval Augmentation](https://arxiv.org/pdf/2408.00555), Xiaoye Qu, Qiyuan Chen, Wei wei, **Jiashuo Sun**, Jianfeng Dong.

24. ``NeurIPS 2024 Track Datasets and Benchmarks`` [ConflictBank: A Benchmark for Evaluating Knowledge Conflicts in Large Language Models](https://arxiv.org/pdf/2408.12076), Zhaochen Su, Jun Zhang, Xiaoye Qu, Tong Zhu, Yanshu Li, **Jiashuo Sun**, Juntao Li, Min Zhang, Yu Cheng.

25. ``NAACL 2024`` [Ensuring Safe and High-Quality Outputs: A Guideline Library Approach for Language Models](https://arxiv.org/abs/2403.11838), Yi Luo, Zhenghao Lin, Yuhao Zhang, **Jiashuo Sun**, Chen Lin, Chengjin Xu, Xiangdong Su, Yelong Shen, Jian Guo, Yeyun Gong.

26. ``COLING 2025`` [Look, Compare, Decide: Alleviating Hallucination in Large Vision-Language Models via Multi-View Multi-Path Reasoning](https://arxiv.org/pdf/2408.17150), Xiaoye Qu\*, **Jiashuo Sun**\*, Wei Wei, Daizong Liu, Jianfeng Dong, Yong Deng, Weitao Zheng, Yu Cheng

27. ``EMNLP 2024`` [SURf: Teaching Large Vision-Language Models to Selectively Utilize Retrieved Information](https://arxiv.org/abs/2409.14083#:~:text=Large%20Vision-Language%20Models%20(LVLMs)%20have%20become%20pivotal%20at), **Jiashuo Sun**, Jihai Zhang, Chengyu Zhou, Zhaochen Su, Xiaoye Qu, Yu Cheng

28. ``NAACL 2024 Findings`` [Enhancing Chain-of-Thoughts Prompting with Iterative Bootstrapping in Large Language Models](https://arxiv.org/pdf/2304.11657.pdf), **Jiashuo Sun**\*, Yi Luo\*, Yeyun Gong, Chen Lin, Yelong Shen, Jian Guo, Nan Duan.

29. ``COLING 2024`` [APOLLO: An Optimized Training Approach for Long-form Numerical Reasoning](https://arxiv.org/abs/2212.07249), **Jiashuo Sun**, Hang Zhang, Chen Lin, Yeyun Gong, Jian Guo, Nan Duan.

30. ``ICLR 2024`` [Think-on-Graph: Deep and Responsible Reasoning of Large Language Model on Knowledge Graph](https://arxiv.org/pdf/2307.07697.pdf), **Jiashuo Sun**\*, Chengjin Xu\*, Lumingyuan Tang\*, Saizhuo Wang\*, Chen Lin, Yeyun Gong, Lionel M. Ni, Heung-Yeung Shum, Jian Guo.

# 👨‍💻 Open-Source Projects
- [MetaGPT: The Multi-Agent Framework](https://github.com/FoundationAgents/MetaGPT)

- [NanoRAG: Simple implementation of Retrieval-Augmented Generation System](https://github.com/GasolSun36/NanoRAG)

- [PiXiu: Instruct-tuning Large Language Models with Chinese Financial Knowledge Graph](https://github.com/GasolSun36/pixiu/blob/main/README.md)


# 🎖 Honors and Awards
-  2022.11 [FinQA Competition Leaderboard](https://codalab.lisn.upsaclay.fr/competitions/4138) **Rank 1**
- 2022.11 [ConvFinQA Competition Leaderboard](https://codalab.lisn.upsaclay.fr/competitions/8582) **Rank 1**

# 📖 Educations
- *2025.08 - Present*, Ph.D. in Computer Science, University of Illinois Urbana-Champaign.
- *2021.09 - 2024.06*, M.S. in Computer Science, Xiamen University.
- *2017.09 - 2021.06*, B.S. in Computer Science, Shandong University.

# 💁 Volunteer
- Area Chair: ARR, ACL, EMNLP
- Conference Reviewer: ARR, ICLR, NeurIPS, ACL, EMNLP, ICCV, NAACL, ACMM, TKDE
- *2022.09 - 2023.03*, Object Oriented Programming (2022 Fall) **Teaching Assistant**



# 💻 Internships and Work Experiences
- *2026.05 - 2026.11*, Google Deepmind, Student Researcher
- *2024.08 - 2025.04*, DAMO Academy, Alibaba Group, Algorithm Engineer
- *2023.04 - 2024.01*, International Digital Economy Academy Fin-AI Group, Research Intern


# 🎨 Miscellaneous

- I am an **amateur singer** 🎤 and have won the **Top Ten Singer Award** at Xiamen University twice (you can check out my competition videos at [this](https://www.bilibili.com/video/BV1Hs421T7JD/?spm_id_from=333.999.0.0)). I also enjoy playing instruments, such as the piano 🎹 and guitar 🎸. When I'm not coding, I love listening to music and making music (R&B is my favourite).
- If you have similar interests or would like to connect with me, feel free to email me anytime!

