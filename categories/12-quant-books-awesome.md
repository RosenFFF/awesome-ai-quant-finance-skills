# 12. 量化经典书单、学习路线与高星 Awesome 合集

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-quant-finance-skills/#cat=quant-books-awesome) · [📥 待补充留空区](../BACKLOG.md)

> 全面收录量化金融与算法交易领域最高星 GitHub Awesome 导航合集、经典名著官方/社区配套代码库、权威自学书单与公开讲义、量化求职面试题库，以及 2025–2026 前沿 FinLLM、金融多智能体与 MCP 生态导航资源，构建从数理编程筑基到实盘投研与 AI 量化升级的完整学习地图。

**本专题统计**：收录 **18** 条精选资源 ｜ GitHub 累计 **42,217** Stars ｜ 预留追踪槽位 **7** 个

## 🧭 专题深度综述与选型指南

### 量化学习与开源导航生态全景

量化金融知识体系横跨随机微积分、统计套利、高性能工程与金融机器学习。GitHub 高星 Awesome 合集与经典名著配套代码库构成了当前最高效的自学与选型基座。按演进阶段可分为四大板块：**综合总目录**（以 `awesome-quant`、`awesome-systematic-trading` 为双雄，覆盖全语言工具链与多资产回测）、**名著工程复现**（以 `machine-learning-for-trading`、`py4fi`、`PySystemTrade` 与 AFML 生态为核心，打通理论与代码）、**学院与路线基座**（QuantStart 书单、QuantEcon 与 Quantopian 历史讲义），以及 **2025–2026 AI/LLM/Agent 前沿目录**（覆盖 FinLLMs、多智能体交易、金融 MCP 服务器与 Agent Skills）。

### 核心选型对比与路线建议

- **零基础与转行入门**：优先以 QuantStart 书单建立全局视野，配合 `QuantEcon/lecture-python-programming` 与 `yhilpisch/py4fi2nd` 补齐 Python 数值计算与资产定价基础。
- **策略研发与系统化交易**：期货与多资产 CTA 首选 Rob Carver 的 `pst-group/pysystemtrade`；股票与多因子机器学习首选 Stefan Jansen 的 `stefan-jansen/machine-learning-for-trading`（150+ 端到端 Notebook）。
- **金融机器学习进阶**：精读 Marcos López de Prado《Advances in Financial Machine Learning》时，优先使用免费开源的 `BlackArbsCEO/Adv_Fin_ML_Exercises` 动手复现三重障碍标注（Triple-Barrier）与净化交叉验证。
- **2025–2026 AI 量化升级**：通过 `awesome-ai-in-finance`、`Awesome_AI4Finance`、`awesome-finance-mcp` 与 `awesome-trading-agents` 快速接入研报解析、财报 RAG 与实时行情 MCP 工具链。

### 实战变现与核心避坑要点

1. **警惕许可协议陷阱**：`hudson-and-thames/mlfinlab` 已全面转为商业专有许可（All Rights Reserved），个人学习或中小团队切勿未经授权直接用于商业实盘，应优先参考开源习题库自研核心模块。
2. **杜绝“松鼠症”与回测幻觉**：切忌只收藏书单和 Star 仓库而不复现代码；回测务必防范幸存者偏差、前视偏差与多重检验过拟合，坚持样本外走步验证（Walk-Forward）与纸面交易（Paper Trading）。
3. **LLM 实盘合规与可信边界**：大模型在非结构化财报、情绪与因子挖掘环节变现效率极高，但在直接下单执行中存在幻觉与延迟风险，须结合 `awesome-financial-llm-trustworthiness-benchmarks` 设定严格的风控护栏。

## ⚡ 实操落地路线

1. 明确目标赛道（股票多因子、期货 CTA、衍生品定价或 AI 投研），以 QuantStart 书单与 awesome-quant 建立技能树与工具基线。
2. 用 4–6 周完成 QuantEcon Python 讲义与 `yhilpisch/py4fi2nd` 核心代码演练，掌握向量化数值计算、时间序列统计与基础定价模型。
3. 选定 1 个核心实战代码库深度吃透：系统化期货选 `pst-group/pysystemtrade`，机器学习策略选 `stefan-jansen/machine-learning-for-trading`，并亲手复现至少 3 条完整策略流水线。
4. 研读《Advances in Financial Machine Learning》并用 `BlackArbsCEO/Adv_Fin_ML_Exercises` 落地防过拟合检验（净化交叉验证、样本权重与样本外 Walk-Forward 评估）。
5. 结合 2025–2026 AI 生态（`awesome-finance-mcp`、`awesome-trading-agents`、`Awesome_AI4Finance`）搭建自动化研报/情绪增强流水线，先通过可信度评测与至少 3 个月模拟盘验证，再小资金实盘迭代或冲刺量化面试。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
  A["1. 数理与编程筑基 (QuantEcon/py4fi)"] --> B["2. 书单与全景导航 (QuantStart/awesome-quant)"]
  B --> C["3. 书籍工程实战 (ML4T/PySystemTrade)"]
  C --> D["4. 金融ML防过拟合 (AFML/Triple-Barrier)"]
  D --> E["5. AI与Agent量化升级 (FinLLMs/MCP/Skills)"]
  E --> F["6. 实盘风控与求职面试 (Paper Trading/Interview)"]
```

## 📚 精选索引表（共 18 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**Awesome Systematic Trading**](https://github.com/paperswithbacktest/awesome-systematic-trading) | 系统化交易导航库 | `Awesome List` | 必看核心 | ⭐ 16.7k<br><sub>2026-12-28</sub> | 专注系统化交易与量化投资的高星精选合集，完整覆盖多资产交易框架、策略研究文献、另类数据接口、风险管理与实战书单。<br><sub>💡 约 16.7k Stars；偏重实盘与策略研发视角，收录股票、期货、期权、外汇与加密货币全资产类别的回测框架、Alpha 策略合集、另类数据、券商 API 及专业博客。</sub> | `按资产类别与策略研发环节（数据→研究→回测→执行→风控）逐栏筛选开源组件与经典读物。` |
| 2 | [**Python for Finance 官方配套代码库（py4fi）**](https://github.com/yhilpisch/py4fi2nd) | 经典书籍配套代码库 | `GitHub Repo` | 必看核心 | ⭐ 2.30k<br><sub>2025-06-06</sub> | Yves Hilpisch 经典著作《Python for Finance》的官方代码库，是金融背景转量化编程与工程师进入数据驱动金融领域的必读入门实战代码集。<br><sub>💡 O'Reilly 量化畅销书《Python for Finance》官方配套 Notebook 仓库（另有新版 `yhilpisch/py4fi3rd`），从 NumPy/Pandas 金…</sub> | `克隆仓库并启动 Jupyter Lab，配合《Python for Finance》教材按章节完成金融数据分析、随机模拟与交易原型练习。` |
| 3 | [**Adv_Fin_ML_Exercises（AFML 开源习题复现库）**](https://github.com/BlackArbsCEO/Adv_Fin_ML_Exercises) | 经典书籍配套代码库 | `GitHub Repo` | 必看核心 | ⭐ 2.00k<br><sub>2022-12-08</sub> | 社区高星维护的《Advances in Financial Machine Learning》开源习题解与实验笔记本库，帮助读者零成本动手复现书中的核心算法。<br><sub>💡 作为商业化 MlFinLab 的极佳免费开源学习搭档，完整提供 AFML 各核心章节习题的实验性 Python 脚本与 Notebook，涵盖金融数据结构、三重障碍标注与样本权重。</sub> | `克隆仓库并在本地 Python 环境中配合原著逐章精读、运行与改写习题代码，夯实金融机器学习底层实现能力。` |
| 4 | [**Awesome AI4Finance**](https://github.com/AI4Finance-Foundation/Awesome_AI4Finance) | AI 与大模型金融导航 | `Awesome List` | 必看核心 | ⭐ 359<br><sub>2026-12-28</sub> | AI4Finance 基金会官方开源金融 AI 总索引，全面覆盖金融强化学习、开源金融大语言模型与多智能体金融工程生态。<br><sub>💡 由知名开源组织 AI4Finance 基金会官方维护，串联 FinGPT（开源金融大模型）、FinRL（金融深度强化学习）与 FinRobot（多智能体金融分析平台）等核心开源项目与配套教…</sub> | `以此仓库为入口进入 AI4Finance 全家桶，配合官方 Colab Notebook 和论文复现代码快速上手金融 RL 与 FinLL…` |
| 5 | [**QuantEcon Python 量化经济与金融开源讲义**](https://github.com/QuantEcon/lecture-python-programming) | 开源教材与讲义 | `Guide` | 必看核心 | ⭐ 81<br><sub>2026-12-24</sub> | 享誉全球高校与央行的开源计算经济与量化金融教学体系，以严谨的数学推导结合可运行 Python 代码，覆盖数值方法、时间序列、动态规划与现代金融计算。<br><sub>💡 由诺贝尔经济学奖得主 Thomas Sargent 与 John Stachurski 联合发起，免费开源提供高质量 Python/Julia 量化经济与计算金融交互式讲义，近年已新增 J…</sub> | `直接在 quantecon.org 在线阅读交互式教材，或克隆 `QuantEcon/lecture-python-programming…` |
| 6 | [**QuantStart 量化金融书单与全栈学习指南**](https://www.quantstart.com) | 学习路线与经典书单 | `Guide` | 必看核心 | —<br><sub>量化自学黄金标杆</sub> | 由 Michael Halls-Moore 打造的经典量化自学门户与阅读书单体系，系统规划软件工程师与理工科学习者转行 Quant 所需的数学、编程、衍生品与策略开发路径。<br><sub>💡 业界传阅最广的自学书单与职业路线图之一，按市场直觉与金融文化、量化交易策略、随机微积分与衍生品定价、C++/Python 编程四条主线系统编排，并配套开源事件驱动回测框架 `mhallsm…</sub> | `访问 QuantStart 官网按主题（Python、C++、Mathematical Finance、Algorithmic Tradi…` |
| 7 | [**MlFinLab（《Advances in Financial Machine Learning》工程库）**](https://github.com/hudson-and-thames/mlfinlab) | 经典书籍配套代码库 | `GitHub Repo` | 强烈推荐 | ⭐ 5.00k<br><sub>2023-10-02</sub> | Hudson & Thames 打造的金融机器学习专业库，将《金融机器学习之进展》中的数据结构、标注、特征与防回测过拟合方法论工程化落地。<br><sub>💡 系统工程化实现了 Marcos López de Prado《Advances in Financial Machine Learning》及《Machine Learning for A…</sub> | `机构或商业用户需向 Hudson & Thames 购买商业/企业许可后通过授权通道安装；个人自学者可先查阅文档理念并结合开源复现库动手编…` |
| 8 | [**Awesome Quant Machine Learning Trading**](https://github.com/grananqvist/Awesome-Quant-Machine-Learning-Trading) | 机器学习量化导航库 | `Awesome List` | 强烈推荐 | ⭐ 4.19k<br><sub>2025-05-21</sub> | 专注机器学习与深度学习驱动的量化及算法交易资源精选列表，汇总核心开源库、论文、数据集与实践教程。<br><sub>💡 精准聚焦传统统计量化向机器学习/深度学习转型的核心痛点，分类整理预测建模框架、特征工程文献、高频与另类数据建模教程。</sub> | `适合具备基础量化回测经验的开发者按“机器学习/深度学习/预测建模”主题检索论文与工具包。` |
| 9 | [**PySystemTrade（《Systematic Trading》官方开源实盘框架）**](https://github.com/pst-group/pysystemtrade) | 经典书籍配套代码库 | `GitHub Repo` | 强烈推荐 | ⭐ 3.74k<br><sub>2026-11-02</sub> | 前 AHL 对冲基金经理 Rob Carver 著作《Systematic Trading》与《Leveraged Trading》的官方开源 Python 系统化期货回测与实盘交易框架。<br><sub>💡 原 `robcarver17/pysystemtrade` 已迁移至社区组织 `pst-group` 持续维护；完整实现波动率目标仓位管理、多规则预测合成、跨品种分散化与 Interact…</sub> | `通过 Git 克隆并按官方文档配置 Python 环境与模拟行情数据，边读《Systematic Trading》边运行全链路 CTA 回…` |
| 10 | [**Quantopian Research Public 经典量化公开讲义归档**](https://github.com/quantopian/research_public) | 开源教材与讲义 | `GitHub Repo` | 强烈推荐 | ⭐ 2.92k<br><sub>2020-11-03</sub> | 传奇量化众包对冲基金 Quantopian 留下的官方公开量化教研与 Notebook 讲义归档，系统讲解时间序列、统计套利与多因子投研基础。<br><sub>💡 虽为历史归档库，但其涵盖协整配对交易、统计套利、均值方差优化、多因子检验与过拟合识别的经典量化讲义 Notebook 至今仍是量化入门者最易上手的统计学实战教材之一。</sub> | `克隆或直接在线查阅 Notebook 讲义，将其中的数据读取逻辑替换为本地 CSV 或免费行情接口即可复现经典统计套利与因子分析流程。` |
| 11 | [**Awesome Finance AI Papers**](https://github.com/junhua/awesome-finance-ai-papers) | 金融 AI 学术论文与评测 | `Paper/Benchmark` | 强烈推荐 | ⭐ 87<br><sub>2024-11-24</sub> | 面向顶会文献的金融人工智能结构化论文合集，系统梳理价格预测、风控建模与大模型金融推理等前沿研究成果。<br><sub>💡 精选 NeurIPS、KDD、AAAI、IJCAI 等顶级学术会议的金融 AI 论文，系统归类价格预测、风险建模与金融推理智能体等核心研究方向。</sub> | `用于量化研究员跟踪顶会前沿方法、撰写策略调研报告或寻找开源论文复现灵感。` |
| 12 | [**Awesome FinLLMs**](https://github.com/DataArcTech/Awesome-FinLLMs) | AI 与大模型金融导航 | `Awesome List` | 强烈推荐 | ⭐ 70<br><sub>2026-12-28</sub> | 聚焦金融领域大语言模型（FinLLMs）的中英双语开源资源索引，收录领域论文、开源权重、微调代码与评估基准。<br><sub>💡 兼顾中英文金融语境，系统汇总开源金融大模型权重、领域微调代码库、金融评测基准以及前沿学术论文，便于国内与国际团队对照选型。</sub> | `按基础模型、微调方案、评测基准与中英文代码库检索适合自建金融投研助手的开源底座。` |
| 13 | [**Awesome Finance Skills**](https://github.com/RKiding/Awesome-finance-skills) | 智能体与 MCP 金融导航 | `Awesome List` | 前沿追踪 | ⭐ 3.17k<br><sub>2026-03-29</sub> | 面向自主金融工作流的即插即用 Agent Skills 集合，覆盖情绪分析、技术指标、时序预测与自动化研报生成等核心能力模块。<br><sub>💡 以模块化“Skill”视角组织金融智能体能力，涵盖实时新闻追踪、市场情绪分析、技术指标计算、时间序列预测与研报自动生成。</sub> | `按投研任务流选取对应 Agent Skill 模板，直接集成到多智能体运行时中提升金融任务复用效率。` |
| 14 | [**Awesome Trading Agents**](https://github.com/LLMQuant/awesome-trading-agents) | 智能体与 MCP 金融导航 | `Awesome List` | 前沿追踪 | ⭐ 1.13k<br><sub>2026-11-28</sub> | 由 LLMQuant 社区维护的开源交易智能体合集，梳理基于 LLM 的自主市场研究、信号生成、交易执行与 MCP 接入项目。<br><sub>💡 精准聚焦“大模型如何自主投研与交易执行”，分类收录单/多智能体交易系统、金融 MCP 数据连接器以及可组合的交易 Agent Skills。</sub> | `作为搭建 AI 自主投研与半自动交易流水线的架构参考目录，按需组合其中的开源 Agent 与 MCP 组件。` |
| 15 | [**Awesome Finance MCP**](https://github.com/BlockRunAI/awesome-finance-mcp) | 智能体与 MCP 金融导航 | `Awesome List` | 前沿追踪 | ⭐ 279<br><sub>2026-12-14</sub> | 金融领域 Model Context Protocol (MCP) 服务器精选目录，帮助开发者将实时行情、宏观数据、财报与券商接口无缝接入 AI 智能体。<br><sub>💡 专项盘点面向 SEC 财报、Yahoo Finance、Alpaca、FRED、Polygon 等主流数据源的金融 MCP Server，解决 LLM 量化投研缺乏实时、可信结构化行情的痛…</sub> | `根据所用数据源与券商接口挑选对应 MCP Server，配置到支持 MCP 的智能体客户端或自定义投研编排流中。` |
| 16 | [**Awesome Finance Agents**](https://github.com/aowang-ai/awesome-finance-agents) | 智能体与 MCP 金融导航 | `Awesome List` | 前沿追踪 | ⭐ 105<br><sub>2026-12-27</sub> | 结构化的中英双语开源金融智能体导航库，按金融业务职能、应用场景与可靠性框架分类整理前沿项目。<br><sub>💡 提供中英双语分类，按职能场景（权益投研、组合优化、风险管理、自动化会计记账等）与可靠性维度梳理开源金融智能体项目。</sub> | `根据自身业务角色（投研、风控、组合管理或财务分析）快速匹配可落地的开源智能体参考实现。` |
| 17 | [**Awesome Financial LLM Trustworthiness Benchmarks**](https://github.com/FDU-INS/awesome-financial-llm-trustworthiness-benchmarks) | 金融 AI 学术论文与评测 | `Paper/Benchmark` | 前沿追踪 | ⭐ 4<br><sub>2026-09-17</sub> | 聚焦金融大语言模型可信度、幻觉抑制、合规对齐与安全评测的基准资源合集，助力建立可靠的 AI 金融风控防线。<br><sub>💡 直击金融大模型落地的最大瓶颈——幻觉率、合规风险与安全性评估，提供系统化的可信度评测基准与对齐研究索引。</sub> | `在将 LLM 或 Agent 引入真实投研/交易环节前，对照该库中的评测基准构建自动化回归与风控校验集。` |
| 18 | [**Awesome Quant Interview Prep（量化求职与面试准备导航）**](https://github.com/QuantBrainteasers/awesome-quant-interview-prep) | 量化求职与面试准备 | `Awesome List` | 进阶扩展 | ⭐ 40<br><sub>2026-04-15</sub> | 专注量化研究员（QR）、量化交易员（QT）与量化开发（QD）求职面试的精选备考资源导航，覆盖数理概率、衍生品直觉与编程题库。<br><sub>💡 针对对冲基金与做市商量化研发/交易员岗位，汇总概率统计、随机过程、脑筋急转弯、算法编程及经典面试书籍（如 Xinfeng Zhou《绿皮书》）备考路线。</sub> | `按数学概率、金融衍生品、C++/Python 编程与模拟题分类制定刷题计划，结合社区题库进行量化面试冲刺。` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] 金融大模型（FinLLM）与推理模型在端到端因子挖掘及多模态研报解析中的开源基准演进
- [ ] 面向实时行情、SEC 财报与券商执行接口的标准化金融 MCP Server 生态与安全沙箱规范
- [ ] 面向个人与中小团队的轻量化多智能体投研工作流（TradingAgents / FinRobot 衍生 Skills 库）
- [ ] 《Advances in Financial Machine Learning》及因果推断金融机器学习的纯开源替代工程库（MIT/Apache）
- [ ] 基于 Rust / JAX / GPU 加速的新一代开源量化教材与高性能回测教学案例（如 NautilusTrader 与 QuantEcon JAX 系列）
- [ ] 金融 AI 合规对齐、反幻觉评测与防回测过拟合自动化审计工具链
- [ ] 面向中英文双语量化学习者的交互式在线实验平台与现代量化面试题库更新

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
