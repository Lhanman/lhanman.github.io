# Lhanman 的知识库

和 Claude Code 一起写下的方案、手册和调研，以及从个人知识库同步来的笔记，自动发布在 https://lhanman.github.io/ 。

## 目录结构

- `文档/<项目>/<标题>.html`：每篇文档，按项目分目录，文件名就是标题；不属于任何项目的放在 `文档/其他/`。
- `知识库/<目录>/<笔记>.html`：从知识库同步来的笔记，目录结构和知识库一致。
- `index.html`：网站首页，可以搜索、按标签和类别筛选。
- `知识图谱.html`：知识图谱页，线上在 `graph/`。
- `catalog.json`、`kb.json`：文档和笔记的清单数据。
- `.github/`：部署流程。上线时按清单把页面复制到英文网址 `p/<slug>/`、`kb/<slug>/`，线上不出现中文路径。

这些文件全部由 `dispatch-pages` 自动生成，不要手动修改；笔记的正文请在知识库里改，下一次同步会覆盖这里的副本。

## 文档清单（40 篇）

### ashare-quant

- [技术指标手册](%E6%96%87%E6%A1%A3/ashare-quant/%E6%8A%80%E6%9C%AF%E6%8C%87%E6%A0%87%E6%89%8B%E5%86%8C.html) · [线上](https://lhanman.github.io/p/ashare-ta-handbook/) · 2026-12-12 — 看技术指标先记三件事：多半在说同一件事、都慢半拍、强势里会钝化
- [财报分析手册](%E6%96%87%E6%A1%A3/ashare-quant/%E8%B4%A2%E6%8A%A5%E5%88%86%E6%9E%90%E6%89%8B%E5%86%8C.html) · [线上](https://lhanman.github.io/p/ashare-financial-statements/) · 2026-12-12 — 看财报按五步走：先看赚钱是不是真的、稳不稳，最后才问贵不贵
- [A股技术指标调研](%E6%96%87%E6%A1%A3/ashare-quant/A%E8%82%A1%E6%8A%80%E6%9C%AF%E6%8C%87%E6%A0%87%E8%B0%83%E7%A0%94.html) · [线上](https://lhanman.github.io/p/ashare-ta-indicators/) · 2026-12-11 — A 股常用技术指标有哪些、怎么用、在 A 股到底有没有用，以及报告页据此补了什么
- [报告技术分析方案](%E6%96%87%E6%A1%A3/ashare-quant/%E6%8A%A5%E5%91%8A%E6%8A%80%E6%9C%AF%E5%88%86%E6%9E%90%E6%96%B9%E6%A1%88.html) · [线上](https://lhanman.github.io/p/ashare-report-ta-plan/) · 2026-12-11 — 盘前、14:30、收盘三份报告各讲什么，技术指标按什么口径算
- [外围研究事前规矩](%E6%96%87%E6%A1%A3/ashare-quant/%E5%A4%96%E5%9B%B4%E7%A0%94%E7%A9%B6%E4%BA%8B%E5%89%8D%E8%A7%84%E7%9F%A9.html) · [线上](https://lhanman.github.io/p/ashare-quant-x1-prereg/) · 2026-12-11 — 外围进策略研究开始前定死的规矩，只有一处读数方式待选
- [X1 外围进策略 · 审阅页](%E6%96%87%E6%A1%A3/ashare-quant/X1%20%E5%A4%96%E5%9B%B4%E8%BF%9B%E7%AD%96%E7%95%A5%20%C2%B7%20%E5%AE%A1%E9%98%85%E9%A1%B5.html) · [线上](https://lhanman.github.io/p/ashare-quant-x1-review/) · 2026-12-10 — X1 外围数据进策略规格审阅页
- [ashare-quant 进展汇报](%E6%96%87%E6%A1%A3/ashare-quant/ashare-quant%20%E8%BF%9B%E5%B1%95%E6%B1%87%E6%8A%A5.html) · [线上](https://lhanman.github.io/p/ashare-quant-progress-1210/) · 2026-12-10 — ashare-quant 截至 2026-12-10 的进展汇报：变更进度、这两天做完的事、模拟盘数字（账户写明策略）、待办
- [选股第四步审阅](%E6%96%87%E6%A1%A3/ashare-quant/%E9%80%89%E8%82%A1%E7%AC%AC%E5%9B%9B%E6%AD%A5%E5%AE%A1%E9%98%85.html) · [线上](https://lhanman.github.io/p/ashare-quant-m4b4-review/) · 2026-12-10 — 选股第四步：7 个观察账户的规格审阅页
- [ETF 倾斜审阅](%E6%96%87%E6%A1%A3/ashare-quant/ETF%20%E5%80%BE%E6%96%9C%E5%AE%A1%E9%98%85.html) · [线上](https://lhanman.github.io/p/ashare-quant-e2-review/) · 2026-12-10 — E2 ETF 按类倾斜的规格审阅页
- [iPhone App 第一期审阅](%E6%96%87%E6%A1%A3/ashare-quant/iPhone%20App%20%E7%AC%AC%E4%B8%80%E6%9C%9F%E5%AE%A1%E9%98%85.html) · [线上](https://lhanman.github.io/p/ashare-quant-app1-review/) · 2026-12-10 — iPhone App 第一期（只看）规格审阅页
- [AI2 候选清单审阅](%E6%96%87%E6%A1%A3/ashare-quant/AI2%20%E5%80%99%E9%80%89%E6%B8%85%E5%8D%95%E5%AE%A1%E9%98%85.html) · [线上](https://lhanman.github.io/p/ashare-quant-ai2-review/) · 2026-12-10 — AI2 每天 14:20 候选清单的规格审阅页，含 9 条待拍板
- [ashare-quant 路线图](%E6%96%87%E6%A1%A3/ashare-quant/ashare-quant%20%E8%B7%AF%E7%BA%BF%E5%9B%BE.html) · [线上](https://lhanman.github.io/p/ashare-quant-roadmap/) · 2026-12-09 — ashare-quant 截至 2026-12-09 的进度、在收尾的事项、考试时间轴和动真钱的四道关
- [AI1 第二轮审阅](%E6%96%87%E6%A1%A3/ashare-quant/AI1%20%E7%AC%AC%E4%BA%8C%E8%BD%AE%E5%AE%A1%E9%98%85.html) · [线上](https://lhanman.github.io/p/ashare-ai1-round2-review/) · 2026-11-13 — A 股量化助手 AI 问股第二轮改动审阅：短中长三个期限、ETF 和指数、LangGraph 串流程
- [三个开源项目的数据源对比：TradingAgents、TradingAgents-CN、daily_stock_analysis](%E6%96%87%E6%A1%A3/ashare-quant/%E4%B8%89%E4%B8%AA%E5%BC%80%E6%BA%90%E9%A1%B9%E7%9B%AE%E7%9A%84%E6%95%B0%E6%8D%AE%E6%BA%90%E5%AF%B9%E6%AF%94%EF%BC%9ATradingAgents%E3%80%81TradingAgents-CN%E3%80%81daily_stock_analysis.html) · [线上](https://lhanman.github.io/p/opensource-data-sources/) · 2026-10-26 — TradingAgents、TradingAgents-CN、daily_stock_analysis 三个开源项目取 A 股数据的来源与优先级，Tushare 在里面是必需还是可选，以及对 ashare-quant 的含义
- [青霉素出海股速览](%E6%96%87%E6%A1%A3/ashare-quant/%E9%9D%92%E9%9C%89%E7%B4%A0%E5%87%BA%E6%B5%B7%E8%82%A1%E9%80%9F%E8%A7%88.html) · [线上](https://lhanman.github.io/p/penicillin-export-stocks/) · 2026-09-25 — A股青霉素出海公司：最近一周、日本梅毒事件复盘、买卖点、近一月A股主线与医药走势
- [盘前简报安装指南](%E6%96%87%E6%A1%A3/ashare-quant/%E7%9B%98%E5%89%8D%E7%AE%80%E6%8A%A5%E5%AE%89%E8%A3%85%E6%8C%87%E5%8D%97.html) · [线上](https://lhanman.github.io/p/ashare-brief-setup/) · 2026-09-25 — 盘前简报的 Telegram 机器人、定时任务和行情自动更新的安装步骤

### claude-dispatch

- [dispatch 接入指南](%E6%96%87%E6%A1%A3/claude-dispatch/dispatch%20%E6%8E%A5%E5%85%A5%E6%8C%87%E5%8D%97.html) · [线上](https://lhanman.github.io/p/dispatch-setup/) · 2026-12-10 — dispatch 接入指南（0.12.0）：在另一台电脑或给其他人装插件，接上知识库、个人笔记库和文档站，在项目里启用、逐项检查
- [dispatch 接入 Orca 与架构优化](%E6%96%87%E6%A1%A3/claude-dispatch/dispatch%20%E6%8E%A5%E5%85%A5%20Orca%20%E4%B8%8E%E6%9E%B6%E6%9E%84%E4%BC%98%E5%8C%96.html) · [线上](https://lhanman.github.io/p/dispatch-orca-optimization/) · 2026-12-10 — dispatch 0.10.0–0.12.0：接入 Orca 并行编排和产物出口，七条架构优化建议全部做完，三种 agent 当 worker 的实测
- [dispatch 分级调度手册](%E6%96%87%E6%A1%A3/claude-dispatch/dispatch%20%E5%88%86%E7%BA%A7%E8%B0%83%E5%BA%A6%E6%89%8B%E5%86%8C.html) · [线上](https://lhanman.github.io/p/dispatch-manual/) · 2026-12-10 — dispatch 插件手册（0.12.0）：分层方案、七条原则、运行过程、五个级别、模型与消耗、Orca 并行编排、知识库、文档站、日常用法
- [分级调度方案](%E6%96%87%E6%A1%A3/claude-dispatch/%E5%88%86%E7%BA%A7%E8%B0%83%E5%BA%A6%E6%96%B9%E6%A1%88.html) · [线上](https://lhanman.github.io/p/dispatch-design/) · 2026-09-22 — dispatch 的设计决策记录：L0–L4 定级、路由规则、子 agent 编制、审查触发的修订、成本对比，以及业界方案调研与取舍
- [grill-me 与 OpenSpec 手册](%E6%96%87%E6%A1%A3/claude-dispatch/grill-me%20%E4%B8%8E%20OpenSpec%20%E6%89%8B%E5%86%8C.html) · [线上](https://lhanman.github.io/p/grill-openspec/) · 2026-09-19 — grill-me 需求拷问与 OpenSpec 规格驱动开发的使用手册：安装位置、命令、流程和两者的配合

### daily-news

- [晨星报迁移方案](%E6%96%87%E6%A1%A3/daily-news/%E6%99%A8%E6%98%9F%E6%8A%A5%E8%BF%81%E7%A7%BB%E6%96%B9%E6%A1%88.html) · [线上](https://lhanman.github.io/p/morningstar-migration/) · 2026-12-11 — 分 A、B、C 三期迁移，每期的步骤、放行条件和回滚
- [晨星报数据库迁移方案](%E6%96%87%E6%A1%A3/daily-news/%E6%99%A8%E6%98%9F%E6%8A%A5%E6%95%B0%E6%8D%AE%E5%BA%93%E8%BF%81%E7%A7%BB%E6%96%B9%E6%A1%88.html) · [线上](https://lhanman.github.io/p/morningstar-db-migration/) · 2026-12-11 — 九张 SQLite 表、可重复跑的导入脚本、双写对账与切换
- [晨星报技术架构方案](%E6%96%87%E6%A1%A3/daily-news/%E6%99%A8%E6%98%9F%E6%8A%A5%E6%8A%80%E6%9C%AF%E6%9E%B6%E6%9E%84%E6%96%B9%E6%A1%88.html) · [线上](https://lhanman.github.io/p/morningstar-architecture/) · 2026-12-11 — 晨星报迁到香港服务器的目标架构：systemd、SQLite、FastAPI，Cloudflare 继续在前

### tesla-assistant

- [地点为什么叫不出名字](%E6%96%87%E6%A1%A3/tesla-assistant/%E5%9C%B0%E7%82%B9%E4%B8%BA%E4%BB%80%E4%B9%88%E5%8F%AB%E4%B8%8D%E5%87%BA%E5%90%8D%E5%AD%97.html) · [线上](https://lhanman.github.io/p/tesla-reverse-geocoding/) · 2026-11-11 — 特助手地点叫不出名字的原因：反向地理编码从上线起没成功过（百度密钥没开通服务），常去地点的名字都来自导航
- [国内地图服务选型](%E6%96%87%E6%A1%A3/tesla-assistant/%E5%9B%BD%E5%86%85%E5%9C%B0%E5%9B%BE%E6%9C%8D%E5%8A%A1%E9%80%89%E5%9E%8B.html) · [线上](https://lhanman.github.io/p/tesla-map-providers/) · 2026-11-11 — 中国大陆地图服务选型：九个候选筛选、高德腾讯百度对比、成本与迁移量，推荐整体换高德、腾讯备选
- [首页为什么一直读取中](%E6%96%87%E6%A1%A3/tesla-assistant/%E9%A6%96%E9%A1%B5%E4%B8%BA%E4%BB%80%E4%B9%88%E4%B8%80%E7%9B%B4%E8%AF%BB%E5%8F%96%E4%B8%AD.html) · [线上](https://lhanman.github.io/p/tesla-home-slow-cause/) · 2026-11-11 — 特助手首页一直读取中的原因：导航对比每次重算、路线比较逐点重量整条路线、服务器只有一个核，以及修复前后的耗时
- [特助手首页改版](%E6%96%87%E6%A1%A3/tesla-assistant/%E7%89%B9%E5%8A%A9%E6%89%8B%E9%A6%96%E9%A1%B5%E6%94%B9%E7%89%88.html) · [线上](https://lhanman.github.io/p/tesla-home-insights-recap/) · 2026-11-11 — 特助手首页改版做了什么：新版本提示、电池读数、今天时间条、软件版本页，以及服务端上线和遥测订阅下发的经过
- [熟路时段三种写法](%E6%96%87%E6%A1%A3/tesla-assistant/%E7%86%9F%E8%B7%AF%E6%97%B6%E6%AE%B5%E4%B8%89%E7%A7%8D%E5%86%99%E6%B3%95.html) · [线上](https://lhanman.github.io/p/slot-directions/) · 2026-11-11 — 熟路页时段一行的三种写法对比：表格、一句话、横条
- [特助手 数据库迁移方案](%E6%96%87%E6%A1%A3/tesla-assistant/%E7%89%B9%E5%8A%A9%E6%89%8B%20%E6%95%B0%E6%8D%AE%E5%BA%93%E8%BF%81%E7%A7%BB%E6%96%B9%E6%A1%88.html) · [线上](https://lhanman.github.io/p/db-migration/) · 2026-11-01 — 特助手服务端数据库怎么迁移、靠什么保证稳定，以及 2026-11-01 上线新增的六张表和一列
- [特助手 日志方向](%E6%96%87%E6%A1%A3/tesla-assistant/%E7%89%B9%E5%8A%A9%E6%89%8B%20%E6%97%A5%E5%BF%97%E6%96%B9%E5%90%91.html) · [线上](https://lhanman.github.io/p/log-directions/) · 2026-10-28 — 特助手日志页按首页读数风格重做的三套方向
- [特助手 车窗与哨兵](%E6%96%87%E6%A1%A3/tesla-assistant/%E7%89%B9%E5%8A%A9%E6%89%8B%20%E8%BD%A6%E7%AA%97%E4%B8%8E%E5%93%A8%E5%85%B5.html) · [线上](https://lhanman.github.io/p/ui-directions-4/) · 2026-10-27 — 状态区车窗四种做法与哨兵图标两态的设计方案
- [特助手 界面方向](%E6%96%87%E6%A1%A3/tesla-assistant/%E7%89%B9%E5%8A%A9%E6%89%8B%20%E7%95%8C%E9%9D%A2%E6%96%B9%E5%90%91.html) · [线上](https://lhanman.github.io/p/ui-directions/) · 2026-10-26 — 特助手首页、指令进行中提示、日志详情的多套界面做法对比（示例数据）
- [特助手 首页方案](%E6%96%87%E6%A1%A3/tesla-assistant/%E7%89%B9%E5%8A%A9%E6%89%8B%20%E9%A6%96%E9%A1%B5%E6%96%B9%E6%A1%88.html) · [线上](https://lhanman.github.io/p/home-proposal/) · 2026-10-26 — 特助手首页、发送指令胶囊、日志耗时详情的设计方案（示例数据）
- [特助手 UI 预览](%E6%96%87%E6%A1%A3/tesla-assistant/%E7%89%B9%E5%8A%A9%E6%89%8B%20UI%20%E9%A2%84%E8%A7%88%EF%BC%88ui-preview-artifact%EF%BC%89.html) · [线上](https://lhanman.github.io/p/ui-preview-artifact/) · 2026-10-19 — 特助手手机 App 界面预览：iOS 液态玻璃与 Android 毛玻璃，四个页面，示例数据
- [特助手 UI 预览](%E6%96%87%E6%A1%A3/tesla-assistant/%E7%89%B9%E5%8A%A9%E6%89%8B%20UI%20%E9%A2%84%E8%A7%88.html) · [线上](https://lhanman.github.io/p/tesla-assistant-ui-preview/) · 2026-10-19 — 特助手移动端 UI 预览：首页默认是平面示意图，可导入特斯拉 App 截图并在本机抠出车身，统一的仪表刻度语言，浅色和深色，全部为演示数据。
- [特助手 功能清单与矩阵](%E6%96%87%E6%A1%A3/tesla-assistant/%E7%89%B9%E5%8A%A9%E6%89%8B%20%E5%8A%9F%E8%83%BD%E6%B8%85%E5%8D%95%E4%B8%8E%E7%9F%A9%E9%98%B5.html) · [线上](https://lhanman.github.io/p/tesla-assistant-features/) · 2026-10-18 — 特助手的功能清单、属性矩阵、入口矩阵和调研与实测结论

### 麻将

- [牌局结算器](%E6%96%87%E6%A1%A3/%E9%BA%BB%E5%B0%86/%E7%89%8C%E5%B1%80%E7%BB%93%E7%AE%97%E5%99%A8.html) · [线上](https://lhanman.github.io/p/mahjong-settlement-calculator/) · 2026-11-24 — 填最后筹码和公池代币数，自动算房费分摊（可让赢家多补、输家多退）、最少转账，并保存每局记录和累计战绩

### 其他

- [全链路文档模板](%E6%96%87%E6%A1%A3/%E5%85%B6%E4%BB%96/%E5%85%A8%E9%93%BE%E8%B7%AF%E6%96%87%E6%A1%A3%E6%A8%A1%E6%9D%BF.html) · [线上](https://lhanman.github.io/p/doc-templates/) · 2026-12-10 — 产品全链路 16 类文档的统一模板：一页纸版式、手账彩铅手绘图，附样例和 Markdown 空白模板
- [小说 AI 改编评估](%E6%96%87%E6%A1%A3/%E5%85%B6%E4%BB%96/%E5%B0%8F%E8%AF%B4%20AI%20%E6%94%B9%E7%BC%96%E8%AF%84%E4%BC%B0.html) · [线上](https://lhanman.github.io/p/novel-ai-adaptation/) · 2026-09-19 — 输入书名，产出章节高光与概述、章节漫画、多角色有声剧：国内与海外模型方案的成本对比、可行性、实现方案与风险

## 知识库笔记（17 篇）

### ashare-quant

- [ETF轮动研究的教训](%E7%9F%A5%E8%AF%86%E5%BA%93/%E4%B8%AA%E4%BA%BA%E9%A1%B9%E7%9B%AE/ashare-quant/ETF%E8%BD%AE%E5%8A%A8%E7%A0%94%E7%A9%B6%E7%9A%84%E6%95%99%E8%AE%AD.html) · [线上](https://lhanman.github.io/kb/etf-rotation-lessons/) · 2026-09-28 — ETF轮动打分选3只每周换，跑不赢按类等权对照组；窗口拉长有效，结果对keep_top敏感，样本内打平样本外差36点
- [组合型策略与独立风控的设计要点](%E7%9F%A5%E8%AF%86%E5%BA%93/%E4%B8%AA%E4%BA%BA%E9%A1%B9%E7%9B%AE/ashare-quant/%E7%BB%84%E5%90%88%E5%9E%8B%E7%AD%96%E7%95%A5%E4%B8%8E%E7%8B%AC%E7%AB%8B%E9%A3%8E%E6%8E%A7%E7%9A%84%E8%AE%BE%E8%AE%A1%E8%A6%81%E7%82%B9.html) · [线上](https://lhanman.github.io/kb/portfolio-strategy-risk-design/) · 2026-09-26 — 组合型策略别把指数择时写进卖出规则；风控要看的历史需单独载入；复现旧回测用 --cash 1000000 --no-risk
- [A股中短线策略研究的教训](%E7%9F%A5%E8%AF%86%E5%BA%93/%E4%B8%AA%E4%BA%BA%E9%A1%B9%E7%9B%AE/ashare-quant/A%E8%82%A1%E4%B8%AD%E7%9F%AD%E7%BA%BF%E7%AD%96%E7%95%A5%E7%A0%94%E7%A9%B6%E7%9A%84%E6%95%99%E8%AE%AD.html) · [线上](https://lhanman.github.io/kb/ashare-strategy-lessons/) · 2026-09-25 — A股追当天大涨的买点负期望、高开大概率低走；大盘过滤加破位清仓唯一普遍有效；好成绩先查集中度，样本外只考一次
- [自研A股日线回测引擎的几个关键口径](%E7%9F%A5%E8%AF%86%E5%BA%93/%E4%B8%AA%E4%BA%BA%E9%A1%B9%E7%9B%AE/ashare-quant/%E8%87%AA%E7%A0%94A%E8%82%A1%E6%97%A5%E7%BA%BF%E5%9B%9E%E6%B5%8B%E5%BC%95%E6%93%8E%E7%9A%84%E5%87%A0%E4%B8%AA%E5%85%B3%E9%94%AE%E5%8F%A3%E5%BE%84.html) · [线上](https://lhanman.github.io/kb/note-f6c1c4/) · 2026-09-23 — A股日线回测：持仓存真实价、除权日按复权因子折股数；先卖后买、开盘涨停作废；账平不代表引擎对
- [A股免费数据源实测与数据层决策](%E7%9F%A5%E8%AF%86%E5%BA%93/%E4%B8%AA%E4%BA%BA%E9%A1%B9%E7%9B%AE/ashare-quant/A%E8%82%A1%E5%85%8D%E8%B4%B9%E6%95%B0%E6%8D%AE%E6%BA%90%E5%AE%9E%E6%B5%8B%E4%B8%8E%E6%95%B0%E6%8D%AE%E5%B1%82%E5%86%B3%E7%AD%96.html) · [线上](https://lhanman.github.io/kb/note-a087d7/) · 2026-09-23 — A股日线免费源实测：东财封IP弃用，Baostock主新浪备，北交所靠新浪，涨跌停自算，复权以as_of为基准
- [A股回测引擎体检方法与查出的缺陷](%E7%9F%A5%E8%AF%86%E5%BA%93/%E4%B8%AA%E4%BA%BA%E9%A1%B9%E7%9B%AE/ashare-quant/A%E8%82%A1%E5%9B%9E%E6%B5%8B%E5%BC%95%E6%93%8E%E4%BD%93%E6%A3%80%E6%96%B9%E6%B3%95%E4%B8%8E%E6%9F%A5%E5%87%BA%E7%9A%84%E7%BC%BA%E9%99%B7.html) · [线上](https://lhanman.github.io/kb/note-32c264/) · 2026-09-23 — 回测体检五法（独立记账、截断对照、已知答案、逐笔核对、成本敏感性）查出除权、强平、半分钱、零股四处缺陷

### claude-dispatch

- [dispatch 分级调度使用速查](%E7%9F%A5%E8%AF%86%E5%BA%93/%E4%B8%AA%E4%BA%BA%E9%A1%B9%E7%9B%AE/claude-dispatch/dispatch%20%E5%88%86%E7%BA%A7%E8%B0%83%E5%BA%A6%E4%BD%BF%E7%94%A8%E9%80%9F%E6%9F%A5.html) · [线上](https://lhanman.github.io/kb/dispatch/) · 2026-09-22 — dispatch 插件日常用法：L0–L4 自动定级、#L 手动定级、setup 接入、脑暴、审查环节、知识库检索与沉淀、HTML 发布到文档站

### 博客

- [Personal Blog 项目概览](%E7%9F%A5%E8%AF%86%E5%BA%93/%E4%B8%AA%E4%BA%BA%E9%A1%B9%E7%9B%AE/%E5%8D%9A%E5%AE%A2/00%20-%20%E9%A1%B9%E7%9B%AE%E6%A6%82%E8%A7%88.html) · [线上](https://lhanman.github.io/kb/personal-blog/) · 2026-09-23 — 基于 Kotlin Multiplatform (KMP) + Compose Multiplatform 构建的全栈跨平台个人博客系统。
- [故障排除](%E7%9F%A5%E8%AF%86%E5%BA%93/%E4%B8%AA%E4%BA%BA%E9%A1%B9%E7%9B%AE/%E5%8D%9A%E5%AE%A2/08%20-%20%E6%95%85%E9%9A%9C%E6%8E%92%E9%99%A4.html) · [线上](https://lhanman.github.io/kb/note-a8f9f9/) · 2026-09-23 — 确认后端运行： ./status.sh
- [使用手册](%E7%9F%A5%E8%AF%86%E5%BA%93/%E4%B8%AA%E4%BA%BA%E9%A1%B9%E7%9B%AE/%E5%8D%9A%E5%AE%A2/05%20-%20%E4%BD%BF%E7%94%A8%E6%89%8B%E5%86%8C.html) · [线上](https://lhanman.github.io/kb/note-909ace/) · 2026-09-23 — Android 应用：在模拟器或真机上打开
- [API 文档](%E7%9F%A5%E8%AF%86%E5%BA%93/%E4%B8%AA%E4%BA%BA%E9%A1%B9%E7%9B%AE/%E5%8D%9A%E5%AE%A2/04%20-%20API%20%E6%96%87%E6%A1%A3.html) · [线上](https://lhanman.github.io/kb/note-70c8b2/) · 2026-09-23 — Base URL（开发）： http://localhost:8080/api/v1
- [后端架构](%E7%9F%A5%E8%AF%86%E5%BA%93/%E4%B8%AA%E4%BA%BA%E9%A1%B9%E7%9B%AE/%E5%8D%9A%E5%AE%A2/01%20-%20%E5%90%8E%E7%AB%AF%E6%9E%B6%E6%9E%84.html) · [线上](https://lhanman.github.io/kb/note-2ecc84/) · 2026-09-22 — Kotlin + Ktor Server — RESTful API
- [前端架构](%E7%9F%A5%E8%AF%86%E5%BA%93/%E4%B8%AA%E4%BA%BA%E9%A1%B9%E7%9B%AE/%E5%8D%9A%E5%AE%A2/02%20-%20%E5%89%8D%E7%AB%AF%E6%9E%B6%E6%9E%84.html) · [线上](https://lhanman.github.io/kb/note-205fd1/) · 2026-09-22 — Kotlin Multiplatform — 跨平台代码共享
- [开发指南](%E7%9F%A5%E8%AF%86%E5%BA%93/%E4%B8%AA%E4%BA%BA%E9%A1%B9%E7%9B%AE/%E5%8D%9A%E5%AE%A2/06%20-%20%E5%BC%80%E5%8F%91%E6%8C%87%E5%8D%97.html) · [线上](https://lhanman.github.io/kb/note-cbd676/) · 2026-03-29 — 项目包含三个 Gradle 子项目：
- [数据库设计](%E7%9F%A5%E8%AF%86%E5%BA%93/%E4%B8%AA%E4%BA%BA%E9%A1%B9%E7%9B%AE/%E5%8D%9A%E5%AE%A2/03%20-%20%E6%95%B0%E6%8D%AE%E5%BA%93%E8%AE%BE%E8%AE%A1.html) · [线上](https://lhanman.github.io/kb/note-26818f/) · 2026-03-29 — 使用 Flyway 管理，迁移文件位于 backend/src/main/resources/db/migration/
- [部署指南](%E7%9F%A5%E8%AF%86%E5%BA%93/%E4%B8%AA%E4%BA%BA%E9%A1%B9%E7%9B%AE/%E5%8D%9A%E5%AE%A2/07%20-%20%E9%83%A8%E7%BD%B2%E6%8C%87%E5%8D%97.html) · [线上](https://lhanman.github.io/kb/note-08a4b6/) · 2026-03-29 — 前端： http://localhost

### 技术笔记

- [Markdown 语法总结](%E7%9F%A5%E8%AF%86%E5%BA%93/%E6%8A%80%E6%9C%AF%E7%AC%94%E8%AE%B0/Markdown%20%E8%AF%AD%E6%B3%95%E6%80%BB%E7%BB%93.html) · [线上](https://lhanman.github.io/kb/markdown/) · 2026-03-31 — 日期：2026-03-20 标签：#技术笔记 #Markdown
