# 05. 金融大模型 (FinLLM) 学术论文与权威 Benchmarks

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-quant-finance-skills/#cat=finllm-papers-benchmarks) · [📥 待补充留空区](../BACKLOG.md)

> 系统收录 22 项经 arXiv 与 GitHub 核实的金融大模型 (FinLLM) 奠基论文、GRPO 推理基座、财报问答基准、量化多智能体交易架构及 2025–2026 无污染实盘评测基准，覆盖从静态金融 NLP 到 Agentic Quant 全链路。

**本专题统计**：收录 **19** 条精选资源 ｜ GitHub 累计 **5,332** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

## 金融大模型 (FinLLM) 演进脉络与基准全景

金融大模型与量化 Agent 领域已清晰演进出三个代际：**第一代（2021–2023）**以 FinQA 数值问答基准与 BloombergGPT、FinGPT、PIXIU 为标志，验证了领域预训练与 LoRA 轻量微调的可行性；**第二代（2024）**转向多智能体交易协作与全景能力评测，TradingAgents、FinMem、FinAgent、FinCon 模拟真实资管团队分工，FinanceBench 与 FinBen 则补齐开卷财报检索与多任务对齐；**第三代（2025–2026）**迈入强化学习推理与无污染实盘验证阶段，Fin-R1 与 DianJin-R1 借助 SFT+GRPO 让 7B 级模型具备高性价比财报推演能力，R&D-Agent-Quant 打通因子挖掘与模型训练闭环，StockBench、FINSABER 与 LiveTradeBench 直击数据泄漏与回测过拟合痛点。

### 核心选型对比
- **财报 RAG 与投研助手评测**：优先采用 **FinanceBench** 与 **DocFinQA** 验证超长文档提取与抗幻觉能力，再结合 **Vals AI Finance Agent Benchmark** 与 **BizFinBench** 评测多工具调用及中文业务适配度。
- **低成本私有化基座模型**：切忌盲目从头预训练，应优先在 **Fin-R1**、**DianJin-R1** 或 **FinGPT** 数据流水线上结合机构专有研报做轻量微调，平衡推理精度、数据隐私与延迟成本。
- **量化交易与因子研发 Agent**：中低频基本面择时重点借鉴 **TradingAgents** 与 **FinCon** 的多空辩论和风控审查范式；系统化因子研发首选 **R&D-Agent-Quant (RD-Agent(Q))** 对接 Qlib；策略验证必须过 **FINSABER** 跨周期大样本检验，再接入 **StockBench / LiveTradeBench** 做无污染样本外跟踪。

### 实战落地与避坑要点
1. **严防前视偏差与数据污染**：大模型预训练语料包含海量历史行情与财报，静态历史回测极易虚高，必须采用滚动时间切分、跨牛熊宽标的池及实时流式评测。
2. **杜绝“裸模型直出实盘指令”**：生产环境应让 FinLLM 专注信号抽取、因子假设生成与风控复核，仓位优化与交易执行交由确定性量化引擎，并强制计入滑点、手续费与流动性上限。
3. **锚定高 ROI 变现闭环**：多智能体多轮辩论的 Token 与时延开销高昂，不适合超高频套利；商业落地最稳健的路径是机构投研 Copilot、量化因子研发提效以及自动化合规审计。

## ⚡ 实操落地路线

1. 1. 明确业务场景定位：区分“财报投研问答 / RAG 助手”、“中低频多智能体基本面决策”还是“量化因子与模型自动研发”，避免混用评测标准。
2. 2. 建立静态能力基线：使用 FinBen 与 FinanceBench / DocFinQA 对候选通用大模型及开源金融推理模型（如 Fin-R1、DianJin-R1）做财报抽取、数值计算与抗幻觉横向打分，中文业务加测 BizFinBench。
3. 3. 选型与搭建 Agent 架构：投研检索类参考 Vals AI Finance Agent Benchmark 接入 SEC/财报与计算器工具；策略研发类优先部署 microsoft/RD-Agent 对接 Qlib 跑因子-模型协同闭环，择时辩论类参考 TradingAgents 或 FinCon 构建风控约束节点。
4. 4. 执行防泄漏与跨周期压力测试：将策略接入 FINSABER 验证跨十年牛熊与宽标的池下的稳健性，显式扣减滑点、手续费与冲击成本，彻底排查幸存者偏差与前视偏差。
5. 5. 样本外实时仿真与灰度上线：接入 StockBench 或 LiveTradeBench 范式的实时流式数据开展 1~3 个月样本外模拟盘观察，核验最大回撤、Sortino 比率及 Token 延迟成本达标后再以确定性风控网关小仓位上线。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
    A["金融基座与推理模型 (BloombergGPT / FinGPT / Fin-R1 / DianJin-R1)"] --> B["财报与综合评测基准 (FinQA / DocFinQA / FinanceBench / FinBen)"]
    A --> C["量化多智能体架构 (TradingAgents / FinMem / FinAgent / RD-Agent)"]
    B --> D["工具增强投研 Agent 基准 (Vals Finance Agent / BizFinBench)"]
    C --> E["无污染长周期与实盘评测 (StockBench / FINSABER / LiveTradeBench)"]
    D --> F["标准化选型与合规上线 (Open FinLLM Leaderboard)"]
    E --> F
```

## 📚 精选索引表（共 19 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**FinMem**](https://github.com/pipiku915/FinMem-LLM-StockTrading) | 量化多智能体与策略研发论文 | `Paper/Benchmark` | 必看核心 | ⭐ 977<br><sub>2024-08-18</sub> | 分层记忆增强型 LLM 股票交易智能体经典论文（arXiv:2311.13743），奠定了量化 Agent 长期记忆检索、时间衰减加权与交易反思架构基础。<br><sub>💡 设计模仿人类认知的分层记忆系统（浅/中/深层记忆衰减机制）与可定制风险偏好画像（Character Design），支持从历史盈亏中持续反思并动态调整持仓逻辑。</sub> | `git clone https://github.com/pipiku915/FinMem-LLM-StockTrading，准备历史价量…` |
| 2 | [**PIXIU (FinMA & FLARE)**](https://github.com/The-FinAI/PIXIU) | 金融基础与推理大模型 | `Paper/Benchmark` | 必看核心 | ⭐ 898<br><sub>2026-10-08</sub> | NeurIPS 收录的综合性开源金融大模型框架（arXiv:2306.05443），集指令数据集 FIT、金融基座模型 FinMA 与统一评估套件于一体。<br><sub>💡 开源了 13.6 万条金融指令微调数据集（FIT）、基于 LLaMA 微调的 FinMA 系列金融大模型，以及多任务金融评测基准套件 FLARE。</sub> | `git clone https://github.com/The-FinAI/PIXIU，可直接加载 Hugging Face 权重 Fi…` |
| 3 | [**FinQA**](https://github.com/czyssrs/FinQA) | 财报推理与综合评测基准 | `Paper/Benchmark` | 必看核心 | ⭐ 421<br><sub>2022-06-06</sub> | EMNLP 2021 经典金融数值推理基准与论文（arXiv:2109.00122），开创了基于上市公司财报文本与表格进行多步算术推理的评测范式。<br><sub>💡 由金融专业人士基于标普 500 上市公司年报标注 8,281 条问答及可执行数值推理程序（DSL），成为检验大模型表文混合算术与财务指标推演能力的金标准。</sub> | `git clone https://github.com/czyssrs/FinQA，使用 dataset/ 下训练与测试集，通过代码评测…` |
| 4 | [**FinanceBench**](https://github.com/patronus-ai/financebench) | 财报推理与综合评测基准 | `Paper/Benchmark` | 必看核心 | ⭐ 408<br><sub>2024-12-03</sub> | Patronus AI 推出的工业级开卷金融问答基准（arXiv:2311.11944），揭示通用大模型在真实 SEC 财报问答中的高频幻觉与拒答不足问题。<br><sub>💡 精选真实上市公司 10-K、10-Q、8-K 与业绩公告构建开卷问答集，覆盖指标计算、跨期对比与事实核验，成为工业界金融 RAG 抗幻觉评测事实标准。</sub> | `git clone https://github.com/patronus-ai/financebench，直接复用开源标注样本集与对应…` |
| 5 | [**StockBench**](https://github.com/ChenYXxxx/stockbench) | 无污染实盘与 Agent 评测基准 | `Paper/Benchmark` | 必看核心 | ⭐ 191<br><sub>2025-10-28</sub> | 2025 年无污染股票交易 Agent 评测基准与论文（arXiv:2510.02209），直面“大模型是否真能在真实市场稳定盈利”的核心命题，暴露多数模型跑输大盘的真实瓶颈。<br><sub>💡 构建无数据污染的真实多月连续交易环境，Agent 按日接收行情、基本面与新闻流做出买卖持仓决策，以累计收益、最大回撤与 Sortino 比率严格对标买入持有基线。</sub> | `git clone https://github.com/ChenYXxxx/stockbench，并参考项目主页 https://sto…` |
| 6 | [**ConvFinQA**](https://github.com/czyssrs/ConvFinQA) | 财报推理与综合评测基准 | `Paper/Benchmark` | 必看核心 | ⭐ 129<br><sub>2022-11-09</sub> | EMNLP 2022 多轮对话金融数值推理基准（arXiv:2210.03849），模拟分析师与系统的连续追问过程，检验模型跨轮次复合计算稳定性。<br><sub>💡 将单轮财务问答扩展为多轮对话式数值推理链，精准考察模型在长对话上下文中指代消解、中间结果复用与连续财务建模的能力。</sub> | `git clone https://github.com/czyssrs/ConvFinQA，加载 data/ 下多轮对话财报数据集并接入…` |
| 7 | [**FinBen**](https://github.com/The-FinAI/FinBen) | 财报推理与综合评测基准 | `Paper/Benchmark` | 必看核心 | ⭐ 19<br><sub>2026-10-08</sub> | The FinAI 打造的超大规模全景金融大模型评测套件（arXiv:2402.12659），也是 PIXIU 基准的全面升级版，覆盖最广的金融任务谱系。<br><sub>💡 整合涵盖信息抽取、文本分析、问答、文本生成、风险管理、市场预测与决策在内的几十个金融子数据集，深度集成 lm-evaluation-harness 实现一键复现。</sub> | `git clone https://github.com/The-FinAI/FinBen，按文档配置 lm-evaluation-har…` |
| 8 | [**BloombergGPT**](https://arxiv.org/abs/2303.17564) | 金融基础与推理大模型 | `Paper/Benchmark` | 必看核心 | —<br><sub>2023 · Classic Mile…</sub> | 金融大模型领域的开山奠基论文（arXiv:2303.17564），首次系统验证超大规模专有金融语料与通用语料混合预训练的工程范式与评测框架。<br><sub>💡 50B 参数解码器架构，融合 3630 亿专有金融 Token（FinPile）与 3450 亿通用语料从头预训练，验证了领域混合预训练在金融情感、NER 与问答上的显著增益。</sub> | `闭源研究论文（arXiv:2303.17564），建议精读其数据配比策略、Tokenizer 设计与公开/内部双维评测方法论。` |
| 9 | [**DocFinQA**](https://arxiv.org/abs/2401.06915) | 财报推理与综合评测基准 | `Paper/Benchmark` | 必看核心 | —<br><sub>2024 · Classic Benc…</sub> | Kensho 发布的长文档金融推理基准与论文（arXiv:2401.06915），用于系统评估超长上下文窗口 LLM 与金融 RAG 检索增强管线的端到端准确率。<br><sub>💡 将原 FinQA 片段上下文拓展至完整 SEC 财报全文（单文档平均约 12.3 万词），直击真实投研中大海捞针检索与超长上下文推理衰减难题。</sub> | `查阅论文 arXiv:2401.06915，并通过 Hugging Face 直接加载数据集：datasets.load_dataset(…` |
| 10 | [**FinAgent**](https://arxiv.org/abs/2402.18485) | 量化多智能体与策略研发论文 | `Paper/Benchmark` | 必看核心 | —<br><sub>2024 (KDD) · Classi…</sub> | KDD 2024 收录的多模态工具增强金融交易基础智能体论文（arXiv:2402.18485），突破纯文本交易局限，实现图表视觉理解与反思决策协同。<br><sub>💡 首次将 K 线视觉图表、宏观新闻文本与结构化价量数据统一接入交易智能体，结合市场情报抽取、双层反思记忆模块与技术分析工具调用实现多资产泛化。</sub> | `精读 KDD 2024 论文 arXiv:2402.18485 的多模态市场情报与低/高层双反思模块设计，用于指导视觉+工具型交易 Age…` |
| 11 | [**Fin-R1**](https://github.com/SUFE-AIFLM-Lab/Fin-R1) | 金融基础与推理大模型 | `Model` | 强烈推荐 | ⭐ 824<br><sub>2025-03-27</sub> | 2025 年开源金融深度推理模型与论文（arXiv:2503.16252），将 SFT + GRPO 强化学习范式成功引入金融数值计算与合规推理领域。<br><sub>💡 基于 Qwen2.5-7B-Instruct，先通过 6 万+ 条高质量蒸馏思维链数据（Fin-R1-Data）做 SFT，再结合可验证金融任务进行 GRPO 强化学习，以 7B 轻量化体…</sub> | `git clone https://github.com/SUFE-AIFLM-Lab/Fin-R1，按仓库指引从 Hugging Fac…` |
| 12 | [**DianJin-R1 (通义点金)**](https://github.com/aliyun/qwen-dianjin) | 金融基础与推理大模型 | `Model` | 强烈推荐 | ⭐ 651<br><sub>2026-11-09</sub> | 阿里云通义点金开源的金融推理模型家族与评测体系，面向中英文复杂财务计算、风控合规审查与多模态财报文档解析场景。<br><sub>💡 配套论文 DianJin-R1（arXiv:2504.15716）采用结构化思维链与双奖励 GRPO 强化学习强化财务计算与合规校验；延伸工作 DianJin-OCR-R1（arXiv:2…</sub> | `访问 https://github.com/aliyun/qwen-dianjin 及 Hugging Face 组织 DianJin 获…` |
| 13 | [**Finance Agent Benchmark (Vals AI)**](https://github.com/vals-ai/finance-agent) | 无污染实盘与 Agent 评测基准 | `Paper/Benchmark` | 强烈推荐 | ⭐ 176<br><sub>2026-11-26</sub> | Vals AI 开源的工具调用型金融投研 Agent 基准与论文（arXiv:2508.00828），衡量前沿大模型在真实检索、多步推演与端到端财务分析上的生产力上限。<br><sub>💡 配套论文（arXiv:2508.00828）模拟真实投行与买方分析师工作流，让 Agent 自主调用 SEC EDGAR 财报检索、网页搜索与 Python 计算工具完成复杂财务归因与研究…</sub> | `git clone https://github.com/vals-ai/finance-agent，配置 SEC 检索、SerpAPI…` |
| 14 | [**BizFinBench**](https://github.com/HiThink-Research/BizFinBench) | 财报推理与综合评测基准 | `Paper/Benchmark` | 强烈推荐 | ⭐ 173<br><sub>2026-05-01</sub> | 2025 年 ICML 收录的业务驱动型中英双语金融评测基准（arXiv:2505.19457），着重检验大模型在真实券商、资管与投顾工作流中的可用性。<br><sub>💡 面向真实商业金融场景构建中英双语评测集，涵盖数值计算、逻辑推理、信息抽取、预测识别与知识问答五大维度，并提出 IteraJudge 降低 LLM 自动评判偏差。</sub> | `git clone https://github.com/HiThink-Research/BizFinBench，加载双语任务集并配置…` |
| 15 | [**FINSABER**](https://github.com/waylonli/FINSABER) | 无污染实盘与 Agent 评测基准 | `Paper/Benchmark` | 强烈推荐 | ⭐ 155<br><sub>2026-09-17</sub> | KDD 收录的长周期严谨 LLM 量化投资回测框架与论文（arXiv:2505.07078），系统祛除短窗口择时论文的过拟合幻觉，提供机构级回测验证基线。<br><sub>💡 针对现有论文样本短、挑选牛股的幸存者偏差与数据窥探问题，构建跨越数十年长周期与宽标的池的严谨回测框架，显式纳入滑点、流动性上限与交易手续费约束。</sub> | `git clone https://github.com/waylonli/FINSABER，将待测 LLM 择时或选股策略接入回测引擎，…` |
| 16 | [**FinCon**](https://github.com/The-FinAI/FinCon) | 量化多智能体与策略研发论文 | `Paper/Benchmark` | 强烈推荐 | ⭐ 76<br><sub>2026-10-08</sub> | NeurIPS 2024 收录的层级化金融多智能体系统（arXiv:2407.06567），用低成本的语言概念强化替代昂贵参数微调，实现策略自我迭代。<br><sub>💡 采用“基金经理-多领域分析师”层级组织，独创概念级语言强化机制（CVRF），通过周期性盈亏复盘提炼投资信念并自上而下更新风险控制策略，兼顾单股交易与组合管理。</sub> | `查阅 NeurIPS 2024 论文 arXiv:2407.06567 与仓库 https://github.com/The-FinAI/…` |
| 17 | [**InvestorBench**](https://github.com/felis33/INVESTOR-BENCH) | 无污染实盘与 Agent 评测基准 | `Paper/Benchmark` | 强烈推荐 | ⭐ 36<br><sub>2025-09-13</sub> | ACL 收录的跨资产金融投资决策智能体基准与论文（arXiv:2412.18174），提供标准化沙箱对比不同基座模型在股票、加密与 ETF 市场中的策略表现。<br><sub>💡 构建覆盖单股、加密货币与 ETF 三大资产类别的统一决策沙箱，横向系统评测十余种开源/闭源大模型作为单智能体底座的收益风险比与泛化稳定性。</sub> | `git clone https://github.com/felis33/INVESTOR-BENCH，按仓库配置多市场历史数据集与 LL…` |
| 18 | [**Open FinLLM Leaderboard**](https://github.com/Open-Finance-Lab/FinLLM-Leaderboard) | 权威评测榜单与社区枢纽 | `Platform` | 强烈推荐 | ⭐ 27<br><sub>2026-03-01</sub> | 社区驱动的开源金融大模型与金融 Agent 实时评测平台及代码库，提供跨开源与闭源模型的标准化横向追踪与选型参考。<br><sub>💡 依托 ACM ICAIF 等金融 AI 学术与工业社区共建，面向零样本与代理化金融任务提供公开透明的持续榜单评测，涵盖文档分析、信贷风控、预测及 FinAgent 行为评估。</sub> | `访问 https://github.com/Open-Finance-Lab/FinLLM-Leaderboard 及 Hugging F…` |
| 19 | [**LiveTradeBench**](https://github.com/ulab-uiuc/live-trade-bench) | 无污染实盘与 Agent 评测基准 | `Paper/Benchmark` | 前沿追踪 | ⭐ 171<br><sub>2026-02-17</sub> | UIUC 推出的实时流式跨市场 LLM 交易评测框架与论文（arXiv:2511.03628），代表 2025–2026 量化 Agent 评测从历史回测迈向实时样本外（Live Out-of-Sample）的新标杆。<br><sub>💡 摒弃易受数据泄漏影响的静态回测，采用实时流式行情与新闻驱动，跨美股资产配置与 Polymarket 预测市场评估 LLM 交易智能体在真实未来不确定性下的序贯决策能力。</sub> | `git clone https://github.com/ulab-uiuc/live-trade-bench，接入实时行情与预测市场数据…` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] 2026–2027 样本外实时流式多市场交易评测（跨美股、A股、加密永续合约与预测市场）的持续演进与防泄漏协议标准化
- [ ] 融合视觉图表、财报 PDF 版面与实时订单簿数据的多模态金融推理模型（如 DianJin-OCR-R1 后续演进）
- [ ] 基于强化学习（GRPO / RLVR）在可验证金融计算与合规规则上的小参数端侧金融推理模型突破
- [ ] 量化因子挖掘与模型架构协同进化（Factor-Model Co-Optimization）在实盘高换手与容量约束下的衰减监控基准
- [ ] 金融 Agent 的可信度、合规审计、反幻觉与对抗鲁棒性专项评测体系（Trustworthy FinAgent Benchmarks）
- [ ] 结合 MCP 工具生态与实时 SEC/财报/行情数据库的长程 Deep Research 投研 Agent 端到端评估榜单

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
