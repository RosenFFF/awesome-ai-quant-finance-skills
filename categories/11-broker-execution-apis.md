# 11. 券商程序化交易接口、模拟盘与执行基建

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-quant-finance-skills/#cat=broker-execution-apis) · [📥 待补充留空区](../BACKLOG.md)

> 全面梳理全球主流券商程序化交易 API、模拟盘仿真环境与统一执行基建，涵盖 Interactive Brokers、Alpaca、Charles Schwab、Webull、Tastytrade、Tradier、富途、长桥、老虎证券及国内 CTP 期货与 MiniQMT 生态，并重点收录 Rust 高性能执行引擎与 2025–2026 官方交易 MCP Server。

**本专题统计**：收录 **14** 条精选资源 ｜ GitHub 累计 **8,568** Stars ｜ 预留追踪槽位 **7** 个

## 🧭 专题深度综述与选型指南

### 一、架构演进与核心版图
券商程序化交易基建正经历从“本地重型客户端 + 回调式 Socket/C++”向“云原生 REST/gRPC/WebSocket + Rust 统一执行引擎 + AI Agent MCP Server”的三重跃迁。围绕交易市场与资产类别，全球开源接口生态可划分为五大核心阵营：全球多资产（Interactive Brokers）、北美直连券商（Alpaca、Schwab、Webull、Tastytrade、Tradier）、港美股中资券商（LongPort、Futu、Tiger）、国内期货与 A 股柜台（CTP、OpenCTP、MiniQMT/XtQuant），以及屏蔽券商差异的跨市场统一执行引擎与 MCP 协议层。

### 二、主流接口选型对比
- **全球多资产与高流动性首选 IBKR**：交易端优先采用 `ib_async` 搭配 `ib-gateway-docker` 容器化运行；若偏好云原生无头架构，可选 `IBind` + `IBeam` 走 Client Portal Web API；机构级直连与暗池路由则基于 `QuickFIX`。
- **美股策略孵化与 AI 实验首选 Alpaca**：`alpaca-py` 提供零门槛永久免费 Paper Trading 模拟盘与现代 Pydantic 类型校验，极适合快速验证与自动化部署；美股期权与波动率策略推荐 `tastytrade`（集成 DXLink Greeks 流）或 `Tradier`；存量美股账户自动化与多区域品类可关注 `schwab-py` 与支持 gRPC/MQTT 的 `Webull OpenAPI`。
- **港美股中资券商分化明显**：`LongPort OpenAPI` 基于 Rust 核心实现免本地网关直连，云端运维体验最佳；`py-futu-api` 生态最成熟但需常驻 `FutuOpenD`；`Tiger OpenAPI` 通过 RSA 签名与 Protobuf 推送兼顾直连与安全。
- **国内期货与 A 股执行基建**：商品/金融期货以 `vnpy_ctp`、`openctp-ctp-python` 与轻量级 `ctpbee` 为核心，测试期可无缝对接上期技术 SimNow 与 OpenCTP 7x24 TTS 模拟盘；A 股合规实盘主流路径为券商版 MiniQMT 配合 `vnpy_xt` / `xtquant`。

### 三、实战落地与核心避坑要点
1. **鉴权失效与网关运维风险**：老牌自动化工具 `IbcAlpha/IBC` 已于 2026 年底归档退役，IBKR 长期架构需提前评估官方 OAuth 2.0/Web API 方案；Charles Schwab 存在严格的 **7 天 Refresh Token 强制重登限制**，必须设计定时续签与告警机制。
2. **回测-实盘一致性**：单券商脚本极易在滑点、部分成交与撤单竞态中失效，建议通过 `NautilusTrader` 或 `QuantConnect LEAN` 实现策略代码在回测、模拟盘与实盘的完全同构，并定期执行本地账本与券商持仓对账。
3. **合规与 AI Agent 执行安全**：国内市场须严守穿透式监管与高频报撤单阈值；将 `alpaca-mcp-server` 或 `longport-mcp` 接入 LLM Agent 时，务必默认锁定 `Read-Only` 与 Paper 环境，对真实下单操作强制实施单笔限额、日内回撤熔断及人工二次确认。

## ⚡ 实操落地路线

1. 按目标市场与资产类别敲定主备券商通道（如美股研发选 Alpaca、全球多资产选 IBKR、港美股云端直连选 LongPort、国内期货/A 股选 CTP 与 MiniQMT），并完成 API 权限与穿透式认证申请。
2. 优先在隔离的模拟盘环境（Alpaca Paper、IBKR Paper 4002 端口、SimNow 或 OpenCTP TTS）跑通鉴权、合约查询、行情订阅、报撤单与异常断线重连全链路。
3. 落地无头网关与凭据自动化运维：IBKR 使用 ib-gateway-docker 或 IBeam 容器化并配置心跳监控；Schwab 等 OAuth 接口建立 7 天周期自动刷新提醒与安全密钥托管。
4. 引入统一执行抽象层（如 NautilusTrader、QuantConnect LEAN 或 VeighNa），剥离策略逻辑与券商协议耦合，确保回测、模拟盘与实盘代码同构并记录逐笔延迟与滑点指标。
5. 上线前部署独立于策略进程的事前/事中风控网关（单笔下单限额、最大持仓敞口、报撤单速率流控、日内最大亏损熔断）及定时券商持仓/资金自动对账任务。
6. 若集成 alpaca-mcp-server 或 longport-mcp 进行 AI Agent 投研与半自动交易，严格采用“先只读查询 -> 模拟盘干跑（Dry-Run）-> 人工审批下单”三阶段灰度机制。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
  A["策略与投研层 (Python / Rust / AI Agent)"] --> B["统一执行与风控层 (NautilusTrader / LEAN / VeighNa / MCP)"]
  B --> C1["全球多资产通道 (IBKR ib_async / IB Gateway Docker / IBind)"]
  B --> C2["北美直连 API (Alpaca / Schwab / Webull / Tastytrade)"]
  B --> C3["港美股中资 OpenAPI (LongPort / FutuOpenD / Tiger)"]
  B --> C4["国内期货与 A 股柜台 (CTP / OpenCTP / MiniQMT XtQuant)"]
  C1 --> D["全链路仿真验证 (Alpaca Paper / SimNow / OpenCTP TTS)"]
  C2 --> D
  C3 --> D
  C4 --> D
  D --> E["生产实盘执行 (OMS 路由 / 熔断风控 / 持仓对账)"]
```

## 📚 精选索引表（共 14 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**ib-gateway-docker**](https://github.com/gnzsnz/ib-gateway-docker) | Interactive Brokers (IBKR) 生态 | `GitHub Repo` | 必看核心 | ⭐ 1.34k<br><sub>2026-12-28</sub> | 面向生产环境的 Interactive Brokers Gateway 无头容器化部署方案，支持 7x24 小时云端自动维护连接与模拟/实盘一键切换，与 ib_async 配合组成最经典的 IBKR 自动化执行栈。<br><sub>💡 将 IB Gateway、自动化登录控制组件与 Xvfb 打包进轻量级 Docker 镜像，支持通过环境变量切换 Paper/Live 模式、配置每日定时重启与可选 VNC 调试，解决 I…</sub> | `通过 docker compose 配置 TWS_USERID、TWS_PASSWORD 与 TRADING_MODE=paper\|li…` |
| 2 | [**py-futu-api (富途 / Moomoo OpenAPI)**](https://github.com/FutunnOpen/py-futu-api) | 港美股中资券商 OpenAPI | `GitHub Repo` | 必看核心 | ⭐ 1.34k<br><sub>2026-04-01</sub> | 富途牛牛及海外版 Moomoo 的官方 Python 程序化交易接口，在华人量化社区中生态最为成熟，覆盖从实盘交易、港美股行情订阅到模拟盘演练的完整链路。<br><sub>💡 官方维护的港股、美股、A股通与新加坡市场全功能 SDK，支持实时 Lv2 行情、历史 K 线、条件单、期权链及高仿真模拟盘，需通过本地或服务器部署的 FutuOpenD 网关中转加密通信。</sub> | `pip install futu-api（需在同机或内网启动官方 FutuOpenD 网关程序并配置端口）` |
| 3 | [**vnpy_ctp (VeighNa CTP 网关)**](https://github.com/vnpy/vnpy_ctp) | 中国期货 CTP 与 A 股执行基建 | `GitHub Repo` | 必看核心 | ⭐ 253<br><sub>2026-12-21</sub> | 国内最具影响力的开源量化框架 VeighNa（原 vn.py）官方维护的 CTP 期货交易接口模块，经过大量私募与实盘资金长期验证。<br><sub>💡 内置国内期货穿透式监管所需的最新官方实盘与评测动态库，将底层 C++ 异步回调无缝桥接至 VeighNa 事件引擎，开箱支持 CTA 策略、价差套利、期权波动率交易及柜台流控管理。</sub> | `pip install vnpy_ctp（作为 VeighNa 交易网关模块加载）` |
| 4 | [**openctp-ctp-python (OpenCTP 生态)**](https://github.com/openctp/openctp-ctp-python) | 中国期货 CTP 与 A 股执行基建 | `GitHub Repo` | 必看核心 | ⭐ 212<br><sub>2025-10-16</sub> | OpenCTP 社区维护的开源 CTP Python 封装与跨柜台兼容生态，打通了国内期货模拟仿真（SimNow/TTS）与股票/期权柜台“一套 CTP 代码跑全市场”的底层接口壁垒。<br><sub>💡 基于 SWIG 封装标准 CTP C++ 接口并支持 pip 一键安装，核心亮点是可无缝对接上期技术官方 SimNow、OpenCTP 7x24 全天候 TTS 模拟盘，以及通过替换动态库…</sub> | `pip install openctp-ctp（配合 SimNow 或 OpenCTP TTS 前置地址测试）` |
| 5 | [**ctpbee**](https://github.com/ctpbee/ctpbee) | 中国期货 CTP 与 A 股执行基建 | `GitHub Repo` | 强烈推荐 | ⭐ 1.03k<br><sub>2026-12-18</sub> | 轻量级、开发者友好的 Python CTP 期货实盘交易微框架，显著降低国内商品与金融期货程序化接口的上手与定制门槛。<br><sub>💡 借鉴 Flask 微框架设计哲学，剥离重型 GUI 与复杂依赖，用极简装饰器与事件接口封装 CTP 实盘行情、下单、仓位管理与本地风控，极适合快速编写轻量级期货实盘脚本与交易工具。</sub> | `pip install ctpbee` |
| 6 | [**schwab-py**](https://github.com/alexgolec/schwab-py) | 北美券商程序化 API | `GitHub Repo` | 强烈推荐 | ⭐ 508<br><sub>2026-12-07</sub> | 嘉信理财（Charles Schwab）零售交易 API 社区标杆级 Python 封装库，广泛承接原 TD Ameritrade/ThinkOrSwim 量化用户的自动化交易与期权数据抓取需求。<br><sub>💡 由原 TD Ameritrade 知名库 tda-api 作者打造，内置安全的 OAuth 2.0 授权流与后台自动 Token 刷新机制，采用极薄透明封装暴露账户查询、历史 K 线、期权…</sub> | `pip install schwab-py（需在 Schwab Developer Portal 注册 App 获取 OAuth 凭据并注…` |
| 7 | [**IBind**](https://github.com/Voyz/ibind) | Interactive Brokers (IBKR) 生态 | `GitHub Repo` | 强烈推荐 | ⭐ 454<br><sub>2026-11-08</sub> | 专为 Interactive Brokers Client Portal Web API 打造的现代 Python REST/WebSocket 客户端，适合希望摆脱传统 TWS Socket 协议、采用云原生 Web API 架构的量化与运维团队。<br><sub>💡 原生适配 IBKR Client Portal REST 与 WebSocket API，内置自动速率控制、并行请求队列管理与 OAuth 1.0a 认证支持，无需依赖传统 Java GU…</sub> | `pip install ibind（配合 IBKR Client Portal Gateway、IBeam 或官方 OAuth 凭证使用）` |
| 8 | [**Tiger OpenAPI Python SDK (老虎证券)**](https://github.com/tigerfintech/openapi-python-sdk) | 港美股中资券商 OpenAPI | `GitHub Repo` | 强烈推荐 | ⭐ 154<br><sub>2026-12-25</sub> | 老虎证券官方开源 Python SDK，免本地重型网关即可通过标准直连协议访问多市场行情、资讯财务与程序化交易能力。<br><sub>💡 支持 HTTPS 直连与基于 TCP/TLS/Protobuf 的低延迟行情与订单回报推送，采用 RSA 非对称密钥签名保障通信安全，覆盖美股、港股、期货、期权与环球多账户管理及官方模拟账…</sub> | `pip install tigeropen（配置 Tiger ID、账户号与 RSA 私钥即可直连模拟或实盘）` |
| 9 | [**Webull OpenAPI Python SDK**](https://github.com/webull-inc/openapi-python-sdk) | 北美券商程序化 API | `GitHub Repo` | 前沿追踪 | ⭐ 93<br><sub>2026-06-22</sub> | 微牛证券（Webull）官方推出的程序化交易 Python SDK，融合现代 gRPC/MQTT 通信协议与多区域多品类支持，成为 2025–2026 年快速崛起的零售与半专业量化新入口。<br><sub>💡 官方内置请求签名、加密与 Token 管理，覆盖美、港、新、日等多区域市场，支持股票、期权、期货、加密货币及事件合约全品类下单，并采用 MQTT 推送实时行情、gRPC 推送订单回报。</sub> | `pip install webull-openapi-python-sdk` |
| 10 | [**longport-mcp (长桥官方 MCP Server)**](https://github.com/longportapp/longport-mcp) | AI Agent 交易执行 MCP Server | `MCP Server` | 前沿追踪 | ⭐ 4<br><sub>2026-07-29</sub> | 长桥证券官方开源的 Rust 版 MCP 服务器，代表中资及港美股券商在 AI Agent 投研分析与程序化执行接口标准化上的最前沿实践。<br><sub>💡 基于 Rust（rmcp + axum）打造的高性能官方 MCP Server，向 AI 编程与研究助手暴露 145+ 金融工具，覆盖美港股实时报价、期权链、基本面财报、分析师评级、持仓分…</sub> | `编译运行本地 MCP 二进制或直接接入官方 OAuth 托管端点 https://mcp.longportapp.com` |
| 11 | [**QuickFIX**](https://github.com/quickfix/quickfix) | 跨券商执行引擎与协议基建 | `GitHub Repo` | 进阶扩展 | ⭐ 2.02k<br><sub>2026-12-29</sub> | 工业级开源 FIX 协议通信引擎，支撑专业量化机构绕过零售 REST API，直接对接主经纪商（Prime Broker）、流动性提供商与交易所执行网关。<br><sub>💡 金融信息交换协议（FIX 4.0–5.0）最具权威性的开源 C++ 实现，提供 Python、Java、.NET 绑定，内置会话状态机、序列号恢复与消息校验，是自建机构级券商直连网关、暗池…</sub> | `通过 CMake 编译 C++ 核心或安装对应语言绑定并配置 FIX DataDictionary 与会话文件` |
| 12 | [**IBeam**](https://github.com/Voyz/ibeam) | Interactive Brokers (IBKR) 生态 | `Tool` | 进阶扩展 | ⭐ 868<br><sub>2026-12-03</sub> | Interactive Brokers Client Portal Gateway 的开源容器化认证与会话管理工具，专攻云端部署时的自动登录、Session 续期与健康检查。<br><sub>💡 自动拉起并守护 IBKR Client Portal Gateway，支持无头登录、心跳保活、断线自动重鉴权以及 2FA 处理钩子，是 IbcAlpha/IBC 归档退役背景下基于 Web…</sub> | `docker run --env-file env.list -p 5000:5000 voyz/ibeam` |
| 13 | [**tastytrade Python SDK**](https://github.com/tastyware/tastytrade) | 北美券商程序化 API | `GitHub Repo` | 进阶扩展 | ⭐ 264<br><sub>2026-12-23</sub> | Tastytrade 券商 API 的高质量异步 Python 开源封装，在美股衍生品、波动率套利与多腿期权程序化交易社区中具有极高活跃度与工程完成度。<br><sub>💡 强类型全异步 Python SDK 并附带 tastytrade-cli 命令行工具，原生集成 DXLink 实时流式报价与希腊字母（Greeks）订阅，面向主动期权与期货量化交易者提供高…</sub> | `pip install tastytrade` |
| 14 | [**lumiwealth-tradier**](https://github.com/Lumiwealth/lumiwealth-tradier) | 北美券商程序化 API | `GitHub Repo` | 进阶扩展 | ⭐ 17<br><sub>2026-09-29</sub> | 面向开发者友好型券商 Tradier 的开源 Python 客户端封装，填补沙盒仿真与实盘多腿期权执行之间的工程封装空白。<br><sub>💡 深度封装 Tradier 股票与复杂多腿期权下单、持仓流水查询、WebSocket 实时流及沙盒环境切换，专为高频/期权主动交易者设计，可独立调用或直接作为 Lumibot 实盘执行后端。</sub> | `pip install lumiwealth-tradier` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] Interactive Brokers 在 IbcAlpha/IBC 于 2026 年底归档退役后的官方 OAuth 2.0 Web API 与无头托管网关演进路线
- [ ] 券商官方 MCP Server（如 Alpaca、LongPort 及未来 IBKR/Futu/Schwab 原生端点）的交易确认协议、只读权限隔离与多签风控规范
- [ ] 中国 A 股程序化交易新规与期货穿透式监管下的报撤单速率限制、异常交易监测及 Linux 远程代理架构（MiniQMT 跨平台桥接）
- [ ] Rust 原生低延迟执行引擎（NautilusTrader 等）对接直连 FIX 柜台与极速行情源的零拷贝与确定性撮合实践
- [ ] 美股 24/5 夜盘及全球跨时区多资产交易中的隔夜保证金监控、跨券商统一 OMS 路由与自动持仓对账基建
- [ ] 美股多腿期权（Multi-Leg Options）与事件合约（Event Contracts）在 Webull、Tastytrade、Tradier API 中的组合保证金与拆单执行算法
- [ ] 高保真开源模拟撮合引擎（结合订单簿深度、排队位置与市场冲击成本模型）以缩小 Paper Trading 与实盘滑点差距

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
