# 09. 组合优化、风险管理、Kelly 公式与合规风控

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-quant-finance-skills/#cat=portfolio-risk-ops) · [📥 待补充留空区](../BACKLOG.md)

> 全面覆盖量化组合优化、凸规划求解器、风险平价与 Kelly 仓位控制、衍生品与波动率风控、绩效归因、回测过拟合防范及算法合规治理的权威开源库、奠基论文与监管指南。

**本专题统计**：收录 **20** 条精选资源 ｜ GitHub 累计 **48,144** Stars ｜ 预留追踪槽位 **7** 个

## 🧭 专题深度综述与选型指南

### 专题定位与全景架构

组合优化、风险管理、仓位控制与合规治理是将量化 Alpha 信号转化为可持续实盘复利的核心中枢。在真实市场中，单靠高预测精度的信号远不足以盈利——参数估计误差、肥尾黑天鹅、过度杠杆、隐蔽数据泄露以及缺失盘前熔断，往往在极端行情中一次击穿净值。

### 核心开源库选型对比

| 层次与场景 | 推荐开源库 / 标准 | 核心定位与选型建议 |
| :--- | :--- | :--- |
| 经典与全谱系组合优化 | `PyPortfolioOpt`、`Riskfolio-Lib` | 入门及经典 MVO/Black-Litterman/HRP 选 `PyPortfolioOpt`；需 CVaR/CDaR/EVaR、风险平价及对数 Kelly 优化首选 `Riskfolio-Lib` |
| ML 工程化与抗过拟合 | `skfolio` | 原生对齐 `scikit-learn` Pipeline，内置 `CombinatorialPurgedCV` 与压力测试，最适合现代量化投研生产管线 |
| 多期优化与底层求解 | `CVXPY`、`Clarabel`、`Cvxportfolio` | 自定义交易成本、换手率及复杂凸约束直写 `CVXPY` + `Clarabel` 求解器；多期真实摩擦回测选 `Cvxportfolio` |
| 尾部情景与衍生品风控 | `QuantLib`、`GS Quant`、`fortitudo.tech`、`arch` | 衍生品全估值 VaR 与 Greeks 选 `QuantLib`/`GS Quant`；动态波动率预测选 `arch`；非正态熵池化压力测试追踪 `fortitudo.tech` |
| 绩效指标与归因报告 | `Empyrical-Reloaded`、`Pyfolio-Reloaded`、`QuantStats` | 底层向量计算选 `Empyrical-Reloaded`；策略深度归因选 `Pyfolio-Reloaded`；快速生成 HTML Tear Sheet 选 `QuantStats` |

### 实战落地与避坑要点

1. **驯服协方差估计噪声**：切忌直接对原始样本协方差求逆做无约束 Markowitz 优化，否则权重极度不稳定；实盘应默认叠加 Ledoit-Wolf 收缩、去噪协方差，或切换至 HRP/风险预算框架。
2. **分数 Kelly 与回撤硬边界**：全 Kelly 准则对预期收益误差极度敏感，易触发超过 50% 的剧烈回撤；生产环境普遍采用 0.25x–0.5x 分数 Kelly，或借鉴斯坦福 Risk-Constrained Kelly 框架直接嵌入 CVaR/CDaR 凸约束与动态降仓阈值。
3. **过拟合一票否决机制**：单次样本外划分极易因反复调参退化为样本内泄露，上线前必须执行 `CombinatorialPurgedCV`、PBO 过拟合概率评估与 DSR 压缩夏普检验，显式扣除多重试验次数带来的选优偏差。
4. **合规风控与披露底线**：算法交易系统须对齐 SEC 15c3-5、FINRA 15-09/24-09 与美联储 SR 11-7 要求，固化代码版本台账、盘前限额、价格笼子与独立 Kill Switch；对外展示回测或模拟组合时，严格遵循 SEC Marketing Rule 206(4)-1 附注假设业绩免责声明，如实披露滑点、费用、生存偏差与模型失效风险，杜绝“AI 洗白”违规隐患。

## ⚡ 实操落地路线

1. 清洗多资产收益率并估计稳健风险矩阵：剔除生存偏差与未来函数，利用 Ledoit-Wolf 收缩估计或 arch 的 GARCH 族模型预测条件波动率与时变协方差，避免直接对噪声样本协方差求逆。
2. 构建带真实摩擦约束的组合优化引擎：通过 skfolio、Riskfolio-Lib 或 Cvxportfolio（底层 CVXPY + Clarabel）求解最小 CVaR/CDaR、HRP 或风险预算目标权重，显式纳入买卖价差、市场冲击与换手率硬上限。
3. 配置分数 Kelly 仓位缩放与回撤熔断机制：参考 Risk-Constrained Kelly 框架将理论仓位保守缩放至 0.25x–0.5x，叠加波动率目标化（Volatility Targeting）及按最大回撤阶梯触发的自动减仓止损线。
4. 执行防过拟合统计学审查门槛：调用 skfolio 的 CombinatorialPurgedCV（设置合理 purging 与 embargo 窗口）评估多路径样本外分布，计算 PBO 过拟合概率与 DSR 压缩夏普比率，淘汰数据窥探假阳性策略。
5. 运行绩效归因与极端情景压力测试：采用 Empyrical-Reloaded 输出标准风险指标，经 Pyfolio-Reloaded/QuantStats 审视水下回撤与因子暴露，并结合 QuantLib 估值或 fortitudo.tech 熵池化模拟黑天鹅冲击。
6. 落实盘前硬风控与合规披露上线：参照 SEC 15c3-5、FINRA 15-09/24-09 与 SR 11-7 部署独立盘前限额、一键 Kill Switch 与模型验证留痕，并依据 SEC 206(4)-1 为所有对外回测报表加注完整假设业绩免责声明。

## 🗺️ 领域生态图谱

```mermaid
flowchart TD
    A["原始行情与因子收益输入"] --> B["协方差去噪与条件波动率预测 (arch / Shrinkage)"]
    B --> C["组合优化与仓位控制 (CVXPY / Riskfolio-Lib / skfolio / Fractional Kelly)"]
    C --> D["尾部风险与回撤约束 (VaR / CVaR / CDaR / QuantLib)"]
    D --> E["防过拟合统计审验 (CPCV / PBO / DSR)"]
    E -->|"未通过: 收缩参数或重构特征"| B
    E -->|"通过检验"| F["绩效归因与诊断报告 (Empyrical / Pyfolio / QuantStats)"]
    F --> G["盘前硬风控与合规披露 (SEC 15c3-5 / FINRA 15-09 / 206(4)-1)"]
```

## 📚 精选索引表（共 20 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**QuantLib**](https://github.com/lballabio/QuantLib) | 定价引擎、波动率与风险归因 | `GitHub Repo` | 必看核心 | ⭐ 7.98k<br><sub>2026-12-28</sub> | 工业级开源量化金融与衍生品定价/风险计算 C++ 框架，为多资产组合估值、希腊字母对冲、利率风险及机构级 VaR/CVaR 引擎提供高精度数值基础。<br><sub>💡 全球金融机构与买方投研广泛采用的开源 C++ 量化工程底座，官方提供 Python 绑定（QuantLib-Python），覆盖利率曲线、固收、期权 Greeks、蒙特卡洛/有限差分定价及…</sub> | `pip install QuantLib（或从源码编译 C++ 库）` |
| 2 | [**CVXPY**](https://github.com/cvxpy/cvxpy) | 组合优化与凸求解器 | `GitHub Repo` | 必看核心 | ⭐ 6.45k<br><sub>2026-12-26</sub> | 斯坦福大学团队主导的 Python 凸优化建模语言，自动将遵循规范凸规划（DCP）规则的金融优化问题编译并分发至 Clarabel、OSQP、ECOS、SCS 等高性能数值求解器。<br><sub>💡 量化组合优化领域的底层事实标准 DSL，PyPortfolioOpt、Riskfolio-Lib、skfolio 与 Cvxportfolio 均构筑其上，支持以接近数学公式的语法直接构建…</sub> | `pip install cvxpy` |
| 3 | [**PyPortfolioOpt**](https://github.com/PyPortfolio/PyPortfolioOpt) | 组合优化与凸求解器 | `GitHub Repo` | 必看核心 | ⭐ 6.28k<br><sub>2026-07-07</sub> | 广泛使用的 Python 组合优化库，将经典现代投资组合理论（均值-方差、Black-Litterman）与稳健收缩估计、HRP 层次聚类配置有机结合，文档详尽且 API 简洁直观。<br><sub>💡 Python 组合优化入门与工程落地标杆，涵盖 Markowitz 有效前沿、Black-Litterman 观点融合、Ledoit-Wolf 协方差收缩、层次风险平价（HRP）及面向实盘…</sub> | `pip install PyPortfolioOpt` |
| 4 | [**Riskfolio-Lib**](https://github.com/dcajasn/Riskfolio-Lib) | 组合优化与凸求解器 | `GitHub Repo` | 必看核心 | ⭐ 4.73k<br><sub>2026-12-26</sub> | 面向机构级战略资产配置与量化风控的 Python 组合优化旗舰库，提供极度丰富的风险度量、资产类别/换手率/基数约束及专业可视化报表功能。<br><sub>💡 基于 CVXPY 构建的全谱系组合优化库，内置 24+ 种凸风险度量（含 CVaR、EVaR、CDaR、EDaR、最大回撤），原生支持风险平价、HRP/HERC/NCO 层次配置、最坏情形…</sub> | `pip install riskfolio-lib` |
| 5 | [**skfolio**](https://github.com/skfolio/skfolio) | 组合优化与凸求解器 | `GitHub Repo` | 必看核心 | ⭐ 2.84k<br><sub>2026-12-27</sub> | 新一代机器学习原生 Python 组合优化框架，覆盖均值-风险、CVaR/CDaR、风险预算、HRP/HERC/NCO 与因子模型，将规范的交叉验证与模型选择深度融入资产配置流程。<br><sub>💡 完全兼容 scikit-learn Estimator 与 Pipeline 生态的现代组合优化库，内置 CombinatorialPurgedCV（组合清洗交叉验证，含 purging…</sub> | `pip install skfolio` |
| 6 | [**Empyrical-Reloaded**](https://github.com/stefan-jansen/empyrical-reloaded) | 定价引擎、波动率与风险归因 | `GitHub Repo` | 必看核心 | ⭐ 142<br><sub>2026-12-28</sub> | 轻量级、高可靠性的量化绩效与风险指标计算引擎，作为回测流水线与自动化风控监控的核心度量层，解决原版 empyrical 停更与依赖冲突难题。<br><sub>💡 原 Quantopian 核心绩效指标库 empyrical 的现代化复活版，全面适配 Python 3.10+、NumPy 2 与 Pandas 2/3，无重型绘图依赖地高速计算 Alp…</sub> | `pip install empyrical-reloaded` |
| 7 | [**FINRA Regulatory Notice 15-09 (算法交易有效监管实践指南)**](https://www.finra.org/rules-guidance/notices/15-09) | 合规风控、模型治理与披露准则 | `Guide` | 必看核心 | —<br><sub>现行核心指引（衔接 24-09）</sub> | 美国金融业监管局面向算法与量化交易发布的权威监管指引，覆盖从策略编码、灰度验证到实盘监控的全生命周期治理细则，是券商与量化私募内控建设核心范本。<br><sub>💡 系统定义算法交易策略监督五大防线：综合风险评估、代码研发与变更管理、上线前极端压力测试、交易后异常监控（Surveillance）及跨部门协作；同时衔接 2024 年发布的 FINRA R…</sub> | `对照五大领域建设算法台账（Algorithm Inventory）、代码双人评审、沙盒压测与盘后审计留痕` |
| 8 | [**SEC Marketing Rule 206(4)-1 (回测与假设业绩合规披露准则)**](https://www.sec.gov/rules/final/2020/ia-5653.pdf) | 合规风控、模型治理与披露准则 | `Guide` | 必看核心 | —<br><sub>现行严格执法准则</sub> | 美国 SEC 投资顾问营销规则最终采纳文本，明确规定历史回测与模拟组合业绩的披露底线、合规免责声明要素与反误导性宣传红线。<br><sub>💡 全面规制投资顾问展示“假设业绩（Hypothetical Performance，含模型组合与历史回测曲线）”的合规边界：要求具备适当性政策、完整披露回测假设前提、交易成本/流动性局限及生…</sub> | `对外发布量化策略报告、Tear Sheet、路演材料或 API 产品时，按本准则嵌入合规免责声明与假设披露` |
| 9 | [**SEC Rule 15c3-5 (Market Access Rule 盘前风控法规)**](https://www.sec.gov/rules/final/2010/34-63241.pdf) | 合规风控、模型治理与披露准则 | `Guide` | 必看核心 | —<br><sub>现行生效法规</sub> | 全球算法交易盘前硬风控的法规蓝本，明确界定订单路由前必须执行的自动化限额、价格笼子与异常阻断机制，与欧盟 MiFID II RTS 6 共同构成机构实盘风控底线。<br><sub>💡 美国市场准入硬性法规（Market Access Rule），强制要求提供直接市场准入（DMA）及自动化交易的机构部署不可绕过的盘前风控系统（Pre-Trade Risk Controls…</sub> | `作为算法交易柜台与 OMS/EMS 盘前风控模块架构设计的强制合规检查清单` |
| 10 | [**The Deflated Sharpe Ratio (DSR)**](https://ssrn.com/abstract=2460551) | 回测过拟合防范与统计审验 | `Paper/Benchmark` | 必看核心 | —<br><sub>行业经典基准（持续引用）</sub> | 解决金融数据窥探（Data Snooping）与多重假设检验偏差的里程碑论文（Journal of Portfolio Management / SSRN 2460551），是现代量化团队上线前必过的夏普显著性门槛。<br><sub>💡 在概率夏普比率（PSR）基础上提出压缩夏普比率（DSR），同时校正“多重试验选择偏差（试验次数 N 与方差）”与“收益分布非正态性（负偏度与厚尾峰度）”，并推导最小实盘/回测记录长度（Mi…</sub> | `将策略试错总次数 N、夏普方差、偏度与峰度代入 DSR 检验，筛除假阳性策略` |
| 11 | [**The Probability of Backtest Overfitting (PBO / CSCV)**](https://ssrn.com/abstract=2326253) | 回测过拟合防范与统计审验 | `Paper/Benchmark` | 必看核心 | —<br><sub>行业经典基准（持续引用）</sub> | 量化投研抗过拟合领域的奠基性论文（Journal of Computational Finance / SSRN 2326253），为策略评审提供了可量化的过拟合概率与样本外绩效退化检验标准。<br><sub>💡 首次提出组合对称交叉验证（CSCV）与回测过拟合概率（PBO）统计框架，通过穷举样本划分组合精确量化“样本内最优参数在样本外表现跌至中位数以下”的概率，直接揭露暴力网格搜索制造的虚假 Al…</sub> | `论文方法可结合 skfolio 的 CombinatorialPurgedCV 或 R 包 mrbcuda/pbo 工程落地` |
| 12 | [**GS Quant (gs-quant)**](https://github.com/goldmansachs/gs-quant) | 定价引擎、波动率与风险归因 | `GitHub Repo` | 强烈推荐 | ⭐ 15.2k<br><sub>2026-12-16</sub> | 高盛面向全球量化开发者开源的机构级金融工程 Python SDK，提供时间序列风控度量、衍生品结构分析与因子归因框架，兼具本地工具与 Marquee 生态扩展能力。<br><sub>💡 高盛官方开源的量化金融与风控 Python 工具包，集成了衍生品分析、时间序列风险统计（滚动波动率、最大回撤、相关性）、因子风险归因与结构化组合构建接口，并持续对接 Marquee 机构数…</sub> | `pip install gs-quant` |
| 13 | [**arch**](https://github.com/bashtage/arch) | 定价引擎、波动率与风险归因 | `GitHub Repo` | 强烈推荐 | ⭐ 1.76k<br><sub>2026-12-28</sub> | 专注于条件波动率建模、协整检验与统计自举的 Python 计量经济学标杆库，为动态风控限额、时变 VaR 估算与波动率目标仓位调节提供坚实统计引擎。<br><sub>💡 Python 金融计量与条件异方差建模权威库，完整实现 ARCH、GARCH、EGARCH、TARCH、FIGARCH、APARCH 族模型、协整与单位根检验及自举法（Bootstrap）…</sub> | `pip install arch` |
| 14 | [**Cvxportfolio**](https://github.com/cvxgrp/cvxportfolio) | 组合优化与凸求解器 | `GitHub Repo` | 强烈推荐 | ⭐ 1.35k<br><sub>2026-04-27</sub> | 专注于多期凸优化组合构建与高保真交易成本回测的 Python 框架，帮助量化研究员显式权衡预期收益、多因子风险、换手率上限与实盘摩擦成本。<br><sub>💡 斯坦福凸优化团队与 BlackRock 学者联合打造，深度落地论文《Multi-Period Trading via Convex Optimization》(arXiv:1705.001…</sub> | `pip install cvxportfolio` |
| 15 | [**Risk-Constrained Kelly Gambling (kelly_code)**](https://github.com/cvxgrp/kelly_code) | 风险平价、Kelly 与尾部风控 | `GitHub Repo` | 强烈推荐 | ⭐ 33<br><sub>2020-10-02</sub> | 斯坦福凸优化团队开源的风险约束 Kelly 仓位管理代码库，解决经典 Kelly 公式因收益估计误差引发剧烈回撤的痛点，为量化资金管理提供严谨的凸优化求解范式。<br><sub>💡 对应奠基论文《Risk-Constrained Kelly Gambling》(arXiv:1603.06183) 的官方开源代码库，给出将传统高波动全 Kelly 准则改写为带风险厌恶/…</sub> | `git clone https://github.com/cvxgrp/kelly_code 并在 Jupyter 中运行 CVXPY 示例` |
| 16 | [**Federal Reserve SR 11-7 (机构模型风险管理指南)**](https://www.federalreserve.gov/supervisionreg/srletters/sr1107.htm) | 合规风控、模型治理与披露准则 | `Guide` | 强烈推荐 | —<br><sub>全球金融通用标准</sub> | 美联储发布的机构级模型风险管理权威指南，定义从模型设计假设审查、压力回测到独立校验与治理问责的完整标准，有效防范模型退化与黑箱失控风险。<br><sub>💡 全球金融机构模型风险管理（MRM）最高指导框架，要求围绕概念稳健性（Conceptual Soundness）、独立模型验证（Independent Validation）、持续性能监控与…</sub> | `在机构量化团队中落地模型台账、投研与风控独立复核机制及模型失效降级预案` |
| 17 | [**Clarabel**](https://github.com/oxfordcontrol/Clarabel.rs) | 组合优化与凸求解器 | `GitHub Repo` | 前沿追踪 | ⭐ 651<br><sub>2026-12-24</sub> | 新一代 Rust 开源圆锥凸优化求解器，原生支持 LP、QP、SOCP、SDP 与指数锥问题，显著提升大规模尾部风险（CVaR/EVaR）与对数效用组合优化的求解可靠性。<br><sub>💡 基于 Rust 编写的高精度内点法圆锥规划求解器，已作为 CVXPY 现代版本的核心默认开源求解器之一，在二次目标函数、二阶锥（SOCP）及指数锥（对数 Kelly 与熵风险优化）上较传统…</sub> | `pip install clarabel（CVXPY 中指定 solver=cp.CLARABEL）` |
| 18 | [**fortitudo.tech**](https://github.com/fortitudo-tech/fortitudo.tech) | 风险平价、Kelly 与尾部风控 | `GitHub Repo` | 前沿追踪 | ⭐ 316<br><sub>2026-12-17</sub> | 基于完全一般情景分布的现代组合构建与尾部风险管理 Python 库，适合含衍生品、非对称厚尾资产及宏观压力情景建模的机构级资产配置实践。<br><sub>💡 彻底摆脱正态分布与单期协方差假设，主打基于全一般蒙特卡洛分布的熵池化（Entropy Pooling / Sequential Entropy Pooling）压力测试、线性规划 CVaR…</sub> | `pip install fortitudo.tech` |
| 19 | [**PortfolioOptimisers.jl**](https://github.com/dcelisgarza/PortfolioOptimisers.jl) | 风险平价、Kelly 与尾部风控 | `GitHub Repo` | 前沿追踪 | ⭐ 35<br><sub>2026-12-29</sub> | Julia 量化生态中功能极全面的现代组合优化库，涵盖经典与前沿凸风险度量、层次资产配置与稳健协方差估计，是 Python 生态之外的高速数值替代方案。<br><sub>💡 基于 Julia 与 JuMP 生态的高性能组合优化库，支持超过 50 种风险度量（CVaR、EVaR、偏下风险及各类回撤风险）、层次聚类、风险预算与因子估计，在超大规模资产池求解场景下具…</sub> | `Julia Pkg: using Pkg; Pkg.add("PortfolioOptimisers")` |
| 20 | [**riskparity.py**](https://github.com/convexfi/riskparity.py) | 风险平价、Kelly 与尾部风控 | `GitHub Repo` | 进阶扩展 | ⭐ 327<br><sub>2026-08-31</sub> | 专为高速、可扩展风险平价与风险预算（Risk Budgeting）组合设计打造的 Python 库，兼顾严格凸求解与非凸扩展约束下的高收敛效率。<br><sub>💡 港科大 Daniel Palomar 团队开源的专业风险平价求解库，底层整合 NumPy、JAX、Quadprog 与 Pybind，高效实现 Spinu、Griveau-Billion…</sub> | `pip install riskparityportfolio` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] 端到端可微组合优化（Decision-Focused Learning / Differentiable Convex Optimization Layers）将预测误差直接对齐实盘净值与换手成本的收敛稳定性与工程化工具链。
- [ ] Rust 与 GPU 加速圆锥及线性规划求解器（如 Clarabel.rs 与大规模一阶求解器）在日内高频 CVaR/CDaR 实时再平衡场景中的落地进展。
- [ ] 分布鲁棒优化（Distributionally Robust Optimization, DRO，基于 Wasserstein 球与相对熵约束）在宏观体制切换（Regime Shift）下的样本外抗崩溃能力。
- [ ] 路径依赖尾部风险指标（CDaR、EDaR 及 Conditional Maximum Loss）在多期含衍生品、保证金与杠杆约束组合中的标准化普及。
- [ ] 面向 AI/LLM 驱动量化策略的新一代监管细则（对齐 FINRA 24-09、SEC 反 AI 洗白执法与 EU AI Act 金融治理）及自动化合规审计工具。
- [ ] 针对多因子挖掘与生成式合成数据回测的抗过拟合验证基准、因果因子归因与多重检验校正 Python 标准库。
- [ ] 7x24 小时多市场与加密衍生品组合中的实时流动性深度衰减、相关性骤升及极端去杠杆压力测试开源框架。

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
