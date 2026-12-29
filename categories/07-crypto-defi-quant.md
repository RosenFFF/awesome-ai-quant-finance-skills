# 07. Crypto 与链上量化、做市与套利开源框架

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-quant-finance-skills/#cat=crypto-defi-quant) · [📥 待补充留空区](../BACKLOG.md)

> 系统梳理 Crypto 加密资产自动化交易、高频做市、跨所资金费率/网格套利、链上数据索引、MEV 原子套利、DeFi 集中流动性回测以及 2025–2026 Crypto/DeFi MCP 智能体生态的 22 个标杆开源项目与核心文献，覆盖从数据基建、微观仿真到实盘风控的完整技术栈。

**本专题统计**：收录 **19** 条精选资源 ｜ GitHub 累计 **116,169** Stars ｜ 预留追踪槽位 **7** 个

## 🧭 专题深度综述与选型指南

## 架构全景与核心选型对比

Crypto 与链上量化已演进为“多源数据索引—微观结构仿真—多场所低延迟执行”三层开源架构，不同频率与资金体量应严格匹配技术栈：

- **中低频趋势与网格策略**：以 `CCXT` 作为 100+ 交易所统一网关；`Freqtrade`（生态最完善、回测与实盘闭环成熟）和 `Jesse`（多周期研究严谨）适合 Python 策略开发，`OctoBot` 则偏重 Web UI 与开箱即用的 DCA/网格托管。
- **做市与跨所/资金费率套利**：`Hummingbot` 的模块化 V2 框架内置 `GridExecutor` 与 `v2_funding_rate_arb.py` 模板，覆盖 CEX 与 DEX，是跨所资金费率套利与基础做市的首选起点；若进入高竞争低延迟赛道，建议升级至 Rust 核心的 `NautilusTrader`（原生适配 Hyperliquid 与主流 CEX，回测实盘同构）并结合 `HftBacktest` 精细模拟 L2/L3 订单簿排队与网络延迟。
- **链上分析、LP 策略与 MEV 原子套利**：宏观与协议基本面首选 `DefiLlama API`、`Dune Spellbook/Client` 与 `The Graph`；区块级历史数仓与状态仿真依托 Paradigm 的 `Cryo`、`Artemis`（Rust MEV 框架）及 PropellerHeads 的 `Tycho`；Uniswap V3 集中流动性（LP）策略应使用 `Demeter` 并结合 LVR 理论量化逆向选择损耗。
- **2025–2026 AI Agent 协同**：`CryptoQuant MCP` 与 `DefiLlama MCP` 正成为 LLM 自动化链上因子归因与舆情/资金流监控的标准接入层。

## 实战落地与避坑要点

1. **真实成本建模**：中低频回测必须计入滑点、梯级手续费与资金费率结算；做市与套利若忽略挂单队列优先级、撤单延迟及 Gas 激增，极易出现回测盈利、实盘持续失血。
2. **Delta 中性与单边敞口风控**：资金费率与跨所搬砖的核心风险在于单腿未成交（Legging Risk）与极端插针穿仓，务必设置单边敞口熔断、自动市价兜底对冲与跨所保证金监控。
3. **链上防夹与私钥隔离**：DEX 原子套利需通过 Flashbots 等私有通道提交 Bundle 规避内存池抢跑；实盘应严格执行热钱包限额、API 禁提现及 IP 白名单隔离。

## ⚡ 实操落地路线

1. 搭建多源数据基建：用 CCXT 采集 CEX 行情与资金费率，结合 DefiLlama API、Dune Client/Spellbook 或 Cryo 构建链上 TVL、资金流与区块级 Parquet 数仓。
2. 按策略频率选定仿真引擎：中低频趋势/网格选用 Freqtrade 或 Jesse；订单簿做市用 HftBacktest 建模 L2/L3 队列与延迟；DeFi LP 与 DEX 套利使用 Demeter、Tycho 并对照 LVR 公式核验净收益。
3. 编写策略与风控模块：基于 Hummingbot V2（Controllers + Executors）或 NautilusTrader 封装下单状态机，强制内置单边敞口熔断、滑点上限、止损与资金费率反转退出逻辑。
4. 纸面交易与极小资金灰度：先在主网小额或模拟盘连续验证 WebSocket 断线重连、非对称成交对冲（Legging Protection）、手续费口径与实际成交延迟差异。
5. 低延迟生产部署与安全隔离：将做市或 Artemis MEV 执行节点部署至邻近交易所/验证者机房，DEX 交易经私有 RPC/Flashbots 提交，API 严格关闭提现权限并实施冷热钱包分离。
6. 接入自动化监控与 AI 复盘：通过 CryptoQuant MCP 与 DefiLlama MCP 辅助追踪巨鲸异动、协议 TVL 异常与费率结构变化，结合实盘归因日志持续迭代参数。

## 🗺️ 领域生态图谱

```mermaid
flowchart TD
    A["数据采集与索引层 (CCXT / DefiLlama / Dune / The Graph / Cryo)"] --> B["因子分析与 AI 协同层 (Dune Spellbook / CryptoQuant MCP / DefiLlama MCP)"]
    B --> C{"策略建模与微观仿真层"}
    C -->|"中低频趋势与网格"| D["Freqtrade / Jesse / OctoBot"]
    C -->|"L2/L3 做市与高频"| E["HftBacktest / NautilusTrader"]
    C -->|"LP 无常损失与 DEX 路由"| F["Demeter / Tycho / LVR 模型"]
    D --> G["多场所执行与套利层 (Hummingbot V2 / Hyperliquid SDK / Artemis MEV)"]
    E --> G
    F --> G
    G --> H["实盘风控与私有通道 (Delta 熔断 / 保证金再平衡 / Flashbots Bundle)"]
```

## 📚 精选索引表（共 19 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**Freqtrade**](https://github.com/freqtrade/freqtrade) | 交易所连接与通用量化框架 | `GitHub Repo` | 必看核心 | ⭐ 58.5k<br><sub>2026-12-28</sub> | 免费开源的 Python 加密资产自动化交易机器人框架，覆盖数据拉取、向量化/事件回测、策略调优、风控管理与多交易所实盘托管。<br><sub>💡 基于 Python 与 CCXT 构建，提供完备的现货/合约历史回测、策略模板化开发、参数优化及实盘执行能力，社区活跃度与生态文档长期居开源加密机器人首位。</sub> | `支持 Docker Compose 一键部署或 pip 安装，通过 freqtrade download-data / backtesti…` |
| 2 | [**Hummingbot**](https://github.com/hummingbot/hummingbot) | 做市与跨所套利框架 | `GitHub Repo` | 必看核心 | ⭐ 21.9k<br><sub>2026-12-24</sub> | 专注加密做市、网格交易与跨交易所/DEX 套利的开源高频策略框架，广泛用于做市商、项目方流动性维护与 Delta 中性套利执行。<br><sub>💡 采用模块化 V2 Strategy Framework（Controllers + Executors），内置 GridExecutor、PositionExecutors 及跨所资金费率…</sub> | `git clone https://github.com/hummingbot/hummingbot.git && docker comp…` |
| 3 | [**The Graph (graph-node)**](https://github.com/graphprotocol/graph-node) | 链上数据聚合与索引基建 | `GitHub Repo` | 必看核心 | ⭐ 3.17k<br><sub>2026-12-24</sub> | Web3 核心去中心化区块链数据索引协议的开源 Rust 节点实现，用于构建实时、可定制的 DEX 流动性、借贷健康度与合约事件 API。<br><sub>💡 Rust 编写的去中心化链上索引节点核心，按自定义 Subgraph 清单实时扫描区块、解析智能合约事件并暴露低延迟 GraphQL 查询端点，支持自托管以满足量化团队对数据确定性与可用性…</sub> | `通过 Docker 或 Rust 源码部署 graph-node 连接归档 RPC 与 PostgreSQL，发布 Subgraph 后经…` |
| 4 | [**Artemis MEV Framework**](https://github.com/paradigmxyz/artemis) | MEV、DEX 套利与 DeFi 策略回测 | `GitHub Repo` | 必看核心 | ⭐ 2.99k<br><sub>2024-03-05</sub> | Paradigm 开源的 Rust 模块化 MEV 与链上原子套利开发框架，广泛用于构建高性能 DEX 套利机器人、链上清算器与自动化搜索者（Searcher）系统。<br><sub>💡 经典三段式事件驱动架构：Collector 监听新块/内存池/MEV-Share → Strategy 计算原子套利或清算逻辑 → Executor 经 Flashbots 私有通道提交…</sub> | `克隆 Rust 工作区，基于内置 MEV-Share/套利示例实现自定义 Collector、Strategy 与 Executor tr…` |
| 5 | [**Dune Spellbook**](https://github.com/duneanalytics/spellbook) | 链上数据聚合与索引基建 | `GitHub Repo` | 必看核心 | ⭐ 1.53k<br><sub>2026-12-28</sub> | Dune Analytics 开源链上数据转换层（dbt 项目），提供标准化、可审计的跨链 DEX、DeFi 与资金流 SQL 抽象表。<br><sub>💡 基于 dbt 构建的社区协作 SQL 与 Jinja 模型仓，将海量原始 EVM/非 EVM 解码日志标准化为 DEX 成交、借贷清算、代币流转等高质量宽表，是学习链上指标构建与跨协议因子…</sub> | `浏览 models/ 目录下各协议 SQL 模型用于 Dune 查询或自建数仓复用，亦可提交 PR 贡献自定义链上数据表。` |
| 6 | [**DefiLlama Adapters & API**](https://github.com/DefiLlama/DefiLlama-Adapters) | 链上数据聚合与索引基建 | `GitHub Repo` | 必看核心 | ⭐ 1.29k<br><sub>2026-12-28</sub> | 全球最大开源 DeFi 数据聚合平台 DefiLlama 的核心协议适配器代码库与数据口径标准，为链上基本面量化、收益率筛选与协议风控提供透明数据源。<br><sub>💡 汇总数千个多链 DeFi 协议的开源 TVL 与资金流计算适配器，支撑免费开放的 api.llama.fi REST API（覆盖 TVL、Yields、稳定币、协议费用及历史代币价格），…</sub> | `直接调用 https://api.llama.fi 公共 REST 接口拉取结构化数据，或克隆仓库核查特定协议 TVL 链上计算口径。` |
| 7 | [**Automated Market Making and Loss-Versus-Rebalancing (LVR)**](https://arxiv.org/abs/2208.06046) | MEV、DEX 套利与 DeFi 策略回测 | `Paper/Benchmark` | 必看核心 | —<br><sub>经典奠基论文 (持续广泛引用)</sub> | DeFi 自动做市商微观经济学奠基论文（arXiv:2208.06046），成为所有链上 AMM 做市、动态费率设计与 CEX-DEX 价差套利建模的必读理论基准。<br><sub>💡 正式定义 Loss-Versus-Rebalancing（LVR），从连续时间套利视角量化 AMM 流动性提供者因池内报价滞后于外部市场所承受的逆向选择成本，并建立 LP 收益的 Alph…</sub> | `阅读论文推导 LVR 闭式估算公式，并在 Demeter 或 Tycho 回测中将手续费收入与 LVR 损耗对账以评估 LP 策略净 Al…` |
| 8 | [**Jesse**](https://github.com/jesse-ai/jesse) | 交易所连接与通用量化框架 | `GitHub Repo` | 强烈推荐 | ⭐ 8.96k<br><sub>2026-12-18</sub> | 面向进阶量化研究者的 Python 加密算法交易框架，聚焦策略研究、高精度历史回测、参数优化与实盘自动化部署。<br><sub>💡 语法清晰简洁，强调防未来函数与多周期联合回测，内建常用技术指标库与绩效分析面板，适合量化研究员快速迭代中低频加密策略。</sub> | `通过 Docker 或 pip install jesse 初始化项目，编写 Strategy 类执行回测与实盘交易。` |
| 9 | [**Hyperliquid Python SDK**](https://github.com/hyperliquid-dex/hyperliquid-python-sdk) | 高频做市与订单簿执行引擎 | `GitHub Repo` | 强烈推荐 | ⭐ 1.96k<br><sub>2026-12-04</sub> | 主流链上订单簿永续与现货交易所 Hyperliquid 的官方 Python SDK，是链上永续合约做市、资金费率套利及 CEX-DEX 搬砖的核心接入组件。<br><sub>💡 直接对接当下流动性最深的链上订单簿永续合约 DEX，覆盖行情订阅、批量改单/撤单、Vault 与链上签名执行；同组织亦维护低延迟 Rust 版本 hyperliquid-rust-sdk。</sub> | `pip install hyperliquid-python-sdk，配置 API Wallet 私钥后通过 Info 与 Exchang…` |
| 10 | [**Cryo**](https://github.com/paradigmxyz/cryo) | 链上数据聚合与索引基建 | `Tool` | 强烈推荐 | ⭐ 1.60k<br><sub>2026-10-20</sub> | Paradigm 开源的高性能 Rust 区块链历史数据提取工具，专为链上量化研究、有毒流量（Toxic Flow）分析与 MEV 回测数据集构建而生。<br><sub>💡 极速 Rust 链上历史数据抽取引擎，直接并行从节点拉取区块、交易、事件日志与池子状态并落盘为 Parquet、CSV、JSON 或 Python DataFrame，显著缩短 DeFi/…</sub> | `cargo install cryo_cli（或 pip install cryo），执行 cryo logs / blocks --rp…` |
| 11 | [**Dune Client SDK**](https://github.com/duneanalytics/dune-client) | 链上数据聚合与索引基建 | `Tool` | 强烈推荐 | ⭐ 141<br><sub>2026-12-01</sub> | Dune Analytics 官方 Python SDK，打通链上 SQL 分析看板与本地量化策略脚本之间的自动化数据接口。<br><sub>💡 官方 Python API 客户端，支持以编程方式参数化执行 Dune SQL 查询、拉取最新结果集、管理自定义数据集及上传 CSV，方便将链上信号直接并入量化研究与实盘管道。</sub> | `pip install dune-client，配置 DUNE_API_KEY 后使用 DuneClient().get_latest_r…` |
| 12 | [**Demeter**](https://github.com/zelos-alpha/demeter) | MEV、DEX 套利与 DeFi 策略回测 | `GitHub Repo` | 强烈推荐 | ⭐ 91<br><sub>2026-10-24</sub> | 面向 DeFi 协议的模块化 Python 链上量化回测框架，解决集中流动性区间做市、无常损失测算与复合借贷对冲策略难以精准仿真的痛点。<br><sub>💡 专为 DeFi 策略打造的 Python 回测框架，精准还原 Uniswap V3 集中流动性（LP）做市、代币兑换、Aave 借贷与期权机制，配合 demeter-fetch 提取链上日…</sub> | `pip install zelos-demeter，配合 zelos-alpha/demeter-fetch 下载池子历史事件并运行 Un…` |
| 13 | [**Awesome Web3 MCP Servers**](https://github.com/demcp/awesome-web3-mcp-servers) | Crypto/DeFi AI Agent 与 MCP 生态 | `Awesome List` | 前沿追踪 | ⭐ 618<br><sub>2025-05-22</sub> | 社区精选维护的 Web3 与 DeFi MCP Server 开源导航清单，覆盖链上数据检索、协议交互与智能体交易工具链。<br><sub>💡 系统聚合 2025–2026 涌现的 Web3、DeFi、行情接口、跨链执行、链上组合追踪与智能合约安全分析 MCP Server，是追踪 AI Agent 接入加密量化基础设施的高效入口。</sub> | `按场景检索对应 MCP 仓库，结合只读权限与沙盒风控配置快速组装个人加密投研或交易监控 Agent。` |
| 14 | [**Tycho**](https://github.com/propeller-heads/tycho) | MEV、DEX 套利与 DeFi 策略回测 | `GitHub Repo` | 前沿追踪 | ⭐ 210<br><sub>2026-12-29</sub> | PropellerHeads 开源的高性能链上流动性索引与 DEX 链下仿真引擎，赋能原子套利搜索、订单路由优化与多协议 DeFi 策略回测。<br><sub>💡 聚焦低延迟 DEX 状态索引与链下多跳池子模拟（含 tycho-simulation 与 tycho-x 扩展），覆盖 Uniswap v2/v3、Balancer、Curve 等主流 A…</sub> | `通过 Rust crate 引入 tycho-simulation 或部署 Tycho 索引服务，订阅实时池子状态并在链下求解最优交易路由…` |
| 15 | [**CryptoQuant Official MCP Server**](https://github.com/CryptoQuantOfficial/cryptoquant-mcp) | Crypto/DeFi AI Agent 与 MCP 生态 | `MCP Server` | 前沿追踪 | ⭐ 10<br><sub>2026-12-23</sub> | 机构级链上数据平台 CryptoQuant 官方推出的 Model Context Protocol 服务，加速“AI 投研代理 + 链上微观指标归因”新工作流落地。<br><sub>💡 官方开源 MCP Server，直接向 Claude、Cursor 等 AI Agent 暴露 245+ 机构级链上与衍生品指标（MVRV、SOPR、交易所净流入/出、巨鲸行为、资金费率）…</sub> | `通过 npx cryptoquant-mcp 本地启动，或在 MCP 客户端中配置官方远程端点 https://mcp.cryptoqua…` |
| 16 | [**DefiLlama MCP Server**](https://github.com/dcSpark/mcp-server-defillama) | Crypto/DeFi AI Agent 与 MCP 生态 | `MCP Server` | 前沿追踪 | ⭐ 9<br><sub>2025-03-17</sub> | dcSpark 开源的 DefiLlama 协议标准 MCP 服务封装，让 AI Agent 可直接对话式检索与对比全网 DeFi 流动性与收益率数据。<br><sub>💡 将 DefiLlama 的协议 TVL、公链拆解、稳定币规模与代币历史价格能力封装为标准 MCP 工具接口，便于多智能体投研系统自动化完成跨链资金迁移监测与 DeFi 收益率筛选。</sub> | `在支持 MCP 的客户端中配置 npx @mcp-dockmaster/mcp-server-defillama 或按仓库说明源码构建运行。` |
| 17 | [**OctoBot**](https://github.com/Drakkar-Software/OctoBot) | 交易所连接与通用量化框架 | `GitHub Repo` | 进阶扩展 | ⭐ 7.09k<br><sub>2026-12-22</sub> | 模块化开源加密自动交易框架，提供可视化 Web 界面与灵活的评估器/策略扩展机制，适合个人与小型团队托管自动化策略。<br><sub>💡 模块化插件体系与自带 Web 控制面板，内置网格、定投（DCA）、指标信号与多策略组合管理，大幅降低自动化交易编排与日常运维门槛。</sub> | `支持官方 Docker 镜像启动或源码安装，在本地 Web UI 中配置交易所 API 与网格/策略模板。` |
| 18 | [**Freqtrade Strategies**](https://github.com/freqtrade/freqtrade-strategies) | 资金费率套利与策略模板 | `Template` | 进阶扩展 | ⭐ 5.76k<br><sub>2026-12-05</sub> | Freqtrade 官方维护的开源加密交易策略参考仓库，提供丰富的实战级指标与风控编写范例。<br><sub>💡 汇集大量遵循 Freqtrade 标准接口的可运行现货与合约策略脚本，涵盖趋势跟踪、均值回归、多指标共振与动态止盈止损范式，适合作为策略研究与信号工程的基线代码库。</sub> | `克隆仓库后将目标策略文件放入 user_data/strategies/，使用 freqtrade backtesting 验证并结合自定…` |
| 19 | [**Funding Rate Arbitrage Scanner**](https://github.com/aoki-h-jp/funding-rate-arbitrage) | 资金费率套利与策略模板 | `GitHub Repo` | 进阶扩展 | ⭐ 316<br><sub>2023-11-05</sub> | 轻量开源 Python 跨交易所永续合约资金费率监控与套利筛选工具，直观展示多场所 Delta 中性费率套利的数据采集与机会发现逻辑。<br><sub>💡 专注抓取 Binance、Bybit、OKX、Gate.io 等多平台永续合约实时资金费率，快速定位跨所费率极值差，为 Delta 中性资金费率套利与跨所对冲策略提供轻量开源参考实现。</sub> | `克隆 Python 仓库并安装依赖，定时拉取多交易所永续资金费率表筛选正负套利交易对，可与 Hummingbot/CCXT 执行层对接。` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] Uniswap v4 Hooks 动态费率与链上抗 LVR（Loss-Versus-Rebalancing）主动做市策略开源实现
- [ ] Hyperliquid 等高性能链上订单簿（CLOB）永续 DEX 的 Rust 微观结构做市与 CEX-DEX 混合延迟套利
- [ ] 跨链意图（Intent）Solver 网络与基于 Tycho / Revm / Alloy 的多链原子套利引擎演进
- [ ] 预测市场（Prediction Markets）跨平台定价偏差套利与做市策略开源框架（已逐步纳入 CCXT 等统一网关）
- [ ] 基于标准化 MCP Server 与执行风控沙盒的 AI Agent 自主链上投研、告警与半自动再平衡闭环
- [ ] 永续合约资金费率与期现基差动态网格（Funding Rate + Grid）组合收益策略的自动化风控模板
- [ ] 面向机构级多场所加密账户的统一保证金调度、自动减仓（ADL）防护与实时链上清算预警系统

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
