# 值得配置吗？AI 仓库每日 Top 10 · 2026-12-25

采集时间：2026-12-25T02:32:21.665Z。每日综合榜及 9 个语言榜采样，AI 相关性依据仓库介绍及 topics；去重后按今日新增 Stars 降序取前十。
排序依据为 GitHub Trending 报告的今日新增 Stars；不是总 Stars，也不是全 GitHub 的穷尽排名。建议是基于 README 的初评，未经本机安装验证。

| 排名 | 仓库 | 今日新增 Stars | 总 Stars | 功能简介 | 是否值得配置 | Windows / 成本与前置条件 | 与现有工具的关系 |
| ---: | :--- | ---: | ---: | :--- | :--- | :--- | :--- |
| 1 | [stablyai/orca](https://github.com/stablyai/orca) | 3035 | 211066 | 编排 Claude Code、Codex 等代理的桌面与远程工作台 | 值得配置：与现有 Codex、Claude Code 直接互补，适合工程审查、并行任务与自动化；建议先小范围验证权限、成本与稳定性。 | 提供 Windows 原生 exe；需自备 Claude Code/Codex 订阅或 API，费用未确认；硬件要求未确认；远程与移动端配置未确认。 | 与 Claude Code、Codex、Pi Agent 的编排能力重叠，补充多代理工作树、Diff 审查和自动化；需核对已有配置。 |
| 2 | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 1251 | 170191 | 为 AI 代理提供 UI/UX 设计规则与设计系统生成技能 | 不建议配置：用户重点在办公文档、工程审查、知识库和自动化，此技能主要服务前端界面设计，收益有限，且会增加技能维护面。 | 需 Python 3.x；通过 npm CLI 或插件安装；搜索脚本称无网络调用；宿主模型 API 费用未确认；Windows 兼容性未确认。 | 与 Claude Code、Codex 的技能机制重叠；仅补充 UI/UX 设计，和办公文档、工程审查、知识库关联弱；需核对已有技能。 |
| 3 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 1051 | 111094 | 统一调度本机 Claude Code、Codex、Pi 等编码代理的桌面/网页/手机控制台。 | 可观望：已用多种代理时，可统一线程、权限审批、Git 工作树与远程操作；但核心偏编码，是否需额外控制面及远程审批需先核对现有工作流。 | Windows 原生桌面版（winget/scoop）或 PowerShell；需先安装并登录 Claude Code、Codex、Pi 等代理；底层订阅或 API 费用、硬件要求未确认。 | 与 Codex、Claude Code、Pi 的客户端及代理会话管理重叠；是否用其统一调度需核对已有配置。 |
| 4 | [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) | 986 | 10140 | 将网站实际使用的接口逆向为带类型的 API 客户端，支持多种语言。 | 可观望：仅适合缺少官方 API 的网页自动化；会录制 Cookie/令牌，可能涉及站点条款与安全边界，非办公/知识库核心工具，先小范围验证。 | 64 位 Windows、Python 3.11+；代理模式需 Node 20.19+ 与 Chrome/Playwright，手动模式用 Chrome；依赖已配置的 Claude/Codex 等模型，API 费用未确认。 | 可作为 Codex/Claude Code 技能调用；与现有浏览器自动化或抓取脚本可能重叠，需核对已有配置。 |
| 5 | [affaan-m/ECC](https://github.com/affaan-m/ECC) | 530 | 328196 | 为编码代理提供规划、审查、记忆、技能与安全钩子的工作流框架。 | 可观望：与 Claude Code、Codex 直接相关，可补充工程审查和记忆流程；但会写入插件与 hooks，且跨多工具配置复杂，需先核对现有环境与权限。 | Windows 有 PowerShell 引导；需 Node.js 18+、Git，Claude Code 路径需 2.1+；MIT 开源，Pro 私有仓库托管 19 美元/席/月起；模型/API 费用未确认。 | 可能与现有 Claude Code/Codex 技能、记忆、审查和自动化配置重叠，需核对已有配置。 |
| 6 | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 458 | 130632 | 为编码代理提供界面设计审查、优化命令和规则检测。 | 可观望：主要面向网页/UI 设计与无障碍检查，和办公文档、工程审查、知识库关联较弱；仅当常产出 HTML 界面或报告时再评估。 | 用 npx 安装需 Node；检测器为自包含二进制，文档称无需 LLM/API key；Codex 等需批准 hook；Windows 支持未确认。 | 与现有编码代理的技能/审查能力可能重叠，需核对；不替代文档与工程审查工具。 |
| 7 | [obra/superpowers](https://github.com/obra/superpowers) | 454 | 343353 | 面向编码代理的技能框架与软件开发方法论。 | 值得配置：明确支持 Codex、Claude Code、Pi，可补充需求拆解、计划、TDD 与子代理审查流程；对办公文档和知识库帮助有限。 | 以现有 Claude Code/Codex/Pi 为载体；Windows 原生兼容性未确认；是否产生额外 API 费用未说明。 | 与现有编码代理的规划、测试和审查流程可能重叠，需核对已有配置。 |
| 8 | [hacksider/Deep-Live-Cam](https://github.com/hacksider/Deep-Live-Cam) | 450 | 101985 | 基于单张图片的实时换脸与视频深度伪造工具。 | 不建议配置：与办公文档、工程审查、知识库和自动化工作流无直接关系，且涉及换脸滥用与合规风险，不匹配当前目标。 | Windows 可原生运行，需 Python、ffmpeg 和约300MB模型；GPU可选；有付费预构建版，AGPL-3.0。 | 与现有办公、工程审查、知识库和自动化链路基本无重叠。 |
| 9 | [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | 444 | 60887 | 结合确定性规则与 LLM 的代码审查 CLI，支持逐行评论和整文件扫描。 | 值得配置：你已用 Codex 与 Claude Code 做工程审查；该工具支持两者插件与委派模式，规则化流程可补足审查覆盖和定位稳定性，Windows 可直接运行。 | Windows 原生可用；需 Git≥2.41 和 Node/npm；默认自配 LLM，也可用宿主代理委派；API 费用取决于供应商，硬件未确认。 | 与 Codex/Claude Code 的审查能力重叠；需核对现有审查配置，规则化分块和整文件扫描可作补充。 |
| 10 | [earendil-works/pi](https://github.com/earendil-works/pi) | 422 | 129433 | 可扩展的 AI 编码代理 CLI 与工具包，含 TUI、SDK 和多模型 API。 | 可观望：你已使用 Pi Agent，若为同一项目则无需重复配置；其 SDK/RPC 对自动化有补充价值，但无内置权限隔离，需核对版本与沙箱方案。 | Windows 有安装脚本，需 Node.js≥22.19；模型可用订阅或 API 密钥，费用未确认；无内置权限系统，需自行容器/沙箱，硬件未确认。 | 与所用 Pi Agent 高度重合；需核对是否同一项目或版本，SDK 与 RPC 可补充自动化。 |

在 Codex 里问：今天有哪些值得配置的 AI 仓库？或：评估第 3 个仓库是否适合我的电脑。由你决定哪些要配置。

## 证据与采集范围
- [stablyai/orca README](https://github.com/stablyai/orca#readme)；最近推送 2026-12-25T02:31:23Z；许可证 MIT
- [nextlevelbuilder/ui-ux-pro-max-skill README](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill#readme)；最近推送 2026-12-25T01:04:52Z；许可证 MIT
- [pingdotgg/t3code README](https://github.com/pingdotgg/t3code#readme)；最近推送 2026-12-25T02:29:25Z；许可证 MIT
- [kalil0321/reverse-api-engineer README](https://github.com/kalil0321/reverse-api-engineer#readme)；最近推送 2026-12-24T21:03:44Z；许可证 MIT
- [affaan-m/ECC README](https://github.com/affaan-m/ECC#readme)；最近推送 2026-12-23T12:51:01Z；许可证 MIT
- [pbakaus/impeccable README](https://github.com/pbakaus/impeccable#readme)；最近推送 2026-12-25T01:55:28Z；许可证 Apache-2.0
- [obra/superpowers README](https://github.com/obra/superpowers#readme)；最近推送 2026-12-24T02:10:43Z；许可证 MIT
- [hacksider/Deep-Live-Cam README](https://github.com/hacksider/Deep-Live-Cam#readme)；最近推送 2026-12-20T02:03:05Z；许可证 AGPL-3.0
- [alibaba/open-code-review README](https://github.com/alibaba/open-code-review#readme)；最近推送 2026-12-24T13:13:27Z；许可证 Apache-2.0
- [earendil-works/pi README](https://github.com/earendil-works/pi#readme)；最近推送 2026-12-25T01:30:28Z；许可证 MIT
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
