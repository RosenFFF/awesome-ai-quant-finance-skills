# 06. 主流股票/期货开源量化回测与实盘引擎

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-quant-finance-skills/#cat=backtesting-frameworks) · [📥 待补充留空区](../BACKLOG.md)

> 系统梳理 22 个经核实的 Python/Rust/C++ 股票与期货开源量化回测及实盘引擎，覆盖 Rust/C++ 高性能核心、企业级多资产平台、经典事件驱动、高速向量化与国内 QMT/PTrade 实盘工具链。

**本专题统计**：收录 **21** 条精选资源 ｜ GitHub 累计 **186,089** Stars ｜ 预留追踪槽位 **7** 个

## 🧭 专题深度综述与选型指南

### 一、核心架构演进与选型矩阵

当前开源股票与期货量化引擎已形成**三层清晰分工**：第一层是**向量化初筛层**（以 `VectorBT`、`PyBroker` 为代表），借助 NumPy/Numba 矩阵化计算实现毫秒级参数网格扫描与机器学习滚动验证，但难以精确刻画路径依赖与微观撮合；第二层是**事件驱动精测层**（`Backtrader`、`Zipline-reloaded`、`RQAlpha`、`QuantConnect LEAN`、`vn.py`），完整模拟订单状态机、组合风控与公司行为复权；第三层则是 2025–2026 年成为生产级主流的 **Rust/C++ 混合核心引擎**（`NautilusTrader`、`WonderTrader`、`Hikyuu`、`HftBacktest`、`Barter`），以底层编译语言保证纳秒/微秒级撮合与低内存占用，同时保留 Python 控制面兼顾策略迭代效率。

### 二、分市场实战落地路线

- **国内 A 股与商品/股指期货**：研究与实盘首选 `vn.py`（全品类生态与 `vnpy_xt`/CTP 网关）、`WonderTrader`（机构级多引擎并发）或 `Hikyuu`（全市场严格复权账务）；券商正规实盘则以迅投 `xtquant`（QMT/MiniQMT）和恒生 PTrade 为核心出口，辅以 `EasyXT`、`JQ2PTrade` 及 `QMT-MCP` 降低工程对接成本。
- **海外美股、期权与全球期货**：强烈推荐 `NautilusTrader`（原生 Rust 适配器直连 IBKR 与 Databento，回测与实盘零代码漂移）或企业级多资产平台 `QuantConnect LEAN`；截面多因子研究可搭配 `Zipline-reloaded`，单标的快速原型可用 `backtesting.py`。
- **高频做市与订单簿微结构**：优先选用支持 L2/L3 逐笔撮合、网络延迟与队列位置建模的 `HftBacktest`。

### 三、实盘变现与高频避坑要点

多数开源回测“样本内华丽、实盘即亏损”源于五大陷阱：**前视偏差（未来函数）**、**未含退市股的幸存者偏差**、**忽视 A 股 T+1/涨跌停/冲击成本与盘口排队**、**多重参数试错导致过拟合**以及**回测与实盘两套代码漂移**。落地变现必须坚持**“向量化粗筛 → 事件驱动精细复现 → Walk-Forward 与 PBO/DSCV 统计校验 → 仿真盘成交偏差核对 → 小资金实盘灰度”**的工程纪律；在 QMT 环境下尤其要做好 Windows 宿主机守护、断线重连幂等报单及独立风控熔断，避免策略异常引发实盘穿仓风险。

## ⚡ 实操落地路线

1. 步骤 1（数据底座建设）：清洗并落盘未前复权原始行情、除权除息/分红因子、合约乘数与交易日历（A 股需纳入退市股防幸存者偏差，期货需妥善处理主力换月跳空），统一存储为 Parquet/HDF5/Arrow 格式。
2. 步骤 2（向量化海选初筛）：使用 VectorBT 或 PyBroker 对候选 Alpha 信号与择时因子执行高速参数扫描与相关性剔除，重点观察参数高原稳定性而非孤立最优尖峰。
3. 步骤 3（事件驱动精准复现）：将通过初筛的策略迁入 NautilusTrader、LEAN、vn.py、Hikyuu 或 RQAlpha，注入真实交易制度约束（T+1、涨跌停、保证金、手续费、滑点及冲击成本）进行逐 Bar 或逐 Tick 撮合回测。
4. 步骤 4（防过拟合与统计体检）：执行 Walk-Forward 滚动样本外验证、Deflated Sharpe Ratio / PBO 检验，并结合 QuantStats 输出完整 Tearsheet 审查最大回撤、换手率容量与不同市场风格下的表现。
5. 步骤 5（仿真与实盘通道联调）：对接目标实盘柜台（国内期货 CTP、A 股 QMT/xtquant 或 PTrade；海外 IBKR），在仿真环境连续运行 2~4 周，逐笔核对仿真成交价、成交率与回测预期的漂移偏差。
6. 步骤 6（小资金灰度与风控运维）：上线独立事前/事中风控熔断（单日最大亏损、撤单率、仓位上限与资金偏离告警），部署断线重连与本地账本自动对账机制后，再按资金容量曲线逐步扩仓。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
    A["多市场行情与财务底座 (L1/L2/Tick/复权)"] --> B["向量化海选初筛 (VectorBT / PyBroker)"]
    B --> C["事件驱动精测 (NautilusTrader / LEAN / vn.py / Hikyuu)"]
    C --> D["防过拟合与归因体检 (Walk-Forward / PBO / QuantStats)"]
    D --> E{"实盘通道与风控路由"}
    E --> F["国内股票与期货实盘 (CTP / QMT xtquant / PTrade)"]
    E --> G["海外多资产与高频做市 (IBKR / Databento / HftBacktest)"]
```

## 📚 精选索引表（共 21 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**vn.py (VeighNa)**](https://github.com/vnpy/vnpy) | 中国股票/期货实盘平台 | `Platform` | 必看核心 | ⭐ 46.9k<br><sub>2026-12-22</sub> | 面向中国及全球专业交易者的开源 Python 事件驱动量化交易平台开发框架，完整打通国内期货、股票、期权从策略研究到实盘风控的全流程。<br><sub>💡 国内生态最成熟的开源量化平台；内置 CTA、组合策略、价差交易与期权回测/实盘应用，广泛对接期货 CTP、迅投 QMT 及海外主流券商柜台。</sub> | `通过 VeighNa Studio 集成环境一键安装或 pip install vnpy 按需安装网关与应用模块` |
| 2 | [**NautilusTrader**](https://github.com/nautechsystems/nautilus_trader) | Rust/C++ 高性能核心引擎 | `GitHub Repo` | 必看核心 | ⭐ 32.9k<br><sub>2026-12-29</sub> | 生产级高性能算法交易与事件驱动回测平台，以 Rust 构建核心执行与撮合引擎并提供 Python 控制层，支持股票、期货、外汇及衍生品多市场回测与实盘无缝切换。<br><sub>💡 Rust 纳秒级事件驱动核心 + Python 控制面；内置 IBKR 与 Databento 原生适配器；回测与实盘代码零漂移，支持 Arrow/Redis/Postgres 状态恢复。</sub> | `pip install -U nautilus_trader（支持 Python 3.13+ 预编译轮子与原生 Rust 策略开发）` |
| 3 | [**Backtrader**](https://github.com/mementum/backtrader) | 经典 Python 事件驱动框架 | `GitHub Repo` | 必看核心 | ⭐ 24.0k<br><sub>2024-08-19</sub> | 全球量化社区极具影响力的老牌开源 Python 事件驱动回测与交易框架，适合中低频择时、技术分析与多标的组合原型快速验证。<br><sub>💡 Cerebro 引擎与 next() 事件循环直观易学；内置大量技术指标、多周期重采样、Analyzer 分析器及 IBKR 实盘接入，全网教程与策略范例最丰富。</sub> | `pip install backtrader（配合 matplotlib 进行策略信号与净值绘图）` |
| 4 | [**QuantConnect LEAN**](https://github.com/QuantConnect/Lean) | 企业级多资产实盘引擎 | `Platform` | 必看核心 | ⭐ 23.2k<br><sub>2026-12-29</sub> | 企业级开源多资产算法交易与回测引擎，底层采用 C# 实现并深度集成 Python API，具备完善的投资组合构建、风控、滑点与订单撮合模型。<br><sub>💡 支持股票、期货、期权、外汇等全品类多资产选股宇宙；原生处理除权分红与公司行为；可开源自部署或对接 QuantConnect 云端与多券商实盘。</sub> | `支持通过官方 Lean CLI（pip install lean）拉取 Docker 镜像进行本地回测与实盘部署` |
| 5 | [**VectorBT**](https://github.com/polakowo/vectorbt) | 向量化与机器学习回测 | `GitHub Repo` | 必看核心 | ⭐ 10.3k<br><sub>2026-12-28</sub> | 高速全向量化 Python 量化研究与回测框架，借助 Numba JIT 编译实现超大规模参数网格扫描、指标筛选与绩效可视化。<br><sub>💡 基于 NumPy/Pandas/Numba 将回测转化为多维数组矩阵运算；毫秒级遍历数千组参数与多标的组合，极适合 Alpha 信号初筛与蒙特卡洛压力测试。</sub> | `pip install vectorbt（开源核心版免费，另提供功能更全的商业 PRO 版本）` |
| 6 | [**WonderTrader**](https://github.com/wondertrader/wondertrader) | Rust/C++ 高性能核心引擎 | `GitHub Repo` | 必看核心 | ⭐ 6.50k<br><sub>2026-09-01</sub> | 基于 C++ 开发的全天候、全市场高性能开源量化交易与回测框架，覆盖数据落地清洗、极速回测分析、多策略并发实盘及运营监控调度。<br><sub>💡 C++ 底层面向机构级多市场高并发场景，内置 CTA/SEL/HFT/UFT 四大核心引擎及风控调度；配套 Python 子框架 wondertrader/wtpy 支持研究与并行参数优化。</sub> | `C++ 核心按文档编译，Python 策略开发者可直接 pip install wtpy 接入底层回测与实盘引擎` |
| 7 | [**xtquant（迅投 QMT 官方 Python SDK）**](https://pypi.org/project/xtquant/) | QMT/PTrade 国内实盘生态 | `Tool` | 必看核心 | —<br><sub>官方持续维护（支持至 Python 3…</sub> | 迅投科技面向 QMT / MiniQMT 终端推出的独立原生 Python 行情与交易接口库，是国内个人与专业私募对接券商正规实盘通道的核心基础设施。<br><sub>💡 国内券商实盘事实标准 SDK，包含 xtdata（A股/期货/期权历史与实时 L1/L2 行情及财务）与 xttrader（实盘报单撤单与资金持仓查询），配套 dict.thinktrad…</sub> | `pip install xtquant（需在 Windows x64 下运行并登录券商提供的 MiniQMT 客户端，支持 Python…` |
| 8 | [**backtesting.py**](https://github.com/kernc/backtesting.py) | 轻量快速原型回测 | `GitHub Repo` | 强烈推荐 | ⭐ 9.56k<br><sub>2026-08-05</sub> | 轻量、高效且易上手的 Python 交易策略回测库，专为单标的择时原型验证、教学演示与 Jupyter 交互式策略复盘设计。<br><sub>💡 API 极度精简，直接兼容 Pandas DataFrame；内置网格与启发式参数优化，并基于 Bokeh 自动生成可交互缩放的 HTML 交易明细与净值图表。</sub> | `pip install backtesting（在 Jupyter Notebook 中几行代码即可运行完整回测与绘图）` |
| 9 | [**RQAlpha**](https://github.com/ricequant/rqalpha) | 中国股票/期货实盘平台 | `GitHub Repo` | 强烈推荐 | ⭐ 6.96k<br><sub>2026-12-22</sub> | 米筐科技开源的可扩展、可替换 Python 算法交易与回测框架，广泛用于 A 股及国内商品/股指期货策略回测、仿真及二次开发实盘落地。<br><sub>💡 原生贴合中国 A 股（T+1、涨跌停、停复牌）、ETF 及国内期货交易规则；高度模块化的 Mod 插件体系支持自由替换数据源、撮合与实盘通道。</sub> | `pip install rqalpha && rqalpha download-bundle（一键下载基础日线数据包即可本地回测）` |
| 10 | [**HftBacktest**](https://github.com/nkaz001/hftbacktest) | 高频与订单簿微结构引擎 | `GitHub Repo` | 强烈推荐 | ⭐ 5.29k<br><sub>2025-12-23</sub> | 专为高频交易（HFT）与做市策略打造的开源订单簿回测与实盘框架，能够高度还原微观结构中的延迟、部分成交与排队优先级效应。<br><sub>💡 原生 Rust 实现并提供 Python 绑定；支持完整 Level-2（MBP）与 Level-3（MBO）订单簿逐笔撮合，精确模拟行情/报单网络延迟与限价单队列排队位置。</sub> | `pip install hftbacktest 或在 Rust Cargo 项目中引入 hftbacktest crate 进行高频策略仿…` |
| 11 | [**Hikyuu**](https://github.com/fasiondog/hikyuu) | Rust/C++ 高性能核心引擎 | `GitHub Repo` | 强烈推荐 | ⭐ 3.89k<br><sub>2026-12-28</sub> | 基于 C++ 与 Python 的超高速开源量化交易研究与回测框架，通过系统化的交易组件抽象实现全市场股票多策略快速建模与精确账本回测。<br><sub>💡 C++ 核心 + Python 绑定，强调严格的金融语义与除权除息、分红送股、税费账务准确性；极速执行全市场数千只 A 股多策略并行扫描。</sub> | `pip install hikyuu（配套 hikyuu 数据管理工具接入本地 HDF5/MySQL/TDX 行情库）` |
| 12 | [**PyBroker**](https://github.com/edtechre/pybroker) | 向量化与机器学习回测 | `GitHub Repo` | 强烈推荐 | ⭐ 3.76k<br><sub>2026-12-28</sub> | 面向机器学习量化策略开发的 Python 回测与研究框架，通过滚动前进验证与统计检验显著降低模型回测中的未来函数与过拟合风险。<br><sub>💡 融合 NumPy/Numba 加速回测、原生 Walk-Forward 滚动样本外训练分析、Bootstrap 统计显著性评估与 Optuna 超参优化，专为 ML 策略防过拟合打造。</sub> | `pip install lib-pybroker（内置 Yahoo Finance/Alpaca 数据适配及 scikit-learn/L…` |
| 13 | [**Zipline-reloaded**](https://github.com/stefan-jansen/zipline-reloaded) | 股票因子与组合回测 | `GitHub Repo` | 强烈推荐 | ⭐ 2.06k<br><sub>2026-12-29</sub> | 面向股票多因子与系统化投资组合研究的开源事件驱动回测框架，广泛用于量化选股、统计套利与机器学习因子验证流程。<br><sub>💡 Quantopian 经典 zipline 引擎的现代 Python 社区复活版；独具优势的 Pipeline API 支持大规模股票截面因子计算与精准公司行为复权处理。</sub> | `pip install zipline-reloaded（通过 ingest 导入本地或第三方股票 Bundle 数据）` |
| 14 | [**vnpy_xt**](https://github.com/vnpy/vnpy_xt) | QMT/PTrade 国内实盘生态 | `GitHub Repo` | 强烈推荐 | ⭐ 76<br><sub>2026-10-05</sub> | VeighNa（vn.py）官方迅投数据服务与实盘交易网关，实现开源策略研究框架与国内券商 QMT 实盘柜台的工程级闭环对接。<br><sub>💡 vn.py 官方维护的迅投研与 QMT/MiniQMT 接入模块，将国内股票、期货、期权实时行情与报单通道无缝融入 vn.py 事件驱动架构。</sub> | `pip install vnpy_xt（在 VeighNa 中加载 XtGateway 与数据服务配置即可连通本地 MiniQMT）` |
| 15 | [**Barter (barter-rs)**](https://github.com/barter-rs/barter-rs) | Rust/C++ 高性能核心引擎 | `GitHub Repo` | 前沿追踪 | ⭐ 2.41k<br><sub>2026-08-24</sub> | 纯 Rust 打造的模块化、高吞吐事件驱动回测、模拟与实盘执行引擎，面向追求内存安全与低延迟的系统化量化基础设施开发者。<br><sub>💡 数据导向的 O(1) 状态索引设计与极低内存分配；基于 Tokio 异步并发架构，提供可插拔 Strategy 与 RiskManager Trait，适用于统计套利与做市系统。</sub> | `在 Rust Cargo.toml 中引入 barter 相关 crate（barter / barter-data / barter-e…` |
| 16 | [**EasyXT**](https://github.com/quant-king299/EasyXT) | QMT/PTrade 国内实盘生态 | `GitHub Repo` | 前沿追踪 | ⭐ 764<br><sub>2026-12-11</sub> | 基于迅投 xtquant 二次开发的开源模块化量化工具集，面向 A 股与衍生品开发者提供更易用的数据、回测与实盘交易封装层。<br><sub>💡 兼容大 QMT 与 MiniQMT 双模式，封装自动重连、多数据源智能降级与内置回测模块 easyxt_backtest，大幅降低原生 xtquant 实盘开发样板代码。</sub> | `克隆仓库安装依赖并配置本地 MiniQMT 路径与资金账号，支持直接运行内置策略与回测示例` |
| 17 | [**QMT-MCP**](https://github.com/guangxiangdebizi/QMT-MCP) | QMT/PTrade 国内实盘生态 | `MCP Server` | 前沿追踪 | ⭐ 261<br><sub>2025-07-17</sub> | 结合 MCP 协议与迅投 xtquant 的前沿开源量化助手，探索大语言模型智能体与国内正规券商实盘柜台之间的标准化桥接范式。<br><sub>💡 将迅投 QMT/xtquant 的股票、期货、期权行情与交易能力封装为标准 Model Context Protocol (MCP) 工具，赋能 AI Agent 辅助研究与实盘交互。</sub> | `克隆仓库并在安装 MiniQMT/xtquant 的 Windows 环境中启动 MCP Server，接入支持 MCP 的 AI 客户端` |
| 18 | [**Quant Research Framework**](https://github.com/DaruFinance/quant-research-framework) | 防过拟合与严谨验证引擎 | `GitHub Repo` | 前沿追踪 | ⭐ 45<br><sub>2026-09-25</sub> | 以“正确性优先”为设计准则的新一代 Python/Rust 量化回测与统计验证框架，专注防范前视偏差、账本错算与多重检验过拟合。<br><sub>💡 采用 Python 与 Rust 双实现交叉对账校验以消除引擎实现缺陷；内置账本级不变式断言、Walk-Forward 优化及 PSR/PBO/CSCV 防过拟合检验。</sub> | `克隆仓库并按 README 配置 Python/Rust 工具链，运行跨语言一致性校验与滚动回测流水线` |
| 19 | [**PyAlgoTrade**](https://github.com/gbeced/pyalgotrade) | 经典 Python 事件驱动框架 | `GitHub Repo` | 进阶扩展 | ⭐ 4.68k<br><sub>2026-11-13</sub> | 经典的开源 Python 事件驱动算法交易与回测库，聚焦技术分析类策略回测评估、基础模拟交易与结构化教学参考。<br><sub>💡 结构清晰的纯 Python 事件驱动架构，内置 TA-Lib 指标支持、夏普率与回撤分析模块及多格式 CSV 行情抽象，代码易读适合研习撮合引擎原理。</sub> | `pip install pyalgotrade（适合中低频策略验证及事件驱动引擎底层学习）` |
| 20 | [**LumiBot**](https://github.com/Lumiwealth/lumibot) | 企业级多资产实盘引擎 | `GitHub Repo` | 进阶扩展 | ⭐ 2.36k<br><sub>2026-12-29</sub> | 面向实战部署的开源 Python 算法交易与回测框架，强调多券商实盘开箱接入与跨资产自动化策略执行。<br><sub>💡 覆盖美股、期权、期货、外汇与预测市场；开箱支持多家主流海外券商实盘对接，并集成 AI 智能体工作流以加速自动化策略部署。</sub> | `pip install lumibot（支持本地历史回测后配置券商凭据直接切换实盘运行）` |
| 21 | [**JQ2PTrade**](https://github.com/quant-king299/JQ2PTrade) | QMT/PTrade 国内实盘生态 | `Tool` | 进阶扩展 | ⭐ 59<br><sub>2026-12-11</sub> | 面向国内券商恒生 PTrade 量化终端的开源策略迁移辅助工具，解决云端研究回测平台与券商端实盘 API 语法割裂的工程痛点。<br><sub>💡 支持将聚宽（JoinQuant）研究策略代码自动转换为恒生 PTrade 实盘兼容代码，内置语法检查器并提供 CLI 与 GUI 双交互模式。</sub> | `克隆仓库按文档运行 CLI 或 GUI 界面，导入聚宽策略脚本执行语法转换与兼容性校验` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] Rust-First 核心与 Python 控制面架构的进一步收敛（如 NautilusTrader v2 正式版及其多券商适配器扩展）
- [ ] 基于 Apache Arrow / Polars / DuckDB 的零拷贝多资产统一历史与实时数据底座演进
- [ ] 基于 MCP（Model Context Protocol）与 AI Agent 接入 QMT/IBKR 实盘的权限隔离、风控拦截与审计标准
- [ ] 国内 MiniQMT/xtquant 跨平台代理（Linux 策略端 + Windows 柜台端）与高可用断线重连框架成熟度
- [ ] 面向 A 股、期权及股指期货的 Level-2/Level-3 逐笔订单簿队列撮合与低延迟微结构回测开源化
- [ ] 将 Walk-Forward、PBO/CSCV 与 Deflated Sharpe Ratio 自动化嵌入回测引擎的“防过拟合即默认”范式
- [ ] GPU / SIMD 加速的大规模多因子截面与强化学习执行策略并行仿真引擎

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
