# 01. 多市场金融数据 API 与行情底座 (美股/A股/港股/宏观)

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-quant-finance-skills/#cat=market-data-apis) · [📥 待补充留空区](../BACKLOG.md)

> 覆盖美股、A股、港股、宏观经济、监管披露与加密货币的多市场开源金融数据接口、商用级行情 SDK、AI Agent 原生 MCP Server 及本地时序存储底座全景知识库。

**本专题统计**：收录 **22** 条精选资源 ｜ GitHub 累计 **224,214** Stars ｜ 预留追踪槽位 **7** 个

## 🧭 专题深度综述与选型指南

### 多市场金融数据底座全景与演进趋势

在量化投研与 AI 金融 Agent 架构中，数据底座直接决定策略回测保真度与实盘上限。2025–2026 年该领域呈现三大演进：一是 **OpenBB Open Data Platform (ODP)** 推动“连接一次、多端消费”的统一抽象；二是为破解爬虫源限流，以 **DefeatBeta API**（Hugging Face + DuckDB）与 **Databento**（DBN 二进制流）为代表的新一代数据分发范式崛起；三是 **MCP (Model Context Protocol)** 成为标配，OpenBB、AKTools、Massive（原 Polygon.io）、Alpha Vantage 与 Financial Datasets 均已提供原生 MCP Server，令大模型可直接调用结构化行情与财报。

### 分市场选型对比

- **美股与全球**：入门与原型验证首选 **yfinance** / **YahooQuery**；避免抓取封禁可选 **DefeatBeta API**；生产级回测与低延迟实盘应升级至 **Massive (原 Polygon.io)**、**Databento**（L2/L3 逐笔）或券商接口 **Alpaca-py**、**ib_async**。
- **A股与港股**：免费全品类研究首选 **AKShare**，配合 **BaoStock** 补全 1990 年至今历史 K 线与复权因子，以 **efinance** / **MOOTDX** 作为东财与通达信源热备；严谨因子回测推荐清洗度更高的 **Tushare Pro**；港美股实时深度行情优先接入 **LongPort OpenAPI** 或 **ib_async**。
- **宏观、财报与加密**：美股官方披露直连 **EdgarTools**（免 Key 解析 XBRL/10-K/13F），宏观时序必用 **FRED API (`fredapi`)**（支持 ALFRED 历史修正版本防未来函数），加密多所行情统一交由 **CCXT**。

### 实战落地、变现与避坑要点

1. **多源冗余与本地落盘**：切勿在回测或实盘链路中实时高频直调免费爬虫接口，必须建立“采集层 → 清洗复权层 → 本地 Parquet / DuckDB / **ArcticDB**”三层架构，做到主备切换与断点续传。
2. **严防数据陷阱**：警惕前视偏差（宏观数据须用发布日 Vintage，财报须对齐公告日 `filing_date`）、幸存者偏差（务必纳入退市股）以及前复权随分红漂移导致的历史信号失真，回测建议统一使用**后复权**或原始价配复权因子。
3. **合规与变现路径**：多数免费源（如 Yahoo、东财爬取）仅限个人研究，严禁直接二次分发商用；商用投研 SaaS、量化信号订阅或 AI 财经 Copilot 变现，务必采购具备再分发授权的商用源（如 Massive、Databento、Alpha Vantage 商业版）叠加 SEC/FRED 等公共领域数据构建高壁垒投研工作流。

## ⚡ 实操落地路线

1. 1. 明确资产覆盖与合规边界：先界定目标市场（美股/A股/港股/宏观/加密）、数据频率（日线/分钟/L2-L3 Tick）以及用途（个人研究 vs 商用再分发），据此区分免费开源源与付费商用源组合。
2. 2. 搭建统一标的映射与主备采集层：以 FinanceDatabase 或交易所官方列表维护统一 Ticker/ISIN 映射表，借助 OpenBB ODP 或自建适配器编排“主源 + 备源”（如 A股 AKShare+BaoStock+efinance，美股 Massive+DefeatBeta/yfinance），并配置指数退避重试与速率限制。
3. 3. 实施数据质量校验与防未来函数清洗：对历史行情统一保存原始价与复权因子（回测采用后复权），补齐停复牌与退市标的数据，对 EdgarTools 财报对齐公告日（filing_date）并对 FRED 宏观序列启用 ALFRED Vintage 日期。
4. 4. 落地本地高性能时序存储底座：按“日更增量拉取 + 定时全量巡检”将清洗后数据写入 ArcticDB 或 DuckDB + 分区 Parquet，实现毫秒级时间窗口切片与数据版本快照管理，解耦上游 API 波动。
5. 5. 向上游多终端与 AI Agent 开放服务：同时向本地量化回测框架、实盘执行网关（ib_async/Alpaca/LongPort/CCXT）以及 MCP Server（OpenBB MCP/AKTools/Financial Datasets MCP）暴露统一只读查询接口，并接入缺失率与延迟告警监控。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
    subgraph S1["多市场数据源层"]
        A1["美股与全球 (Massive / Databento / yfinance / DefeatBeta)"]
        A2["A股与港股 (AKShare / Tushare / BaoStock / LongPort)"]
        A3["宏观与监管披露 (FRED API / EdgarTools)"]
        A4["加密货币与券商 (CCXT / Alpaca / ib_async)"]
    end
    subgraph S2["统一适配与清洗层"]
        B1["多源适配器与限流重试 (OpenBB ODP)"]
        B2["复权校准 / 退市对齐 / Point-in-Time 防未来函数"]
    end
    subgraph S3["本地行情底座层"]
        C1["时序与列式存储 (ArcticDB / DuckDB / Parquet)"]
        C2["全球标的元数据索引 (FinanceDatabase)"]
    end
    subgraph S4["消费与应用层"]
        D1["量化因子研究与回测引擎"]
        D2["AI Agent / MCP Server (AKTools / Financial Datasets)"]
        D3["实盘执行与风控监控"]
    end
    A1 --> B1
    A2 --> B1
    A3 --> B1
    A4 --> B1
    B1 --> B2
    B2 --> C1
    B2 --> C2
    C1 --> D1
    C1 --> D2
    C1 --> D3
    C2 --> D1
    C2 --> D2
```

## 📚 精选索引表（共 22 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**OpenBB Platform (ODP)**](https://github.com/openbq-org/OpenBB) | 多市场统一数据平台 | `Platform` | 必看核心 | ⭐ 77.1k<br><sub>2026-11-29</sub> | 开源多市场金融数据统一抽象层与 AI 原生投研工作台，以“连接一次、多端消费”架构打通美股、期权、宏观、加密等多维数据源，面向 Python、Excel、REST API 与 AI Agent 输出标准化数据。<br><sub>💡 Open Data Platform (ODP) 统一抽象 30~100+ 数据源，2025–2026 全面支持 OpenBB Workspace、FastAPI REST 与原生 MCP…</sub> | `pip install openbb；Python 调用 obb.equity.price.historical(symbol='AAPL…` |
| 2 | [**CCXT**](https://github.com/ccxt/ccxt) | 加密货币与高频行情流 | `GitHub Repo` | 必看核心 | ⭐ 45.4k<br><sub>2026-12-28</sub> | 加密货币领域最权威的开源多交易所行情与交易连接库，以统一数据模型消除各交易所接口差异，是加密量化研究、行情采集与跨所执行引擎的事实标准。<br><sub>💡 统一抽象全球 100+ 加密货币交易所（现货、永续合约、交割期货与期权）的公私 REST API 及 WebSocket（CCXT Pro），提供 Python/JS/TS/PHP/C#/…</sub> | `pip install ccxt；示例：ccxt.binance().fetch_ohlcv('BTC/USDT', timeframe=…` |
| 3 | [**yfinance**](https://github.com/ranaroussi/yfinance) | 美股与全球轻量接口 | `GitHub Repo` | 必看核心 | ⭐ 26.3k<br><sub>2026-12-23</sub> | 面向 Yahoo Finance 的 Python 开源封装库，零门槛提供全球股票历史 OHLCV、复权价、期权链、分红拆股与基础财报，是金融数据科学与教学研究事实标准。<br><sub>💡 全球最普及的免费行情 Python 库，覆盖美股、港股（如 0700.HK）、A股及全球 ETF/指数/期权链与分红拆股数据；需注意 Yahoo 非官方接口限流与偶发字段变动，生产环境须配…</sub> | `pip install yfinance；示例：yf.download('AAPL', period='1y') 或 yf.Ticker(…` |
| 4 | [**AKShare**](https://github.com/akfamily/akshare) | A股/港股与中文市场 | `GitHub Repo` | 必看核心 | ⭐ 24.0k<br><sub>2026-12-28</sub> | 中文量化生态最核心的开源财经数据接口库，聚合东方财富、新浪、同花顺及各类公开统计口径数据，覆盖跨市场行情、基本面与宏观另类指标，是个人投研首选入口。<br><sub>💡 完全免费免 Token，覆盖 A股/港股/美股/期货/期权/基金/债券/宏观/资金流/另类情绪数据，返回规范 Pandas DataFrame，社区响应极快并配套官方 AKTools MC…</sub> | `pip install akshare --upgrade；示例：ak.stock_zh_a_hist(symbol='000001',…` |
| 5 | [**Tushare (Pro)**](https://github.com/waditu/tushare) | A股/港股与中文市场 | `Platform` | 必看核心 | ⭐ 15.5k<br><sub>2024-03-13</sub> | 国内历史最悠久且数据规范度领先的金融大数据平台，覆盖 A股、港股、美股、期货、公募基金与宏观指标，适合构建高保真多因子量化回测数据库。<br><sub>💡 字段命名高度标准化、财务与复权数据清洗完整，包含龙虎榜、沪深港通、融资融券、停复牌与退市列表等严谨回测必需数据；Pro 版采用积分权限分级体系。</sub> | `pip install tushare；注册获取 Token 后调用 pro = ts.pro_api('YOUR_TOKEN'); pr…` |
| 6 | [**EdgarTools (SEC EDGAR)**](https://github.com/dgunning/edgartools) | 宏观经济与监管披露 | `GitHub Repo` | 必看核心 | ⭐ 3.12k<br><sub>2026-12-28</sub> | 开源美股监管公告与 XBRL 财报解析利器，直接从美国证监会官方源拉取高保真一手财务报表、机构持仓与重大事项披露，兼具基本面量化与 AI 投研阅读能力。<br><sub>💡 无需 API Key 或付费数据商，直连 SEC EDGAR 将 10-K/10-Q/8-K、XBRL 财务报表、13F 机构持仓与 Form 4 内幕交易解析为干净 DataFrame，…</sub> | `pip install edgartools；执行 set_identity('Name email@domain.com') 后调用 C…` |
| 7 | [**FRED API & fredapi**](https://github.com/mortada/fredapi) | 宏观经济与监管披露 | `GitHub Repo` | 必看核心 | ⭐ 1.73k<br><sub>2026-01-28</sub> | 美联储圣路易斯分行权威宏观经济数据库（FRED/ALFRED）的标杆 Python 客户端，是大类资产配置、利率择时与宏观因子模型不可或缺的权威数据源。<br><sub>💡 对接圣路易斯联储官方 FRED API（https://fred.stlouisfed.org/docs/api/fred/），免费获取数十万条全球及美国 GDP、CPI、收益率曲线与就业…</sub> | `pip install fredapi；申请免费 32 位 FRED API Key 后执行 Fred(api_key='...').ge…` |
| 8 | [**Massive (原 Polygon.io) Python Client**](https://github.com/massive-com/client-python) | 机构级行情与券商 SDK | `GitHub Repo` | 必看核心 | ⭐ 1.52k<br><sub>2026-12-21</sub> | 美股及衍生品机构级行情标杆服务 Massive（原 Polygon.io）官方 Python SDK，提供高并发 REST 与低延迟 WebSocket 接口，是商用量化回测、实盘行情与金融 SaaS 的主流付费底座。<br><sub>💡 Polygon.io 于 2025 年 10 月正式品牌升级为 Massive.com（仓库由 polygon-io/client-python 迁至 massive-com/client…</sub> | `pip install massive（兼容 polygon-api-client）；初始化 RESTClient 或 WebSocket…` |
| 9 | [**FinanceDatabase**](https://github.com/JerBouma/FinanceDatabase) | 多市场统一数据平台 | `GitHub Repo` | 强烈推荐 | ⭐ 9.79k<br><sub>2026-12-27</sub> | 开源全球金融标的离线元数据索引库，收录全球股票、ETF、共同基金、指数、外汇、货币市场与加密货币分类信息，解决量化选股初期“找不到全市场标的代码列表”的痛点。<br><sub>💡 离线可检索全球数十万金融标的元数据，支持按国家、行业、板块、市值与资产类别筛选并生成跨平台 Ticker 映射池，常与 yfinance/OpenBB/EdgarTools 联动。</sub> | `pip install financedatabase；通过 fd.Equities().select(country='United S…` |
| 10 | [**efinance**](https://github.com/Micro-sheep/efinance) | A股/港股与中文市场 | `GitHub Repo` | 强烈推荐 | ⭐ 4.22k<br><sub>2026-07-17</sub> | 面向东方财富数据源的轻量级 Python 金融行情抓取库，覆盖股票、ETF、可转债与基金的实时快照、历史 K 线和主力资金流向，开箱即用。<br><sub>💡 轻量免 Token、接口极简直观，专注直连东方财富获取 A股/港股/美股/公募基金实时与历史行情、日内主力资金流与财务报表，常作为 AKShare 同源接口失效时的快速平替。</sub> | `pip install efinance；示例：ef.stock.get_quote_history('600519') 或 ef.sto…` |
| 11 | [**ib_async**](https://github.com/ib-api-reloaded/ib_async) | 机构级行情与券商 SDK | `GitHub Repo` | 强烈推荐 | ⭐ 1.85k<br><sub>2026-12-28</sub> | 盈透证券（Interactive Brokers）TWS API 的现代异步 Python 封装框架，覆盖全球美股、港股、欧股、期货、期权、外汇与债券实时行情及程序化交易。<br><sub>💡 高星项目 ib_insync 的现代社区继任者，将 Interactive Brokers (IBKR) 晦涩的异步 TWS Socket 协议封装为优雅的 Python async/aw…</sub> | `pip install ib_async；连接本地 TWS/IB Gateway 后调用 ib.reqHistoricalData() 或…` |
| 12 | [**Alpaca-py**](https://github.com/alpacahq/alpaca-py) | 机构级行情与券商 SDK | `GitHub Repo` | 强烈推荐 | ⭐ 1.66k<br><sub>2026-12-28</sub> | 面向美股与加密货币算法交易开发者的统一官方 Python SDK，将行情订阅、历史数据拉取与模拟/实盘委托执行整合在同一类型安全框架内。<br><sub>💡 替代旧版 alpaca-trade-api 的新一代统一官方 SDK，同时提供美股（IEX/SIP）与加密历史及实时 WebSocket 行情流，并原生衔接免佣模拟盘（Paper Trad…</sub> | `pip install alpaca-py；使用 StockHistoricalDataClient 与 StockDataStream…` |
| 13 | [**YahooQuery**](https://github.com/dpguthrie/yahooquery) | 美股与全球轻量接口 | `GitHub Repo` | 强烈推荐 | ⭐ 943<br><sub>2025-05-15</sub> | 主打异步高并发与深层结构化财务数据的 Yahoo Finance Python 封装库，适合需要一次性批量扫描多标的财务指标、估值与期权数据的研究脚本。<br><sub>💡 基于异步并发请求调用 Yahoo Finance 底层结构化端点，单次批量查询上百只标的的深度财报、估值倍数、机构持仓与期权链速度显著优于传统串行爬虫。</sub> | `pip install yahooquery；示例：Ticker(['AAPL', 'MSFT'], asynchronous=True)…` |
| 14 | [**Databento Python SDK**](https://github.com/databento/databento-python) | 机构级行情与券商 SDK | `GitHub Repo` | 强烈推荐 | ⭐ 349<br><sub>2026-12-28</sub> | 面向中高频量化与微结构研究的机构级行情云平台官方 SDK，以按需计费与超高性能 DBN 二进制协议大幅降低获取纳秒级逐笔与全深度订单簿数据的门槛。<br><sub>💡 采用按量付费（Pay-as-you-go）云原生模式替代昂贵年费专线，通过自研 DBN 二进制编码提供极速解析的交易所原始 PCAP、L2/L3 订单簿与逐笔成交，覆盖美股、CME 期货与…</sub> | `pip install databento；通过 db.Historical().timeseries.get_range(dataset…` |
| 15 | [**Alpha Vantage API & Official MCP**](https://www.alphavantage.co/documentation/) ([GitHub](https://github.com/alphavantage/alpha_vantage_mcp)) | 机构级行情与券商 SDK | `Platform` | 强烈推荐 | ⭐ 234<br><sub>2026-12-23</sub> | 老牌全栈云端金融数据 API 平台，兼具免费开发档与商用档，通过单一 API Key 同时输出多资产价格、技术指标、公司财报与新闻情绪，并率先完成官方 MCP 协议适配。<br><sub>💡 覆盖美股、ETF、外汇、加密、期权链、50+ 服务端预计算技术指标（RSI/MACD/SMA）、基本面与 AI 新闻情绪；除经典 REST/Python 封装（RomelTorres/al…</sub> | `REST/Python 可 pip install alpha_vantage；AI 助手可直接接入官方远程 MCP 端点 https:/…` |
| 16 | [**BaoStock (证券宝)**](https://www.baostock.com) | A股/港股与中文市场 | `Tool` | 强烈推荐 | —<br><sub>长期稳定运行（盘后定时更新）</sub> | 面向中国证券市场的免费开源历史行情与基础财务 Python 接口，特别适合用于低成本、高稳定性地批量补全 A股长周期历史 K 线与复权底座。<br><sub>💡 完全免费、免注册免 Token，A股日/周/月 K 线可追溯至 1990 年 12 月并提供 5/15/30/60 分钟线、复权因子与沪深 300 等指数成分股，稳定性极高；缺点为无盘中实…</sub> | `pip install baostock；调用 bs.login() 后使用 bs.query_history_k_data_plus()…` |
| 17 | [**ArcticDB**](https://github.com/man-group/ArcticDB) | AI Agent 金融数据 MCP 与存储底座 | `GitHub Repo` | 前沿追踪 | ⭐ 3.17k<br><sub>2026-12-28</sub> | 机构级开源高性能金融时序 DataFrame 存储引擎，专门解决将各类行情 API 数据落盘后的高速读写、版本回溯与大规模多因子回测 I/O 瓶颈问题。<br><sub>💡 全球知名量化对冲基金 Man Group 开源的 C++ 内核无服务器 DataFrame 时序数据库，原生对接 S3/本地存储，支持十亿级行情切片、增量追加与 Point-in-Time…</sub> | `pip install arcticdb；通过 ac = adb.Arctic('lmdb://./market_db') 建库，直接 l…` |
| 18 | [**Financial Datasets MCP Server**](https://github.com/financial-datasets/mcp-server) | AI Agent 金融数据 MCP 与存储底座 | `MCP Server` | 前沿追踪 | ⭐ 2.35k<br><sub>2025-06-05</sub> | Financial Datasets 官方维护的金融数据 MCP Server，为 Claude、Cursor 及自研多智能体投研系统提供标准化、低噪音的美股基本面财报与市场行情工具调用接口。<br><sub>💡 面向 AI 金融智能体的官方标杆 MCP Server，提供结构化利润表、资产负债表、现金流量表、实时/历史股价、新闻与加密价格工具，专为降低 LLM 财报幻觉而优化。</sub> | `通过 uv 运行仓库并配置 FINANCIAL_DATASETS_API_KEY，在 Claude Desktop 或 Cursor 的…` |
| 19 | [**AKTools (AKShare HTTP & MCP)**](https://github.com/akfamily/aktools) | AI Agent 金融数据 MCP 与存储底座 | `MCP Server` | 前沿追踪 | ⭐ 1.62k<br><sub>2026-12-23</sub> | AKShare 官方开源的跨语言 HTTP API 与 Model Context Protocol (MCP) 服务包装层，打通中国市场开源财经数据向非 Python 应用与 AI 投研智能体的最后一公里。<br><sub>💡 将 AKShare 海量 A股/港股/美股/期货/宏观数据接口一键封装为跨语言 HTTP REST API 及原生 MCP Server，支持 Claude Desktop、Cursor…</sub> | `pip install aktools；执行 python -m aktools 启动本地 HTTP 服务，或配置 MCP 入口供 Cla…` |
| 20 | [**DefeatBeta API**](https://github.com/defeat-beta/defeatbeta-api) | 美股与全球轻量接口 | `GitHub Repo` | 前沿追踪 | ⭐ 833<br><sub>2026-12-22</sub> | 专为解决 Yahoo Finance 频繁限流与结构失效而生的新一代开源金融数据库，以“Hugging Face 数据集 + DuckDB 本地引擎”新范式提供免 Key、高稳定的美股行情与财报检索。<br><sub>💡 2025–2026 新锐开源替代方案，将整理好的结构化行情与季度/年度财报托管至 Hugging Face 并结合本地 DuckDB 缓存查询，彻底摆脱 yfinance 的 IP 限流与…</sub> | `pip install defeatbeta-api；通过 Ticker('AAPL').price() 或 quarterly_inco…` |
| 21 | [**MOOTDX**](https://github.com/mootdx/mootdx) | A股/港股与中文市场 | `GitHub Repo` | 进阶扩展 | ⭐ 2.48k<br><sub>2024-07-16</sub> | 纯 Python 封装的通达信（TDX）本地与在线行情读取工具库，为国内量化开发者提供轻量、高速、脱离 Web 反爬限制的 A股行情获取通道。<br><sub>💡 支持直接解析通达信（TDX）本地二进制盘后数据文件，也可直连在线行情服务器获取 A股日线/分钟线、除权除息与财务数据，并发速度快且不依赖网页爬虫。</sub> | `pip install mootdx；在线调用 Quotes.factory(market='std').bars(symbol='600…` |
| 22 | [**LongPort OpenAPI SDK**](https://github.com/longportapp/openapi) | A股/港股与中文市场 | `GitHub Repo` | 进阶扩展 | ⭐ 12<br><sub>2026-11-26</sub> | 长桥证券官方开源的多语言跨市场券商行情与交易 SDK，底层基于 Rust/Protobuf 构建，是港股与美股个人及小型量化团队获取实时深度行情与低延迟下单的优质底座。<br><sub>💡 提供 Python、Rust、Go、Node.js、C++、Java 多语言原生高性能 SDK，支持港股、美股、新加坡及 A股通实时报价、买卖盘深度、历史 K 线推送与程序化交易闭环。</sub> | `pip install longport；配置 App Key/Secret 与 Access Token 后初始化 QuoteConte…` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] 金融数据 MCP Server 标准化与权限治理：追踪 OpenBB、Massive、Alpha Vantage、AKTools 等官方 MCP 在工具组合、内存 SQL 查询与 Token 成本控制上的演进
- [ ] 去爬虫化的开放数据集分发范式：关注类似 DefeatBeta API 基于 Hugging Face Parquet 与 DuckDB 本地零限流查询的模式在 A股与港股市场的复制
- [ ] 美股与多资产高频 L2/L3 数据云原生化：持续跟踪 Databento DBN 与 Massive 等按量计费逐笔数据底座在个人量化与中小团队中的降本边界
- [ ] Point-in-Time (PIT) 防未来函数开源基建：追踪围绕 SEC XBRL 公告日对齐、ALFRED 宏观修正版本（Vintage）及 A股退市股复权回测的自动化校验工具
- [ ] 多市场券商 OpenAPI 与实盘行情融合：观察 LongPort、Alpaca、IBKR (ib_async) 及富途等券商接口在 Rust/Python 异步推流与期权希腊值订阅方面的能力扩展
- [ ] AI 金融投研专用的非结构化披露解析：关注 EdgarTools 等库对财报附注、电话会议纪要（Earnings Call）及 13F 机构持仓变动的结构化提取与 RAG 融合
- [ ] 轻量级本地金融时序引擎演进：追踪 ArcticDB、DuckDB 与 Polars 在单机十亿行级日内 Tick 行情切片、版本快照与增量更新场景下的性能基准

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
