# 大语言模型与智能体的代表与近期研究

核验截止：2026 年 10 月 2 日。按研究问题选择代表与近期来源，包含选读论文和领域外部基础工作；未进行穷尽检索。网页核验范围以摘要、版本和出版信息为主，选读核心论文相关方法页已另见[综述](review.md)。

## 基础与代表性研究

| 研究 | 时间与状态 | 阅读价值与来源 |
|---|---|---|
| Attention Is All You Need | 2017 年预印本首发；此处使用 arXiv 来源 | 理解注意力与 Transformer 架构。[原论文](https://arxiv.org/abs/1706.03762) |
| Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks | 2020 年预印本首发 | 理解参数知识与外部文档结合、检索潜变量。[原论文](https://arxiv.org/abs/2005.11401) |
| LoRA | 2021 年预印本首发 | 理解冻结参数与低秩适配，作为高效微调论文的前置阅读。[原论文](https://arxiv.org/abs/2106.09685) |
| ReAct | 2022 年预印本首发 | 理解推理、动作和环境反馈交替的流程。[原论文](https://arxiv.org/abs/2210.03629) |
| Direct Preference Optimization | 2023 年预印本首发 | 理解偏好对、参考策略和优化目标。[原论文](https://arxiv.org/abs/2305.18290) |
| Self-RAG | 2023 年预印本首发 | 按需检索与自我评估，适合与固定流程比较。[原论文](https://arxiv.org/abs/2310.11511) |
| Corrective RAG | 2024 年预印本首发 | 检索质量评估与纠正机制，强调失败时的行为。[原论文](https://arxiv.org/abs/2401.15884) |
| HippoRAG 2 | 2025 年 2 月 20 日预印本首发 | 图结构与关联记忆，比较其图构建和在线检索。[原论文](https://arxiv.org/abs/2502.14802) |

以上年份描述预印本出现时间；不自动等同于正式会议或期刊发表日期。

## 共同作者团队与 2026 年近期研究

| 研究 | 可核验版本与状态 | 阅读问题与来源 |
|---|---|---|
| TeaRAG | arXiv 首发 2025-11-07，v2 为 2026-07-23；CityU Scholars 记载 TOIS 在线发表 2026-06-13、卷期 2026 年 7 月 | 证据压缩与过程训练各解决什么问题？[arXiv](https://arxiv.org/abs/2511.05385)、[正式出版记录](https://scholars.cityu.edu.hk/en/publications/tearag-a-token-efficient-agentic-retrieval-augmented-generation-f/) |
| DAS：To Search or Not to Search | arXiv 首发 2026-02-03；所读 PDF 首页列 WWW 2026 与 DOI 10.1145/3774904.3792235 | 怎样定义和诊断过度／不足搜索？[arXiv](https://arxiv.org/abs/2602.03304)、[DOI](https://doi.org/10.1145/3774904.3792235) |
| MemGAS | arXiv 首发 2025-05-26，v2 为 2025-09-29；所读 PDF 与 OpenReview 正式 PDF 标 ICLR 2026 | 长期记忆为什么需要多个粒度？[arXiv](https://arxiv.org/abs/2505.19549)、[会议 PDF](https://openreview.net/pdf?id=i2yIvZARnG) |
| SkillBrew | arXiv 首发 2026-05-28；页面注明预印本、审稿中 | 技能库为什么需要删除、改写和整体评估？[原论文](https://arxiv.org/abs/2605.29440) |
| Tandem | arXiv 首发 2026-04-26；本轮出版状态仅据该预印本页 | 大模型指导与小模型执行如何计算质量和成本？[原论文](https://arxiv.org/abs/2604.23623) |
| DeepResearch-9K | 所读 PDF 标 arXiv:2603.01152v2、2026-06-20，首页列 SIGIR 2026 与 DOI | 数据如何生成、分难度和评测？[arXiv](https://arxiv.org/abs/2603.01152)、[DOI](https://doi.org/10.1145/3805712.3808597) |
| A-RAG | arXiv 首发 2026-02-03；本轮按预印本来源标记 | 层级检索接口如何让模型决定搜索与阅读？[原论文](https://arxiv.org/abs/2602.03442) |
| Data-Centric Perspectives on Agentic RAG | ACL Findings 2026，2026 年 7 月 | 从任务、轨迹、训练和评测数据观察智能体检索。[ACL 官方记录](https://aclanthology.org/2026.findings-acl.78/) |

MemGAS 的 OpenReview 论坛页访问触发浏览器验证，本次未绕过；会议状态以可获取的正式 PDF 和所读 PDF 为依据。

## 核验发现与继续阅读边界

TeaRAG 共同作者团队稿页脚有模板式的 January 2026 字样，与 CityU Scholars 的正式在线和卷期日期不同。对外引用使用上表可核验出版记录，并注明所读 PDF 版本，不能仅凭页脚决定出版时间。

近期研究并非仅按年份排序。本轮选取搜索接口、搜索决策、证据压缩、记忆、技能维护、协作推理与数据评测几个问题，作为继续查文献的检索起点。更晚检索时需记录新增论文和版本变化；当前内容不预测核验截止日期之后的研究状态。

## 延伸研究与版本核验（2026-10-02）

本表列出直接论文来源、版本状态与阅读依据。

| 论文 | 已核验来源 | 发表与版本状态 | 阅读依据 |
|---|---|---|---|
| [Region-Level Policy Optimization for Fine-grained MLLM Perception](<../papers/P051.md>) | [直接来源](<https://arxiv.org/abs/2609.19745v1>) | 已核 arXiv 预印本；官方摘要页未见会议/期刊发表声明，本次未确认正式发表。 | fulltext |
| [Q-Zoom: Query-Aware Adaptive Perception for Efficient Multimodal Large Language Models](<../papers/P059.md>) | [直接来源](<https://arxiv.org/abs/2604.06912v1>) | 已核 arXiv 预印本；官方摘要页未见会议/期刊发表声明，本次未确认正式发表。 | fulltext |
| [RoRA: Role-Oriented Regional Allocation for Visual Token Pruning in MLLMs](<../papers/P054.md>) | [直接来源](<https://arxiv.org/abs/2608.07088v1>) | 已核 arXiv 预印本；官方摘要页未见会议/期刊发表声明，本次未确认正式发表。 | abstract |
| [Symbiotic Game and Foundation Models for Cyber Deception Operations in Strategic Cyber Warfare](<../papers/P148.md>) | [直接来源](<https://arxiv.org/abs/2403.10570>) | Foundations of Cyber Deception正式书章2025-10-21；arxiv首发2024-03-14。 | fulltext |
