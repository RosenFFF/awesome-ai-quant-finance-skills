# 03. AI 财报拆解、基本面投研与 DCF 估值 Skills

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-quant-finance-skills/#cat=financial-analysis-skills) · [📥 待补充留空区](../BACKLOG.md)

> 聚焦 AI 财报拆解、SEC/XBRL 标准化解析、三表联动与动态 DCF/LBO 估值 Skills、多智能体基本面投研框架、金融 MCP 数据协议层及组合绩效归因工具，涵盖头部开源标杆与 2025–2026 前沿基准。

**本专题统计**：收录 **18** 条精选资源 ｜ GitHub 累计 **355,339** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

### 技术范式演进：从“财报摘要”迈向“可验证建模”
2025 至 2026 年，AI 基本面投研已跨越早期“直接把 PDF 财报丢给大模型做总结”的演示阶段，全面演进为**金融 MCP 数据协议层 + 确定性计算引擎 + 机构级 Modeling Skills + 多智能体交叉质询**四层解耦架构。大模型不再充当易出错的计算器，而是作为总控分析师，通过标准化工具拉取官方 XBRL 财报并调用脚本完成动态三表联动与 DCF 估值。

### 核心生态选型对比
- **财报与数据底座**：美股深度披露首选原生内置 MCP 的 `EdgarTools`（零费率直连 SEC XBRL）与开箱即用的 `Financial Datasets MCP`；跨资产与宏观联查推荐 `OpenBB Platform` 与交互式 `OpenBB Copilot`；个人快速验证免 Key 实时流可关注 `WorldFin`。
- **确定性计算与组合归因**：财务指标与估值比率计算首推内置 1,400+ 透明公式且支持 MCP 的 `FinanceToolkit`；基本面选股策略的收益风险诊断与 Tear Sheet 生成推荐轻量级 `QuantStats` 或现代化维护分支 `PyFolio Reloaded`。
- **三表联动与 DCF 建模 Skills**：追求华尔街机构工作流标准可直接部署官方 `Anthropic Financial Services Plugins` 与 `Claude Cookbooks` 金融建模模板；偏重本地无头 `openpyxl` 动态公式 Excel 与中港美三地个股深研，推荐组合使用 `claude-office-skills` 与 `equity-research-skill`。
- **自主投研与多智能体编排**：复杂单股多步迭代核查首选 `Dexter`；构建投资大师流派协同与多空辩论机制可参考 `AI Hedge Fund`、`TradingAgents`、`FinRobot` 与本地隐私优先的 `ValueCell`。

### 实战落地、变现与核心避坑
独立开发者与中小买方可将“财报季自动拆解 + 10 页签动态 DCF Excel + 关键风险纪要”封装为垂直订阅服务或定制 Copilot 交付，实现高杠杆提效。工程落地须严守四大红线：**第一，算术强制外包**，所有折现、WACC 测算与资产负债表配平必须交由 Python 或 Excel 公式执行，严禁 LLM 心算；**第二，警惕重述与口径漂移**，跨期比对 10-K/10-Q 时必须识别历史重述（Restatement）及 Non-GAAP 调节项；**第三，论据强溯源**，对标 `FAB` 与 `Deep FinResearch Bench` 强制绑定原始申报页码与 XBRL 标签；**第四，合规边界清晰**，所有 AI 估值模型与信号均应作为研究辅助，严禁未经专业人工复核直连实盘交易。

## ⚡ 实操落地路线

1. 搭建低幻觉数据底座：在 Claude Code 或 Cursor 中配置 EdgarTools MCP（免费直连 SEC EDGAR XBRL）与 Financial Datasets MCP，并结合 OpenBB 补齐宏观与行业可比公司行情数据。
2. 挂载确定性财务计算引擎：通过 uvx 启用 FinanceToolkit MCP 服务端，将 DuPont 拆解、自由现金流（FCF）、ROIC 与各类偿债/估值比率计算全面外包给透明 Python 公式，杜绝 LLM 心算误差。
3. 加载三表联动与 DCF 建模 Skill：安装 anthropics/financial-services、fivetaku/claude-office-skills 或 rollingSirius/equity-research-skill，强制 Agent 通过无头 openpyxl 生成全公式驱动（非硬编码）的动态三表 Excel 及 WACC/永续增长率敏感性矩阵。
4. 引入多视角交叉质询与深度研报编排：运行 virattt/dexter 针对关键财务异常进行多步自校验检索，并参考 AI Hedge Fund 或 TradingAgents 引入多空辩论角色压力测试核心营收与利润率假设。
5. 完成组合归因与基准级幻觉审计：对基本面因子筛选组合使用 QuantStats 或 PyFolio Reloaded 输出夏普、回撤与归因 Tear Sheet，并参照 Finance Agent Benchmark 与 Deep FinResearch Bench 维度抽检历史重述口径与原始财报引用锚点。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
    A["原始财报与市场数据 (SEC 10-K/XBRL/行情)"] --> B["MCP 数据连接层 (Financial Datasets / EdgarTools / OpenBB)"]
    B --> C["确定性财务计算引擎 (FinanceToolkit / Python)"]
    B --> D["多智能体投研编排 (Dexter / FinRobot / AI Hedge Fund)"]
    C --> E["三表与 DCF 建模 Skills (Anthropic FinServices / Office Skills)"]
    D --> E
    E --> F["结构化交付与绩效归因 (动态 Excel / 研报 / QuantStats)"]
    F --> G["基准确认与幻觉审计 (FAB / Deep FinResearch Bench)"]
```

## 📚 精选索引表（共 18 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**AI Hedge Fund**](https://github.com/virattt/ai-hedge-fund) | 自主基本面投研与多智能体框架 | `GitHub Repo` | 必看核心 | ⭐ 65.3k<br><sub>2026-12-08</sub> | 面向股票研究与模拟对冲基金运作的多智能体开源框架，通过并行编排多位传奇投资人风格代理与基本面、估值、情绪、风险管理代理协同生成投资信号。<br><sub>💡 以多角色投资大师（价值投资、成长、估值、基本面、技术与风控）协同决策为蓝本，内置回测与模拟组合引擎，是学习金融多智能体架构的标杆仓库。</sub> | `git clone https://github.com/virattt/ai-hedge-fund.git && poetry inst…` |
| 2 | [**Anthropic Financial Services Plugins**](https://github.com/anthropics/financial-services) | 三表联动、DCF 估值与投行建模 Skills | `Agent Skill` | 必看核心 | ⭐ 42.3k<br><sub>2026-11-30</sub> | Anthropic 官方开源的机构级金融服务工作流自动化仓库与插件市场，覆盖投行、股票研究、PE 与资管场景，可直接部署至 Claude Code、Claude Cowork 或 Managed Agents API。<br><sub>💡 官方金融服务参考插件市场，内置核心财务分析技能（DCF、可比公司 /comps、LBO、三表建模、财报审阅与 Excel/PPT 审计）及 LSEG/S&P Global 等 MCP 连接…</sub> | `claude plugin marketplace add anthropics/financial-services && claude…` |
| 3 | [**Dexter**](https://github.com/virattt/dexter) | 自主基本面投研与多智能体框架 | `GitHub Repo` | 必看核心 | ⭐ 28.1k<br><sub>2026-09-23</sub> | 基于 TypeScript 与 Bun 构建的自主深度财务研究 Agent，能够将复杂投研提问拆分为可执行研究计划，自动抓取实时财报与行情并经自我校验后输出结构化结论。<br><sub>💡 不同于静态角色扮演，具备动态任务拆解、工具自调用、数据自核验与反思迭代闭环，专攻复杂多步深度财务研究问题。</sub> | `git clone https://github.com/virattt/dexter.git && cd dexter && bun i…` |
| 4 | [**FinRobot**](https://github.com/AI4Finance-Foundation/FinRobot) | 自主基本面投研与多智能体框架 | `Platform` | 必看核心 | ⭐ 8.66k<br><sub>2026-12-24</sub> | AI4Finance 基金会打造的开源金融智能体平台与投研工作站，融合基础大模型、定量金融工具与金融思维链（Financial CoT）以实现可信财报分析与股权研报自动化生成。<br><sub>💡 已演进为多代架构体系：V2 原生桌面投研工作站（PydanticAI + FastAPI + React/Tauri）、V1 个股 HTML/PDF 研报生成 Web 应用与 V0 Aut…</sub> | `git clone https://github.com/AI4Finance-Foundation/FinRobot.git，按需进入…` |
| 5 | [**FinanceToolkit**](https://github.com/JerBouma/FinanceToolkit) | 财务比率引擎与组合绩效归因工具 | `Tool` | 必看核心 | ⭐ 5.72k<br><sub>2026-12-28</sub> | 将确定性财务公式计算与大模型 MCP 协议无缝结合的标杆开源库，彻底解决 LLM 直接计算 DuPont 拆解、WACC、盈利与偿债比率时易产生算术幻觉的痛点。<br><sub>💡 完全透明的开源 Python 财务分析引擎，内置超过 1,400 项财务比率、估值模型、风险绩效、期权与宏观指标计算，并原生支持 MCP Server 向导一键接入 Claude/Chat…</sub> | `pip install financetoolkit；或运行 uvx --from "financetoolkit[mcp]" finan…` |
| 6 | [**OpenBB Copilot**](https://github.com/OpenBB-finance/openbb-copilot) | 财报数据、SEC XBRL 解析与金融 MCP 协议层 | `Platform` | 必看核心 | ⭐ 2<br><sub>2026-10-01</sub> | OpenBB 推出的金融工作空间专属 AI 副驾驶，允许分析师以自然语言操控终端仪表盘、联查基本面与行情组件并执行交互式深度投研。<br><sub>💡 原生集成于 OpenBB Workspace 的金融 AI Copilot 智能体（配套开源 agent-rita 与 agents-for-openbb 自定义代理集合），支持跨图表、多…</sub> | `通过 OpenBB Workspace Web/桌面端直接启用内置 Copilot，或克隆 openbb-copilot / agents…` |
| 7 | [**Finance Agent Benchmark (FAB)**](https://arxiv.org/abs/2508.00828) | 金融投研 Agent 评测基准与前沿论文 | `Paper/Benchmark` | 必看核心 | —<br><sub>2025.08 发布</sub> | arXiv:2508.00828 权威金融 Agent 评测基准，聚焦检索最新 EDGAR 披露文件与多步定量建模能力，是衡量 AI 基本面分析师实战能力的行业风向标。<br><sub>💡 由金融专业人士编写的真实世界金融研究任务基准，覆盖最新 SEC 财报检索、跨期 10-K 披露变化追踪以及 DCF/NPV、LBO、M&A 等 Python 财务建模评测，揭示当前大模型在…</sub> | `阅读论文并结合 Vals AI 评测榜单与任务分类体系，为自研金融 Agent 构建回归测试集` |
| 8 | [**TradingAgents**](https://github.com/TauricResearch/TradingAgents) | 自主基本面投研与多智能体框架 | `GitHub Repo` | 强烈推荐 | ⭐ 127.7k<br><sub>2026-12-23</sub> | 仿真实机构投研与交易团队组织架构的多智能体 LLM 框架，通过跨角色信息汇集、正反方逻辑辩论与风险审查产出透明的自然语言研判。<br><sub>💡 引入“多空研究员结构化辩论（Bull/Bear Debate）”与独立风控委员会机制，基于 LangGraph 编排基本面、舆情、新闻与技术分析师，显著提升投研决策可解释性。</sub> | `git clone https://github.com/TauricResearch/TradingAgents.git && pip…` |
| 9 | [**Anthropic Claude Cookbooks (Financial Modeling Skills)**](https://github.com/anthropics/claude-cookbooks) | 三表联动、DCF 估值与投行建模 Skills | `Guide` | 强烈推荐 | ⭐ 57.0k<br><sub>2026-12-22</sub> | Anthropic 官方实践手册与代码范例集中的金融建模专题，提供标准化财务建模 Skill 编写范式与可复现估值分析模板。<br><sub>💡 包含官方 creating-financial-models 技能示例（SKILL.md），系统示范如何驱动大模型执行 DCF 估值、WACC 测算、敏感性测试、多情景规划及蒙特卡洛模拟。</sub> | `克隆仓库后查阅 skills/creating-financial-models 目录中的 SKILL.md 与配套脚本示例` |
| 10 | [**QuantStats**](https://github.com/ranaroussi/quantstats) | 财务比率引擎与组合绩效归因工具 | `Tool` | 强烈推荐 | ⭐ 8.17k<br><sub>2026-11-02</sub> | 量化与基本面多因子选股策略常用的组合绩效评估与可视化报告工具，适合在 AI 投研工作流末端自动生成标准化回测与风险收益诊断单。<br><sub>💡 轻量高效的投资组合画像与归因分析库，一行代码计算夏普、索提诺、卡尔玛比率及最大回撤，并生成可直接交付的交互式 HTML Tear Sheet 报告（新版依赖亦可选社区维护分支 quants…</sub> | `pip install quantstats --upgrade --no-cache-dir，通过 qs.reports.html(re…` |
| 11 | [**Equity Research Skill**](https://github.com/rollingSirius/equity-research-skill) | 三表联动、DCF 估值与投行建模 Skills | `Agent Skill` | 强烈推荐 | ⭐ 507<br><sub>2026-08-21</sub> | 面向 Agent 原生环境的跨市场个股深度基本面研究与定量估值 Skill，将卖方深度报告写作规范与确定性估值脚本封装为可复用技能。<br><sub>💡 提供九章节机构级个股深度拆解与财报质量审计流程，内置脚本化 DCF、EPV（盈利能力价值）与 EVA（经济增加值）估值模型，原生支持美股、港股与 A 股及中英双语。</sub> | `git clone https://github.com/rollingSirius/equity-research-skill.git…` |
| 12 | [**Claude Office Skills (3-Statement & DCF)**](https://github.com/fivetaku/claude-office-skills) | 三表联动、DCF 估值与投行建模 Skills | `Agent Skill` | 强烈推荐 | ⭐ 76<br><sub>2026-04-08</sub> | 面向本地办公文件的模块化金融建模技能库，使 AI 编程代理能够在无桌面 Office 依赖下直接构建、校验与更新专业级三表联动 Excel 模型和投研演示文稿。<br><sub>💡 将专业 Excel/PPT 金融建模规范重构为开放纯文本 SKILL.md（含 3-statement-model、DCF、LBO、Comps），强制使用无头 openpyxl 写入动态公…</sub> | `git clone https://github.com/fivetaku/claude-office-skills.git 并在 Cla…` |
| 13 | [**ValueCell**](https://github.com/ValueCell-ai/valuecell) | 自主基本面投研与多智能体框架 | `Platform` | 前沿追踪 | ⭐ 11.1k<br><sub>2026-03-09</sub> | 社区驱动的开源金融多智能体应用平台，支持编排专业化 AI 投研团队协同完成深度基本面分析、组合监控、舆情追踪与本地化投研知识沉淀。<br><sub>💡 强调本地数据隐私安全（SQLite 与本地文件持久化），采用模块化市场数据与模型适配器，集成选股、持仓跟踪、财报分析与策略回测工作台。</sub> | `git clone https://github.com/ValueCell-ai/valuecell.git，按仓库说明启动 Pytho…` |
| 14 | [**WorldFin Terminal & XBRL-to-DCF MCP**](https://github.com/todda98/worldfin) | 财报数据、SEC XBRL 解析与金融 MCP 协议层 | `MCP Server` | 前沿追踪 | ⭐ 23<br><sub>2026-12-28</sub> | 集成零门槛实时行情源、XBRL 自动化 DCF 建模导出与全功能 MCP 协议接口的开源 AI 投研终端，大幅降低个人开发者搭建端到端估值环境的成本。<br><sub>💡 开源机构风格 AI 市场终端，内置 7 路免 API Key 实时数据流、SEC EDGAR XBRL 一键自动导出 .xlsx DCF 估值模型以及含 24 个金融工具的 MCP Ser…</sub> | `git clone https://github.com/todda98/worldfin.git，按仓库指南启动终端或将内置 24 工具…` |
| 15 | [**Equity Research Agent (10-Tab Excel & DCF Pipeline)**](https://github.com/siddheshumrigar-tech/equity-research-agent) | 三表联动、DCF 估值与投行建模 Skills | `Workflow` | 前沿追踪 | ⭐ 2<br><sub>2026-12-28</sub> | 端到端自主一级券商水准股权研究与 DCF 财务建模流水线，展示如何通过规范化提示词与代码生成交付完整多页签动态 Excel 估值簿与机构风格深度覆盖研报。<br><sub>💡 基于结构化 AGENT.md 驱动，直接将原始披露数据编译为含管理层仪表盘、分部营收拆解、债务/租赁明细与三表预测公式的 10 页签动态 Excel 模型及 16 页券商风格 PDF 首次…</sub> | `git clone https://github.com/siddheshumrigar-tech/equity-research-age…` |
| 16 | [**Deep FinResearch Bench**](https://arxiv.org/abs/2604.21006) | 金融投研 Agent 评测基准与前沿论文 | `Paper/Benchmark` | 前沿追踪 | —<br><sub>2026.04 发布</sub> | arXiv:2604.21006 机构级金融深度研究评测基准，重点检验深度研究 Agent 在复杂公司基本面分析、估值假设合理性及原始财报引用准确性上的专业水准。<br><sub>💡 摩根大通 AI 研究团队推出的深度投研（Deep Research）Agent 评测基准，从定性严谨性、定量预测/估值准确度与论据可验证性三大核心维度直接对标人类专业分析师报告。</sub> | `借鉴其三维度自动化评分 Rubric 与溯源核查方法，对企业内部 AI 研报系统进行上线前验收` |
| 17 | [**FinRpt: Dataset, Evaluation System and Multi-agent Framework for Equity Research Report Generation**](https://arxiv.org/abs/2511.07322) | 金融投研 Agent 评测基准与前沿论文 | `Paper/Benchmark` | 前沿追踪 | —<br><sub>2025.11 发布 / AAAI 2…</sub> | arXiv:2511.07322 学术前沿论文（AAAI 2026 录用方向），专门攻克端到端股票深度研报的数据融合、多智能体撰写架构与自动化质量评测难题。<br><sub>💡 系统定义自动化股票研究报告（ERR）生成任务，提出整合 7 类金融数据源的数据构建流水线、11 项细粒度评估指标及多智能体研报生成框架 FinRpt-Gen。</sub> | `参考论文数据编排与 11 维评估 Rubric 设计自动化研报生成与质量质检流水线` |
| 18 | [**PyFolio Reloaded**](https://github.com/stefan-jansen/pyfolio-reloaded) | 财务比率引擎与组合绩效归因工具 | `Tool` | 进阶扩展 | ⭐ 650<br><sub>2026-12-28</sub> | 机构级开源投资组合绩效与风险归因库，弥补原版 pyfolio 停更后的生态缺口，常与基本面因子回测框架及 AI 投研组合构建环节配合使用。<br><sub>💡 经典 Quantopian pyfolio 库的现代化社区维护延续版，修复原版已停止维护导致的依赖冲突，兼容新版 Python 与 Pandas，支持贝叶斯风险分析、因子暴露与回撤期拆解。</sub> | `pip install pyfolio-reloaded，通过 pf.create_full_tear_sheet(returns) 执行…` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] 财报 PDF 跨页复杂附注、Non-GAAP 调节表与分部明细的多模态视觉-XBRL 联合对齐解析
- [ ] 覆盖美股 US GAAP、港股 IFRS 与 A 股 CAS 跨会计准则自动口径转换与可比公司估值对齐 Skills
- [ ] 具备自动资产负债表配平检查（Balance Sheet Check = 0）与循环引用迭代求解的动态 Excel 建模代理标准
- [ ] 面向买方与卖方合规审计的“单元格级数字血缘（Lineage）”与原始申报文件精确锚点溯源协议
- [ ] 结合业绩电话会实时音频转录与管理层问答语调偏移检测的事件驱动型财报瞬时拆解 Agent
- [ ] 严格杜绝前视偏差（Look-ahead Bias）与幸存者偏差的 AI 基本面研报跨周期实盘盲测基准

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
