# 值得配置吗？AI 仓库每日 Top 10 · 2026-12-26

采集时间：2026-12-26T02:19:07.496Z。每日综合榜及 9 个语言榜采样，AI 相关性依据仓库介绍及 topics；去重后按今日新增 Stars 降序取前十。
排序依据为 GitHub Trending 报告的今日新增 Stars；不是总 Stars，也不是全 GitHub 的穷尽排名。建议是基于 README 的初评，未经本机安装验证。

| 排名 | 仓库 | 今日新增 Stars | 总 Stars | 功能简介 | 是否值得配置 | Windows / 成本与前置条件 | 与现有工具的关系 |
| ---: | :--- | ---: | ---: | :--- | :--- | :--- | :--- |
| 1 | [stablyai/orca](https://github.com/stablyai/orca) | 2825 | 213502 | 用自有 Claude Code/Codex 等订阅编排多代理并审查代码差异。 | 可观望：与现有 Codex、Claude Code、Pi Agent 的编排和审查场景高度相关，Windows 桌面可用；但偏代码开发，办公文档与知识库收益有限，建议先核对现有工作流再试。 | Windows 原生 .exe；macOS/Linux 亦可。模型走自带订阅或 API，费用按提供商计；手机/远程为可选。硬件与内网安全未确认。 | 与 Codex、Claude Code、Pi Agent 在代理编排和代码审查上重叠，需核对已有配置；对办公/知识库补充有限。 |
| 2 | [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) | 2375 | 77792 | 跨平台多代理客户端，可本机运行或远程连接并手机遥控。 | 不建议配置：多代理客户端和手机遥控偏离办公文档、工程审查和知识库主线，且含 Live2D、宠物、Tavern 等非必要模块；社区客户端，建议仅在确有移动控制需求时评估。 | Windows x64 压缩包，内置 Node 22 与 VC++ 运行库；Android/iOS 等另行安装。模型按所配提供商计费；AGPL-3.0；硬件未确认。 | 与现有 Codex、DeepSeek、Pi Agent 及远程控制方案可能重叠，需核对；娱乐模块与核心办公场景无关。 |
| 3 | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 1962 | 171846 | 为 AI 编程助手提供 UI/UX 设计规则与风格检索的 Skill。 | 可观望：用户重心在办公文档、工程审查、知识库和自动化，UI 设计非当前主线；仅在开发内部界面时可再评估。 | 需 Python 3.x 与 npm 安装 CLI；Windows 原生可用性未确认；无独立 API 收费证据，模型调用费取决于宿主 Agent。 | 补充 Codex/Claude Code 的界面设计知识；与文档、审查、知识库工具无明显重叠，需核对已有 Skill。 |
| 4 | [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) | 1504 | 11626 | 抓取浏览器网络流量并生成类型化 API 客户端代码。 | 可观望：适合把无公开 API 的网站接入自动化，但会接触登录态、Cookie 和令牌；须先确认合规、授权与脱敏流程，暂不宜默认配置。 | Python 3.11+、Node.js 与 Chrome，64 位 Windows 有支持说明；需配置模型服务，API 费用取决于所选服务；抓包可能含敏感凭据。 | 与 Codex/Claude Code 的浏览器抓取、接口对接能力可能重叠；需核对已有自动化脚本与权限策略。 |
| 5 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 1281 | 112339 | 聚合 Claude Code、Codex、Pi 等编码代理，支持桌面、网页和手机统一控制与远程审批。 | 值得配置：你已用 Codex、Claude Code、Pi Agent，可统一线程、Git worktree 和手机审批；工程审查可在统一界面看 diff，办公与知识库需核对是否纳入。 | Windows 可用 winget/Scoop 原生安装；需已登录至少一个代理；远程访问需网络配置；硬件未确认；不转售 token，模型费用仍由原订阅/API 承担。 | 与现有 Codex、Claude Code、Pi 的终端/IDE 入口重叠，补充跨代理编排、远程审批和 Git 工作树；需核对已有配置。 |
| 6 | [future-agi/future-agi](https://github.com/future-agi/future-agi) | 1180 | 5798 | 开源自托管 LLM/Agent 评估观测平台，含追踪、评测、仿真、数据集与网关护栏。 | 可观望：偏 LLM 应用开发与运维，办公文档、工程审查、知识库自动化收益不直接；若要做代理评测再评估，且需接受较重部署。 | 需 Docker Compose，最低约 2 vCPU/4GB，镜像约 800MB，首次约 10–20 分钟；部分功能需企业许可；默认遥测；模型 API 费用未确认。 | 与现有 Claude Code、Codex、Pi 无直接重叠，可能补充自动化流程的追踪评测；知识库功能需核对现有配置。 |
| 7 | [Thysrael/Horizon](https://github.com/Thysrael/Horizon) | 950 | 18179 | AI 新闻雷达，抓取 RSS 等来源并用大模型生成中英文每日简报。 | 可观望：可做信息订阅与每日摘要自动化，但对办公文档、工程审查、知识库主线增益有限；需先确认信息源、LLM 费用和维护收益。 | Windows 原生兼容未确认；Docker 可选；Python 3.11.5+/uv；LLM API 计费或本地 Ollama；硬件未确认。 | 与现有自动化/知识库工具需核对；可补充资讯采集与简报，不替代文档处理、工程审查或代码代理。 |
| 8 | [affaan-m/ECC](https://github.com/affaan-m/ECC) | 910 | 328973 | 为 Claude Code、Codex 等代理提供技能、记忆、安全与审查工作流的增强层。 | 值得配置：与现有 Claude Code/Codex 直接相关，能补强计划、测试、审查、记忆和自动化；安装会改 hooks/技能，建议先小范围试用并审查脚本。 | Windows 原生可用（PowerShell）；Node 18+、Git、Claude Code 2.1+；Pro 私有仓库 $19/席/月；模型调用另计；硬件未确认。 | 与已有 Claude Code/Codex 技能、hooks 和配置重叠，需核对避免重复叠加；可作为审查与记忆流程补充。 |
| 9 | [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | 469 | 61290 | 混合规则与LLM的代码审查CLI，支持行级评论和代理插件接入。 | 值得配置：直接面向工程审查，支持Windows及Codex、Claude Code接入，可补强Diff审查与扫描；需先核对已有审查插件和模型费用。 | Windows/macOS/Linux，需Git≥2.41；npm全局安装。需自配LLM或委派宿主模型，费用取决于所选API；硬件未确认。 | 与Codex、Claude Code现有审查能力部分重叠，需核对既有审查流程与规则配置。 |
| 10 | [obra/superpowers](https://github.com/obra/superpowers) | 451 | 343743 | 编码代理的技能与方法论框架，规范需求拆解、计划与TDD流程。 | 可观望：可为Claude Code、Codex、Pi提供从需求到TDD的流程约束；但偏软件开发，不直接服务办公文档或知识库，建议先小范围试用。 | Shell技能包，按宿主分别安装；Windows原生兼容性未确认。依赖现有代理模型，本身无独立模型，API费用与硬件未确认。 | 与Claude Code、Codex、Pi现有技能/工作流机制重叠；需核对已装技能后再评估补充价值。 |

在 Codex 里问：今天有哪些值得配置的 AI 仓库？或：评估第 3 个仓库是否适合我的电脑。由你决定哪些要配置。

## 证据与采集范围
- [stablyai/orca README](https://github.com/stablyai/orca#readme)；最近推送 2026-12-26T02:17:38Z；许可证 MIT
- [ccch1mneyyy/dsh-Go README](https://github.com/ccch1mneyyy/dsh-Go#readme)；最近推送 2026-12-24T19:10:15Z；许可证 AGPL-3.0
- [nextlevelbuilder/ui-ux-pro-max-skill README](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill#readme)；最近推送 2026-12-26T01:07:16Z；许可证 MIT
- [kalil0321/reverse-api-engineer README](https://github.com/kalil0321/reverse-api-engineer#readme)；最近推送 2026-12-25T23:09:28Z；许可证 MIT
- [pingdotgg/t3code README](https://github.com/pingdotgg/t3code#readme)；最近推送 2026-12-26T02:18:21Z；许可证 MIT
- [future-agi/future-agi README](https://github.com/future-agi/future-agi#readme)；最近推送 2026-12-26T02:17:46Z；许可证 Apache-2.0
- [Thysrael/Horizon README](https://github.com/Thysrael/Horizon#readme)；最近推送 2026-12-25T23:24:58Z；许可证 MIT
- [affaan-m/ECC README](https://github.com/affaan-m/ECC#readme)；最近推送 2026-12-23T12:51:01Z；许可证 MIT
- [alibaba/open-code-review README](https://github.com/alibaba/open-code-review#readme)；最近推送 2026-12-25T15:47:01Z；许可证 Apache-2.0
- [obra/superpowers README](https://github.com/obra/superpowers#readme)；最近推送 2026-12-25T21:18:50Z；许可证 MIT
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
