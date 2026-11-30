# 值得配置吗？AI 仓库每日 Top 10 · 2026-11-30

采集时间：2026-11-30T03:26:00.449Z。每日综合榜及 9 个语言榜采样，AI 相关性依据仓库介绍及 topics；去重后按今日新增 Stars 降序取前十。
排序依据为 GitHub Trending 报告的今日新增 Stars；不是总 Stars，也不是全 GitHub 的穷尽排名。建议是基于 README 的初评，未经本机安装验证。

| 排名 | 仓库 | 今日新增 Stars | 总 Stars | 功能简介 | 是否值得配置 | Windows / 成本与前置条件 | 与现有工具的关系 |
| ---: | :--- | ---: | ---: | :--- | :--- | :--- | :--- |
| 1 | [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | 1221 | 28764 | Claude Code 渗透测试技能包，覆盖漏洞挖掘、侦察与报告 | 不建议配置：功能集中于授权漏洞挖掘与外部红队，和办公文档、工程审查、知识库及自动化主线关联弱；除非有安全测试任务，否则配置收益低。 | 需 Claude Code 等兼容技能框架；README 提到 Windows PowerShell 安装脚本；Burp 与 HackerOne 可选；API 费用未确认。 | 与 Codex、Claude Code、Pi 的技能机制可能重叠，需核对已有配置；安全测试能力属补充。 |
| 2 | [obra/superpowers](https://github.com/obra/superpowers) | 826 | 329980 | 面向编码代理的技能框架与软件开发流程方法论 | 可观望：可辅助规划、TDD 与子代理协作，对自动化和工程审查有参考；但偏软件开发，办公文档与知识库收益需验证，Windows 原生兼容未明示。 | 需在 Claude Code、Codex、Pi 等对应代理中分别安装；安装依赖与系统兼容性未完整确认，模型 API 费用随服务，未确认免费。 | 与现有 Claude Code、Codex、Pi 的技能或插件体系可能重叠，需核对配置；可作方法论补充。 |
| 3 | [mjmirza/app-store-compliance](https://github.com/mjmirza/app-store-compliance) | 715 | 9242 | 移动应用上架前扫描 App Store/Google Play 拒审风险。 | 可观望：若项目涉及 iOS/Android 发布，可在 Codex/Claude Code 提交前审查；当前办公文档与工程审查场景关联较弱，先核对是否有移动发布需求。 | 需 git 与 bash；非 Claude Code 工具还需 python3；Windows 原生支持未确认，需兼容 shell；硬件无特殊要求；费用/许可需核对。 | 与 Claude Code/Codex 的钩子机制可集成；需核对现有工程审查与发布流程是否已有同类检查。 |
| 4 | [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | 655 | 213071 | 将网页/PDF/Office 文档抓取为 Markdown，并提供搜索与 MCP 接入。 | 值得配置：对网页资料入库和自动化采集有直接补充，且可接入 Codex/Claude Code；需先验证 Windows 下 Rust、浏览器与云 API 计费。 | Local 需 Rust、C 编译器与 Chrome/Chromium，MCP 需 Node.js 22+；Windows 原生未确认，可能需 WSL/Docker；云 API 费用未确认；自托管 AGPL-3.0。 | 需核对现有网页检索/采集或 MCP 工具；可补充结构化抓取与文档转 Markdown。 |
| 5 | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 638 | 201551 | 面向 AI 编码代理的极简写码技能插件，主张少写代码、优先复用现有实现。 | 可观望：提供 Claude Code 与 Codex 的插件安装方式，MIT 许可，未见额外 API 费用；但效果数据均来自作者自测，且会全局改变代理行为，可能影响工程审查的严谨度，宜先在非关键仓库试用。 | 需 Claude Code 或 Codex，按插件市场流程安装，部分面板功能要求 Claude Code 2.1.290+ 且在终端或桌面端可用；纯提示与技能层，硬件与 API 收费未确认，Windows 原生兼容性未明确说明。 | 与现有 Codex、Claude Code 直接叠加；需核对已有的 AGENTS.md、规则文件与 hooks 是否冲突。 |
| 6 | [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) | 557 | 18778 | 本地优先的 AI 视频剪辑桌面工具，把长视频自动剪成带字幕、封面和文案的短视频。 | 不建议配置：用户关注办公文档、工程审查、知识库与自动化，批量短视频出片不在其列；安装包与本地模型依赖较重，投入产出与现有工作流不匹配。 | Windows 10/11 x64 安装包，自带 Python 与 FFmpeg；可选用本地 Ollama/LM Studio 加 Whisper 离线运行，或自备云端 API Key 按量计费；显存等硬件门槛未确认。 | 与现有编码代理无功能重叠；其 MCP 服务可被 agent 调用，但剪辑场景独立，需核对是否已有视频转写或知识库管线。 |
| 7 | [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 552 | 77593 | 跨 Reddit、X、YouTube、HN 等近期内容检索并综合研究简报 | 可观望：可与 Codex/Claude Code 集成，补充近30天技术舆情调研；但多源密钥、付费与 Windows 兼容未确认，且非办公文档/工程审查核心 | 需 Node/npx；Claude Desktop 需 Python 3.12+，其 Windows 支持明确延期；多源 API Key 或浏览器会话，部分源收费；Codex 路径与 DeepSeek/Pi Agent 适配未确认 | 与现有代理的联网检索、通用调研和知识库采集可能重叠，需核对已配置搜索插件 |
| 8 | [affaan-m/ECC](https://github.com/affaan-m/ECC) | 547 | 313076 | 为 Claude Code/Codex 等代理加装规划、记忆、审查与技能工作流 | 可观望：与工程审查和自动化契合，且提供 Windows/Codex/Claude Code 路径；但会改 hooks 与配置，需先评估与现有代理栈冲突 | Node.js 18+、Git、Claude Code 2.1+；Windows 有引导安装；MIT 开源，Pro 私有仓库 $19/座/月起，模型/API 费用及 DeepSeek/Pi Agent 适配未确认 | 与 Claude Code/Codex 自带技能、记忆、审查流程及现有自动化编排重叠，需核对配置 |
| 9 | [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | 530 | 75579 | 为编程助手生成自包含 HTML/SVG 图表，支持 52 种图型。 | 值得配置：可把架构、流程说明直接转成图表，便于工程审查与文档交付；已明确支持 Codex、Claude Code、Pi，Windows 无符号链接时回退复制。 | 需 Node/npx 或插件市场；Windows 原生可装，符号链接需开发者模式，否则复制；无额外服务端，宿主模型费用未确认。 | 需核对已有 Mermaid/绘图流程；作为技能补充 Codex、Claude Code、Pi 的图表产出。 |
| 10 | [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | 353 | 73084 | 从零训练 64M 级小语言模型的教学与训练项目。 | 不建议配置：核心用途是从零训练极小模型的学习实验，不直接服务办公文档、工程审查或知识库；GPU 训练成本与当前工具目标不匹配。 | 需 Python/PyTorch/CUDA；README 实测单卡 RTX 3090 可跑 SFT；Windows 原生支持未确认，宜 WSL/Linux；云 GPU 有费用。 | 与现有 Codex、Claude、DeepSeek 的推理使用不重叠，属训练学习；需核对已有实验环境。 |

在 Codex 里问：今天有哪些值得配置的 AI 仓库？或：评估第 3 个仓库是否适合我的电脑。由你决定哪些要配置。

## 证据与采集范围
- [elementalsouls/Claude-BugHunter README](https://github.com/elementalsouls/Claude-BugHunter#readme)；最近推送 2026-11-29T23:47:10Z；许可证 MIT
- [obra/superpowers README](https://github.com/obra/superpowers#readme)；最近推送 2026-11-28T05:13:56Z；许可证 MIT
- [mjmirza/app-store-compliance README](https://github.com/mjmirza/app-store-compliance#readme)；最近推送 2026-11-30T02:06:54Z；许可证 NOASSERTION
- [firecrawl/firecrawl README](https://github.com/firecrawl/firecrawl#readme)；最近推送 2026-11-29T19:41:16Z；许可证 AGPL-3.0
- [DietrichGebert/ponytail README](https://github.com/DietrichGebert/ponytail#readme)；最近推送 2026-11-22T02:31:58Z；许可证 MIT
- [zhouxiaoka/autoclip README](https://github.com/zhouxiaoka/autoclip#readme)；最近推送 2026-11-30T02:39:06Z；许可证 MIT
- [mvanhorn/last30days-skill README](https://github.com/mvanhorn/last30days-skill#readme)；最近推送 2026-11-29T18:42:50Z；许可证 MIT
- [affaan-m/ECC README](https://github.com/affaan-m/ECC#readme)；最近推送 2026-11-23T04:55:48Z；许可证 MIT
- [cathrynlavery/diagram-design README](https://github.com/cathrynlavery/diagram-design#readme)；最近推送 2026-11-26T19:48:58Z；许可证 MIT
- [jingyaogong/minimind README](https://github.com/jingyaogong/minimind#readme)；最近推送 2026-11-26T08:55:11Z；许可证 Apache-2.0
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
