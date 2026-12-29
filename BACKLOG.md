# 📥 未来更新留空区与定时发现池 — Awesome AI Quant Trading, Financial Research & Valuation Skills

[← 返回 README](README.md) · [📋 全量索引表](INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-quant-finance-skills/)

> 最后同步时间：`2026-12-29`。本文件用于集中管理后续新增条目、各方向追踪清单以及每周 GitHub Actions 自动发现的新项目候选。

## 1. 顶层预留主题槽位（Reserved Slots）

| 槽位 ID | 目标分类 | 预留扩展方向 | 当前状态 | 说明 |
| :--- | :--- | :--- | :-: | :--- |
| `QT-01` | `financial-analysis-skills` | A股/港股/美股三大准则财报自动核对与红旗预警 Skill | 🟡 待补充 | 预留 XBRL/PDF 财报自动抽表与财务造假指标检查工具 |
| `QT-02` | `ai-trading-agents` | 多智能体投研辩论框架（基本面 × 技术面 × 宏观风控）实测 | 🟡 待补充 | 持续追踪 TradingAgents 等开源项目演进与回测表现 |
| `QT-03` | `portfolio-risk-ops` | 多资产相关性风险监控与自动化周度净值归因报告 | 🟡 待补充 | 结合图表生成自动推送净值回撤报表 |

## 2. 定时巡检自动发现候选池（Auto-Discovered Inbox）

> 🟢 当前候选池为空。每周一定时工作流（或手动运行 `scheduled-update.yml`）会自动将新发现的高星项目填充到此处与 `data/pending_inbox.json`。

## 3. 手动快速录入模板（复制到 `data/catalog.json` 对应分类后运行 `python scripts/render_docs.py`）

```json
{
  "id": "custom-01",
  "name": "待补充项目或文章名称",
  "url": "https://github.com/owner/repo",
  "github_repo": "owner/repo",
  "category_id": "market-data-apis",
  "category_title": "多市场金融数据 API 与行情底座 (美股/A股/港股/宏观)",
  "subcategory": "子分类名",
  "resource_type": "GitHub Repo",
  "summary": "一句话清晰说明核心价值与适用场景",
  "highlights": "关键亮点或实测指标",
  "tags": [
    "Tag1",
    "Tag2"
  ],
  "author_or_org": "作者或机构",
  "year_or_status": "2026",
  "install_or_usage": "可选安装命令或入口",
  "recommended_level": "强烈推荐"
}
```

## 4. 12 大分类细分追踪清单（Watchlist）

### 01. 多市场金融数据 API 与行情底座 (美股/A股/港股/宏观)

- [ ] 金融数据 MCP Server 标准化与权限治理：追踪 OpenBB、Massive、Alpha Vantage、AKTools 等官方 MCP 在工具组合、内存 SQL 查询与 Token 成本控制上的演进
- [ ] 去爬虫化的开放数据集分发范式：关注类似 DefeatBeta API 基于 Hugging Face Parquet 与 DuckDB 本地零限流查询的模式在 A股与港股市场的复制
- [ ] 美股与多资产高频 L2/L3 数据云原生化：持续跟踪 Databento DBN 与 Massive 等按量计费逐笔数据底座在个人量化与中小团队中的降本边界
- [ ] Point-in-Time (PIT) 防未来函数开源基建：追踪围绕 SEC XBRL 公告日对齐、ALFRED 宏观修正版本（Vintage）及 A股退市股复权回测的自动化校验工具
- [ ] 多市场券商 OpenAPI 与实盘行情融合：观察 LongPort、Alpaca、IBKR (ib_async) 及富途等券商接口在 Rust/Python 异步推流与期权希腊值订阅方面的能力扩展
- [ ] AI 金融投研专用的非结构化披露解析：关注 EdgarTools 等库对财报附注、电话会议纪要（Earnings Call）及 13F 机构持仓变动的结构化提取与 RAG 融合
- [ ] 轻量级本地金融时序引擎演进：追踪 ArcticDB、DuckDB 与 Polars 在单机十亿行级日内 Tick 行情切片、版本快照与增量更新场景下的性能基准

### 02. 金融新闻舆情、另类数据与公告实时监控

- [ ] 多模态财报电话会信号提取：融合语音停顿、语速波动、声学情绪与文本 Q&A 回避度检测，构建管理层信心量化因子。
- [ ] 预测市场跨平台微观结构与对冲：追踪 Polymarket 与 Kalshi 等合规预测市场之间的跨市套利、事件流动性深度及宏观利率/选举隐含概率外溢效应。
- [ ] 金融 MCP 协议低延迟流式化：关注支持 WebSocket/SSE 推送、具备严格时间戳校验与权限审计的机构级金融数据 MCP Server 标准演进。
- [ ] 端侧小参数金融情绪蒸馏模型：追踪基于 1B-8B 参数蒸馏与 QLoRA 微调的中文/双语金融专有模型，在保证推理精度下压低全市场新闻实时打分算力成本。
- [ ] A 股与港股公告 iXBRL/多栏表格高精度解析：聚焦复杂年报附注、业绩预告、减持/增持与定增公告的端到端视觉文档解析（VLM + Layout Parser）开源工具。
- [ ] 虚假新闻与 AI 幻觉风控防线：建立跨信源交叉核验、官方披露源优先加权与突发社媒谣言识别机制，防止事件驱动交易 Agent 被恶意舆情操纵。

### 03. AI 财报拆解、基本面投研与 DCF 估值 Skills

- [ ] 财报 PDF 跨页复杂附注、Non-GAAP 调节表与分部明细的多模态视觉-XBRL 联合对齐解析
- [ ] 覆盖美股 US GAAP、港股 IFRS 与 A 股 CAS 跨会计准则自动口径转换与可比公司估值对齐 Skills
- [ ] 具备自动资产负债表配平检查（Balance Sheet Check = 0）与循环引用迭代求解的动态 Excel 建模代理标准
- [ ] 面向买方与卖方合规审计的“单元格级数字血缘（Lineage）”与原始申报文件精确锚点溯源协议
- [ ] 结合业绩电话会实时音频转录与管理层问答语调偏移检测的事件驱动型财报瞬时拆解 Agent
- [ ] 严格杜绝前视偏差（Look-ahead Bias）与幸存者偏差的 AI 基本面研报跨周期实盘盲测基准

### 04. AI 因子挖掘、Alpha 研究与机器学习量化

- [ ] 端到端封闭样本外 Agent 评测基准追踪（如 Quant-Arena arXiv:2610.30113 与实盘摩擦感知排行榜）
- [ ] 自演化经验记忆与模块化 Skill 架构在防因子同质化与跨市场迁移中的工程落地
- [ ] 基于 MCP 协议与多智能体蜂群（Lead/Miner/Reviewer）的无人值守量化投研流水线（如 QuantGPT / QuantaAlpha-claw）
- [ ] 金融时间序列基础模型（Financial Foundation Models）与传统表格树模型（LightGBM/CatBoost）的混合 Alpha 融合
- [ ] 多模态另类数据（财报电话会、供应链新闻、卫星与高频订单簿微结构）的联合因子提取与对齐
- [ ] GPU/CUDA 与 C++/Rust 级因子表达式即时编译（JIT）引擎对百万级候选因子秒级筛选的算力突破
- [ ] AI 挖掘因子的可解释性审计与经济假设一致性验证框架（如 FaVOR 等防伪相关与防 p-hacking 范式）

### 05. 金融大模型 (FinLLM) 学术论文与权威 Benchmarks

- [ ] 2026–2027 样本外实时流式多市场交易评测（跨美股、A股、加密永续合约与预测市场）的持续演进与防泄漏协议标准化
- [ ] 融合视觉图表、财报 PDF 版面与实时订单簿数据的多模态金融推理模型（如 DianJin-OCR-R1 后续演进）
- [ ] 基于强化学习（GRPO / RLVR）在可验证金融计算与合规规则上的小参数端侧金融推理模型突破
- [ ] 量化因子挖掘与模型架构协同进化（Factor-Model Co-Optimization）在实盘高换手与容量约束下的衰减监控基准
- [ ] 金融 Agent 的可信度、合规审计、反幻觉与对抗鲁棒性专项评测体系（Trustworthy FinAgent Benchmarks）
- [ ] 结合 MCP 工具生态与实时 SEC/财报/行情数据库的长程 Deep Research 投研 Agent 端到端评估榜单

### 06. 主流股票/期货开源量化回测与实盘引擎

- [ ] Rust-First 核心与 Python 控制面架构的进一步收敛（如 NautilusTrader v2 正式版及其多券商适配器扩展）
- [ ] 基于 Apache Arrow / Polars / DuckDB 的零拷贝多资产统一历史与实时数据底座演进
- [ ] 基于 MCP（Model Context Protocol）与 AI Agent 接入 QMT/IBKR 实盘的权限隔离、风控拦截与审计标准
- [ ] 国内 MiniQMT/xtquant 跨平台代理（Linux 策略端 + Windows 柜台端）与高可用断线重连框架成熟度
- [ ] 面向 A 股、期权及股指期货的 Level-2/Level-3 逐笔订单簿队列撮合与低延迟微结构回测开源化
- [ ] 将 Walk-Forward、PBO/CSCV 与 Deflated Sharpe Ratio 自动化嵌入回测引擎的“防过拟合即默认”范式
- [ ] GPU / SIMD 加速的大规模多因子截面与强化学习执行策略并行仿真引擎

### 07. Crypto 与链上量化、做市与套利开源框架

- [ ] Uniswap v4 Hooks 动态费率与链上抗 LVR（Loss-Versus-Rebalancing）主动做市策略开源实现
- [ ] Hyperliquid 等高性能链上订单簿（CLOB）永续 DEX 的 Rust 微观结构做市与 CEX-DEX 混合延迟套利
- [ ] 跨链意图（Intent）Solver 网络与基于 Tycho / Revm / Alloy 的多链原子套利引擎演进
- [ ] 预测市场（Prediction Markets）跨平台定价偏差套利与做市策略开源框架（已逐步纳入 CCXT 等统一网关）
- [ ] 基于标准化 MCP Server 与执行风控沙盒的 AI Agent 自主链上投研、告警与半自动再平衡闭环
- [ ] 永续合约资金费率与期现基差动态网格（Funding Rate + Grid）组合收益策略的自动化风控模板
- [ ] 面向机构级多场所加密账户的统一保证金调度、自动减仓（ADL）防护与实时链上清算预警系统

### 08. 多智能体 AI Trading Agents 与投资研究框架

- [ ] 基于强化学习（RL/GRPO）与金融推理模型（Fin-R1/o3 类推理链路）的自主交易策略微调与防过拟合机制
- [ ] MCP 与 A2A（Agent-to-Agent）协议在多券商统一路由、实时行情流（WebSocket/FIX）及多智能体权限隔离中的标准化落地
- [ ] 面向真实市场微结构（订单簿冲击、动态滑点、资金费率与熔断机制）的 Agent 级仿真沙盒与长周期无前视偏差（Point-in-Time）评测基准
- [ ] 多模态交易智能体对 K 线形态、财报图表、电话会音频及卫星/供应链另类数据的跨模态联合推理能力
- [ ] 量化代码自动演进智能体（如 RD-Agent(Q) 范式）在高频因子挖掘、策略组合去相关性与端到端实盘低延迟部署中的工程突破
- [ ] AI 交易系统的合规审计、决策可解释性链路存证（Audit Trail）及防 Prompt 注入的确定性风控护栏体系
- [ ] 个人本地优先（Local-First）开源投研终端与轻量化端侧模型结合的隐私保护型智能投资副驾驶生态

### 09. 组合优化、风险管理、Kelly 公式与合规风控

- [ ] 端到端可微组合优化（Decision-Focused Learning / Differentiable Convex Optimization Layers）将预测误差直接对齐实盘净值与换手成本的收敛稳定性与工程化工具链。
- [ ] Rust 与 GPU 加速圆锥及线性规划求解器（如 Clarabel.rs 与大规模一阶求解器）在日内高频 CVaR/CDaR 实时再平衡场景中的落地进展。
- [ ] 分布鲁棒优化（Distributionally Robust Optimization, DRO，基于 Wasserstein 球与相对熵约束）在宏观体制切换（Regime Shift）下的样本外抗崩溃能力。
- [ ] 路径依赖尾部风险指标（CDaR、EDaR 及 Conditional Maximum Loss）在多期含衍生品、保证金与杠杆约束组合中的标准化普及。
- [ ] 面向 AI/LLM 驱动量化策略的新一代监管细则（对齐 FINRA 24-09、SEC 反 AI 洗白执法与 EU AI Act 金融治理）及自动化合规审计工具。
- [ ] 针对多因子挖掘与生成式合成数据回测的抗过拟合验证基准、因果因子归因与多重检验校正 Python 标准库。
- [ ] 7x24 小时多市场与加密衍生品组合中的实时流动性深度衰减、相关性骤升及极端去杠杆压力测试开源框架。

### 10. K线图表、投研看板与净值归因可视化工具

- [ ] WebGPU 金融图表引擎在千万级 Tick 渲染与订单簿流动性热力图（开源 Bookmap 平替）中的生产成熟度
- [ ] MCP 协议驱动的 AI-Native 行情终端演进，实现 AI Agent 自动切换周期、画线复盘与触发回测
- [ ] OpenBB 核心资产移交 OpenBQ 基金会与 Linux 基金会 FINOS 后的开源 Workspace 生态治理与插件进展
- [ ] 期权隐含波动率三维曲面、Greeks 敏感性热力图与 L2/L3 市场微结构专用的轻量化 Web 可视化开源组件
- [ ] 基于 Rust/WebAssembly 的端到端实时流式组合归因（实时 Brinson、动态 VaR 与风险贡献监控）
- [ ] Generative UI 与 Text-to-Dashboard 在机构投研看板编排中的可复现性、数据权限隔离与审计追踪

### 11. 券商程序化交易接口、模拟盘与执行基建

- [ ] Interactive Brokers 在 IbcAlpha/IBC 于 2026 年底归档退役后的官方 OAuth 2.0 Web API 与无头托管网关演进路线
- [ ] 券商官方 MCP Server（如 Alpaca、LongPort 及未来 IBKR/Futu/Schwab 原生端点）的交易确认协议、只读权限隔离与多签风控规范
- [ ] 中国 A 股程序化交易新规与期货穿透式监管下的报撤单速率限制、异常交易监测及 Linux 远程代理架构（MiniQMT 跨平台桥接）
- [ ] Rust 原生低延迟执行引擎（NautilusTrader 等）对接直连 FIX 柜台与极速行情源的零拷贝与确定性撮合实践
- [ ] 美股 24/5 夜盘及全球跨时区多资产交易中的隔夜保证金监控、跨券商统一 OMS 路由与自动持仓对账基建
- [ ] 美股多腿期权（Multi-Leg Options）与事件合约（Event Contracts）在 Webull、Tastytrade、Tradier API 中的组合保证金与拆单执行算法
- [ ] 高保真开源模拟撮合引擎（结合订单簿深度、排队位置与市场冲击成本模型）以缩小 Paper Trading 与实盘滑点差距

### 12. 量化经典书单、学习路线与高星 Awesome 合集

- [ ] 金融大模型（FinLLM）与推理模型在端到端因子挖掘及多模态研报解析中的开源基准演进
- [ ] 面向实时行情、SEC 财报与券商执行接口的标准化金融 MCP Server 生态与安全沙箱规范
- [ ] 面向个人与中小团队的轻量化多智能体投研工作流（TradingAgents / FinRobot 衍生 Skills 库）
- [ ] 《Advances in Financial Machine Learning》及因果推断金融机器学习的纯开源替代工程库（MIT/Apache）
- [ ] 基于 Rust / JAX / GPU 加速的新一代开源量化教材与高性能回测教学案例（如 NautilusTrader 与 QuantEcon JAX 系列）
- [ ] 金融 AI 合规对齐、反幻觉评测与防回测过拟合自动化审计工具链
- [ ] 面向中英文双语量化学习者的交互式在线实验平台与现代量化面试题库更新
