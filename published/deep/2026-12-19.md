# 每周 Cloud Infra 与 AI 技术深度阅读：2026-12-19

> 候选窗口：最近 7 天。生成模式：`codebuddy`。本报告与每日新闻报告独立。

## Cloud Infra Engineering 专业文章 Top 5

### 1. 在 Cloud TPU 上协同设计全开放前沿模型

- **原标题：** Co-designing fully open frontier AI on Cloud TPUs with Ai2 (Allen Institute for AI)
- **来源：** Google Cloud Blog
- **发布时间：** 2026-12-18T16:30:00+00:00
- **原文：** https://cloud.google.com/blog/products/ai-machine-learning/co-designing-the-next-olmo-model-on-google-cloud-tpus
- **推荐理由：** 展示从零训练 72.6B 参数 MoE 模型的完整工程链，含自定义内核与大规模预训练的量化对比
- **核心问题：** 如何在不依赖闭源栈的情况下用云上 TPU 从零训练有竞争力的开放模型并降低预训练算力开销
- **关键思路：** 架构协同设计、自定义 Pallas 内核、基于 Cloud Pathways 的 14 万亿 token 预训练、在开源 MaxText 中做长上下文与多模态中期训练及 SFT，强化学习在开源 TPU 栈上进行；模型为 72.6B 参数（4.1B 激活）的混合 MoE
- **工程启示：** 采用 MoE 与自定义内核可显著降本：比稠密 Olmo 3 32B 少约 70% 预训练算力，中期训练前 OlmoBaseEval 高 7.7 分（69.1 对 61.4）
- **局限与待验证项：** 候选数据未给出训练成本绝对值、能耗与完整下游评测；强化学习仍在进行，结论尚不完整

### 2. Moloco 用无边界 Lakehouse 每天处理万亿次竞价请求

- **原标题：** How Moloco processes 1 trillion bid requests with Google Cloud’s borderless Lakehouse
- **来源：** Google Cloud Blog
- **发布时间：** 2026-12-16T17:00:00+00:00
- **原文：** https://cloud.google.com/blog/products/data-analytics/moloco-scales-data-pipelines-with-borderless-lakehouse
- **推荐理由：** 提供日均万亿请求、每小时数十 TB 遥测数据下的真实架构重构与性能优化数据
- **核心问题：** 在查询速度、流水线稳定性与存储成本间做工程权衡，避免全量原始事件入仓和过度配置算力应对内存峰值
- **关键思路：** 将上游数据流水线重构为 Apache Iceberg Lakehouse，配合 Google Cloud 无边界 Lakehouse 与 Cloud Storage，用 BigQuery 和 Managed Service for Apache Spark 等无服务器引擎激活数据
- **工程启示：** 平均流水线运行时间降低 65%（部分关键负载达 80%），消除 OOM 作业失败，并使全量未采样数据可用
- **局限与待验证项：** 候选数据未说明迁移成本、数据一致性细节与具体查询负载特征，收益可迁移性有限

### 3. 在 Merck 构建可组合的临床数据层

- **原标题：** How we built a composable clinical data layer at Merck & Co., Inc.
- **来源：** AWS Architecture Blog
- **发布时间：** 2026-12-17T18:37:53+00:00
- **原文：** https://aws.amazon.com/blogs/architecture/how-we-built-a-composable-clinical-data-layer-at-merck-co-inc
- **推荐理由：** 展示无服务器架构如何把可复用临床数据处理能力与业务流程解耦并落地规范化提交数据集
- **核心问题：** 临床数据处理能力与具体工作流耦合难以复用，且需在数据库锁定内生成标准化提交数据集
- **关键思路：** Merck 与 AWS Professional Services 构建 Clinical Data Layer 无服务器平台，将可复用临床数据处理能力与使用它们的工作流分离，通过规范驱动的组合生成数据集
- **工程启示：** 规范驱动的组合与能力/流程解耦可在数据库锁定内生成标准化提交数据集，提升复用性与合规性
- **局限与待验证项：** 候选数据未提供吞吐量、成本、性能基准或与其他方案的对比，实际规模效益无法判断

### 4. OIDC 绑定：让 Worker 无法泄露它从未看到的令牌

- **原标题：** You can't leak an OIDC token your Worker never sees: OIDC bindings for Workers
- **来源：** Cloudflare Blog
- **发布时间：** 2026-12-16T14:00:00+00:00
- **原文：** https://blog.cloudflare.com/oidc-workers-bindings
- **推荐理由：** 给出零静态密钥、避免 OIDC JWT 与短期访问令牌暴露给代码/日志/依赖的鉴权设计
- **核心问题：** Worker 向 AWS、Google Cloud、Anthropic、OpenAI 等外部服务鉴权时，静态密钥与令牌易通过代码、日志或依赖泄露
- **关键思路：** 使用 Cloudflare Workers 的 OIDC 绑定，使 Worker 无需持有也看不到 OIDC JWT 或短期访问令牌即可完成鉴权
- **工程启示：** 通过绑定机制消除静态密钥、缩小令牌暴露面，降低凭据泄露风险并简化多服务鉴权配置
- **局限与待验证项：** 候选数据未提供性能开销、令牌刷新机制与跨服务配置细节，落地约束不明

### 5. 用 OpenTelemetry starter 与 Micrometer 为 Spring Boot 4 插桩

- **原标题：** Instrumenting Spring Boot 4 with the OpenTelemetry starter and Micrometer
- **来源：** CNCF Blog
- **发布时间：** 2026-12-17T12:30:00+00:00
- **原文：** https://www.cncf.io/blog/2026/12/17/instrumenting-spring-boot-4-with-the-opentelemetry-starter-and-micrometer
- **推荐理由：** 厘清两条不同插桩路径，帮助团队避免混用依赖与配置造成观测失效
- **核心问题：** Spring Boot 的 spring-boot-starter-opentelemetry 与社区的 opentelemetry-spring-boot-starter 走不同插桩路径，混用会导致配置冲突或观测缺失
- **关键思路：** 对比两条插桩路径并提出先选定其一再配置依赖与属性；在 Spring 管理的可观测性体系中用 Micrometer Observation 做应用级操作插桩
- **工程启示：** 部署前明确选择单一插桩起点，并用 Micrometer Observation 统一应用侧指标与追踪语义，减少重复或冲突配置
- **局限与待验证项：** 候选数据仅给出要点摘要，缺少具体配置示例、版本兼容性说明与性能开销数据

## AI 前沿 专业文章 Top 5

### 1. 睡眠研究中认知障碍筛查方法的系统比较

- **原标题：** Comparing approaches to screening for cognitive impairment during sleep studies in the George B. Moody PhysioNet Challenge 2026
- **来源：** arXiv AI
- **发布时间：** 2026-12-17T18:15:51+00:00
- **原文：** https://arxiv.org/abs/2612.29308v1
- **推荐理由：** 对 41 份参赛方案做代码级追踪与统一评测，给出架构选择与性能差异的量化证据
- **核心问题：** 如何基于多导睡眠图预测 1 至 6 年后的轻度认知障碍、阿尔茨海默病或痴呆，并比较不同建模选择的影响
- **关键思路：** 用年龄条件 AUROC 在留出机构数据上评测；借助大模型辅助并人工核验追踪训练与推理代码，用 26 项评分表记录架构、训练目标、信号与标注输入及人口统计特征；五类架构分类法解释了 26% 的性能排名方差
- **工程启示：** 统一数据与评测使建模选择可横向比较；代码级追踪加人工核验为可复现的方法学审计提供可借鉴流程
- **局限与待验证项：** 候选数据在 profiled 70 处截断，未给出完整结论；结果基于特定留出机构，泛化性有限

### 2. Iditarod：什么才是好的分布式追踪表示

- **原标题：** Iditarod: What Makes a Good Distributed Trace Representation?
- **来源：** arXiv AI
- **发布时间：** 2026-12-17T16:57:35+00:00
- **原文：** https://arxiv.org/abs/2612.29133v1
- **推荐理由：** 首个面向真实数据的分布式追踪表示学习多任务基准，数据来自 Datadog 与 Uber 生产系统，工程相关性强
- **核心问题：** 分布式追踪图对运维、安全与性能调试至关重要，却缺乏机器学习领域的系统化表示学习基准
- **关键思路：** 构建 Iditarod 多任务基准，含来自 Datadog 内部系统的 318 万条追踪及 Uber 追踪语料子集；四项任务评估两个互补维度：通过两项内在任务检验是否保留单条追踪关键属性，以及为下游应用提供高效可用的嵌入
- **工程启示：** 为追踪异常检测、性能优化与调试的表示模型提供可量化、贴近生产的评测框架，便于模型选型与对比
- **局限与待验证项：** 候选数据未给出各任务具体指标、基线结果与标注细节，模型表现的可比性需查原文

## 数据源状态

- `ACM Queue`：HTTP Error 410: Gone
