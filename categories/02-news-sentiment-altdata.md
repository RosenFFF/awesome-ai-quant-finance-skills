# 02. 金融新闻舆情、另类数据与公告实时监控

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-quant-finance-skills/#cat=news-sentiment-altdata) · [📥 待补充留空区](../BACKLOG.md)

> 聚焦金融新闻舆情分析、财报电话会与 SEC/巨潮公告解析、雪球/财联社实时告警工作流、宏观日历/GDELT 另类数据及 Polymarket 预测市场 API 的开源生态全景图谱。

**本专题统计**：收录 **17** 条精选资源 ｜ GitHub 累计 **81,289** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

### 领域定位与演进
金融新闻舆情与另类数据正从“离线词典/单一情感极性”迈向“语义树解析 + 协议化实时接入（MCP）+ 预测市场隐含概率”的新范式。当传统量价因子日益拥挤，公告披露、财报电话会管理层语调、全球突发事件流与预测市场赔率成为事件驱动 Alpha 的核心来源。

### 核心选型对比
- **情绪模型层**：高并发低延迟流式打分首选轻量级 `FinBERT` 与 `FinBERT-Tone`（毫秒级推理，适合全市场新闻扫描）；复杂归因、财报指引提取与多步逻辑推理优先选用 `FinGPT` 搭配 LoRA 领域微调。
- **美股公告与电话会**：`EdgarTools` 覆盖全量 EDGAR 数据与 XBRL 财务报表，`sec-parser` 擅长将混乱 HTML 还原为精准语义树以适配 RAG；电话会文字稿开源获取推荐 `DefeatBeta API` 与 `EarningsCall` 生态，配合 `concall-parser` 拆分管理层陈述与分析师问答。
- **中文公告与实时监控**：全量静态/准实时行情及快讯首选 `AKShare`；巨潮公告关键词定向监控可选 `CNInfoHedgeCrawler`，结合 `RSSHub` 聚合财联社电报与雪球动态，并通过 `cninfo-mcp`、`sec-edgar-mcp` 让 AI Agent 直连一手公告源。
- **宏观与预测市场**：使用 `fredapi`（ALFRED 历史修订版）对齐宏观日历，用 `gdelt-doc-api` 量化全球地缘媒体语调，再以 `Polymarket` CLOB API 与 Agent 框架捕捉事件隐含概率与现货资产的定价偏差。

### 实战落地与避坑要点
变现路径主要集中在事件驱动短线策略、预测市场跨市套利及垂直投研告警 SaaS。工程落地务必严防三大陷阱：其一，严格对齐 **Point-in-Time（发布精确时间戳）**，杜绝使用事后修订数据或财报发布前夕的未来函数；其二，警惕非官方爬虫的 TLS 指纹封禁与接口变动，生产环境需建立双源互备与限流退避机制；其三，做好新闻去重、首发时间校准与信息半衰期衰减建模，避免对滞后转载产生重复交易信号。

## ⚡ 实操落地路线

1. 步骤 1（多源采集与双源互备）：美股通过 EdgarTools + DefeatBeta API + Finnhub 接入公告、电话会与新闻流；A 股以 AKShare + 私有化 RSSHub（财联社/雪球路由）+ CNInfoHedgeCrawler 组成实时监控底座，宏观与预测市场接入 fredapi（ALFRED）及 Polymarket Gamma/CLOB API。
2. 步骤 2（文档结构化与实体对齐）：对 SEC HTML 财报使用 sec-parser 切分 Item 1A/7 语义树，对电话会纪要使用 concall-parser 区分管理层陈述与分析师 Q&A，统一映射股票 Ticker/CIK、精确 UTC 发布时间戳与事件类别，并执行新闻 SimHash 去重与首发时间归并。
3. 步骤 3（两级情绪打分与 MCP 归因）：全市场高频快讯先经 FinBERT / FinBERT-Tone 完成毫秒级情绪极性与语调打分，触发阈值异动或重大公告后再通过 sec-edgar-mcp / cninfo-mcp 喂入 FinGPT 或大模型 Agent 生成结构化事件影响评估与核心数据摘录。
4. 步骤 4（Point-in-Time 因子入库与事件回测）：将情绪得分、管理层信心差值、GDELT 宏观语调与 Polymarket 隐含概率变动按严格点时时间戳写入时序库，叠加信息衰减核函数与交易滑点成本完成事件研究（Event Study）及多因子合成回测。
5. 步骤 5（秒级告警与执行闭环）：将高置信度公告异动与预测市场赔率偏差接入飞书/企业微信/Telegram Webhook 实现人工投研秒级触达，或在严格风控限额下通过 Polymarket py-clob-client / 券商交易接口执行半自动或全自动事件驱动策略。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
    subgraph S1["多源另类数据采集层"]
        A1["SEC EDGAR 与电话会 (EdgarTools / DefeatBeta)"]
        A2["A股公告与舆情 (巨潮 / 雪球 / RSSHub)"]
        A3["宏观日历与预测市场 (FRED / GDELT / Polymarket)"]
    end
    subgraph S2["语义解析与协议接入层"]
        B1["文档树解析 (sec-parser / concall-parser)"]
        B2["MCP 实时工具层 (sec-edgar-mcp / cninfo-mcp)"]
    end
    subgraph S3["情绪打分与多因子融合"]
        C1["轻量情绪打分 (FinBERT / FinBERT-Tone)"]
        C2["大模型深度归因 (FinGPT / Agent Skills)"]
    end
    subgraph S4["量化信号与实时告警"]
        D1["Point-in-Time 因子库与事件回测"]
        D2["秒级告警推送与预测市场执行 (Webhook / CLOB)"]
    end
    A1 --> B1
    A1 --> B2
    A2 --> B2
    A3 --> C1
    B1 --> C1
    B2 --> C2
    C1 --> D1
    C2 --> D2
    D1 --> D2
```

## 📚 精选索引表（共 17 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**FinGPT**](https://github.com/AI4Finance-Foundation/FinGPT) | 金融情感模型与大模型 | `GitHub Repo` | 必看核心 | ⭐ 21.9k<br><sub>2026-12-15</sub> | 开源金融大语言模型标杆生态，覆盖自动化金融新闻与社媒数据清洗、轻量微调情感分析、财经问答与股价方向预测等核心投研任务。<br><sub>💡 以数据为中心（Data-centric）的开源金融大模型全栈框架，配套 FinNLP 多源采集管道与 FinRobot 多智能体架构，支持 LoRA/QLoRA 低成本微调 Llama-3…</sub> | `git clone 后按模块安装依赖，利用 FinGPT-Sentiment 与 FinGPT-Forecaster 脚本运行微调或推理。` |
| 2 | [**FinBERT (ProsusAI)**](https://github.com/ProsusAI/finBERT) | 金融情感模型与大模型 | `GitHub Repo` | 必看核心 | ⭐ 2.34k<br><sub>2026-10-12</sub> | 基于大规模金融语料（TRC2-financial）二次预训练并在 Financial PhraseBank 上微调的情感分类模型与开源代码库，是新闻舆情因子构建的工业级基线。<br><sub>💡 金融领域最经典的预训练 BERT 情绪分析开源实现，提供现成的句子级正/负/中性三分类推理管线与基准复现脚本。</sub> | `pip install transformers torch；通过 HuggingFace 加载 ProsusAI/finbert 执行批…` |
| 3 | [**Polymarket Python CLOB Client**](https://github.com/Polymarket/py-clob-client) | 预测市场数据与量化代理 | `GitHub Repo` | 必看核心 | ⭐ 1.23k<br><sub>2026-05-25</sub> | 全球最大链上预测市场 Polymarket 的官方 Python 交易与盘口接口库，是将宏观政策、选举与财报事件实时隐含概率纳入量化交易体系的核心基础设施。<br><sub>💡 Polymarket 官方中心化限价订单簿（CLOB）Python 客户端（亦已演进至统一版 py-sdk），完整支持 EIP-712 钱包签名、L2 HMAC 鉴权、盘口隐含概率抓取与自…</sub> | `pip install py-clob-client；结合 Gamma API 获取事件 Token ID，再通过 ClobClient…` |
| 4 | [**FinBERT: Financial Sentiment Analysis with Pre-trained Language Models**](https://arxiv.org/abs/1908.10063) | 金融情感模型与大模型 | `Paper/Benchmark` | 必看核心 | —<br><sub>2019 / 里程碑论文</sub> | 提出 FinBERT 的开创性学术论文（arXiv:1908.10063），深入剖析金融文本专业术语与隐含语境对语言模型迁移学习的影响及微调策略。<br><sub>💡 首次系统证明领域自适应预训练在金融情感分类中显著超越通用模型，确立了 Financial PhraseBank 等主流基准的评测范式。</sub> | `在线阅读论文全文与实验设定，作为构建或评估金融情感微调模型的理论参照。` |
| 5 | [**RSSHub**](https://github.com/DIYgod/RSSHub) | 中文公告与舆情实时告警 | `Workflow` | 强烈推荐 | ⭐ 47.9k<br><sub>2026-12-29</sub> | 全球领先的开源万物转 RSS 聚合引擎，是搭建低成本、可扩展、多平台（财联社/雪球/巨潮/监管机构）实时财经快讯与舆情告警管线的底层利器。<br><sub>💡 内置海量开箱即用的金融信息路由，包括财联社电报（/cls/telegraph）、雪球今日话题与用户动态（/xueqiu/...）及巨潮公告订阅，极易与 n8n/飞书串联成秒级告警流。</sub> | `通过 Docker Compose 私有化部署 RSSHub 实例，订阅目标财经路由并配合 Webhook/消息机器人触发关键词过滤与 A…` |
| 6 | [**Finnhub Python Client**](https://github.com/Finnhub-Stock-API/finnhub-python) | 宏观日历与另类数据底座 | `Tool` | 强烈推荐 | ⭐ 1.11k<br><sub>2026-11-05</sub> | 机构级财经与另类数据服务 Finnhub 的官方 Python 客户端，为个人与中小量化团队提供开箱即用的美股新闻情绪、事件日历与另类指标 API 入口。<br><sub>💡 官方 Python SDK 覆盖美股实时公司新闻、内置新闻情感得分、财报发布日历、宏观经济日历、SEC 公告及国会议员交易等稀缺另类数据端点。</sub> | `pip install finnhub-python；使用免费或付费 API Key 初始化 Client，调用 company_news…` |
| 7 | [**sec-parser**](https://github.com/domesly/sec-parser) | SEC 公告解析与监控 | `GitHub Repo` | 强烈推荐 | ⭐ 301<br><sub>2026-11-16</sub> | 面向大模型与深度文本挖掘的 SEC 公告语义解析引擎，解决传统正则切片在复杂 HTML 财报排版中极易失效的工程痛点。<br><sub>💡 专注将结构混乱的 SEC EDGAR 原始 HTML 公告转化为高度保真的语义元素树，精准分离 Item 1A 风险因素、Item 7 管理层讨论与复杂财务表格。</sub> | `pip install sec-parser；将原始 10-Q/10-K HTML 文本传入 Edgar10QParser() 构建语义树…` |
| 8 | [**gdelt-doc-api (gdeltdoc)**](https://github.com/alex9smith/gdelt-doc-api) | 宏观日历与另类数据底座 | `GitHub Repo` | 强烈推荐 | ⭐ 236<br><sub>2026-12-28</sub> | 全球事件、语言与语调数据库（GDELT 2.0 Doc API）的轻量级 Python 客户端，广泛用于外汇、国债期货与大宗商品的地缘政治风险及宏观情绪 Alpha 挖掘。<br><sub>💡 无需下载海量原始表即可直接查询 GDELT 2.0 全球实时新闻文档、国家/主题声量时间序列与媒体情感语调（Tone），原生返回 pandas DataFrame 便于宏观因子工程。</sub> | `pip install gdeltdoc；通过 Filters 设定关键词、国家与时间窗口，调用 timeline_search('tim…` |
| 9 | [**CNInfoHedgeCrawler**](https://github.com/Interstellar1217/CNInfoHedgeCrawler) | 中文公告与舆情实时告警 | `Workflow` | 强烈推荐 | ⭐ 16<br><sub>2026-12-27</sub> | 开箱即用的 A 股巨潮资讯公告定向爬取、PDF 结构化字段提取与实时告警工作流，极适合搭建垂直事件驱动监控与 AI 公告初筛管道。<br><sub>💡 针对巨潮资讯网打造的全自动公告监控工作流，使用 curl_cffi 模拟 TLS 指纹绕过反爬，自动下载 PDF 抽取关键字段，并实时推送企业微信卡片或接入 Dify 工作流。</sub> | `配置监控关键词（如业绩预告、套期保值、回购、定增）与企业微信/Dify Webhook，通过定时调度或后台守护运行。` |
| 10 | [**EarningsCall Analysis Toolkit**](https://github.com/EarningsCall/earnings-call-analysis) | 财报电话会抽取与分析 | `Tool` | 强烈推荐 | ⭐ 6<br><sub>2026-03-04</sub> | 围绕 EarningsCall 结构化电话会数据库打造的开源分析工具集与代码示例，帮助量化团队快速构建电话会文字稿拉取、管理层语气对比与关键事件提取流水线。<br><sub>💡 EarningsCall 官方生态开源分析脚本集（配套 earningscall Python SDK），完整示范如何按代码拉取上市公司电话会转录文本、执行情绪分析与自动摘要。</sub> | `pip install earningscall 并克隆示例仓库运行 Jupyter Notebook 与情绪评分脚本（免费版支持主流样例…` |
| 11 | [**FinBERT-Tone**](https://huggingface.co/yiyanghkust/finbert-tone) | 金融情感模型与大模型 | `Model` | 强烈推荐 | —<br><sub>持续广泛使用</sub> | 香港科技大学开源的金融语调分析预训练模型，专注识别分析师研报、财报披露及财经新闻中的细微正面、负面与中性情绪倾向。<br><sub>💡 基于 49 亿 Token 财报、电话会与研报语料预训练，并在万条人工标注分析师研报句子上微调，对机构研报与财报语调辨识度极高。</sub> | `使用 transformers pipeline('sentiment-analysis', model='yiyanghkust/fin…` |
| 12 | [**Polymarket Agents**](https://github.com/Polymarket/agents) | 预测市场数据与量化代理 | `Template` | 前沿追踪 | ⭐ 3.82k<br><sub>2024-11-05</sub> | Polymarket 官方发布的开源 AI 交易智能体模板，完整示范如何将实时财经新闻、外部检索数据与大模型概率推理转化为预测市场的自动化定价套利系统。<br><sub>💡 官方开源 AI 自主预测与交易智能体框架，内置 Gamma API 事件发现、ChromaDB 新闻检索增强（RAG）、大模型概率重估与 CLOB 自动下单完整闭环。</sub> | `克隆仓库并配置 OpenAI/LLM Key、新闻检索源与 Polygon 钱包凭证，运行 agents 流水线测试自动化事件估值与交易策…` |
| 13 | [**sec-edgar-mcp**](https://github.com/stefanoamorelli/sec-edgar-mcp) | SEC 公告解析与监控 | `MCP Server` | 前沿追踪 | ⭐ 399<br><sub>2026-11-01</sub> | 将 SEC EDGAR 官方公告与内部人交易数据直接暴露为标准化 Model Context Protocol 工具的开源服务端，助力 AI 投研助手零代码核查一手披露文件。<br><sub>💡 基于 sec-edgar-toolkit 封装的专用金融 MCP 服务端，提供精确数字级 XBRL 财报、10-K/8-K 章节抽取与 Form 3/4/5 内部人交易查询，支持 stdi…</sub> | `通过 uvx 或 Docker 启动服务端并配置 SEC_EDGAR_USER_AGENT，即可接入 Claude Desktop、Cur…` |
| 14 | [**Polymarket Agent Skills**](https://github.com/Polymarket/agent-skills) | 预测市场数据与量化代理 | `Agent Skill` | 前沿追踪 | ⭐ 213<br><sub>2026-02-19</sub> | 面向自主智能体时代的 Polymarket 官方 Agent Skill 知识与操作规范库，使大模型助手能够稳定、准确地构建预测市场实时监控与程序化交易工作流。<br><sub>💡 Polymarket 官方为 Coding 与 Trading AI Agents 打造的标准化 Skill 套件，涵盖身份认证、市场元数据读取、实时流订阅、仓位管理与跨链桥接规范。</sub> | `将仓库中的 Skill 规范接入支持 Agent Skills 的智能体开发环境，即可显著降低 AI 编写预测市场数据脚本与下单逻辑时的接…` |
| 15 | [**cninfo-mcp**](https://github.com/youhaozhao/cninfo-mcp) | 中文公告与舆情实时告警 | `MCP Server` | 前沿追踪 | ⭐ 32<br><sub>2026-11-16</sub> | 专为 A 股公告研究打造的巨潮资讯网 MCP Server，打通中文上市公司法定披露文件与前沿大模型 Agent 实时调用的最后一公里。<br><sub>💡 将中国证监会指定信息披露平台巨潮资讯网封装为标准 MCP 协议工具，让大模型与投研 Agent 直接按股票代码与公告类型查公告、读定期财报。</sub> | `按仓库文档安装依赖并在 Claude/Cursor/MCP 客户端中注册服务，即可通过自然语言触发巨潮公告检索与摘要。` |
| 16 | [**pysnowball**](https://github.com/uname-yang/pysnowball) | 中文公告与舆情实时告警 | `GitHub Repo` | 进阶扩展 | ⭐ 1.86k<br><sub>2025-10-26</sub> | 对接国内核心投资社区雪球网的 Python 接口封装库，常被量化团队用于采集国内投资者情绪热度、雪球组合资金流与社区讨论度因子。<br><sub>💡 经典雪球（Xueqiu）非官方 Python API 客户端，支持获取实时个股行情、雪球大 V 组合调仓变动、财务指标与市场关注度等中国特色社媒另类数据。</sub> | `pip install pysnowball；配置有效的雪球 Cookie Token（xq_a_token）后调用相关接口拉取组合持仓与…` |
| 17 | [**concall-parser**](https://github.com/JS12540/concall-parser) | 财报电话会抽取与分析 | `GitHub Repo` | 进阶扩展 | ⭐ 6<br><sub>2025-12-07</sub> | 面向投资者关系电话会（Conference Call）纪要的开源 LLM 结构化解析工具，将非结构化长篇问答高效提炼为可入库的业绩与风险字段。<br><sub>💡 支持直接输入本地 PDF 或在线 URL，借助高速 LLM 推理引擎自动拆解财报电话会管理层发言、分析师 Q&A 互动与核心业务指引数据。</sub> | `克隆仓库配置 LLM API Key（如 Groq），通过 Python 调用解析器将原始电话会纪要转换为结构化 JSON 洞察。` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] 多模态财报电话会信号提取：融合语音停顿、语速波动、声学情绪与文本 Q&A 回避度检测，构建管理层信心量化因子。
- [ ] 预测市场跨平台微观结构与对冲：追踪 Polymarket 与 Kalshi 等合规预测市场之间的跨市套利、事件流动性深度及宏观利率/选举隐含概率外溢效应。
- [ ] 金融 MCP 协议低延迟流式化：关注支持 WebSocket/SSE 推送、具备严格时间戳校验与权限审计的机构级金融数据 MCP Server 标准演进。
- [ ] 端侧小参数金融情绪蒸馏模型：追踪基于 1B-8B 参数蒸馏与 QLoRA 微调的中文/双语金融专有模型，在保证推理精度下压低全市场新闻实时打分算力成本。
- [ ] A 股与港股公告 iXBRL/多栏表格高精度解析：聚焦复杂年报附注、业绩预告、减持/增持与定增公告的端到端视觉文档解析（VLM + Layout Parser）开源工具。
- [ ] 虚假新闻与 AI 幻觉风控防线：建立跨信源交叉核验、官方披露源优先加权与突发社媒谣言识别机制，防止事件驱动交易 Agent 被恶意舆情操纵。

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
