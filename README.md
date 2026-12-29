# Awesome AI Quant Trading, Financial Research & Valuation Skills

> AI 量化交易、金融投研与财报自动分析全景库：金融数据 API、财报拆解与 DCF 估值 Skills、开源回测引擎、AI Trading Agents、舆情监控与风控合规

[![Interactive Portal](https://img.shields.io/badge/🌐_在线交互式可视化门户-GitHub_Pages-1B4DFF?style=for-the-badge)](https://rosenfff.github.io/awesome-ai-quant-finance-skills/) [![Items](https://img.shields.io/badge/精选收录-216_条-0D9488?style=for-the-badge)](#完整分类索引表) [![Stars](https://img.shields.io/badge/覆盖_GitHub_Stars-1,494,187-D97706?style=for-the-badge)](INDEX.md) [![Auto Update](https://img.shields.io/github/actions/workflow/status/RosenFFF/awesome-ai-quant-finance-skills/scheduled-update.yml?style=for-the-badge&label=定时自动更新)](https://github.com/RosenFFF/awesome-ai-quant-finance-skills/actions/workflows/scheduled-update.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-475569?style=for-the-badge)](LICENSE)

**最后同步日期**：`2026-12-29` ｜ **GitHub 已核验开源项目**：`194` 个 ｜ **未来追踪留空槽位**：`80` 个 ｜ **自动更新频率**：每周一 10:00 (UTC+8) 自动同步

## 🌐 快速入口

- **交互式可视化门户**：👉 [https://rosenfff.github.io/awesome-ai-quant-finance-skills/](https://rosenfff.github.io/awesome-ai-quant-finance-skills/)（支持全文搜索、多维筛选、统计图表、索引表/卡片/架构视图切换与一键复制；本地 clone 后直接双击 `docs/index.html` 同样可用）
- **一页全量索引大表**：👉 [INDEX.md](INDEX.md)（全部条目扁平汇总，方便 `Ctrl+F` 极速检索）
- **未来留空扩展与定时发现池**：👉 [BACKLOG.md](BACKLOG.md)（预留更新槽位 + 定时巡检候选队列）
- **更新日志与贡献指南**：👉 [CHANGELOG.md](CHANGELOG.md) · [CONTRIBUTING.md](CONTRIBUTING.md)

## 🗺️ 知识体系全景架构

```mermaid
flowchart LR
    D["多市场数据底座<br>行情 / 财报 / 宏观 / 舆情"] --> R["AI 投研与估值引擎<br>SEC 拆解 / DCF / 因子挖掘"] --> B["策略回测与执行<br>VectorBT / Qlib / Freqtrade"] --> G["风控、归因与合规<br>组合优化 / 仓位控制 / 监控"]
```

## 🗂️ 12 大核心方向分类总览

| 编号 | 分类方向 | 精选数 | 累计 Stars | 核心定位 | 深度专题文档 | 留空槽位 |
| :-: | :--- | :-: | :-: | :--- | :-: | :-: |
| 01 | [**多市场金融数据 API 与行情底座 (美股/A股/港股/宏观)**](#cat-01-market-data-apis) | **22** | ⭐ 224.2k | 覆盖美股、A股、港股、宏观经济、监管披露与加密货币的多市场开源金融数据接口、商用级行情 SDK、AI Agent 原生 MCP Server 及本地时序存储底座全景知识库。 | [专题指南 →](categories/01-market-data-apis.md) | 7 项 |
| 02 | [**金融新闻舆情、另类数据与公告实时监控**](#cat-02-news-sentiment-altdata) | **17** | ⭐ 81.3k | 聚焦金融新闻舆情分析、财报电话会与 SEC/巨潮公告解析、雪球/财联社实时告警工作流、宏观日历/GDELT 另类数据及 Polymarket 预测市场 API 的开源生态全景… | [专题指南 →](categories/02-news-sentiment-altdata.md) | 6 项 |
| 03 | [**AI 财报拆解、基本面投研与 DCF 估值 Skills**](#cat-03-financial-analysis-skills) | **18** | ⭐ 355.3k | 聚焦 AI 财报拆解、SEC/XBRL 标准化解析、三表联动与动态 DCF/LBO 估值 Skills、多智能体基本面投研框架、金融 MCP 数据协议层及组合绩效归因工具，涵… | [专题指南 →](categories/03-financial-analysis-skills.md) | 6 项 |
| 04 | [**AI 因子挖掘、Alpha 研究与机器学习量化**](#cat-04-ai-factor-alpha) | **21** | ⭐ 214.4k | 系统梳理 AI 驱动的量化因子挖掘、Alpha 信号研究与机器学习投研全链路开源生态，覆盖 Microsoft Qlib、RD-Agent(Q)、Alpha158/360、W… | [专题指南 →](categories/04-ai-factor-alpha.md) | 7 项 |
| 05 | [**金融大模型 (FinLLM) 学术论文与权威 Benchmarks**](#cat-05-finllm-papers-benchmarks) | **19** | ⭐ 5.33k | 系统收录 22 项经 arXiv 与 GitHub 核实的金融大模型 (FinLLM) 奠基论文、GRPO 推理基座、财报问答基准、量化多智能体交易架构及 2025–2026… | [专题指南 →](categories/05-finllm-papers-benchmarks.md) | 6 项 |
| 06 | [**主流股票/期货开源量化回测与实盘引擎**](#cat-06-backtesting-frameworks) | **21** | ⭐ 186.1k | 系统梳理 22 个经核实的 Python/Rust/C++ 股票与期货开源量化回测及实盘引擎，覆盖 Rust/C++ 高性能核心、企业级多资产平台、经典事件驱动、高速向量化与… | [专题指南 →](categories/06-backtesting-frameworks.md) | 7 项 |
| 07 | [**Crypto 与链上量化、做市与套利开源框架**](#cat-07-crypto-defi-quant) | **19** | ⭐ 116.2k | 系统梳理 Crypto 加密资产自动化交易、高频做市、跨所资金费率/网格套利、链上数据索引、MEV 原子套利、DeFi 集中流动性回测以及 2025–2026 Crypto/… | [专题指南 →](categories/07-crypto-defi-quant.md) | 7 项 |
| 08 | [**多智能体 AI Trading Agents 与投资研究框架**](#cat-08-ai-trading-agents) | **10** | ⭐ 82.7k | 系统梳理开源多智能体 AI 投研与交易框架、自动化量化研发（Quant R&D）智能体、金融 MCP 数据与券商工具服务器及严谨长周期回测基准，助力构建可审计、低幻觉的下一代… | [专题指南 →](categories/08-ai-trading-agents.md) | 7 项 |
| 09 | [**组合优化、风险管理、Kelly 公式与合规风控**](#cat-09-portfolio-risk-ops) | **20** | ⭐ 48.1k | 全面覆盖量化组合优化、凸规划求解器、风险平价与 Kelly 仓位控制、衍生品与波动率风控、绩效归因、回测过拟合防范及算法合规治理的权威开源库、奠基论文与监管指南。 | [专题指南 →](categories/09-portfolio-risk-ops.md) | 7 项 |
| 10 | [**K线图表、投研看板与净值归因可视化工具**](#cat-10-quant-viz-dashboards) | **17** | ⭐ 129.8k | 全面盘点量化投研与实盘交易可视化开源生态，覆盖 Web/Python 高性能 K 线图表引擎、WebGPU/MCP 前沿 AI 行情终端、WebAssembly 流式投研看板… | [专题指南 →](categories/10-quant-viz-dashboards.md) | 6 项 |
| 11 | [**券商程序化交易接口、模拟盘与执行基建**](#cat-11-broker-execution-apis) | **14** | ⭐ 8.57k | 全面梳理全球主流券商程序化交易 API、模拟盘仿真环境与统一执行基建，涵盖 Interactive Brokers、Alpaca、Charles Schwab、Webull、… | [专题指南 →](categories/11-broker-execution-apis.md) | 7 项 |
| 12 | [**量化经典书单、学习路线与高星 Awesome 合集**](#cat-12-quant-books-awesome) | **18** | ⭐ 42.2k | 全面收录量化金融与算法交易领域最高星 GitHub Awesome 导航合集、经典名著官方/社区配套代码库、权威自学书单与公开讲义、量化求职面试题库，以及 2025–2026… | [专题指南 →](categories/12-quant-books-awesome.md) | 7 项 |

## 📑 完整分类索引表

> 💡 提示：点击每个分类标题后的 **「深度综述与图谱」** 可阅读该方向的系统方法论、选型对比、实操路线与专属 Mermaid 图。

<a id="cat-01-market-data-apis"></a>

### 01. 多市场金融数据 API 与行情底座 (美股/A股/港股/宏观)（22 条）

> 覆盖美股、A股、港股、宏观经济、监管披露与加密货币的多市场开源金融数据接口、商用级行情 SDK、AI Agent 原生 MCP Server 及本地时序存储底座全景知识库。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/01-market-data-apis.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**OpenBB Platform (ODP)**](https://github.com/openbq-org/OpenBB) | 多市场统一数据平台 | `Platform` | 必看核心 | ⭐ 77.1k | 开源多市场金融数据统一抽象层与 AI 原生投研工作台，以“连接一次、多端消费”架构打通美股、期权、宏观、加密等多维数据源，面向 Python、Excel、REST API 与 AI Agent 输出标准化数据。 |
| [**CCXT**](https://github.com/ccxt/ccxt) | 加密货币与高频行情流 | `GitHub Repo` | 必看核心 | ⭐ 45.4k | 加密货币领域最权威的开源多交易所行情与交易连接库，以统一数据模型消除各交易所接口差异，是加密量化研究、行情采集与跨所执行引擎的事实标准。 |
| [**yfinance**](https://github.com/ranaroussi/yfinance) | 美股与全球轻量接口 | `GitHub Repo` | 必看核心 | ⭐ 26.3k | 面向 Yahoo Finance 的 Python 开源封装库，零门槛提供全球股票历史 OHLCV、复权价、期权链、分红拆股与基础财报，是金融数据科学与教学研究事实标准。 |
| [**AKShare**](https://github.com/akfamily/akshare) | A股/港股与中文市场 | `GitHub Repo` | 必看核心 | ⭐ 24.0k | 中文量化生态最核心的开源财经数据接口库，聚合东方财富、新浪、同花顺及各类公开统计口径数据，覆盖跨市场行情、基本面与宏观另类指标，是个人投研首选入口。 |
| [**Tushare (Pro)**](https://github.com/waditu/tushare) | A股/港股与中文市场 | `Platform` | 必看核心 | ⭐ 15.5k | 国内历史最悠久且数据规范度领先的金融大数据平台，覆盖 A股、港股、美股、期货、公募基金与宏观指标，适合构建高保真多因子量化回测数据库。 |
| [**EdgarTools (SEC EDGAR)**](https://github.com/dgunning/edgartools) | 宏观经济与监管披露 | `GitHub Repo` | 必看核心 | ⭐ 3.12k | 开源美股监管公告与 XBRL 财报解析利器，直接从美国证监会官方源拉取高保真一手财务报表、机构持仓与重大事项披露，兼具基本面量化与 AI 投研阅读能力。 |
| [**FRED API & fredapi**](https://github.com/mortada/fredapi) | 宏观经济与监管披露 | `GitHub Repo` | 必看核心 | ⭐ 1.73k | 美联储圣路易斯分行权威宏观经济数据库（FRED/ALFRED）的标杆 Python 客户端，是大类资产配置、利率择时与宏观因子模型不可或缺的权威数据源。 |
| [**Massive (原 Polygon.io) Python Client**](https://github.com/massive-com/client-python) | 机构级行情与券商 SDK | `GitHub Repo` | 必看核心 | ⭐ 1.52k | 美股及衍生品机构级行情标杆服务 Massive（原 Polygon.io）官方 Python SDK，提供高并发 REST 与低延迟 WebSocket 接口，是商用量化回测、实盘行情与金融 SaaS 的主流付费底座。 |
| [**FinanceDatabase**](https://github.com/JerBouma/FinanceDatabase) | 多市场统一数据平台 | `GitHub Repo` | 强烈推荐 | ⭐ 9.79k | 开源全球金融标的离线元数据索引库，收录全球股票、ETF、共同基金、指数、外汇、货币市场与加密货币分类信息，解决量化选股初期“找不到全市场标的代码列表”的痛点。 |
| [**efinance**](https://github.com/Micro-sheep/efinance) | A股/港股与中文市场 | `GitHub Repo` | 强烈推荐 | ⭐ 4.22k | 面向东方财富数据源的轻量级 Python 金融行情抓取库，覆盖股票、ETF、可转债与基金的实时快照、历史 K 线和主力资金流向，开箱即用。 |
| [**ib_async**](https://github.com/ib-api-reloaded/ib_async) | 机构级行情与券商 SDK | `GitHub Repo` | 强烈推荐 | ⭐ 1.85k | 盈透证券（Interactive Brokers）TWS API 的现代异步 Python 封装框架，覆盖全球美股、港股、欧股、期货、期权、外汇与债券实时行情及程序化交易。 |
| [**Alpaca-py**](https://github.com/alpacahq/alpaca-py) | 机构级行情与券商 SDK | `GitHub Repo` | 强烈推荐 | ⭐ 1.66k | 面向美股与加密货币算法交易开发者的统一官方 Python SDK，将行情订阅、历史数据拉取与模拟/实盘委托执行整合在同一类型安全框架内。 |
| [**YahooQuery**](https://github.com/dpguthrie/yahooquery) | 美股与全球轻量接口 | `GitHub Repo` | 强烈推荐 | ⭐ 943 | 主打异步高并发与深层结构化财务数据的 Yahoo Finance Python 封装库，适合需要一次性批量扫描多标的财务指标、估值与期权数据的研究脚本。 |
| [**Databento Python SDK**](https://github.com/databento/databento-python) | 机构级行情与券商 SDK | `GitHub Repo` | 强烈推荐 | ⭐ 349 | 面向中高频量化与微结构研究的机构级行情云平台官方 SDK，以按需计费与超高性能 DBN 二进制协议大幅降低获取纳秒级逐笔与全深度订单簿数据的门槛。 |
| [**Alpha Vantage API & Official MCP**](https://www.alphavantage.co/documentation/) | 机构级行情与券商 SDK | `Platform` | 强烈推荐 | ⭐ 234 | 老牌全栈云端金融数据 API 平台，兼具免费开发档与商用档，通过单一 API Key 同时输出多资产价格、技术指标、公司财报与新闻情绪，并率先完成官方 MCP 协议适配。 |
| [**BaoStock (证券宝)**](https://www.baostock.com) | A股/港股与中文市场 | `Tool` | 强烈推荐 | — | 面向中国证券市场的免费开源历史行情与基础财务 Python 接口，特别适合用于低成本、高稳定性地批量补全 A股长周期历史 K 线与复权底座。 |
| [**ArcticDB**](https://github.com/man-group/ArcticDB) | AI Agent 金融数据 MCP 与存储底座 | `GitHub Repo` | 前沿追踪 | ⭐ 3.17k | 机构级开源高性能金融时序 DataFrame 存储引擎，专门解决将各类行情 API 数据落盘后的高速读写、版本回溯与大规模多因子回测 I/O 瓶颈问题。 |
| [**Financial Datasets MCP Server**](https://github.com/financial-datasets/mcp-server) | AI Agent 金融数据 MCP 与存储底座 | `MCP Server` | 前沿追踪 | ⭐ 2.35k | Financial Datasets 官方维护的金融数据 MCP Server，为 Claude、Cursor 及自研多智能体投研系统提供标准化、低噪音的美股基本面财报与市场行情工具调用接口。 |
| [**AKTools (AKShare HTTP & MCP)**](https://github.com/akfamily/aktools) | AI Agent 金融数据 MCP 与存储底座 | `MCP Server` | 前沿追踪 | ⭐ 1.62k | AKShare 官方开源的跨语言 HTTP API 与 Model Context Protocol (MCP) 服务包装层，打通中国市场开源财经数据向非 Python 应用与 AI 投研智能体的最后一公里。 |
| [**DefeatBeta API**](https://github.com/defeat-beta/defeatbeta-api) | 美股与全球轻量接口 | `GitHub Repo` | 前沿追踪 | ⭐ 833 | 专为解决 Yahoo Finance 频繁限流与结构失效而生的新一代开源金融数据库，以“Hugging Face 数据集 + DuckDB 本地引擎”新范式提供免 Key、高稳定的美股行情与财报检索。 |
| [**MOOTDX**](https://github.com/mootdx/mootdx) | A股/港股与中文市场 | `GitHub Repo` | 进阶扩展 | ⭐ 2.48k | 纯 Python 封装的通达信（TDX）本地与在线行情读取工具库，为国内量化开发者提供轻量、高速、脱离 Web 反爬限制的 A股行情获取通道。 |
| [**LongPort OpenAPI SDK**](https://github.com/longportapp/openapi) | A股/港股与中文市场 | `GitHub Repo` | 进阶扩展 | ⭐ 12 | 长桥证券官方开源的多语言跨市场券商行情与交易 SDK，底层基于 Rust/Protobuf 构建，是港股与美股个人及小型量化团队获取实时深度行情与低延迟下单的优质底座。 |

<details><summary>📥 本分类预留更新槽位（7 项待追踪，点击展开）</summary>

- [ ] 金融数据 MCP Server 标准化与权限治理：追踪 OpenBB、Massive、Alpha Vantage、AKTools 等官方 MCP 在工具组合、内存 SQL 查询与 Token 成本控制上的演进
- [ ] 去爬虫化的开放数据集分发范式：关注类似 DefeatBeta API 基于 Hugging Face Parquet 与 DuckDB 本地零限流查询的模式在 A股与港股市场的复制
- [ ] 美股与多资产高频 L2/L3 数据云原生化：持续跟踪 Databento DBN 与 Massive 等按量计费逐笔数据底座在个人量化与中小团队中的降本边界
- [ ] Point-in-Time (PIT) 防未来函数开源基建：追踪围绕 SEC XBRL 公告日对齐、ALFRED 宏观修正版本（Vintage）及 A股退市股复权回测的自动化校验工具
- [ ] 多市场券商 OpenAPI 与实盘行情融合：观察 LongPort、Alpaca、IBKR (ib_async) 及富途等券商接口在 Rust/Python 异步推流与期权希腊值订阅方面的能力扩展
- [ ] AI 金融投研专用的非结构化披露解析：关注 EdgarTools 等库对财报附注、电话会议纪要（Earnings Call）及 13F 机构持仓变动的结构化提取与 RAG 融合
- [ ] 轻量级本地金融时序引擎演进：追踪 ArcticDB、DuckDB 与 Polars 在单机十亿行级日内 Tick 行情切片、版本快照与增量更新场景下的性能基准

</details>

<a id="cat-02-news-sentiment-altdata"></a>

### 02. 金融新闻舆情、另类数据与公告实时监控（17 条）

> 聚焦金融新闻舆情分析、财报电话会与 SEC/巨潮公告解析、雪球/财联社实时告警工作流、宏观日历/GDELT 另类数据及 Polymarket 预测市场 API 的开源生态全景图谱。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/02-news-sentiment-altdata.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**FinGPT**](https://github.com/AI4Finance-Foundation/FinGPT) | 金融情感模型与大模型 | `GitHub Repo` | 必看核心 | ⭐ 21.9k | 开源金融大语言模型标杆生态，覆盖自动化金融新闻与社媒数据清洗、轻量微调情感分析、财经问答与股价方向预测等核心投研任务。 |
| [**FinBERT (ProsusAI)**](https://github.com/ProsusAI/finBERT) | 金融情感模型与大模型 | `GitHub Repo` | 必看核心 | ⭐ 2.34k | 基于大规模金融语料（TRC2-financial）二次预训练并在 Financial PhraseBank 上微调的情感分类模型与开源代码库，是新闻舆情因子构建的工业级基线。 |
| [**Polymarket Python CLOB Client**](https://github.com/Polymarket/py-clob-client) | 预测市场数据与量化代理 | `GitHub Repo` | 必看核心 | ⭐ 1.23k | 全球最大链上预测市场 Polymarket 的官方 Python 交易与盘口接口库，是将宏观政策、选举与财报事件实时隐含概率纳入量化交易体系的核心基础设施。 |
| [**FinBERT: Financial Sentiment Analysis with Pre-trained Language Models**](https://arxiv.org/abs/1908.10063) | 金融情感模型与大模型 | `Paper/Benchmark` | 必看核心 | — | 提出 FinBERT 的开创性学术论文（arXiv:1908.10063），深入剖析金融文本专业术语与隐含语境对语言模型迁移学习的影响及微调策略。 |
| [**RSSHub**](https://github.com/DIYgod/RSSHub) | 中文公告与舆情实时告警 | `Workflow` | 强烈推荐 | ⭐ 47.9k | 全球领先的开源万物转 RSS 聚合引擎，是搭建低成本、可扩展、多平台（财联社/雪球/巨潮/监管机构）实时财经快讯与舆情告警管线的底层利器。 |
| [**Finnhub Python Client**](https://github.com/Finnhub-Stock-API/finnhub-python) | 宏观日历与另类数据底座 | `Tool` | 强烈推荐 | ⭐ 1.11k | 机构级财经与另类数据服务 Finnhub 的官方 Python 客户端，为个人与中小量化团队提供开箱即用的美股新闻情绪、事件日历与另类指标 API 入口。 |
| [**sec-parser**](https://github.com/domesly/sec-parser) | SEC 公告解析与监控 | `GitHub Repo` | 强烈推荐 | ⭐ 301 | 面向大模型与深度文本挖掘的 SEC 公告语义解析引擎，解决传统正则切片在复杂 HTML 财报排版中极易失效的工程痛点。 |
| [**gdelt-doc-api (gdeltdoc)**](https://github.com/alex9smith/gdelt-doc-api) | 宏观日历与另类数据底座 | `GitHub Repo` | 强烈推荐 | ⭐ 236 | 全球事件、语言与语调数据库（GDELT 2.0 Doc API）的轻量级 Python 客户端，广泛用于外汇、国债期货与大宗商品的地缘政治风险及宏观情绪 Alpha 挖掘。 |
| [**CNInfoHedgeCrawler**](https://github.com/Interstellar1217/CNInfoHedgeCrawler) | 中文公告与舆情实时告警 | `Workflow` | 强烈推荐 | ⭐ 16 | 开箱即用的 A 股巨潮资讯公告定向爬取、PDF 结构化字段提取与实时告警工作流，极适合搭建垂直事件驱动监控与 AI 公告初筛管道。 |
| [**EarningsCall Analysis Toolkit**](https://github.com/EarningsCall/earnings-call-analysis) | 财报电话会抽取与分析 | `Tool` | 强烈推荐 | ⭐ 6 | 围绕 EarningsCall 结构化电话会数据库打造的开源分析工具集与代码示例，帮助量化团队快速构建电话会文字稿拉取、管理层语气对比与关键事件提取流水线。 |
| [**FinBERT-Tone**](https://huggingface.co/yiyanghkust/finbert-tone) | 金融情感模型与大模型 | `Model` | 强烈推荐 | — | 香港科技大学开源的金融语调分析预训练模型，专注识别分析师研报、财报披露及财经新闻中的细微正面、负面与中性情绪倾向。 |
| [**Polymarket Agents**](https://github.com/Polymarket/agents) | 预测市场数据与量化代理 | `Template` | 前沿追踪 | ⭐ 3.82k | Polymarket 官方发布的开源 AI 交易智能体模板，完整示范如何将实时财经新闻、外部检索数据与大模型概率推理转化为预测市场的自动化定价套利系统。 |
| [**sec-edgar-mcp**](https://github.com/stefanoamorelli/sec-edgar-mcp) | SEC 公告解析与监控 | `MCP Server` | 前沿追踪 | ⭐ 399 | 将 SEC EDGAR 官方公告与内部人交易数据直接暴露为标准化 Model Context Protocol 工具的开源服务端，助力 AI 投研助手零代码核查一手披露文件。 |
| [**Polymarket Agent Skills**](https://github.com/Polymarket/agent-skills) | 预测市场数据与量化代理 | `Agent Skill` | 前沿追踪 | ⭐ 213 | 面向自主智能体时代的 Polymarket 官方 Agent Skill 知识与操作规范库，使大模型助手能够稳定、准确地构建预测市场实时监控与程序化交易工作流。 |
| [**cninfo-mcp**](https://github.com/youhaozhao/cninfo-mcp) | 中文公告与舆情实时告警 | `MCP Server` | 前沿追踪 | ⭐ 32 | 专为 A 股公告研究打造的巨潮资讯网 MCP Server，打通中文上市公司法定披露文件与前沿大模型 Agent 实时调用的最后一公里。 |
| [**pysnowball**](https://github.com/uname-yang/pysnowball) | 中文公告与舆情实时告警 | `GitHub Repo` | 进阶扩展 | ⭐ 1.86k | 对接国内核心投资社区雪球网的 Python 接口封装库，常被量化团队用于采集国内投资者情绪热度、雪球组合资金流与社区讨论度因子。 |
| [**concall-parser**](https://github.com/JS12540/concall-parser) | 财报电话会抽取与分析 | `GitHub Repo` | 进阶扩展 | ⭐ 6 | 面向投资者关系电话会（Conference Call）纪要的开源 LLM 结构化解析工具，将非结构化长篇问答高效提炼为可入库的业绩与风险字段。 |

<details><summary>📥 本分类预留更新槽位（6 项待追踪，点击展开）</summary>

- [ ] 多模态财报电话会信号提取：融合语音停顿、语速波动、声学情绪与文本 Q&A 回避度检测，构建管理层信心量化因子。
- [ ] 预测市场跨平台微观结构与对冲：追踪 Polymarket 与 Kalshi 等合规预测市场之间的跨市套利、事件流动性深度及宏观利率/选举隐含概率外溢效应。
- [ ] 金融 MCP 协议低延迟流式化：关注支持 WebSocket/SSE 推送、具备严格时间戳校验与权限审计的机构级金融数据 MCP Server 标准演进。
- [ ] 端侧小参数金融情绪蒸馏模型：追踪基于 1B-8B 参数蒸馏与 QLoRA 微调的中文/双语金融专有模型，在保证推理精度下压低全市场新闻实时打分算力成本。
- [ ] A 股与港股公告 iXBRL/多栏表格高精度解析：聚焦复杂年报附注、业绩预告、减持/增持与定增公告的端到端视觉文档解析（VLM + Layout Parser）开源工具。
- [ ] 虚假新闻与 AI 幻觉风控防线：建立跨信源交叉核验、官方披露源优先加权与突发社媒谣言识别机制，防止事件驱动交易 Agent 被恶意舆情操纵。

</details>

<a id="cat-03-financial-analysis-skills"></a>

### 03. AI 财报拆解、基本面投研与 DCF 估值 Skills（18 条）

> 聚焦 AI 财报拆解、SEC/XBRL 标准化解析、三表联动与动态 DCF/LBO 估值 Skills、多智能体基本面投研框架、金融 MCP 数据协议层及组合绩效归因工具，涵盖头部开源标杆与 2025–2026 前沿基准。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/03-financial-analysis-skills.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**AI Hedge Fund**](https://github.com/virattt/ai-hedge-fund) | 自主基本面投研与多智能体框架 | `GitHub Repo` | 必看核心 | ⭐ 65.3k | 面向股票研究与模拟对冲基金运作的多智能体开源框架，通过并行编排多位传奇投资人风格代理与基本面、估值、情绪、风险管理代理协同生成投资信号。 |
| [**Anthropic Financial Services Plugins**](https://github.com/anthropics/financial-services) | 三表联动、DCF 估值与投行建模 Skills | `Agent Skill` | 必看核心 | ⭐ 42.3k | Anthropic 官方开源的机构级金融服务工作流自动化仓库与插件市场，覆盖投行、股票研究、PE 与资管场景，可直接部署至 Claude Code、Claude Cowork 或 Managed Agents API。 |
| [**Dexter**](https://github.com/virattt/dexter) | 自主基本面投研与多智能体框架 | `GitHub Repo` | 必看核心 | ⭐ 28.1k | 基于 TypeScript 与 Bun 构建的自主深度财务研究 Agent，能够将复杂投研提问拆分为可执行研究计划，自动抓取实时财报与行情并经自我校验后输出结构化结论。 |
| [**FinRobot**](https://github.com/AI4Finance-Foundation/FinRobot) | 自主基本面投研与多智能体框架 | `Platform` | 必看核心 | ⭐ 8.66k | AI4Finance 基金会打造的开源金融智能体平台与投研工作站，融合基础大模型、定量金融工具与金融思维链（Financial CoT）以实现可信财报分析与股权研报自动化生成。 |
| [**FinanceToolkit**](https://github.com/JerBouma/FinanceToolkit) | 财务比率引擎与组合绩效归因工具 | `Tool` | 必看核心 | ⭐ 5.72k | 将确定性财务公式计算与大模型 MCP 协议无缝结合的标杆开源库，彻底解决 LLM 直接计算 DuPont 拆解、WACC、盈利与偿债比率时易产生算术幻觉的痛点。 |
| [**OpenBB Copilot**](https://github.com/OpenBB-finance/openbb-copilot) | 财报数据、SEC XBRL 解析与金融 MCP 协议层 | `Platform` | 必看核心 | ⭐ 2 | OpenBB 推出的金融工作空间专属 AI 副驾驶，允许分析师以自然语言操控终端仪表盘、联查基本面与行情组件并执行交互式深度投研。 |
| [**Finance Agent Benchmark (FAB)**](https://arxiv.org/abs/2508.00828) | 金融投研 Agent 评测基准与前沿论文 | `Paper/Benchmark` | 必看核心 | — | arXiv:2508.00828 权威金融 Agent 评测基准，聚焦检索最新 EDGAR 披露文件与多步定量建模能力，是衡量 AI 基本面分析师实战能力的行业风向标。 |
| [**TradingAgents**](https://github.com/TauricResearch/TradingAgents) | 自主基本面投研与多智能体框架 | `GitHub Repo` | 强烈推荐 | ⭐ 127.7k | 仿真实机构投研与交易团队组织架构的多智能体 LLM 框架，通过跨角色信息汇集、正反方逻辑辩论与风险审查产出透明的自然语言研判。 |
| [**Anthropic Claude Cookbooks (Financial Modeling Skills)**](https://github.com/anthropics/claude-cookbooks) | 三表联动、DCF 估值与投行建模 Skills | `Guide` | 强烈推荐 | ⭐ 57.0k | Anthropic 官方实践手册与代码范例集中的金融建模专题，提供标准化财务建模 Skill 编写范式与可复现估值分析模板。 |
| [**QuantStats**](https://github.com/ranaroussi/quantstats) | 财务比率引擎与组合绩效归因工具 | `Tool` | 强烈推荐 | ⭐ 8.17k | 量化与基本面多因子选股策略常用的组合绩效评估与可视化报告工具，适合在 AI 投研工作流末端自动生成标准化回测与风险收益诊断单。 |
| [**Equity Research Skill**](https://github.com/rollingSirius/equity-research-skill) | 三表联动、DCF 估值与投行建模 Skills | `Agent Skill` | 强烈推荐 | ⭐ 507 | 面向 Agent 原生环境的跨市场个股深度基本面研究与定量估值 Skill，将卖方深度报告写作规范与确定性估值脚本封装为可复用技能。 |
| [**Claude Office Skills (3-Statement & DCF)**](https://github.com/fivetaku/claude-office-skills) | 三表联动、DCF 估值与投行建模 Skills | `Agent Skill` | 强烈推荐 | ⭐ 76 | 面向本地办公文件的模块化金融建模技能库，使 AI 编程代理能够在无桌面 Office 依赖下直接构建、校验与更新专业级三表联动 Excel 模型和投研演示文稿。 |
| [**ValueCell**](https://github.com/ValueCell-ai/valuecell) | 自主基本面投研与多智能体框架 | `Platform` | 前沿追踪 | ⭐ 11.1k | 社区驱动的开源金融多智能体应用平台，支持编排专业化 AI 投研团队协同完成深度基本面分析、组合监控、舆情追踪与本地化投研知识沉淀。 |
| [**WorldFin Terminal & XBRL-to-DCF MCP**](https://github.com/todda98/worldfin) | 财报数据、SEC XBRL 解析与金融 MCP 协议层 | `MCP Server` | 前沿追踪 | ⭐ 23 | 集成零门槛实时行情源、XBRL 自动化 DCF 建模导出与全功能 MCP 协议接口的开源 AI 投研终端，大幅降低个人开发者搭建端到端估值环境的成本。 |
| [**Equity Research Agent (10-Tab Excel & DCF Pipeline)**](https://github.com/siddheshumrigar-tech/equity-research-agent) | 三表联动、DCF 估值与投行建模 Skills | `Workflow` | 前沿追踪 | ⭐ 2 | 端到端自主一级券商水准股权研究与 DCF 财务建模流水线，展示如何通过规范化提示词与代码生成交付完整多页签动态 Excel 估值簿与机构风格深度覆盖研报。 |
| [**Deep FinResearch Bench**](https://arxiv.org/abs/2604.21006) | 金融投研 Agent 评测基准与前沿论文 | `Paper/Benchmark` | 前沿追踪 | — | arXiv:2604.21006 机构级金融深度研究评测基准，重点检验深度研究 Agent 在复杂公司基本面分析、估值假设合理性及原始财报引用准确性上的专业水准。 |
| [**FinRpt: Dataset, Evaluation System and Multi-agent Framework for Equity Research Report Generation**](https://arxiv.org/abs/2511.07322) | 金融投研 Agent 评测基准与前沿论文 | `Paper/Benchmark` | 前沿追踪 | — | arXiv:2511.07322 学术前沿论文（AAAI 2026 录用方向），专门攻克端到端股票深度研报的数据融合、多智能体撰写架构与自动化质量评测难题。 |
| [**PyFolio Reloaded**](https://github.com/stefan-jansen/pyfolio-reloaded) | 财务比率引擎与组合绩效归因工具 | `Tool` | 进阶扩展 | ⭐ 650 | 机构级开源投资组合绩效与风险归因库，弥补原版 pyfolio 停更后的生态缺口，常与基本面因子回测框架及 AI 投研组合构建环节配合使用。 |

<details><summary>📥 本分类预留更新槽位（6 项待追踪，点击展开）</summary>

- [ ] 财报 PDF 跨页复杂附注、Non-GAAP 调节表与分部明细的多模态视觉-XBRL 联合对齐解析
- [ ] 覆盖美股 US GAAP、港股 IFRS 与 A 股 CAS 跨会计准则自动口径转换与可比公司估值对齐 Skills
- [ ] 具备自动资产负债表配平检查（Balance Sheet Check = 0）与循环引用迭代求解的动态 Excel 建模代理标准
- [ ] 面向买方与卖方合规审计的“单元格级数字血缘（Lineage）”与原始申报文件精确锚点溯源协议
- [ ] 结合业绩电话会实时音频转录与管理层问答语调偏移检测的事件驱动型财报瞬时拆解 Agent
- [ ] 严格杜绝前视偏差（Look-ahead Bias）与幸存者偏差的 AI 基本面研报跨周期实盘盲测基准

</details>

<a id="cat-04-ai-factor-alpha"></a>

### 04. AI 因子挖掘、Alpha 研究与机器学习量化（21 条）

> 系统梳理 AI 驱动的量化因子挖掘、Alpha 信号研究与机器学习投研全链路开源生态，覆盖 Microsoft Qlib、RD-Agent(Q)、Alpha158/360、WorldQuant 101 Alphas、TA-Lib、Pandas-TA Classic、Alphalens Reloaded、KunQuant、FinRL 与 2025–2026 前沿 LLM/Agent 自动挖因子框架及评测基准。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/04-ai-factor-alpha.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**Microsoft Qlib**](https://github.com/microsoft/qlib) | AI 量化全链路平台与因子基准集 | `Platform` | 必看核心 | ⭐ 51.7k | 微软亚洲研究院开源的工业级 AI 量化投资研究平台，覆盖数据处理、表达式特征工程、机器学习/深度学习模型训练、滚动预测、组合优化与精细化回测全流程，是目前学术界与工业界复现 AI 量化论文的事实标准底座。 |
| [**Qlib Alpha158 / Alpha360 因子基准集**](https://github.com/microsoft/qlib/blob/main/qlib/contrib/data/handler.py) | AI 量化全链路平台与因子基准集 | `Template` | 必看核心 | ⭐ 51.7k | Qlib 官方内置的两大经典量化特征工程处理器（Data Handler），分别面向梯度提升树模型（Alpha158 人工构造量价特征）与深度学习时序模型（Alpha360 原始 60 日量价序列），广泛用作各类 AI 因子挖掘研究的基线标准。 |
| [**Machine Learning for Trading (ML4T)**](https://github.com/stefan-jansen/machine-learning-for-trading) | 前沿基准评测、实战教材与生态导航 | `Guide` | 必看核心 | ⭐ 22.8k | 机器学习量化领域口碑最高的实战教材与开源代码宝库，通过上百个端到端 Jupyter 案例系统讲解从特征工程、Alphalens 因子诊断、树模型与神经网络建模到回测落地的完整工程规范。 |
| [**FinRL (Financial Reinforcement Learning)**](https://github.com/AI4Finance-Foundation/FinRL) | 强化学习、符号回归与生成式神经网络因子挖掘 | `Platform` | 必看核心 | ⭐ 17.4k | AI4Finance 基金会发起的首个知名开源金融强化学习框架，提供覆盖市场环境、DRL 算法库与自动化交易流水线的“训练—测试—交易”全链路基础设施，深受科研与策略原型开发青睐。 |
| [**Microsoft RD-Agent / R&D-Agent-Quant (RD-Agent(Q))**](https://github.com/microsoft/RD-Agent) | LLM 与多智能体自动因子挖掘前沿 | `Workflow` | 必看核心 | ⭐ 16.0k | 微软开源的数据中心化多智能体自动研发框架，其量化分支 RD-Agent(Q) 深度集成 Qlib，打通金融研报解析/假设提出、代码实现、回测验证与迭代演化的全自动因子—模型联合优化闭环。 |
| [**TA-Lib Python (ta-lib-python)**](https://github.com/TA-Lib/ta-lib-python) | 技术指标计算、表达式编译与因子诊断验证 | `Tool` | 必看核心 | ⭐ 12.6k | 工业级 C 语言技术分析库 TA-Lib 的官方 Python 封装，提供 RSI、MACD、布林带、ATR 等经典技术指标及形态识别，长期作为量化特征计算的速度与数值精度基准参考。 |
| [**Alphalens Reloaded**](https://github.com/stefan-jansen/alphalens-reloaded) | 技术指标计算、表达式编译与因子诊断验证 | `Tool` | 必看核心 | ⭐ 726 | 由 ML4T 作者 Stefan Jansen 接力维护的 Alphalens 现代兼容版本，是 Python 量化领域验证单因子预测能力（IC、分层收益、换手与衰减）不可或缺的标准化诊断工具。 |
| [**101 Formulaic Alphas（WorldQuant 奠基论文）**](https://arxiv.org/abs/1601.00991) | AI 量化全链路平台与因子基准集 | `Paper/Benchmark` | 必看核心 | — | WorldQuant 研究员 Zura Kakushadze 发布的经典论文（arXiv:1601.00991），首次系统披露 101 个真实量化交易使用的数学公式化 Alpha，奠定了现代符号化量价因子算子体系与自动因子挖掘基准。 |
| [**Awesome Quant**](https://github.com/wilsonfreitas/awesome-quant) | 前沿基准评测、实战教材与生态导航 | `Awesome List` | 强烈推荐 | ⭐ 31.9k | GitHub 上最具影响力的量化金融开源资源总目录，全面汇集 Python、C++、Rust、R 等生态的因子分析、数据接入、统计建模、机器学习与回测框架，适合架构师做全景选型。 |
| [**FinRL-Meta**](https://github.com/AI4Finance-Foundation/FinRL-Meta) | 强化学习、符号回归与生成式神经网络因子挖掘 | `Paper/Benchmark` | 强烈推荐 | ⭐ 1.98k | FinRL 生态的核心市场仿真环境与基准评测层，致力于弥合金融机器学习中“理想仿真与实盘现实”的鸿沟，为强化学习及端到端 AI 量化策略提供标准化数据管道与公平对比基准。 |
| [**AlphaGen（强化学习协同因子集合挖掘）**](https://github.com/ICT-FinD-Lab/alphagen) | 强化学习、符号回归与生成式神经网络因子挖掘 | `GitHub Repo` | 强烈推荐 | ⭐ 1.32k | KDD 2023 里程碑式论文（arXiv:2306.12964）的官方开源实现，首次系统提出基于强化学习生成“协同公式化 Alpha 集合”的新范式，现已成为各类 LLM/RL 因子挖掘论文必比的经典基线。 |
| [**WorldQuant Alpha101 Python 开源实现**](https://github.com/yli188/WorldQuant_alpha101_code) | AI 量化全链路平台与因子基准集 | `GitHub Repo` | 强烈推荐 | ⭐ 924 | GitHub 上最具代表性的 WorldQuant 101 Formulaic Alphas Python 开源翻译实现之一，将论文中的抽象算子转化为可执行的 Pandas 代码，广泛用于量化入门教学、因子库冷启动与算子对齐验证。 |
| [**Pandas-TA Classic（pandas-ta 社区维护版）**](https://github.com/xgboosted/pandas-ta-classic) | 技术指标计算、表达式编译与因子诊断验证 | `Tool` | 强烈推荐 | ⭐ 510 | 纯 Python 生态下 Pandas 技术分析扩展库 pandas-ta 的活跃社区续作，无缝集成 DataFrame API，无需强制编译 C 底层即可快速构建上百种动量、波动率、成交量与趋势衍生特征。 |
| [**KunQuant（高性能金融因子表达式编译器）**](https://github.com/Menooker/KunQuant) | 技术指标计算、表达式编译与因子诊断验证 | `Tool` | 强烈推荐 | ⭐ 340 | 专为金融时序与跨截面因子表达式打造的开源编译器与优化执行引擎，将类 Alpha101 数学公式图自动优化并编译为极致性能的 C++ 代码，同时支持历史批量回测与低延迟流式实盘计算。 |
| [**QuantaAlpha**](https://github.com/QuantaAlpha/QuantaAlpha) | LLM 与多智能体自动因子挖掘前沿 | `Workflow` | 前沿追踪 | ⭐ 1.75k | 2026 年开源的 LLM 驱动演化式 Alpha 挖掘框架（arXiv:2602.07085），将端到端因子研究轨迹建模为可变异、可交叉的演化单元，突破单轮提示词探索瓶颈并强化跨市场风格切换鲁棒性。 |
| [**AlphaAgent**](https://github.com/RndmVariableQ/AlphaAgent) | LLM 与多智能体自动因子挖掘前沿 | `GitHub Repo` | 前沿追踪 | ⭐ 453 | 专注解决量化“Alpha 衰减（Alpha Decay）”痛点的 LLM 多智能体因子挖掘开源框架（arXiv:2502.16789），通过显式引入正则化探索机制有效遏制大模型生成同质化或过拟合公式。 |
| [**FactorBench（组合感知自动因子挖掘基准）**](https://arxiv.org/abs/2610.06947) | 前沿基准评测、实战教材与生态导航 | `Paper/Benchmark` | 前沿追踪 | — | 2026 年发布的首批面向自动因子挖掘的组合感知标准化评测基准（arXiv:2610.06947），打破仅看单因子样本内 IC 的局限，从真实净值、交易成本与跨期泛化维度全面检验各类 AI 挖因子方法。 |
| [**FactorMiner（自演化技能与经验记忆因子智能体）**](https://arxiv.org/abs/2602.14670) | LLM 与多智能体自动因子挖掘前沿 | `Paper/Benchmark` | 前沿追踪 | — | 2026 年发表并获 ICLR 录用的前沿研究（arXiv:2602.14670），提出轻量级自演化 Alpha 发现智能体框架，通过显式经验记忆与模块化技能调用实现跨轮次知识沉淀与低相关性因子库构建。 |
| [**Navigating the Alpha Jungle (LLM + MCTS 因子挖掘)**](https://arxiv.org/abs/2505.11122) | LLM 与多智能体自动因子挖掘前沿 | `Paper/Benchmark` | 前沿追踪 | — | 清华大学团队提出的 LLM 与蒙特卡洛树搜索（MCTS）深度融合框架（arXiv:2505.11122），将大模型的金融先验推理能力与 MCTS 的系统化树空间探索优势结合，显著提升符号因子发现效率。 |
| [**gplearn（遗传规划符号回归基础库）**](https://github.com/trevorstephens/gplearn) | 强化学习、符号回归与生成式神经网络因子挖掘 | `Tool` | 进阶扩展 | ⭐ 1.91k | Python 生态最经典的遗传规划（Genetic Programming）符号回归开源库，在 LLM 兴起之前一直是私募与学术界通过演化表达式树自动搜索量价公式因子的核心基线工具。 |
| [**AlphaForge（生成—预测网络与动态因子合成）**](https://github.com/DulyHao/AlphaForge) | 强化学习、符号回归与生成式神经网络因子挖掘 | `GitHub Repo` | 进阶扩展 | ⭐ 456 | AAAI 会议录用论文的官方开源代码，结合生成—预测神经网络（Generative-Predictive Neural Network）进行公式化因子挖掘，并引入随时间动态调整权重的组合模块以适配非平稳金融市场。 |

<details><summary>📥 本分类预留更新槽位（7 项待追踪，点击展开）</summary>

- [ ] 端到端封闭样本外 Agent 评测基准追踪（如 Quant-Arena arXiv:2610.30113 与实盘摩擦感知排行榜）
- [ ] 自演化经验记忆与模块化 Skill 架构在防因子同质化与跨市场迁移中的工程落地
- [ ] 基于 MCP 协议与多智能体蜂群（Lead/Miner/Reviewer）的无人值守量化投研流水线（如 QuantGPT / QuantaAlpha-claw）
- [ ] 金融时间序列基础模型（Financial Foundation Models）与传统表格树模型（LightGBM/CatBoost）的混合 Alpha 融合
- [ ] 多模态另类数据（财报电话会、供应链新闻、卫星与高频订单簿微结构）的联合因子提取与对齐
- [ ] GPU/CUDA 与 C++/Rust 级因子表达式即时编译（JIT）引擎对百万级候选因子秒级筛选的算力突破
- [ ] AI 挖掘因子的可解释性审计与经济假设一致性验证框架（如 FaVOR 等防伪相关与防 p-hacking 范式）

</details>

<a id="cat-05-finllm-papers-benchmarks"></a>

### 05. 金融大模型 (FinLLM) 学术论文与权威 Benchmarks（19 条）

> 系统收录 22 项经 arXiv 与 GitHub 核实的金融大模型 (FinLLM) 奠基论文、GRPO 推理基座、财报问答基准、量化多智能体交易架构及 2025–2026 无污染实盘评测基准，覆盖从静态金融 NLP 到 Agentic Quant 全链路。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/05-finllm-papers-benchmarks.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**FinMem**](https://github.com/pipiku915/FinMem-LLM-StockTrading) | 量化多智能体与策略研发论文 | `Paper/Benchmark` | 必看核心 | ⭐ 977 | 分层记忆增强型 LLM 股票交易智能体经典论文（arXiv:2311.13743），奠定了量化 Agent 长期记忆检索、时间衰减加权与交易反思架构基础。 |
| [**PIXIU (FinMA & FLARE)**](https://github.com/The-FinAI/PIXIU) | 金融基础与推理大模型 | `Paper/Benchmark` | 必看核心 | ⭐ 898 | NeurIPS 收录的综合性开源金融大模型框架（arXiv:2306.05443），集指令数据集 FIT、金融基座模型 FinMA 与统一评估套件于一体。 |
| [**FinQA**](https://github.com/czyssrs/FinQA) | 财报推理与综合评测基准 | `Paper/Benchmark` | 必看核心 | ⭐ 421 | EMNLP 2021 经典金融数值推理基准与论文（arXiv:2109.00122），开创了基于上市公司财报文本与表格进行多步算术推理的评测范式。 |
| [**FinanceBench**](https://github.com/patronus-ai/financebench) | 财报推理与综合评测基准 | `Paper/Benchmark` | 必看核心 | ⭐ 408 | Patronus AI 推出的工业级开卷金融问答基准（arXiv:2311.11944），揭示通用大模型在真实 SEC 财报问答中的高频幻觉与拒答不足问题。 |
| [**StockBench**](https://github.com/ChenYXxxx/stockbench) | 无污染实盘与 Agent 评测基准 | `Paper/Benchmark` | 必看核心 | ⭐ 191 | 2025 年无污染股票交易 Agent 评测基准与论文（arXiv:2510.02209），直面“大模型是否真能在真实市场稳定盈利”的核心命题，暴露多数模型跑输大盘的真实瓶颈。 |
| [**ConvFinQA**](https://github.com/czyssrs/ConvFinQA) | 财报推理与综合评测基准 | `Paper/Benchmark` | 必看核心 | ⭐ 129 | EMNLP 2022 多轮对话金融数值推理基准（arXiv:2210.03849），模拟分析师与系统的连续追问过程，检验模型跨轮次复合计算稳定性。 |
| [**FinBen**](https://github.com/The-FinAI/FinBen) | 财报推理与综合评测基准 | `Paper/Benchmark` | 必看核心 | ⭐ 19 | The FinAI 打造的超大规模全景金融大模型评测套件（arXiv:2402.12659），也是 PIXIU 基准的全面升级版，覆盖最广的金融任务谱系。 |
| [**BloombergGPT**](https://arxiv.org/abs/2303.17564) | 金融基础与推理大模型 | `Paper/Benchmark` | 必看核心 | — | 金融大模型领域的开山奠基论文（arXiv:2303.17564），首次系统验证超大规模专有金融语料与通用语料混合预训练的工程范式与评测框架。 |
| [**DocFinQA**](https://arxiv.org/abs/2401.06915) | 财报推理与综合评测基准 | `Paper/Benchmark` | 必看核心 | — | Kensho 发布的长文档金融推理基准与论文（arXiv:2401.06915），用于系统评估超长上下文窗口 LLM 与金融 RAG 检索增强管线的端到端准确率。 |
| [**FinAgent**](https://arxiv.org/abs/2402.18485) | 量化多智能体与策略研发论文 | `Paper/Benchmark` | 必看核心 | — | KDD 2024 收录的多模态工具增强金融交易基础智能体论文（arXiv:2402.18485），突破纯文本交易局限，实现图表视觉理解与反思决策协同。 |
| [**Fin-R1**](https://github.com/SUFE-AIFLM-Lab/Fin-R1) | 金融基础与推理大模型 | `Model` | 强烈推荐 | ⭐ 824 | 2025 年开源金融深度推理模型与论文（arXiv:2503.16252），将 SFT + GRPO 强化学习范式成功引入金融数值计算与合规推理领域。 |
| [**DianJin-R1 (通义点金)**](https://github.com/aliyun/qwen-dianjin) | 金融基础与推理大模型 | `Model` | 强烈推荐 | ⭐ 651 | 阿里云通义点金开源的金融推理模型家族与评测体系，面向中英文复杂财务计算、风控合规审查与多模态财报文档解析场景。 |
| [**Finance Agent Benchmark (Vals AI)**](https://github.com/vals-ai/finance-agent) | 无污染实盘与 Agent 评测基准 | `Paper/Benchmark` | 强烈推荐 | ⭐ 176 | Vals AI 开源的工具调用型金融投研 Agent 基准与论文（arXiv:2508.00828），衡量前沿大模型在真实检索、多步推演与端到端财务分析上的生产力上限。 |
| [**BizFinBench**](https://github.com/HiThink-Research/BizFinBench) | 财报推理与综合评测基准 | `Paper/Benchmark` | 强烈推荐 | ⭐ 173 | 2025 年 ICML 收录的业务驱动型中英双语金融评测基准（arXiv:2505.19457），着重检验大模型在真实券商、资管与投顾工作流中的可用性。 |
| [**FINSABER**](https://github.com/waylonli/FINSABER) | 无污染实盘与 Agent 评测基准 | `Paper/Benchmark` | 强烈推荐 | ⭐ 155 | KDD 收录的长周期严谨 LLM 量化投资回测框架与论文（arXiv:2505.07078），系统祛除短窗口择时论文的过拟合幻觉，提供机构级回测验证基线。 |
| [**FinCon**](https://github.com/The-FinAI/FinCon) | 量化多智能体与策略研发论文 | `Paper/Benchmark` | 强烈推荐 | ⭐ 76 | NeurIPS 2024 收录的层级化金融多智能体系统（arXiv:2407.06567），用低成本的语言概念强化替代昂贵参数微调，实现策略自我迭代。 |
| [**InvestorBench**](https://github.com/felis33/INVESTOR-BENCH) | 无污染实盘与 Agent 评测基准 | `Paper/Benchmark` | 强烈推荐 | ⭐ 36 | ACL 收录的跨资产金融投资决策智能体基准与论文（arXiv:2412.18174），提供标准化沙箱对比不同基座模型在股票、加密与 ETF 市场中的策略表现。 |
| [**Open FinLLM Leaderboard**](https://github.com/Open-Finance-Lab/FinLLM-Leaderboard) | 权威评测榜单与社区枢纽 | `Platform` | 强烈推荐 | ⭐ 27 | 社区驱动的开源金融大模型与金融 Agent 实时评测平台及代码库，提供跨开源与闭源模型的标准化横向追踪与选型参考。 |
| [**LiveTradeBench**](https://github.com/ulab-uiuc/live-trade-bench) | 无污染实盘与 Agent 评测基准 | `Paper/Benchmark` | 前沿追踪 | ⭐ 171 | UIUC 推出的实时流式跨市场 LLM 交易评测框架与论文（arXiv:2511.03628），代表 2025–2026 量化 Agent 评测从历史回测迈向实时样本外（Live Out-of-Sample）的新标杆。 |

<details><summary>📥 本分类预留更新槽位（6 项待追踪，点击展开）</summary>

- [ ] 2026–2027 样本外实时流式多市场交易评测（跨美股、A股、加密永续合约与预测市场）的持续演进与防泄漏协议标准化
- [ ] 融合视觉图表、财报 PDF 版面与实时订单簿数据的多模态金融推理模型（如 DianJin-OCR-R1 后续演进）
- [ ] 基于强化学习（GRPO / RLVR）在可验证金融计算与合规规则上的小参数端侧金融推理模型突破
- [ ] 量化因子挖掘与模型架构协同进化（Factor-Model Co-Optimization）在实盘高换手与容量约束下的衰减监控基准
- [ ] 金融 Agent 的可信度、合规审计、反幻觉与对抗鲁棒性专项评测体系（Trustworthy FinAgent Benchmarks）
- [ ] 结合 MCP 工具生态与实时 SEC/财报/行情数据库的长程 Deep Research 投研 Agent 端到端评估榜单

</details>

<a id="cat-06-backtesting-frameworks"></a>

### 06. 主流股票/期货开源量化回测与实盘引擎（21 条）

> 系统梳理 22 个经核实的 Python/Rust/C++ 股票与期货开源量化回测及实盘引擎，覆盖 Rust/C++ 高性能核心、企业级多资产平台、经典事件驱动、高速向量化与国内 QMT/PTrade 实盘工具链。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/06-backtesting-frameworks.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**vn.py (VeighNa)**](https://github.com/vnpy/vnpy) | 中国股票/期货实盘平台 | `Platform` | 必看核心 | ⭐ 46.9k | 面向中国及全球专业交易者的开源 Python 事件驱动量化交易平台开发框架，完整打通国内期货、股票、期权从策略研究到实盘风控的全流程。 |
| [**NautilusTrader**](https://github.com/nautechsystems/nautilus_trader) | Rust/C++ 高性能核心引擎 | `GitHub Repo` | 必看核心 | ⭐ 32.9k | 生产级高性能算法交易与事件驱动回测平台，以 Rust 构建核心执行与撮合引擎并提供 Python 控制层，支持股票、期货、外汇及衍生品多市场回测与实盘无缝切换。 |
| [**Backtrader**](https://github.com/mementum/backtrader) | 经典 Python 事件驱动框架 | `GitHub Repo` | 必看核心 | ⭐ 24.0k | 全球量化社区极具影响力的老牌开源 Python 事件驱动回测与交易框架，适合中低频择时、技术分析与多标的组合原型快速验证。 |
| [**QuantConnect LEAN**](https://github.com/QuantConnect/Lean) | 企业级多资产实盘引擎 | `Platform` | 必看核心 | ⭐ 23.2k | 企业级开源多资产算法交易与回测引擎，底层采用 C# 实现并深度集成 Python API，具备完善的投资组合构建、风控、滑点与订单撮合模型。 |
| [**VectorBT**](https://github.com/polakowo/vectorbt) | 向量化与机器学习回测 | `GitHub Repo` | 必看核心 | ⭐ 10.3k | 高速全向量化 Python 量化研究与回测框架，借助 Numba JIT 编译实现超大规模参数网格扫描、指标筛选与绩效可视化。 |
| [**WonderTrader**](https://github.com/wondertrader/wondertrader) | Rust/C++ 高性能核心引擎 | `GitHub Repo` | 必看核心 | ⭐ 6.50k | 基于 C++ 开发的全天候、全市场高性能开源量化交易与回测框架，覆盖数据落地清洗、极速回测分析、多策略并发实盘及运营监控调度。 |
| [**xtquant（迅投 QMT 官方 Python SDK）**](https://pypi.org/project/xtquant/) | QMT/PTrade 国内实盘生态 | `Tool` | 必看核心 | — | 迅投科技面向 QMT / MiniQMT 终端推出的独立原生 Python 行情与交易接口库，是国内个人与专业私募对接券商正规实盘通道的核心基础设施。 |
| [**backtesting.py**](https://github.com/kernc/backtesting.py) | 轻量快速原型回测 | `GitHub Repo` | 强烈推荐 | ⭐ 9.56k | 轻量、高效且易上手的 Python 交易策略回测库，专为单标的择时原型验证、教学演示与 Jupyter 交互式策略复盘设计。 |
| [**RQAlpha**](https://github.com/ricequant/rqalpha) | 中国股票/期货实盘平台 | `GitHub Repo` | 强烈推荐 | ⭐ 6.96k | 米筐科技开源的可扩展、可替换 Python 算法交易与回测框架，广泛用于 A 股及国内商品/股指期货策略回测、仿真及二次开发实盘落地。 |
| [**HftBacktest**](https://github.com/nkaz001/hftbacktest) | 高频与订单簿微结构引擎 | `GitHub Repo` | 强烈推荐 | ⭐ 5.29k | 专为高频交易（HFT）与做市策略打造的开源订单簿回测与实盘框架，能够高度还原微观结构中的延迟、部分成交与排队优先级效应。 |
| [**Hikyuu**](https://github.com/fasiondog/hikyuu) | Rust/C++ 高性能核心引擎 | `GitHub Repo` | 强烈推荐 | ⭐ 3.89k | 基于 C++ 与 Python 的超高速开源量化交易研究与回测框架，通过系统化的交易组件抽象实现全市场股票多策略快速建模与精确账本回测。 |
| [**PyBroker**](https://github.com/edtechre/pybroker) | 向量化与机器学习回测 | `GitHub Repo` | 强烈推荐 | ⭐ 3.76k | 面向机器学习量化策略开发的 Python 回测与研究框架，通过滚动前进验证与统计检验显著降低模型回测中的未来函数与过拟合风险。 |
| [**Zipline-reloaded**](https://github.com/stefan-jansen/zipline-reloaded) | 股票因子与组合回测 | `GitHub Repo` | 强烈推荐 | ⭐ 2.06k | 面向股票多因子与系统化投资组合研究的开源事件驱动回测框架，广泛用于量化选股、统计套利与机器学习因子验证流程。 |
| [**vnpy_xt**](https://github.com/vnpy/vnpy_xt) | QMT/PTrade 国内实盘生态 | `GitHub Repo` | 强烈推荐 | ⭐ 76 | VeighNa（vn.py）官方迅投数据服务与实盘交易网关，实现开源策略研究框架与国内券商 QMT 实盘柜台的工程级闭环对接。 |
| [**Barter (barter-rs)**](https://github.com/barter-rs/barter-rs) | Rust/C++ 高性能核心引擎 | `GitHub Repo` | 前沿追踪 | ⭐ 2.41k | 纯 Rust 打造的模块化、高吞吐事件驱动回测、模拟与实盘执行引擎，面向追求内存安全与低延迟的系统化量化基础设施开发者。 |
| [**EasyXT**](https://github.com/quant-king299/EasyXT) | QMT/PTrade 国内实盘生态 | `GitHub Repo` | 前沿追踪 | ⭐ 764 | 基于迅投 xtquant 二次开发的开源模块化量化工具集，面向 A 股与衍生品开发者提供更易用的数据、回测与实盘交易封装层。 |
| [**QMT-MCP**](https://github.com/guangxiangdebizi/QMT-MCP) | QMT/PTrade 国内实盘生态 | `MCP Server` | 前沿追踪 | ⭐ 261 | 结合 MCP 协议与迅投 xtquant 的前沿开源量化助手，探索大语言模型智能体与国内正规券商实盘柜台之间的标准化桥接范式。 |
| [**Quant Research Framework**](https://github.com/DaruFinance/quant-research-framework) | 防过拟合与严谨验证引擎 | `GitHub Repo` | 前沿追踪 | ⭐ 45 | 以“正确性优先”为设计准则的新一代 Python/Rust 量化回测与统计验证框架，专注防范前视偏差、账本错算与多重检验过拟合。 |
| [**PyAlgoTrade**](https://github.com/gbeced/pyalgotrade) | 经典 Python 事件驱动框架 | `GitHub Repo` | 进阶扩展 | ⭐ 4.68k | 经典的开源 Python 事件驱动算法交易与回测库，聚焦技术分析类策略回测评估、基础模拟交易与结构化教学参考。 |
| [**LumiBot**](https://github.com/Lumiwealth/lumibot) | 企业级多资产实盘引擎 | `GitHub Repo` | 进阶扩展 | ⭐ 2.36k | 面向实战部署的开源 Python 算法交易与回测框架，强调多券商实盘开箱接入与跨资产自动化策略执行。 |
| [**JQ2PTrade**](https://github.com/quant-king299/JQ2PTrade) | QMT/PTrade 国内实盘生态 | `Tool` | 进阶扩展 | ⭐ 59 | 面向国内券商恒生 PTrade 量化终端的开源策略迁移辅助工具，解决云端研究回测平台与券商端实盘 API 语法割裂的工程痛点。 |

<details><summary>📥 本分类预留更新槽位（7 项待追踪，点击展开）</summary>

- [ ] Rust-First 核心与 Python 控制面架构的进一步收敛（如 NautilusTrader v2 正式版及其多券商适配器扩展）
- [ ] 基于 Apache Arrow / Polars / DuckDB 的零拷贝多资产统一历史与实时数据底座演进
- [ ] 基于 MCP（Model Context Protocol）与 AI Agent 接入 QMT/IBKR 实盘的权限隔离、风控拦截与审计标准
- [ ] 国内 MiniQMT/xtquant 跨平台代理（Linux 策略端 + Windows 柜台端）与高可用断线重连框架成熟度
- [ ] 面向 A 股、期权及股指期货的 Level-2/Level-3 逐笔订单簿队列撮合与低延迟微结构回测开源化
- [ ] 将 Walk-Forward、PBO/CSCV 与 Deflated Sharpe Ratio 自动化嵌入回测引擎的“防过拟合即默认”范式
- [ ] GPU / SIMD 加速的大规模多因子截面与强化学习执行策略并行仿真引擎

</details>

<a id="cat-07-crypto-defi-quant"></a>

### 07. Crypto 与链上量化、做市与套利开源框架（19 条）

> 系统梳理 Crypto 加密资产自动化交易、高频做市、跨所资金费率/网格套利、链上数据索引、MEV 原子套利、DeFi 集中流动性回测以及 2025–2026 Crypto/DeFi MCP 智能体生态的 22 个标杆开源项目与核心文献，覆盖从数据基建、微观仿真到实盘风控的完整技术栈。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/07-crypto-defi-quant.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**Freqtrade**](https://github.com/freqtrade/freqtrade) | 交易所连接与通用量化框架 | `GitHub Repo` | 必看核心 | ⭐ 58.5k | 免费开源的 Python 加密资产自动化交易机器人框架，覆盖数据拉取、向量化/事件回测、策略调优、风控管理与多交易所实盘托管。 |
| [**Hummingbot**](https://github.com/hummingbot/hummingbot) | 做市与跨所套利框架 | `GitHub Repo` | 必看核心 | ⭐ 21.9k | 专注加密做市、网格交易与跨交易所/DEX 套利的开源高频策略框架，广泛用于做市商、项目方流动性维护与 Delta 中性套利执行。 |
| [**The Graph (graph-node)**](https://github.com/graphprotocol/graph-node) | 链上数据聚合与索引基建 | `GitHub Repo` | 必看核心 | ⭐ 3.17k | Web3 核心去中心化区块链数据索引协议的开源 Rust 节点实现，用于构建实时、可定制的 DEX 流动性、借贷健康度与合约事件 API。 |
| [**Artemis MEV Framework**](https://github.com/paradigmxyz/artemis) | MEV、DEX 套利与 DeFi 策略回测 | `GitHub Repo` | 必看核心 | ⭐ 2.99k | Paradigm 开源的 Rust 模块化 MEV 与链上原子套利开发框架，广泛用于构建高性能 DEX 套利机器人、链上清算器与自动化搜索者（Searcher）系统。 |
| [**Dune Spellbook**](https://github.com/duneanalytics/spellbook) | 链上数据聚合与索引基建 | `GitHub Repo` | 必看核心 | ⭐ 1.53k | Dune Analytics 开源链上数据转换层（dbt 项目），提供标准化、可审计的跨链 DEX、DeFi 与资金流 SQL 抽象表。 |
| [**DefiLlama Adapters & API**](https://github.com/DefiLlama/DefiLlama-Adapters) | 链上数据聚合与索引基建 | `GitHub Repo` | 必看核心 | ⭐ 1.29k | 全球最大开源 DeFi 数据聚合平台 DefiLlama 的核心协议适配器代码库与数据口径标准，为链上基本面量化、收益率筛选与协议风控提供透明数据源。 |
| [**Automated Market Making and Loss-Versus-Rebalancing (LVR)**](https://arxiv.org/abs/2208.06046) | MEV、DEX 套利与 DeFi 策略回测 | `Paper/Benchmark` | 必看核心 | — | DeFi 自动做市商微观经济学奠基论文（arXiv:2208.06046），成为所有链上 AMM 做市、动态费率设计与 CEX-DEX 价差套利建模的必读理论基准。 |
| [**Jesse**](https://github.com/jesse-ai/jesse) | 交易所连接与通用量化框架 | `GitHub Repo` | 强烈推荐 | ⭐ 8.96k | 面向进阶量化研究者的 Python 加密算法交易框架，聚焦策略研究、高精度历史回测、参数优化与实盘自动化部署。 |
| [**Hyperliquid Python SDK**](https://github.com/hyperliquid-dex/hyperliquid-python-sdk) | 高频做市与订单簿执行引擎 | `GitHub Repo` | 强烈推荐 | ⭐ 1.96k | 主流链上订单簿永续与现货交易所 Hyperliquid 的官方 Python SDK，是链上永续合约做市、资金费率套利及 CEX-DEX 搬砖的核心接入组件。 |
| [**Cryo**](https://github.com/paradigmxyz/cryo) | 链上数据聚合与索引基建 | `Tool` | 强烈推荐 | ⭐ 1.60k | Paradigm 开源的高性能 Rust 区块链历史数据提取工具，专为链上量化研究、有毒流量（Toxic Flow）分析与 MEV 回测数据集构建而生。 |
| [**Dune Client SDK**](https://github.com/duneanalytics/dune-client) | 链上数据聚合与索引基建 | `Tool` | 强烈推荐 | ⭐ 141 | Dune Analytics 官方 Python SDK，打通链上 SQL 分析看板与本地量化策略脚本之间的自动化数据接口。 |
| [**Demeter**](https://github.com/zelos-alpha/demeter) | MEV、DEX 套利与 DeFi 策略回测 | `GitHub Repo` | 强烈推荐 | ⭐ 91 | 面向 DeFi 协议的模块化 Python 链上量化回测框架，解决集中流动性区间做市、无常损失测算与复合借贷对冲策略难以精准仿真的痛点。 |
| [**Awesome Web3 MCP Servers**](https://github.com/demcp/awesome-web3-mcp-servers) | Crypto/DeFi AI Agent 与 MCP 生态 | `Awesome List` | 前沿追踪 | ⭐ 618 | 社区精选维护的 Web3 与 DeFi MCP Server 开源导航清单，覆盖链上数据检索、协议交互与智能体交易工具链。 |
| [**Tycho**](https://github.com/propeller-heads/tycho) | MEV、DEX 套利与 DeFi 策略回测 | `GitHub Repo` | 前沿追踪 | ⭐ 210 | PropellerHeads 开源的高性能链上流动性索引与 DEX 链下仿真引擎，赋能原子套利搜索、订单路由优化与多协议 DeFi 策略回测。 |
| [**CryptoQuant Official MCP Server**](https://github.com/CryptoQuantOfficial/cryptoquant-mcp) | Crypto/DeFi AI Agent 与 MCP 生态 | `MCP Server` | 前沿追踪 | ⭐ 10 | 机构级链上数据平台 CryptoQuant 官方推出的 Model Context Protocol 服务，加速“AI 投研代理 + 链上微观指标归因”新工作流落地。 |
| [**DefiLlama MCP Server**](https://github.com/dcSpark/mcp-server-defillama) | Crypto/DeFi AI Agent 与 MCP 生态 | `MCP Server` | 前沿追踪 | ⭐ 9 | dcSpark 开源的 DefiLlama 协议标准 MCP 服务封装，让 AI Agent 可直接对话式检索与对比全网 DeFi 流动性与收益率数据。 |
| [**OctoBot**](https://github.com/Drakkar-Software/OctoBot) | 交易所连接与通用量化框架 | `GitHub Repo` | 进阶扩展 | ⭐ 7.09k | 模块化开源加密自动交易框架，提供可视化 Web 界面与灵活的评估器/策略扩展机制，适合个人与小型团队托管自动化策略。 |
| [**Freqtrade Strategies**](https://github.com/freqtrade/freqtrade-strategies) | 资金费率套利与策略模板 | `Template` | 进阶扩展 | ⭐ 5.76k | Freqtrade 官方维护的开源加密交易策略参考仓库，提供丰富的实战级指标与风控编写范例。 |
| [**Funding Rate Arbitrage Scanner**](https://github.com/aoki-h-jp/funding-rate-arbitrage) | 资金费率套利与策略模板 | `GitHub Repo` | 进阶扩展 | ⭐ 316 | 轻量开源 Python 跨交易所永续合约资金费率监控与套利筛选工具，直观展示多场所 Delta 中性费率套利的数据采集与机会发现逻辑。 |

<details><summary>📥 本分类预留更新槽位（7 项待追踪，点击展开）</summary>

- [ ] Uniswap v4 Hooks 动态费率与链上抗 LVR（Loss-Versus-Rebalancing）主动做市策略开源实现
- [ ] Hyperliquid 等高性能链上订单簿（CLOB）永续 DEX 的 Rust 微观结构做市与 CEX-DEX 混合延迟套利
- [ ] 跨链意图（Intent）Solver 网络与基于 Tycho / Revm / Alloy 的多链原子套利引擎演进
- [ ] 预测市场（Prediction Markets）跨平台定价偏差套利与做市策略开源框架（已逐步纳入 CCXT 等统一网关）
- [ ] 基于标准化 MCP Server 与执行风控沙盒的 AI Agent 自主链上投研、告警与半自动再平衡闭环
- [ ] 永续合约资金费率与期现基差动态网格（Funding Rate + Grid）组合收益策略的自动化风控模板
- [ ] 面向机构级多场所加密账户的统一保证金调度、自动减仓（ADL）防护与实时链上清算预警系统

</details>

<a id="cat-08-ai-trading-agents"></a>

### 08. 多智能体 AI Trading Agents 与投资研究框架（10 条）

> 系统梳理开源多智能体 AI 投研与交易框架、自动化量化研发（Quant R&D）智能体、金融 MCP 数据与券商工具服务器及严谨长周期回测基准，助力构建可审计、低幻觉的下一代智能投研与量化协作栈。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/08-ai-trading-agents.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**Alpaca MCP Server**](https://github.com/alpacahq/alpaca-mcp-server) | 金融 MCP 工具服务器 | `MCP Server` | 必看核心 | ⭐ 1.24k | Alpaca 官方推出的金融交易与市场数据 MCP 服务器，让 AI 智能体能够以标准化工具协议安全获取实时报价、期权 Greeks 并执行模拟或实盘交易操作。 |
| [**TradingAgents-CN**](https://github.com/hsliuping/TradingAgents-CN) | 多智能体协同交易框架 | `GitHub Repo` | 强烈推荐 | ⭐ 33.5k | 面向中文开发者与 A 股/港美股市场深度增强的 TradingAgents 社区发行版，补齐了中文行情财报接入、Web UI 交互及多模型路由能力。 |
| [**Massive (ex-Polygon.io) MCP Server**](https://github.com/massive-com/mcp_massive) | 金融 MCP 工具服务器 | `MCP Server` | 强烈推荐 | ⭐ 404 | 由原 Polygon.io（现更名为 Massive）官方维护的高性能金融市场数据 MCP 服务器，为量化与投研智能体提供低延迟、高粒度的多资产行情数据支撑。 |
| [**FinAgent**](https://github.com/DVampire/FinAgent) | 核心论文、记忆架构与评测基准 | `Paper/Benchmark` | 强烈推荐 | ⭐ 78 | 工具增强、多样化且通用的多模态金融交易基础智能体开源实现，将文本新闻、数值指标与 K 线图像联合纳入反思与交易决策框架。 |
| [**AI-Trader**](https://github.com/HKUDS/AI-Trader) | 多智能体协同交易框架 | `GitHub Repo` | 前沿追踪 | ⭐ 23.8k | 香港大学数据智能实验室（HKUDS）开源的智能体原生（Agent-Native）全自动交易框架，探索大模型在无人工干预闭环下的市场追踪与自主决策能力。 |
| [**NOFX**](https://github.com/NoFxAiOS/nofx) | 多智能体协同交易框架 | `Platform` | 前沿追踪 | ⭐ 13.5k | 覆盖美股、大宗商品、外汇与加密货币永续合约的 AI 交易终端与执行框架，强调模型决策辅助与严格的风控边界及人工确认机制。 |
| [**QuantAgent**](https://github.com/Y-Research-SBU/QuantHarness) | 多智能体协同交易框架 | `GitHub Repo` | 前沿追踪 | ⭐ 2.93k | 面向高频与技术分析场景的价格驱动型多智能体 LLM 交易框架，通过指标计算、图表形态识别与趋势通道分析协同输出结构化交易指令。 |
| [**AlphaAgents**](https://github.com/Ranelkin/AlphaAgents) | 多智能体协同交易框架 | `GitHub Repo` | 前沿追踪 | ⭐ 0 | 基于角色分工与辩论机制的多智能体股票投资组合构建框架，重点研究在不同风险厌恶约束下大语言模型协同选股与资产配置的有效性。 |
| [**Awesome AI in Finance**](https://github.com/georgezouq/awesome-ai-in-finance) | 开源情报与资源索引 | `Awesome List` | 进阶扩展 | ⭐ 6.86k | 覆盖金融大语言模型、AI 量化交易、多智能体投研框架、基准评测集与行业论文的高质量开源资源导航合集。 |
| [**Investor Agent MCP Server**](https://github.com/ferdousbhai/investor-agent) | 金融 MCP 工具服务器 | `MCP Server` | 进阶扩展 | ⭐ 350 | 面向个人投资者与长线投研场景的轻量级金融 MCP 服务器，为大模型客户端提供免费、即插即用的行情、期权、财报日历与技术指标查询能力。 |

<details><summary>📥 本分类预留更新槽位（7 项待追踪，点击展开）</summary>

- [ ] 基于强化学习（RL/GRPO）与金融推理模型（Fin-R1/o3 类推理链路）的自主交易策略微调与防过拟合机制
- [ ] MCP 与 A2A（Agent-to-Agent）协议在多券商统一路由、实时行情流（WebSocket/FIX）及多智能体权限隔离中的标准化落地
- [ ] 面向真实市场微结构（订单簿冲击、动态滑点、资金费率与熔断机制）的 Agent 级仿真沙盒与长周期无前视偏差（Point-in-Time）评测基准
- [ ] 多模态交易智能体对 K 线形态、财报图表、电话会音频及卫星/供应链另类数据的跨模态联合推理能力
- [ ] 量化代码自动演进智能体（如 RD-Agent(Q) 范式）在高频因子挖掘、策略组合去相关性与端到端实盘低延迟部署中的工程突破
- [ ] AI 交易系统的合规审计、决策可解释性链路存证（Audit Trail）及防 Prompt 注入的确定性风控护栏体系
- [ ] 个人本地优先（Local-First）开源投研终端与轻量化端侧模型结合的隐私保护型智能投资副驾驶生态

</details>

<a id="cat-09-portfolio-risk-ops"></a>

### 09. 组合优化、风险管理、Kelly 公式与合规风控（20 条）

> 全面覆盖量化组合优化、凸规划求解器、风险平价与 Kelly 仓位控制、衍生品与波动率风控、绩效归因、回测过拟合防范及算法合规治理的权威开源库、奠基论文与监管指南。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/09-portfolio-risk-ops.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**QuantLib**](https://github.com/lballabio/QuantLib) | 定价引擎、波动率与风险归因 | `GitHub Repo` | 必看核心 | ⭐ 7.98k | 工业级开源量化金融与衍生品定价/风险计算 C++ 框架，为多资产组合估值、希腊字母对冲、利率风险及机构级 VaR/CVaR 引擎提供高精度数值基础。 |
| [**CVXPY**](https://github.com/cvxpy/cvxpy) | 组合优化与凸求解器 | `GitHub Repo` | 必看核心 | ⭐ 6.45k | 斯坦福大学团队主导的 Python 凸优化建模语言，自动将遵循规范凸规划（DCP）规则的金融优化问题编译并分发至 Clarabel、OSQP、ECOS、SCS 等高性能数值求解器。 |
| [**PyPortfolioOpt**](https://github.com/PyPortfolio/PyPortfolioOpt) | 组合优化与凸求解器 | `GitHub Repo` | 必看核心 | ⭐ 6.28k | 广泛使用的 Python 组合优化库，将经典现代投资组合理论（均值-方差、Black-Litterman）与稳健收缩估计、HRP 层次聚类配置有机结合，文档详尽且 API 简洁直观。 |
| [**Riskfolio-Lib**](https://github.com/dcajasn/Riskfolio-Lib) | 组合优化与凸求解器 | `GitHub Repo` | 必看核心 | ⭐ 4.73k | 面向机构级战略资产配置与量化风控的 Python 组合优化旗舰库，提供极度丰富的风险度量、资产类别/换手率/基数约束及专业可视化报表功能。 |
| [**skfolio**](https://github.com/skfolio/skfolio) | 组合优化与凸求解器 | `GitHub Repo` | 必看核心 | ⭐ 2.84k | 新一代机器学习原生 Python 组合优化框架，覆盖均值-风险、CVaR/CDaR、风险预算、HRP/HERC/NCO 与因子模型，将规范的交叉验证与模型选择深度融入资产配置流程。 |
| [**Empyrical-Reloaded**](https://github.com/stefan-jansen/empyrical-reloaded) | 定价引擎、波动率与风险归因 | `GitHub Repo` | 必看核心 | ⭐ 142 | 轻量级、高可靠性的量化绩效与风险指标计算引擎，作为回测流水线与自动化风控监控的核心度量层，解决原版 empyrical 停更与依赖冲突难题。 |
| [**FINRA Regulatory Notice 15-09 (算法交易有效监管实践指南)**](https://www.finra.org/rules-guidance/notices/15-09) | 合规风控、模型治理与披露准则 | `Guide` | 必看核心 | — | 美国金融业监管局面向算法与量化交易发布的权威监管指引，覆盖从策略编码、灰度验证到实盘监控的全生命周期治理细则，是券商与量化私募内控建设核心范本。 |
| [**SEC Marketing Rule 206(4)-1 (回测与假设业绩合规披露准则)**](https://www.sec.gov/rules/final/2020/ia-5653.pdf) | 合规风控、模型治理与披露准则 | `Guide` | 必看核心 | — | 美国 SEC 投资顾问营销规则最终采纳文本，明确规定历史回测与模拟组合业绩的披露底线、合规免责声明要素与反误导性宣传红线。 |
| [**SEC Rule 15c3-5 (Market Access Rule 盘前风控法规)**](https://www.sec.gov/rules/final/2010/34-63241.pdf) | 合规风控、模型治理与披露准则 | `Guide` | 必看核心 | — | 全球算法交易盘前硬风控的法规蓝本，明确界定订单路由前必须执行的自动化限额、价格笼子与异常阻断机制，与欧盟 MiFID II RTS 6 共同构成机构实盘风控底线。 |
| [**The Deflated Sharpe Ratio (DSR)**](https://ssrn.com/abstract=2460551) | 回测过拟合防范与统计审验 | `Paper/Benchmark` | 必看核心 | — | 解决金融数据窥探（Data Snooping）与多重假设检验偏差的里程碑论文（Journal of Portfolio Management / SSRN 2460551），是现代量化团队上线前必过的夏普显著性门槛。 |
| [**The Probability of Backtest Overfitting (PBO / CSCV)**](https://ssrn.com/abstract=2326253) | 回测过拟合防范与统计审验 | `Paper/Benchmark` | 必看核心 | — | 量化投研抗过拟合领域的奠基性论文（Journal of Computational Finance / SSRN 2326253），为策略评审提供了可量化的过拟合概率与样本外绩效退化检验标准。 |
| [**GS Quant (gs-quant)**](https://github.com/goldmansachs/gs-quant) | 定价引擎、波动率与风险归因 | `GitHub Repo` | 强烈推荐 | ⭐ 15.2k | 高盛面向全球量化开发者开源的机构级金融工程 Python SDK，提供时间序列风控度量、衍生品结构分析与因子归因框架，兼具本地工具与 Marquee 生态扩展能力。 |
| [**arch**](https://github.com/bashtage/arch) | 定价引擎、波动率与风险归因 | `GitHub Repo` | 强烈推荐 | ⭐ 1.76k | 专注于条件波动率建模、协整检验与统计自举的 Python 计量经济学标杆库，为动态风控限额、时变 VaR 估算与波动率目标仓位调节提供坚实统计引擎。 |
| [**Cvxportfolio**](https://github.com/cvxgrp/cvxportfolio) | 组合优化与凸求解器 | `GitHub Repo` | 强烈推荐 | ⭐ 1.35k | 专注于多期凸优化组合构建与高保真交易成本回测的 Python 框架，帮助量化研究员显式权衡预期收益、多因子风险、换手率上限与实盘摩擦成本。 |
| [**Risk-Constrained Kelly Gambling (kelly_code)**](https://github.com/cvxgrp/kelly_code) | 风险平价、Kelly 与尾部风控 | `GitHub Repo` | 强烈推荐 | ⭐ 33 | 斯坦福凸优化团队开源的风险约束 Kelly 仓位管理代码库，解决经典 Kelly 公式因收益估计误差引发剧烈回撤的痛点，为量化资金管理提供严谨的凸优化求解范式。 |
| [**Federal Reserve SR 11-7 (机构模型风险管理指南)**](https://www.federalreserve.gov/supervisionreg/srletters/sr1107.htm) | 合规风控、模型治理与披露准则 | `Guide` | 强烈推荐 | — | 美联储发布的机构级模型风险管理权威指南，定义从模型设计假设审查、压力回测到独立校验与治理问责的完整标准，有效防范模型退化与黑箱失控风险。 |
| [**Clarabel**](https://github.com/oxfordcontrol/Clarabel.rs) | 组合优化与凸求解器 | `GitHub Repo` | 前沿追踪 | ⭐ 651 | 新一代 Rust 开源圆锥凸优化求解器，原生支持 LP、QP、SOCP、SDP 与指数锥问题，显著提升大规模尾部风险（CVaR/EVaR）与对数效用组合优化的求解可靠性。 |
| [**fortitudo.tech**](https://github.com/fortitudo-tech/fortitudo.tech) | 风险平价、Kelly 与尾部风控 | `GitHub Repo` | 前沿追踪 | ⭐ 316 | 基于完全一般情景分布的现代组合构建与尾部风险管理 Python 库，适合含衍生品、非对称厚尾资产及宏观压力情景建模的机构级资产配置实践。 |
| [**PortfolioOptimisers.jl**](https://github.com/dcelisgarza/PortfolioOptimisers.jl) | 风险平价、Kelly 与尾部风控 | `GitHub Repo` | 前沿追踪 | ⭐ 35 | Julia 量化生态中功能极全面的现代组合优化库，涵盖经典与前沿凸风险度量、层次资产配置与稳健协方差估计，是 Python 生态之外的高速数值替代方案。 |
| [**riskparity.py**](https://github.com/convexfi/riskparity.py) | 风险平价、Kelly 与尾部风控 | `GitHub Repo` | 进阶扩展 | ⭐ 327 | 专为高速、可扩展风险平价与风险预算（Risk Budgeting）组合设计打造的 Python 库，兼顾严格凸求解与非凸扩展约束下的高收敛效率。 |

<details><summary>📥 本分类预留更新槽位（7 项待追踪，点击展开）</summary>

- [ ] 端到端可微组合优化（Decision-Focused Learning / Differentiable Convex Optimization Layers）将预测误差直接对齐实盘净值与换手成本的收敛稳定性与工程化工具链。
- [ ] Rust 与 GPU 加速圆锥及线性规划求解器（如 Clarabel.rs 与大规模一阶求解器）在日内高频 CVaR/CDaR 实时再平衡场景中的落地进展。
- [ ] 分布鲁棒优化（Distributionally Robust Optimization, DRO，基于 Wasserstein 球与相对熵约束）在宏观体制切换（Regime Shift）下的样本外抗崩溃能力。
- [ ] 路径依赖尾部风险指标（CDaR、EDaR 及 Conditional Maximum Loss）在多期含衍生品、保证金与杠杆约束组合中的标准化普及。
- [ ] 面向 AI/LLM 驱动量化策略的新一代监管细则（对齐 FINRA 24-09、SEC 反 AI 洗白执法与 EU AI Act 金融治理）及自动化合规审计工具。
- [ ] 针对多因子挖掘与生成式合成数据回测的抗过拟合验证基准、因果因子归因与多重检验校正 Python 标准库。
- [ ] 7x24 小时多市场与加密衍生品组合中的实时流动性深度衰减、相关性骤升及极端去杠杆压力测试开源框架。

</details>

<a id="cat-10-quant-viz-dashboards"></a>

### 10. K线图表、投研看板与净值归因可视化工具（17 条）

> 全面盘点量化投研与实盘交易可视化开源生态，覆盖 Web/Python 高性能 K 线图表引擎、WebGPU/MCP 前沿 AI 行情终端、WebAssembly 流式投研看板及机构级净值归因与 Tear Sheet 报告生成工具，助力团队从策略探索到实盘监控与客户交付的全链路落地。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/10-quant-viz-dashboards.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**Streamlit**](https://github.com/streamlit/streamlit) | 投研工作台、流式网格与量化看板 | `GitHub Repo` | 必看核心 | ⭐ 47.1k | 量化研究员构建内部投研原型、参数敏感性分析与策略展示面板效率最高的开源 Python Web 框架。 |
| [**Plotly Dash（含企业级金融看板套件）**](https://github.com/plotly/dash) | 投研工作台、流式网格与量化看板 | `GitHub Repo` | 必看核心 | ⭐ 24.6k | 企业级 Python 响应式 Web 数据应用框架，兼具复杂金融交互逻辑、AG Grid 表格联动与生产级部署稳定性。 |
| [**TradingView Lightweight Charts**](https://github.com/tradingview/lightweight-charts) | 专业 K 线与行情图表引擎 | `GitHub Repo` | 必看核心 | ⭐ 18.5k | TradingView 官方开源的高性能 HTML5 Canvas 金融图表库，是现代 Web 量化平台与交易所行情页面的事实工业标准。 |
| [**Perspective**](https://github.com/perspective-dev/perspective) | 投研工作台、流式网格与量化看板 | `GitHub Repo` | 必看核心 | ⭐ 12.2k | 源自摩根大通并经 FINOS 孵化的工业级实时流式数据透视网格与图表组件，是华尔街实时报价、仓位与订单簿监控的核心基石。 |
| [**mplfinance**](https://github.com/matplotlib/mplfinance) | 专业 K 线与行情图表引擎 | `GitHub Repo` | 必看核心 | ⭐ 4.51k | Matplotlib 官方维护的经典金融数据可视化库，专注从 Pandas 时间序列快速产出出版级静态 K 线与技术形态图表。 |
| [**KLineChart**](https://github.com/klinecharts/KLineChart) | 专业 K 线与行情图表引擎 | `GitHub Repo` | 必看核心 | ⭐ 4.46k | 轻量级、高度可定制的开源 HTML5 Canvas 金融 K 线图表库，广泛应用于国内外量化终端、券商 H5 与加密交易所前端。 |
| [**lightweight-charts-python**](https://github.com/louisnw01/lightweight-charts-python) | 专业 K 线与行情图表引擎 | `GitHub Repo` | 必看核心 | ⭐ 2.19k | TradingView Lightweight Charts 的明星 Python 封装框架，消除量化研究员写前端 JS 的门槛，兼顾丝滑交互与实盘流式更新。 |
| [**Ghostfolio**](https://github.com/ghostfolio/ghostfolio) | 自托管全栈净值与资产看板 | `Platform` | 强烈推荐 | ⭐ 9.91k | 面向个人投资者、家办与小型基金的开源自托管全栈资产组合追踪与净值可视化平台，兼具数据隐私与现代 Web 交互体验。 |
| [**finplot**](https://github.com/highfestiva/finplot) | 专业 K 线与行情图表引擎 | `GitHub Repo` | 强烈推荐 | ⭐ 1.19k | 面向高频与大样本回测的桌面级高性能 Python 金融绘图库，解决浏览器端与 Matplotlib 在超长历史行情下的卡顿痛点。 |
| [**FreqUI**](https://github.com/freqtrade/frequi) | 投研工作台、流式网格与量化看板 | `GitHub Repo` | 强烈推荐 | ⭐ 1.15k | 开源量化实盘交易前端监控与操作看板标杆，将策略信号图表、仓位盈亏与实时风控操作高度集成于单页应用。 |
| [**Quantitative-Finance-Dashboard**](https://github.com/MaximeFARRE/Quantitative-Finance-Dashboard) | 投研工作台、流式网格与量化看板 | `Template` | 强烈推荐 | ⭐ 1 | 结构清晰的开源 Streamlit 量化组合分析与回测仪表盘参考模板，适合个人量化团队快速二次定制。 |
| [**ChartGPU**](https://github.com/ChartGPU/ChartGPU) | 专业 K 线与行情图表引擎 | `GitHub Repo` | 前沿追踪 | ⭐ 3.29k | 开源 TypeScript WebGPU 图表渲染引擎，突破传统 Canvas 2D 性能天花板，适合高频时序与大样本市场微结构可视化。 |
| [**kandle**](https://github.com/Kernel-Hunter/kandle) | AI 原生行情终端与自托管平替 | `Tool` | 前沿追踪 | ⭐ 87 | 免费开源的股票/加密/外汇全市场行情图表工具，率先打通 MCP 协议实现 AI 代理驱动交互式 K 线复盘与策略检验。 |
| [**KLineChartQuant**](https://github.com/363045841/KLineChartQuant) | 专业 K 线与行情图表引擎 | `GitHub Repo` | 前沿追踪 | ⭐ 49 | 专为量化交易场景打造的新一代高性能金融图表终端，主打毫秒级 GPU 渲染与策略信号可视化标注。 |
| [**pybrinson**](https://github.com/gghez/pybrinson) | 净值归因、Tear Sheet 报告与风险可视化 | `GitHub Repo` | 前沿追踪 | ⭐ 3 | 严谨的机构级组合超额收益归因 Python 引擎，精准拆解行业配置效应、选股效应、交互效应与汇率归因。 |
| [**OpenCharts**](https://github.com/dylanpersonguy/OpenCharts) | AI 原生行情终端与自托管平替 | `GitHub Repo` | 进阶扩展 | ⭐ 553 | 现代化自托管开源 TradingView 替代方案，为中小投研团队提供零订阅费、源码可控的交互式看盘与指标分析底座。 |
| [**VinnieView**](https://github.com/inVinnieVeritas/VinnieView) | AI 原生行情终端与自托管平替 | `GitHub Repo` | 进阶扩展 | ⭐ 2 | 融合 KLineCharts v10 渲染能力与多市场实时数据源的自托管 TradingView 风格行情与投资组合终端。 |

<details><summary>📥 本分类预留更新槽位（6 项待追踪，点击展开）</summary>

- [ ] WebGPU 金融图表引擎在千万级 Tick 渲染与订单簿流动性热力图（开源 Bookmap 平替）中的生产成熟度
- [ ] MCP 协议驱动的 AI-Native 行情终端演进，实现 AI Agent 自动切换周期、画线复盘与触发回测
- [ ] OpenBB 核心资产移交 OpenBQ 基金会与 Linux 基金会 FINOS 后的开源 Workspace 生态治理与插件进展
- [ ] 期权隐含波动率三维曲面、Greeks 敏感性热力图与 L2/L3 市场微结构专用的轻量化 Web 可视化开源组件
- [ ] 基于 Rust/WebAssembly 的端到端实时流式组合归因（实时 Brinson、动态 VaR 与风险贡献监控）
- [ ] Generative UI 与 Text-to-Dashboard 在机构投研看板编排中的可复现性、数据权限隔离与审计追踪

</details>

<a id="cat-11-broker-execution-apis"></a>

### 11. 券商程序化交易接口、模拟盘与执行基建（14 条）

> 全面梳理全球主流券商程序化交易 API、模拟盘仿真环境与统一执行基建，涵盖 Interactive Brokers、Alpaca、Charles Schwab、Webull、Tastytrade、Tradier、富途、长桥、老虎证券及国内 CTP 期货与 MiniQMT 生态，并重点收录 Rust 高性能执行引擎与 2025–2026 官方交易 MCP Server。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/11-broker-execution-apis.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**ib-gateway-docker**](https://github.com/gnzsnz/ib-gateway-docker) | Interactive Brokers (IBKR) 生态 | `GitHub Repo` | 必看核心 | ⭐ 1.34k | 面向生产环境的 Interactive Brokers Gateway 无头容器化部署方案，支持 7x24 小时云端自动维护连接与模拟/实盘一键切换，与 ib_async 配合组成最经典的 IBKR 自动化执行栈。 |
| [**py-futu-api (富途 / Moomoo OpenAPI)**](https://github.com/FutunnOpen/py-futu-api) | 港美股中资券商 OpenAPI | `GitHub Repo` | 必看核心 | ⭐ 1.34k | 富途牛牛及海外版 Moomoo 的官方 Python 程序化交易接口，在华人量化社区中生态最为成熟，覆盖从实盘交易、港美股行情订阅到模拟盘演练的完整链路。 |
| [**vnpy_ctp (VeighNa CTP 网关)**](https://github.com/vnpy/vnpy_ctp) | 中国期货 CTP 与 A 股执行基建 | `GitHub Repo` | 必看核心 | ⭐ 253 | 国内最具影响力的开源量化框架 VeighNa（原 vn.py）官方维护的 CTP 期货交易接口模块，经过大量私募与实盘资金长期验证。 |
| [**openctp-ctp-python (OpenCTP 生态)**](https://github.com/openctp/openctp-ctp-python) | 中国期货 CTP 与 A 股执行基建 | `GitHub Repo` | 必看核心 | ⭐ 212 | OpenCTP 社区维护的开源 CTP Python 封装与跨柜台兼容生态，打通了国内期货模拟仿真（SimNow/TTS）与股票/期权柜台“一套 CTP 代码跑全市场”的底层接口壁垒。 |
| [**ctpbee**](https://github.com/ctpbee/ctpbee) | 中国期货 CTP 与 A 股执行基建 | `GitHub Repo` | 强烈推荐 | ⭐ 1.03k | 轻量级、开发者友好的 Python CTP 期货实盘交易微框架，显著降低国内商品与金融期货程序化接口的上手与定制门槛。 |
| [**schwab-py**](https://github.com/alexgolec/schwab-py) | 北美券商程序化 API | `GitHub Repo` | 强烈推荐 | ⭐ 508 | 嘉信理财（Charles Schwab）零售交易 API 社区标杆级 Python 封装库，广泛承接原 TD Ameritrade/ThinkOrSwim 量化用户的自动化交易与期权数据抓取需求。 |
| [**IBind**](https://github.com/Voyz/ibind) | Interactive Brokers (IBKR) 生态 | `GitHub Repo` | 强烈推荐 | ⭐ 454 | 专为 Interactive Brokers Client Portal Web API 打造的现代 Python REST/WebSocket 客户端，适合希望摆脱传统 TWS Socket 协议、采用云原生 Web API 架构的量化与运维团队。 |
| [**Tiger OpenAPI Python SDK (老虎证券)**](https://github.com/tigerfintech/openapi-python-sdk) | 港美股中资券商 OpenAPI | `GitHub Repo` | 强烈推荐 | ⭐ 154 | 老虎证券官方开源 Python SDK，免本地重型网关即可通过标准直连协议访问多市场行情、资讯财务与程序化交易能力。 |
| [**Webull OpenAPI Python SDK**](https://github.com/webull-inc/openapi-python-sdk) | 北美券商程序化 API | `GitHub Repo` | 前沿追踪 | ⭐ 93 | 微牛证券（Webull）官方推出的程序化交易 Python SDK，融合现代 gRPC/MQTT 通信协议与多区域多品类支持，成为 2025–2026 年快速崛起的零售与半专业量化新入口。 |
| [**longport-mcp (长桥官方 MCP Server)**](https://github.com/longportapp/longport-mcp) | AI Agent 交易执行 MCP Server | `MCP Server` | 前沿追踪 | ⭐ 4 | 长桥证券官方开源的 Rust 版 MCP 服务器，代表中资及港美股券商在 AI Agent 投研分析与程序化执行接口标准化上的最前沿实践。 |
| [**QuickFIX**](https://github.com/quickfix/quickfix) | 跨券商执行引擎与协议基建 | `GitHub Repo` | 进阶扩展 | ⭐ 2.02k | 工业级开源 FIX 协议通信引擎，支撑专业量化机构绕过零售 REST API，直接对接主经纪商（Prime Broker）、流动性提供商与交易所执行网关。 |
| [**IBeam**](https://github.com/Voyz/ibeam) | Interactive Brokers (IBKR) 生态 | `Tool` | 进阶扩展 | ⭐ 868 | Interactive Brokers Client Portal Gateway 的开源容器化认证与会话管理工具，专攻云端部署时的自动登录、Session 续期与健康检查。 |
| [**tastytrade Python SDK**](https://github.com/tastyware/tastytrade) | 北美券商程序化 API | `GitHub Repo` | 进阶扩展 | ⭐ 264 | Tastytrade 券商 API 的高质量异步 Python 开源封装，在美股衍生品、波动率套利与多腿期权程序化交易社区中具有极高活跃度与工程完成度。 |
| [**lumiwealth-tradier**](https://github.com/Lumiwealth/lumiwealth-tradier) | 北美券商程序化 API | `GitHub Repo` | 进阶扩展 | ⭐ 17 | 面向开发者友好型券商 Tradier 的开源 Python 客户端封装，填补沙盒仿真与实盘多腿期权执行之间的工程封装空白。 |

<details><summary>📥 本分类预留更新槽位（7 项待追踪，点击展开）</summary>

- [ ] Interactive Brokers 在 IbcAlpha/IBC 于 2026 年底归档退役后的官方 OAuth 2.0 Web API 与无头托管网关演进路线
- [ ] 券商官方 MCP Server（如 Alpaca、LongPort 及未来 IBKR/Futu/Schwab 原生端点）的交易确认协议、只读权限隔离与多签风控规范
- [ ] 中国 A 股程序化交易新规与期货穿透式监管下的报撤单速率限制、异常交易监测及 Linux 远程代理架构（MiniQMT 跨平台桥接）
- [ ] Rust 原生低延迟执行引擎（NautilusTrader 等）对接直连 FIX 柜台与极速行情源的零拷贝与确定性撮合实践
- [ ] 美股 24/5 夜盘及全球跨时区多资产交易中的隔夜保证金监控、跨券商统一 OMS 路由与自动持仓对账基建
- [ ] 美股多腿期权（Multi-Leg Options）与事件合约（Event Contracts）在 Webull、Tastytrade、Tradier API 中的组合保证金与拆单执行算法
- [ ] 高保真开源模拟撮合引擎（结合订单簿深度、排队位置与市场冲击成本模型）以缩小 Paper Trading 与实盘滑点差距

</details>

<a id="cat-12-quant-books-awesome"></a>

### 12. 量化经典书单、学习路线与高星 Awesome 合集（18 条）

> 全面收录量化金融与算法交易领域最高星 GitHub Awesome 导航合集、经典名著官方/社区配套代码库、权威自学书单与公开讲义、量化求职面试题库，以及 2025–2026 前沿 FinLLM、金融多智能体与 MCP 生态导航资源，构建从数理编程筑基到实盘投研与 AI 量化升级的完整学习地图。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/12-quant-books-awesome.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**Awesome Systematic Trading**](https://github.com/paperswithbacktest/awesome-systematic-trading) | 系统化交易导航库 | `Awesome List` | 必看核心 | ⭐ 16.7k | 专注系统化交易与量化投资的高星精选合集，完整覆盖多资产交易框架、策略研究文献、另类数据接口、风险管理与实战书单。 |
| [**Python for Finance 官方配套代码库（py4fi）**](https://github.com/yhilpisch/py4fi2nd) | 经典书籍配套代码库 | `GitHub Repo` | 必看核心 | ⭐ 2.30k | Yves Hilpisch 经典著作《Python for Finance》的官方代码库，是金融背景转量化编程与工程师进入数据驱动金融领域的必读入门实战代码集。 |
| [**Adv_Fin_ML_Exercises（AFML 开源习题复现库）**](https://github.com/BlackArbsCEO/Adv_Fin_ML_Exercises) | 经典书籍配套代码库 | `GitHub Repo` | 必看核心 | ⭐ 2.00k | 社区高星维护的《Advances in Financial Machine Learning》开源习题解与实验笔记本库，帮助读者零成本动手复现书中的核心算法。 |
| [**Awesome AI4Finance**](https://github.com/AI4Finance-Foundation/Awesome_AI4Finance) | AI 与大模型金融导航 | `Awesome List` | 必看核心 | ⭐ 359 | AI4Finance 基金会官方开源金融 AI 总索引，全面覆盖金融强化学习、开源金融大语言模型与多智能体金融工程生态。 |
| [**QuantEcon Python 量化经济与金融开源讲义**](https://github.com/QuantEcon/lecture-python-programming) | 开源教材与讲义 | `Guide` | 必看核心 | ⭐ 81 | 享誉全球高校与央行的开源计算经济与量化金融教学体系，以严谨的数学推导结合可运行 Python 代码，覆盖数值方法、时间序列、动态规划与现代金融计算。 |
| [**QuantStart 量化金融书单与全栈学习指南**](https://www.quantstart.com) | 学习路线与经典书单 | `Guide` | 必看核心 | — | 由 Michael Halls-Moore 打造的经典量化自学门户与阅读书单体系，系统规划软件工程师与理工科学习者转行 Quant 所需的数学、编程、衍生品与策略开发路径。 |
| [**MlFinLab（《Advances in Financial Machine Learning》工程库）**](https://github.com/hudson-and-thames/mlfinlab) | 经典书籍配套代码库 | `GitHub Repo` | 强烈推荐 | ⭐ 5.00k | Hudson & Thames 打造的金融机器学习专业库，将《金融机器学习之进展》中的数据结构、标注、特征与防回测过拟合方法论工程化落地。 |
| [**Awesome Quant Machine Learning Trading**](https://github.com/grananqvist/Awesome-Quant-Machine-Learning-Trading) | 机器学习量化导航库 | `Awesome List` | 强烈推荐 | ⭐ 4.19k | 专注机器学习与深度学习驱动的量化及算法交易资源精选列表，汇总核心开源库、论文、数据集与实践教程。 |
| [**PySystemTrade（《Systematic Trading》官方开源实盘框架）**](https://github.com/pst-group/pysystemtrade) | 经典书籍配套代码库 | `GitHub Repo` | 强烈推荐 | ⭐ 3.74k | 前 AHL 对冲基金经理 Rob Carver 著作《Systematic Trading》与《Leveraged Trading》的官方开源 Python 系统化期货回测与实盘交易框架。 |
| [**Quantopian Research Public 经典量化公开讲义归档**](https://github.com/quantopian/research_public) | 开源教材与讲义 | `GitHub Repo` | 强烈推荐 | ⭐ 2.92k | 传奇量化众包对冲基金 Quantopian 留下的官方公开量化教研与 Notebook 讲义归档，系统讲解时间序列、统计套利与多因子投研基础。 |
| [**Awesome Finance AI Papers**](https://github.com/junhua/awesome-finance-ai-papers) | 金融 AI 学术论文与评测 | `Paper/Benchmark` | 强烈推荐 | ⭐ 87 | 面向顶会文献的金融人工智能结构化论文合集，系统梳理价格预测、风控建模与大模型金融推理等前沿研究成果。 |
| [**Awesome FinLLMs**](https://github.com/DataArcTech/Awesome-FinLLMs) | AI 与大模型金融导航 | `Awesome List` | 强烈推荐 | ⭐ 70 | 聚焦金融领域大语言模型（FinLLMs）的中英双语开源资源索引，收录领域论文、开源权重、微调代码与评估基准。 |
| [**Awesome Finance Skills**](https://github.com/RKiding/Awesome-finance-skills) | 智能体与 MCP 金融导航 | `Awesome List` | 前沿追踪 | ⭐ 3.17k | 面向自主金融工作流的即插即用 Agent Skills 集合，覆盖情绪分析、技术指标、时序预测与自动化研报生成等核心能力模块。 |
| [**Awesome Trading Agents**](https://github.com/LLMQuant/awesome-trading-agents) | 智能体与 MCP 金融导航 | `Awesome List` | 前沿追踪 | ⭐ 1.13k | 由 LLMQuant 社区维护的开源交易智能体合集，梳理基于 LLM 的自主市场研究、信号生成、交易执行与 MCP 接入项目。 |
| [**Awesome Finance MCP**](https://github.com/BlockRunAI/awesome-finance-mcp) | 智能体与 MCP 金融导航 | `Awesome List` | 前沿追踪 | ⭐ 279 | 金融领域 Model Context Protocol (MCP) 服务器精选目录，帮助开发者将实时行情、宏观数据、财报与券商接口无缝接入 AI 智能体。 |
| [**Awesome Finance Agents**](https://github.com/aowang-ai/awesome-finance-agents) | 智能体与 MCP 金融导航 | `Awesome List` | 前沿追踪 | ⭐ 105 | 结构化的中英双语开源金融智能体导航库，按金融业务职能、应用场景与可靠性框架分类整理前沿项目。 |
| [**Awesome Financial LLM Trustworthiness Benchmarks**](https://github.com/FDU-INS/awesome-financial-llm-trustworthiness-benchmarks) | 金融 AI 学术论文与评测 | `Paper/Benchmark` | 前沿追踪 | ⭐ 4 | 聚焦金融大语言模型可信度、幻觉抑制、合规对齐与安全评测的基准资源合集，助力建立可靠的 AI 金融风控防线。 |
| [**Awesome Quant Interview Prep（量化求职与面试准备导航）**](https://github.com/QuantBrainteasers/awesome-quant-interview-prep) | 量化求职与面试准备 | `Awesome List` | 进阶扩展 | ⭐ 40 | 专注量化研究员（QR）、量化交易员（QT）与量化开发（QD）求职面试的精选备考资源导航，覆盖数理概率、衍生品直觉与编程题库。 |

<details><summary>📥 本分类预留更新槽位（7 项待追踪，点击展开）</summary>

- [ ] 金融大模型（FinLLM）与推理模型在端到端因子挖掘及多模态研报解析中的开源基准演进
- [ ] 面向实时行情、SEC 财报与券商执行接口的标准化金融 MCP Server 生态与安全沙箱规范
- [ ] 面向个人与中小团队的轻量化多智能体投研工作流（TradingAgents / FinRobot 衍生 Skills 库）
- [ ] 《Advances in Financial Machine Learning》及因果推断金融机器学习的纯开源替代工程库（MIT/Apache）
- [ ] 基于 Rust / JAX / GPU 加速的新一代开源量化教材与高性能回测教学案例（如 NautilusTrader 与 QuantEcon JAX 系列）
- [ ] 金融 AI 合规对齐、反幻觉评测与防回测过拟合自动化审计工具链
- [ ] 面向中英文双语量化学习者的交互式在线实验平台与现代量化面试题库更新

</details>

## 🗓️ 未来更新留空区与定时自动更新机制

### 1. 预留重点扩充槽位（Reserved Slots）

| 槽位编号 | 所属分类 | 预留主题 | 状态 | 备注 |
| :--- | :--- | :--- | :-: | :--- |
| `QT-01` | `financial-analysis-skills` | A股/港股/美股三大准则财报自动核对与红旗预警 Skill | 🟡 待补充 | 预留 XBRL/PDF 财报自动抽表与财务造假指标检查工具 |
| `QT-02` | `ai-trading-agents` | 多智能体投研辩论框架（基本面 × 技术面 × 宏观风控）实测 | 🟡 待补充 | 持续追踪 TradingAgents 等开源项目演进与回测表现 |
| `QT-03` | `portfolio-risk-ops` | 多资产相关性风险监控与自动化周度净值归因报告 | 🟡 待补充 | 结合图表生成自动推送净值回撤报表 |

当前待审核自动发现候选数：**0** 条（详见 [BACKLOG.md](BACKLOG.md) 与 `data/pending_inbox.json`）。

### 2. GitHub Actions 定时自动更新流水线

本仓库内置完整的自动化巡检与文档重渲染管线，无需人工手动维护数据：

1. **定时触发**：`.github/workflows/scheduled-update.yml` 每周一 `02:00 UTC`（北京时间 `10:00`）自动运行，也可在 GitHub Actions 页面一键点击 **Run workflow** 手动触发。
2. **元数据保鲜**：`scripts/scheduled_update.py` 通过 GitHub GraphQL API 批量刷新 `data/catalog.json` 中全部开源仓库的最新 Stars、Forks、最近推送日期与归档状态。
3. **增量趋势发现**：按 `data/watch_queries.json` 中的关键词检索新晋高星项目，自动去重后写入 `data/pending_inbox.json` 留空候选池，绝不破坏已精选主表结构。
4. **文档与可视化同步**：自动调用 `scripts/render_docs.py` 重新渲染 `README.md`、`INDEX.md`、`BACKLOG.md`、`categories/*.md` 与 `docs/` 数据，并触发 GitHub Pages 自动部署。

```bash
# 本地一键重渲染全部 Markdown 文档与可视化门户数据
python scripts/render_docs.py
```

## 📄 License

本项目采用 [MIT License](LICENSE) 开源，欢迎 Star、Fork 或通过 [Issue 表单](.github/ISSUE_TEMPLATE/submit-resource.yml) 提交优质新资源。
