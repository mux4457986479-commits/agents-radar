# 值得配置吗？AI 仓库每日 Top 10 · 2026-11-29

采集时间：2026-11-29T03:02:24.891Z。每日综合榜及 9 个语言榜采样，AI 相关性依据仓库介绍及 topics；去重后按今日新增 Stars 降序取前十。
排序依据为 GitHub Trending 报告的今日新增 Stars；不是总 Stars，也不是全 GitHub 的穷尽排名。建议是基于 README 的初评，未经本机安装验证。

| 排名 | 仓库 | 今日新增 Stars | 总 Stars | 功能简介 | 是否值得配置 | Windows / 成本与前置条件 | 与现有工具的关系 |
| ---: | :--- | ---: | ---: | :--- | :--- | :--- | :--- |
| 1 | [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | 1367 | 27433 | 漏洞赏金与外部红队 Claude Code 技能包 | 不建议配置：主要服务授权漏洞赏金与红队，和当前办公文档、工程审查、知识库、自动化关注点不直接匹配，且涉及高风险安全操作。 | 需 Claude Code/Codex 等 Agent Skill 支持；Windows 提供 PowerShell 安装脚本；Python/pipx、Burp MCP、HackerOne 可选；费用与硬件未确认。 | 与 Claude Code/Codex 的技能机制重叠；对办公文档、知识库无直接补充，需核对现有安全类配置。 |
| 2 | [mjmirza/app-store-compliance](https://github.com/mjmirza/app-store-compliance) | 908 | 8676 | iOS/Android 上架拒审规则与预提交合规检查 | 可观望：若负责移动应用上架，可作为预提交检查；与当前办公文档、工程审查场景不直接匹配，先核对项目类型与 Windows 环境。 | 需 git 和 bash；非 Claude 工具另需 python3；Windows 原生兼容未确认，可能需 WSL/Git Bash；无硬件或 API 收费证据。 | 与 Claude Code/Codex 的 skill/hook 机制重叠；不替代文档与知识库工具，需核对已有配置。 |
| 3 | [obra/superpowers](https://github.com/obra/superpowers) | 819 | 329214 | 面向编码代理的软件开发方法论与可组合技能框架。 | 可观望：工程审查和自动化有潜在帮助，但偏软件开发流程；需核对现有 Codex、Claude Code、Pi 配置并验证 Windows 安装，办公文档与知识库收益有限。 | 需在对应代理中安装插件或技能；Windows 原生兼容性未确认，模型调用可能产生 API 费用。 | 与已有编码代理技能和工作流可能重叠，需核对配置；可补充规划、TDD 与子代理流程。 |
| 4 | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 817 | 200879 | 让编码代理以极简风格写码并提供代码审查与仓库审计。 | 可观望：代码审查和审计命令与工程审查相关，但偏编码风格与 Claude Code、Codex 集成；需核对现有审查流程并验证 Windows 效果。 | 以 Claude Code 或 Codex 插件、AGENTS.md 或 SKILL.md 接入；Windows 兼容性与 API 费用未确认，部分界面要求 Claude Code 2.1.290+。 | 与编码代理内置审查及 Superpowers 等技能可能重叠，需核对配置；可补充极简实现检查。 |
| 5 | [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | 717 | 212374 | 把网页抓取、爬取和站点地图转为 Markdown，并提供搜索与 MCP 接口。 | 可观望：适合知识库网页采集和自动化；但本地需编译与浏览器，云搜索/结构化功能有额度或收费，Windows 兼容需先验证。 | Local 需 Rust/C 编译器、Node 22+、Chrome/Chromium；云功能有免费额度但可能收费；Windows 原生未确认。 | 补充 Codex/Claude Code 的网页采集；与现有搜索、MCP、知识库导入需核对，避免重复。 |
| 6 | [affaan-m/ECC](https://github.com/affaan-m/ECC) | 700 | 312544 | 为 Claude Code、Codex 等代理提供技能、记忆、审查与安全流程。 | 可观望：与现有 Codex/Claude Code 工作流相关，但会改插件和 hook；建议先审源码并在隔离项目试装，避免配置冲突。 | Node 18+、Git；Claude Code 2.1+；Windows 有 PowerShell 安装说明；Pro 私有仓库收费，其他兼容性未确认。 | 补充代理工作流、记忆与审查；与现有 Codex/Claude Code 插件、hooks 和配置需核对，避免叠加。 |
| 7 | [github/spec-kit](https://github.com/github/spec-kit) | 516 | 152739 | 为编码代理提供规范驱动开发、缺陷修复与想法评估流程 | 可观望：流程化规格与评审对工程审查有补充，但需先确认 Codex/Claude Code 集成及与现有工作流重叠；Windows 与 Python 依赖已明示。 | Python 3.11+、uv 和受支持的编码代理；README 称支持 Windows；Codex/Claude Code 具体集成与 API 费用未确认。 | 与 Codex/Claude Code 的规划、评审流程可能重叠，需核对现有提示词与技能配置。 |
| 8 | [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 513 | 76911 | 跨社媒与网络检索近30天信息并生成摘要的代理技能 | 不建议配置：偏社媒与趋势研究，与办公文档、工程审查关联弱；多源依赖密钥、Cookie或付费服务，稳定性和合规性需自评。 | Claude Desktop 需 Python 3.12+；部分源免费，X、YouTube、ScrapeCreators 等需密钥或浏览器会话；Windows 桌面端支持未完成，Codex 路径兼容未确认。 | 可补充知识库的时效检索；需核对现有搜索、RAG 和代理技能是否已覆盖。 |
| 9 | [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) | 513 | 18184 | 将长视频自动剪成短视频并生成字幕封面，附MCP服务 | 不建议配置：视频剪辑与办公文档、工程审查和知识库主线关联弱；MCP虽可接代理，但会引入独立媒体流程，除非确有长转短需求。 | Windows 10/11 x64 桌面安装包，捆绑Python/FFmpeg；可选Docker自托管；云ASR/LLM需自备密钥，本地模型可离线；硬件要求未确认。 | 与现有代理可通过MCP补充，但视频剪辑与文档/审查/知识库重叠低，需核对已有媒体工具。 |
| 10 | [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | 495 | 74988 | 代理用图表技能，生成单文件HTML/SVG的编辑风格图表 | 值得配置：架构图、流程图可直接服务工程审查、办公文档与知识库；明确支持Codex、Claude Code和Pi，接入成本低。 | 需Node/npx或Codex/Claude Code插件安装；输出单文件HTML+SVG；Windows无开发者模式时用复制回退；模型成本随宿主代理，未确认额外API收费。 | 补充现有代理的图表生成能力；与文档排版、知识库可视化协同，需核对已有技能/插件避免重复。 |

在 Codex 里问：今天有哪些值得配置的 AI 仓库？或：评估第 3 个仓库是否适合我的电脑。由你决定哪些要配置。

## 证据与采集范围
- [elementalsouls/Claude-BugHunter README](https://github.com/elementalsouls/Claude-BugHunter#readme)；最近推送 2026-11-28T22:47:16Z；许可证 MIT
- [mjmirza/app-store-compliance README](https://github.com/mjmirza/app-store-compliance#readme)；最近推送 2026-11-28T21:17:28Z；许可证 NOASSERTION
- [obra/superpowers README](https://github.com/obra/superpowers#readme)；最近推送 2026-11-28T05:13:56Z；许可证 MIT
- [DietrichGebert/ponytail README](https://github.com/DietrichGebert/ponytail#readme)；最近推送 2026-11-22T02:31:58Z；许可证 MIT
- [firecrawl/firecrawl README](https://github.com/firecrawl/firecrawl#readme)；最近推送 2026-11-28T13:04:53Z；许可证 AGPL-3.0
- [affaan-m/ECC README](https://github.com/affaan-m/ECC#readme)；最近推送 2026-11-23T04:55:48Z；许可证 MIT
- [github/spec-kit README](https://github.com/github/spec-kit#readme)；最近推送 2026-11-26T21:54:22Z；许可证 MIT
- [mvanhorn/last30days-skill README](https://github.com/mvanhorn/last30days-skill#readme)；最近推送 2026-11-28T18:29:07Z；许可证 MIT
- [zhouxiaoka/autoclip README](https://github.com/zhouxiaoka/autoclip#readme)；最近推送 2026-11-28T15:53:02Z；许可证 MIT
- [cathrynlavery/diagram-design README](https://github.com/cathrynlavery/diagram-design#readme)；最近推送 2026-11-26T19:48:58Z；许可证 MIT
- [Trending 来源](https://github.com/trending/?since=daily)
- [Trending 来源](https://github.com/trending/python?since=daily)
- [Trending 来源](https://github.com/trending/typescript?since=daily)
- [Trending 来源](https://github.com/trending/javascript?since=daily)
- [Trending 来源](https://github.com/trending/jupyter-notebook?since=daily)
- [Trending 来源](https://github.com/trending/go?since=daily)
- [Trending 来源](https://github.com/trending/rust?since=daily)
- [Trending 来源](https://github.com/trending/shell?since=daily)
- [Trending 来源](https://github.com/trending/c++?since=daily)
- [Trending 来源](https://github.com/trending/java?since=daily)
