# 架构迭代日志

记录每次对「AI 时代数字化全技术栈 · 全景架构」的细化迭代，供每日/每周阶段衔接，避免重复细化同一处。

| 日期 | 类型 | 细化层级 | 新增模块 | 修正 | commit | 备注 |
|---|---|---|---|---|---|---|
| 2026-12-04 | 每日 #1 | L3（新增 3.5 子层） | 10 | 1 | 0fee09c | 先进封装与 Scale-up 互连：CoWoS / Chiplet / UCIe 3.0 / CoPoS；NVLink 5-6 / UALink / 灵衢 UB / OCP ESUN；整机柜交付 / Neocloud |
- 2026-12-05 下钻细化（用户请求）：补齐 67 个空模块（子能力 3–4 项 + 代表方案 2–4 个）；层级条/分组标题支持点击折叠；模块详情新增子能力筛选；修正 ATH 误标为 ACP/AG-UI。
- 2026-12-05 架构迭代（第 2/7 次）：细化 L1 数字孪生与仿真（+物理引擎、+Sim2Real）、L8 身份与安全（+Agent 身份 NHI、+策略即代码新分组）；新增 4 模块，修正 0 处；commit a2ba11b。
- 2026-12-06 架构迭代（第 3/7 次）：细化 L7 AI 工程（+Agent 沙箱与代码执行，新增「Agent 运行时与基础设施」分组）、L10 交互（+GUI Agent 计算机使用智能体）；新增 2 模块，修正 0 处；补 L7/L10 总览卡；commit 9db9478。
| 2026-12-07 | 每日 #4 | L6（6.3 推理优化 / 6.5 安全与对齐） | 6 | 0 | ba18c3b | 6.3 新增「分布式解耦推理」分组（PD 分离 / 专家并行 EP / KV Cache 分层）；6.5 新增「Agent 与内容安全」分组（提示注入防御 / 内容水印与溯源 / 模型权重供应链安全）；每个模块配 3 项子能力与代表方案，L6 总览补 2 张卡 |
| 2026-12-08 | 每日 #5 | L2.2 承载网与高速互联 / L3.2 存储层次 | 5 | 3 | 2cdda92 | L2.2 新增「Scale-up 与光互连」分组（UALink 200G 1.0 / CPO 共封装光学 / OCS 光路交换），修正 NVLink 为 4/5/6 三代（900GB/s→1.8→3.6TB/s，NVL72 260TB/s）与 UEC 1.0（2025-06-11 发布）；L3.2 新增「内存墙突破」分组（近存计算 PIM / HBF 高带宽闪存），修正 HBM 模块为 HBM4/HBM4E（12 层 36GB、>2.8TB/s、48GB 送样）与 CXL 4.0（128GT/s、Bundled Port 约 1.5TB/s）；L2/L3 总览各补 1 张卡，模块卡 237→242 |
| 2026-12-09 | 每日 #6 | L7.3 标准协议 | 5（净增 4） | 3 | 6ad4e42 | 重构为「工具与上下文接入 / 智能体协作 / 支付与商业 / 客户端与界面交互」四组：新增 AP2 v0.2（FIDO 托管）、x402 v2（LF x402 Foundation）、ACP（Zed，ACP Registry）、AG-UI 1.0、A2UI 1.0，拆分原 ATH 合并项；修正 MCP 规范至 2026-07-28 无状态版与 AAIF 治理、A2A 至 v1.0.1/AAIF；模块卡 242→246，L7 总览「协议标准」卡补 AP2/x402/ACP/AG-UI/A2UI |
| 2026-12-10 | 每日 #7（收官） | L6.1 基础模型族 / L7.4 MLOps/LLMOps | 3 | 4 | c592ad5 | L6.1 世界模型补 Genie 4、HY-World 2.0、Cosmos 3 并修正 3 处错误归属（Marble 属 World Labs 闭源商用、混元版本更正为 HY-World 2.0、移除错误 GitHub 链接与「Atlas」）；L7.4 新增「可观测与评测（AgentOps）」分组，含 LLM/Agent 追踪（OTel GenAI、Langfuse、Phoenix、LangSmith）、AI 网关与模型路由（LiteLLM、Portkey、Cloudflare）、Agent 评测与回归（Inspect AI、DeepEval、Braintrust）；累计 77 分组、249 模块卡 |
| 2026-12-17 | 周迭代 #1（第 8 次起） | L5.1 数据湖仓与语义层 / L5.3 特征与记忆 / L4.1 系统软件 / L4.2 数据库 | 12 | 4 | 33ab656 | 避开前 7 次每日已细化的 L1/L2.2/L3.2/L3.5/L6/L7/L8，转攻数据与基础软件：5.1 新增「语义层与数据智能体」（语义层 / 受控 NL2SQL 数据 Agent / MCP 数据服务端）与「开放表格式与开放目录」（Iceberg v3 / DuckLake 1.0 / Iceberg REST 目录 Polaris·UC OSS）；5.3 新增「智能体记忆与上下文存储」（分层记忆 / BM25+向量+Rerank 混合检索）；4.1 新增「AI 原生运行时与调度」（K8s DRA / InferencePool+EPP 推理网关 / CoCo 机密容器 / Kueue 批调度）；修正 4 处：向量库模块口径与 Milvus 3.0.3、Qdrant 1.20、补 pgvector 0.8.7。模块卡 249→261，分组 77→81，新增 2 张总览卡（L5/L4）。 |
