# 04. AI 因子挖掘、Alpha 研究与机器学习量化

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-quant-finance-skills/#cat=ai-factor-alpha) · [📥 待补充留空区](../BACKLOG.md)

> 系统梳理 AI 驱动的量化因子挖掘、Alpha 信号研究与机器学习投研全链路开源生态，覆盖 Microsoft Qlib、RD-Agent(Q)、Alpha158/360、WorldQuant 101 Alphas、TA-Lib、Pandas-TA Classic、Alphalens Reloaded、KunQuant、FinRL 与 2025–2026 前沿 LLM/Agent 自动挖因子框架及评测基准。

**本专题统计**：收录 **21** 条精选资源 ｜ GitHub 累计 **214,354** Stars ｜ 预留追踪槽位 **7** 个

## 🧭 专题深度综述与选型指南

### 1. 范式演进：从手工公式到自演化 Agent 因子工厂
AI 量化与 Alpha 研究正经历三代范式跃迁：第一代是以 **WorldQuant 101 Formulaic Alphas**、**TA-Lib** 和 **Qlib Alpha158/360** 为代表的人工先验特征体系，依赖研究员的金融直觉与树模型（LightGBM/CatBoost）组合；第二代引入 **gplearn** 遗传规划、**AlphaGen** 强化学习与 **AlphaForge** 生成—预测网络，在公式搜索空间中自动发掘高协同因子池；第三代（2025–2026）全面迈向 **LLM 多智能体自动投研**，以 **Microsoft RD-Agent(Q)**、**QuantaAlpha**、**AlphaAgent**、**FactorMiner** 和 **LLM-MCTS** 为代表，打通“研报与假设提出 → 算子代码编写 → 回测反馈 → 经验记忆蒸馏”的闭环，大幅压缩因子研发周期。

### 2. 核心技术栈选型对比
- **底座与基线**：学术复现与多因子中低频体系首选 **Microsoft Qlib** + **Alpha158/360**；端到端强化学习交易与组合管理首选 **FinRL** + **FinRL-Meta** 仿真环境。
- **特征计算与加速**：原型验证用 **TA-Lib** 或社区续作 **Pandas-TA Classic**（注意原 `twopirllc/pandas-ta` 主仓已不可用）；当候选公式达千级以上时，务必切入 **KunQuant** 等 C++ 表达式编译器消除 Pandas 性能瓶颈。
- **自动挖掘与诊断**：追求低门槛自动闭环优先用 **RD-Agent(Q)**；关注抗衰减与低相关性去重可借鉴 **AlphaAgent**（AST 查重）与 **FactorMiner**（经验记忆）；任何自动生成的因子均须经过 **Alphalens Reloaded** 的分位数收益、换手率与行业中性化硬核筛查。

### 3. 实战落地、避坑与变现要点
AI 挖因子最大的陷阱是**数据泄漏与过拟合幻觉**：必须严格隔离前视偏差（Look-ahead Bias）、剔除停牌与退市带来的幸存者偏差，并参考 **FactorBench** 标准在扣除双边手续费、印花税与冲击滑点后评估滚动样本外净值。对于高换手短周期公式，需引入 AST 复杂度惩罚和相关性阈值门控，避免陷入“相关性红海”与实盘快速 Alpha 衰减。在商业与个人变现路径上，个人宽客可基于上述开源工具链参与 WorldQuant BRAIN 等众包 Alpha 顾问分润或数字货币/期货自营交易；量化团队则可将 `RD-Agent + KunQuant + Qlib` 封装为内部私有化投研 Agent 平台，显著提升单位算力与研究员的策略产出比。

## ⚡ 实操落地路线

1. 数据治理与无泄漏基座搭建：拉取复权 OHLCV、基本面与行业分类面板数据，建立严格的时间戳对齐机制（消除前视偏差与幸存者偏差），并在 Qlib 或本地 Parquet 数据湖完成入库。
2. 经典基线复现与算子基准对齐：使用 TA-Lib、Pandas-TA Classic、WorldQuant Alpha101 及 Qlib Alpha158/360 跑通 LightGBM/时序深度学习基准策略，锁定基准 Rank IC、ICIR 与夏普比率。
3. 高速因子表达式编译与批量算子引擎接入：集成 KunQuant 或 Qlib 表达式引擎，对自定义跨截面与时序算子进行公共子表达式消除和 C++/多核加速，支撑海量候选因子秒级求值。
4. AI 自动因子挖掘与正则化防过拟合探索：基于 Microsoft RD-Agent(Q)、AlphaGen 或 QuantaAlpha 开展假设驱动的自动挖掘，同时强制接入 AST 相似度查重、公式复杂度惩罚与现有因子库相关性门控。
5. Alphalens 单因子严苛诊断与动态合成：通过 Alphalens Reloaded 检验单因子分层单调性、多周期 IC 衰减、行业中性化与换手成本，剔除高换手伪信号后，利用滚动训练的 GBDT、神经网络或 FinRL 动态权重层完成组合合成。
6. 成本感知滚动样本外验证与实盘衰减监控：参照 FactorBench 协议在真实滑点、冲击成本与流动性约束下执行 Walk-Forward 滚动回测，上线后持续监控因子实盘 IC 漂移并触发经验记忆蒸馏与再挖掘。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
    A["原始行情与多源数据 (OHLCV / 基本面 / 舆情)"] --> B["特征与指标基座 (TA-Lib / Pandas-TA / Alpha158)"]
    B --> C["自动因子挖掘引擎 (RD-Agent / QuantaAlpha / AlphaGen / gplearn)"]
    C --> D["极速表达式编译与计算 (KunQuant / Qlib 引擎)"]
    D --> E["单因子与相关性诊断 (Alphalens / Rank IC / AST 去重)"]
    E --> F["因子合成与策略建模 (LightGBM / 深度学习 / FinRL)"]
    F --> G["滚动样本外回测与成本检验 (Qlib / FactorBench)"]
    G -->|"衰减监控与经验蒸馏"| C
```

## 📚 精选索引表（共 21 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**Microsoft Qlib**](https://github.com/microsoft/qlib) | AI 量化全链路平台与因子基准集 | `Platform` | 必看核心 | ⭐ 51.7k<br><sub>2026-12-09</sub> | 微软亚洲研究院开源的工业级 AI 量化投资研究平台，覆盖数据处理、表达式特征工程、机器学习/深度学习模型训练、滚动预测、组合优化与精细化回测全流程，是目前学术界与工业界复现 AI 量化论文的事实标准底座。<br><sub>💡 内置高性能二进制表达式计算引擎、完整的时序滚动训练框架（Rolling）、丰富的内置模型库（LightGBM、LSTM、GRU、Transformer、HIST 等）及组合优化器，并与 R…</sub> | `pip install pyqlib && python -m qlib.run.get_data qlib_data --target_…` |
| 2 | [**Qlib Alpha158 / Alpha360 因子基准集**](https://github.com/microsoft/qlib/blob/main/qlib/contrib/data/handler.py) | AI 量化全链路平台与因子基准集 | `Template` | 必看核心 | ⭐ 51.7k<br><sub>2026-12-09</sub> | Qlib 官方内置的两大经典量化特征工程处理器（Data Handler），分别面向梯度提升树模型（Alpha158 人工构造量价特征）与深度学习时序模型（Alpha360 原始 60 日量价序列），广泛用作各类 AI 因子挖掘研究的基线标准。<br><sub>💡 Alpha158 含 158 个多窗口 K 线形态与量价统计因子，适配树模型；Alpha360 保留 60 日 × 6 维原始序列张量，适配端到端时序神经网络，二者是衡量新挖掘因子增量收益…</sub> | `from qlib.contrib.data.handler import Alpha158, Alpha360 # 在 Qlib YAM…` |
| 3 | [**Machine Learning for Trading (ML4T)**](https://github.com/stefan-jansen/machine-learning-for-trading) | 前沿基准评测、实战教材与生态导航 | `Guide` | 必看核心 | ⭐ 22.8k<br><sub>2026-12-24</sub> | 机器学习量化领域口碑最高的实战教材与开源代码宝库，通过上百个端到端 Jupyter 案例系统讲解从特征工程、Alphalens 因子诊断、树模型与神经网络建模到回测落地的完整工程规范。<br><sub>💡 涵盖市场微观结构、传统技术/基本面因子、梯度提升树（LightGBM/XGBoost/CatBoost）、NLP 文本情绪、深度学习与深度强化学习全栈可运行代码，并演进出模块化 ml4t…</sub> | `git clone https://github.com/stefan-jansen/machine-learning-for-tradi…` |
| 4 | [**FinRL (Financial Reinforcement Learning)**](https://github.com/AI4Finance-Foundation/FinRL) | 强化学习、符号回归与生成式神经网络因子挖掘 | `Platform` | 必看核心 | ⭐ 17.4k<br><sub>2026-12-15</sub> | AI4Finance 基金会发起的首个知名开源金融强化学习框架，提供覆盖市场环境、DRL 算法库与自动化交易流水线的“训练—测试—交易”全链路基础设施，深受科研与策略原型开发青睐。<br><sub>💡 支持 A2C、DDPG、PPO、SAC、TD3 等主流深度强化学习算法，提供股票择时、资产组合配置与加密资产交易完整范例，并向生产模块化方向延伸出 FinRL-Trading 生态。</sub> | `pip install git+https://github.com/AI4Finance-Foundation/FinRL.git #…` |
| 5 | [**Microsoft RD-Agent / R&D-Agent-Quant (RD-Agent(Q))**](https://github.com/microsoft/RD-Agent) | LLM 与多智能体自动因子挖掘前沿 | `Workflow` | 必看核心 | ⭐ 16.0k<br><sub>2026-12-10</sub> | 微软开源的数据中心化多智能体自动研发框架，其量化分支 RD-Agent(Q) 深度集成 Qlib，打通金融研报解析/假设提出、代码实现、回测验证与迭代演化的全自动因子—模型联合优化闭环。<br><sub>💡 引入 Co-STEER 代码生成智能体与多臂老虎机反馈调度器，实现因子与模型协同优化；据论文评测（arXiv:2505.15155），在减少约 70% 因子数量下较经典基线实现最高约 2…</sub> | `pip install rdagent && rdagent fin_quant # 配置 LLM API Key 与 Qlib 数据目录…` |
| 6 | [**TA-Lib Python (ta-lib-python)**](https://github.com/TA-Lib/ta-lib-python) | 技术指标计算、表达式编译与因子诊断验证 | `Tool` | 必看核心 | ⭐ 12.6k<br><sub>2026-12-28</sub> | 工业级 C 语言技术分析库 TA-Lib 的官方 Python 封装，提供 RSI、MACD、布林带、ATR 等经典技术指标及形态识别，长期作为量化特征计算的速度与数值精度基准参考。<br><sub>💡 内置超 150 种经典技术指标与 60+ K 线形态识别函数，C 底层执行效率极高；现代版本在主流系统上已提供预编译二进制 Wheel，大幅降低了传统 C 依赖编译门槛。</sub> | `pip install TA-Lib # 若环境编译受阻可使用 conda install -c conda-forge ta-lib` |
| 7 | [**Alphalens Reloaded**](https://github.com/stefan-jansen/alphalens-reloaded) | 技术指标计算、表达式编译与因子诊断验证 | `Tool` | 必看核心 | ⭐ 726<br><sub>2026-12-28</sub> | 由 ML4T 作者 Stefan Jansen 接力维护的 Alphalens 现代兼容版本，是 Python 量化领域验证单因子预测能力（IC、分层收益、换手与衰减）不可或缺的标准化诊断工具。<br><sub>💡 支持一键生成完整因子 Tear Sheet，覆盖 Rank IC / ICIR、分层分位数收益（Quantile Returns）、换手率、自相关衰减与行业中性化分析，解决原 Quanto…</sub> | `pip install alphalens-reloaded # 构造 [date, asset] 双重索引因子 Series 后调用 c…` |
| 8 | [**101 Formulaic Alphas（WorldQuant 奠基论文）**](https://arxiv.org/abs/1601.00991) | AI 量化全链路平台与因子基准集 | `Paper/Benchmark` | 必看核心 | —<br><sub>2016 经典奠基 (arXiv:16…</sub> | WorldQuant 研究员 Zura Kakushadze 发布的经典论文（arXiv:1601.00991），首次系统披露 101 个真实量化交易使用的数学公式化 Alpha，奠定了现代符号化量价因子算子体系与自动因子挖掘基准。<br><sub>💡 完整公开 101 个经过实盘验证的短周期量价公式化 Alpha 表达式，定义了 rank、delay、delta、ts_min、correlation 等标准化跨截面与时序算子集合，是 G…</sub> | `阅读原论文算子附录并结合 KunQuant、Qlib 表达式引擎或开源 Python 实现进行向量化复现与单因子检验。` |
| 9 | [**Awesome Quant**](https://github.com/wilsonfreitas/awesome-quant) | 前沿基准评测、实战教材与生态导航 | `Awesome List` | 强烈推荐 | ⭐ 31.9k<br><sub>2026-12-29</sub> | GitHub 上最具影响力的量化金融开源资源总目录，全面汇集 Python、C++、Rust、R 等生态的因子分析、数据接入、统计建模、机器学习与回测框架，适合架构师做全景选型。<br><sub>💡 按编程语言与领域精细分类，内置专门的 Factor Analysis、Machine Learning、Backtesting 与数据源导航板块，是长期追踪量化开源新轮子与生态变迁的权威索…</sub> | `直接收藏浏览 GitHub README 对应章节（如 Python -> Factor Analysis / Trading & Bac…` |
| 10 | [**FinRL-Meta**](https://github.com/AI4Finance-Foundation/FinRL-Meta) | 强化学习、符号回归与生成式神经网络因子挖掘 | `Paper/Benchmark` | 强烈推荐 | ⭐ 1.98k<br><sub>2026-12-08</sub> | FinRL 生态的核心市场仿真环境与基准评测层，致力于弥合金融机器学习中“理想仿真与实盘现实”的鸿沟，为强化学习及端到端 AI 量化策略提供标准化数据管道与公平对比基准。<br><sub>💡 提供数百个贴近真实市场摩擦（滑点、手续费、流动性约束）的 Gym 风格动态市场仿真环境与标准化多市场数据集，确保不同强化学习与 AI 策略在统一指标下可复现对比。</sub> | `git clone https://github.com/AI4Finance-Foundation/FinRL-Meta.git &&…` |
| 11 | [**AlphaGen（强化学习协同因子集合挖掘）**](https://github.com/ICT-FinD-Lab/alphagen) | 强化学习、符号回归与生成式神经网络因子挖掘 | `GitHub Repo` | 强烈推荐 | ⭐ 1.32k<br><sub>2026-06-04</sub> | KDD 2023 里程碑式论文（arXiv:2306.12964）的官方开源实现，首次系统提出基于强化学习生成“协同公式化 Alpha 集合”的新范式，现已成为各类 LLM/RL 因子挖掘论文必比的经典基线。<br><sub>💡 突破传统方法逐个孤立挖因子的缺陷，直接以下游线性/非线性组合模型的联合 IC 与收益表现作为 RL 奖励信号，动态维护并演化高协同、低冗余的公式化 Alpha 因子池（另含扩展仓库 ICT…</sub> | `git clone https://github.com/RL-MLDM/alphagen.git # 基于 Qlib 准备 A 股 CS…` |
| 12 | [**WorldQuant Alpha101 Python 开源实现**](https://github.com/yli188/WorldQuant_alpha101_code) | AI 量化全链路平台与因子基准集 | `GitHub Repo` | 强烈推荐 | ⭐ 924<br><sub>2019-03-07</sub> | GitHub 上最具代表性的 WorldQuant 101 Formulaic Alphas Python 开源翻译实现之一，将论文中的抽象算子转化为可执行的 Pandas 代码，广泛用于量化入门教学、因子库冷启动与算子对齐验证。<br><sub>💡 提供直观的 Pandas/NumPy 跨截面与滑动窗口算子实现，覆盖绝大部分量价公式逻辑；工程化落地时建议配合 MultiIndex 现代实现（如 lvlh2/alpha101）或 Kun…</sub> | `git clone https://github.com/yli188/WorldQuant_alpha101_code.git # 准备…` |
| 13 | [**Pandas-TA Classic（pandas-ta 社区维护版）**](https://github.com/xgboosted/pandas-ta-classic) | 技术指标计算、表达式编译与因子诊断验证 | `Tool` | 强烈推荐 | ⭐ 510<br><sub>2026-12-25</sub> | 纯 Python 生态下 Pandas 技术分析扩展库 pandas-ta 的活跃社区续作，无缝集成 DataFrame API，无需强制编译 C 底层即可快速构建上百种动量、波动率、成交量与趋势衍生特征。<br><sub>💡 原 twopirllc/pandas-ta 主仓下线后由开源社区接力持续维护，支持 df.ta.rsi() 链式调用及自定义多指标组合策略，且兼容可选 TA-Lib 后端以兼顾易用性与计算…</sub> | `pip install pandas-ta-classic # 导入 import pandas_ta_classic as ta 即可直…` |
| 14 | [**KunQuant（高性能金融因子表达式编译器）**](https://github.com/Menooker/KunQuant) | 技术指标计算、表达式编译与因子诊断验证 | `Tool` | 强烈推荐 | ⭐ 340<br><sub>2026-11-06</sub> | 专为金融时序与跨截面因子表达式打造的开源编译器与优化执行引擎，将类 Alpha101 数学公式图自动优化并编译为极致性能的 C++ 代码，同时支持历史批量回测与低延迟流式实盘计算。<br><sub>💡 自动对批量公式化因子（如 Alpha101/Alpha158）执行公共子表达式消除（CSE）、内存复用与 SIMD/多线程优化，编译为高效 C++ 动态库，较原生 Pandas 提速数十至…</sub> | `git clone https://github.com/Menooker/KunQuant.git && pip install -e…` |
| 15 | [**QuantaAlpha**](https://github.com/QuantaAlpha/QuantaAlpha) | LLM 与多智能体自动因子挖掘前沿 | `Workflow` | 前沿追踪 | ⭐ 1.75k<br><sub>2026-06-29</sub> | 2026 年开源的 LLM 驱动演化式 Alpha 挖掘框架（arXiv:2602.07085），将端到端因子研究轨迹建模为可变异、可交叉的演化单元，突破单轮提示词探索瓶颈并强化跨市场风格切换鲁棒性。<br><sub>💡 支持从自然语言投研方向自动演化与交叉变异挖掘轨迹，控制公式复杂度与冗余度，具备可视化 Web 面板、跨市场零样本迁移能力及面向多智能体协同的 QuantaAlpha-claw 扩展。</sub> | `git clone https://github.com/QuantaAlpha/QuantaAlpha.git && pip insta…` |
| 16 | [**AlphaAgent**](https://github.com/RndmVariableQ/AlphaAgent) | LLM 与多智能体自动因子挖掘前沿 | `GitHub Repo` | 前沿追踪 | ⭐ 453<br><sub>2026-07-03</sub> | 专注解决量化“Alpha 衰减（Alpha Decay）”痛点的 LLM 多智能体因子挖掘开源框架（arXiv:2502.16789），通过显式引入正则化探索机制有效遏制大模型生成同质化或过拟合公式。<br><sub>💡 提出三项核心正则化约束：基于抽象语法树（AST）相似度的原创性强制校验、经济学假设与表达式的语义对齐检验，以及防过拟合的结构复杂度惩罚机制，支持 A 股与全球指数验证。</sub> | `git clone https://github.com/RndmVariableQ/AlphaAgent.git # 按仓库指南配置 Q…` |
| 17 | [**FactorBench（组合感知自动因子挖掘基准）**](https://arxiv.org/abs/2610.06947) | 前沿基准评测、实战教材与生态导航 | `Paper/Benchmark` | 前沿追踪 | —<br><sub>2026 前沿基准 (arXiv:26…</sub> | 2026 年发布的首批面向自动因子挖掘的组合感知标准化评测基准（arXiv:2610.06947），打破仅看单因子样本内 IC 的局限，从真实净值、交易成本与跨期泛化维度全面检验各类 AI 挖因子方法。<br><sub>💡 横跨遗传规划、强化学习与 LLM 智能体三大范式，在多市场环境下对数千个自动挖掘因子进行因子有效性、时间泛化性及扣除真实交易成本后的组合净表现系统化评估。</sub> | `研读 arXiv:2610.06947 评测协议，将其中的成本敏感型组合检验与跨期衰减指标作为自研因子挖掘流水线的验收红线。` |
| 18 | [**FactorMiner（自演化技能与经验记忆因子智能体）**](https://arxiv.org/abs/2602.14670) | LLM 与多智能体自动因子挖掘前沿 | `Paper/Benchmark` | 前沿追踪 | —<br><sub>2026 前沿 (arXiv:2602…</sub> | 2026 年发表并获 ICLR 录用的前沿研究（arXiv:2602.14670），提出轻量级自演化 Alpha 发现智能体框架，通过显式经验记忆与模块化技能调用实现跨轮次知识沉淀与低相关性因子库构建。<br><sub>💡 构建模块化金融 Skill 架构（封装 GPU 加速算子与评估工具）和结构化经验记忆，以“检索—生成—评估—蒸馏”循环持续积累成功范式与失败约束，有效破解高相关性因子“红海”困境。</sub> | `研读 arXiv:2602.14670 架构设计，重点复现其 Experience Memory 经验蒸馏表与相关性阈值门控机制并嵌入自有…` |
| 19 | [**Navigating the Alpha Jungle (LLM + MCTS 因子挖掘)**](https://arxiv.org/abs/2505.11122) | LLM 与多智能体自动因子挖掘前沿 | `Paper/Benchmark` | 前沿追踪 | —<br><sub>2025 前沿 (arXiv:2505…</sub> | 清华大学团队提出的 LLM 与蒙特卡洛树搜索（MCTS）深度融合框架（arXiv:2505.11122），将大模型的金融先验推理能力与 MCTS 的系统化树空间探索优势结合，显著提升符号因子发现效率。<br><sub>💡 将 LLM 作为符号公式推理与变异引擎，利用量化回测多维反馈驱动 MCTS 树搜索，并设计高频子树规避机制（Frequent Subtree Avoidance）以保持因子多样性并降低搜索…</sub> | `研读 arXiv:2505.11122 论文，重点参考其 UCT 评分扩展、回测反馈 Prompt 模板及子树惩罚算法用于公式树搜索系统改…` |
| 20 | [**gplearn（遗传规划符号回归基础库）**](https://github.com/trevorstephens/gplearn) | 强化学习、符号回归与生成式神经网络因子挖掘 | `Tool` | 进阶扩展 | ⭐ 1.91k<br><sub>2026-08-14</sub> | Python 生态最经典的遗传规划（Genetic Programming）符号回归开源库，在 LLM 兴起之前一直是私募与学术界通过演化表达式树自动搜索量价公式因子的核心基线工具。<br><sub>💡 提供与 scikit-learn 高度一致的 SymbolicTransformer 接口，量化研究员可通过自定义时序与截面算子（ts_mean、rank、corr 等）快速搭建经典遗传规…</sub> | `pip install gplearn # 通过 make_function 注册自定义量价算子后实例化 SymbolicTransfor…` |
| 21 | [**AlphaForge（生成—预测网络与动态因子合成）**](https://github.com/DulyHao/AlphaForge) | 强化学习、符号回归与生成式神经网络因子挖掘 | `GitHub Repo` | 进阶扩展 | ⭐ 456<br><sub>2024-09-01</sub> | AAAI 会议录用论文的官方开源代码，结合生成—预测神经网络（Generative-Predictive Neural Network）进行公式化因子挖掘，并引入随时间动态调整权重的组合模块以适配非平稳金融市场。<br><sub>💡 分为两阶段：一阶段用生成—预测网络高效挖掘高潜公式化因子，二阶段基于近期时序滚动表现动态调整因子池权重，显著缓解静态等权或固定模型在市场风格切换时的失效问题。</sub> | `git clone https://github.com/DulyHao/AlphaForge.git # 配置 Qlib 数据集并运行两…` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] 端到端封闭样本外 Agent 评测基准追踪（如 Quant-Arena arXiv:2610.30113 与实盘摩擦感知排行榜）
- [ ] 自演化经验记忆与模块化 Skill 架构在防因子同质化与跨市场迁移中的工程落地
- [ ] 基于 MCP 协议与多智能体蜂群（Lead/Miner/Reviewer）的无人值守量化投研流水线（如 QuantGPT / QuantaAlpha-claw）
- [ ] 金融时间序列基础模型（Financial Foundation Models）与传统表格树模型（LightGBM/CatBoost）的混合 Alpha 融合
- [ ] 多模态另类数据（财报电话会、供应链新闻、卫星与高频订单簿微结构）的联合因子提取与对齐
- [ ] GPU/CUDA 与 C++/Rust 级因子表达式即时编译（JIT）引擎对百万级候选因子秒级筛选的算力突破
- [ ] AI 挖掘因子的可解释性审计与经济假设一致性验证框架（如 FaVOR 等防伪相关与防 p-hacking 范式）

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
