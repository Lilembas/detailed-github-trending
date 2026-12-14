# 🌟 GitHub Trending 概览

> 数据更新于：2026-12-14

---

## 🔍 项目详情

### 1. [obra/superpowers](https://github.com/obra/superpowers)
- 📅 **创建日期**：2025-10-09  
- 🔄 **最近更新**：2026-12-14  
- ⭐ **Stars**：205,477（日 +0｜周 +0｜月 +0）  
- 📝 **描述**：An agentic skills framework & software development methodology that works.  

<details>
<summary><b>📈 Star 与 Commit 历史趋势</b></summary>

![superpowers Star and Commit Trend](charts/obra_superpowers_trend.png)

> *橙色：累计 Stars｜蓝色：累计 Commits（次 Y 轴）*

</details>

<details>
<summary><b>📄 README 摘要</b></summary>

## 1. 项目做什么

**Superpowers 是一套面向 AI 编程代理的完整软件开发方法论**，由一组可组合的“技能（Skills）”和启动引导指令组成。它不是传统意义上的业务应用或开发框架，而是作为 Claude Code、Codex、Cursor、Gemini CLI 等编程代理的插件运行。

它的核心目标是让编程代理不要收到需求后立即写代码，而是遵循一套可重复、可验证的工程流程：

1. 通过提问澄清真实需求、动机和边界。
2. 将理解整理成设计文档，供用户确认。
3. 在设计获批后生成详细实施计划，包括具体文件路径和验证步骤。
4. 在独立 Git Worktree 和新分支中执行开发。
5. 强制采用测试驱动开发，即 **RED → GREEN → REFACTOR**。
6. 通过子代理或当前会话逐项实施，并进行代码审查。
7. 验证测试、合并或创建 PR、清理分支和 Worktree。

这些技能会自动触发，并被定义为强制工作流而非可选建议。因此，代理通常可以在用户确认计划后，按既定方案自主工作较长时间，而不轻易偏离目标。

## 2. 关键功能

- **自动技能引导**
  - `using-superpowers` 技能负责在会话开始时引导代理加载相关技能。
  - 代理在执行任务前会检查是否应调用对应技能。
  - 多个平台通过 `SessionStart` Hook、请求注入或原生扩展机制完成引导。

- **需求澄清与设计**
  - `brainstorming` 技能通过连续提问明确用户真正想解决的问题。
  - 代理会复述自己的理解，允许用户纠正。
  - 小改动生成简短设计文档，大型项目生成可据此制定计划的正式设计文档。

- **结构化实施计划**
  - `writing-plans` 将设计拆成粒度较小、可独立验证的任务。
  - 每项任务都包含准确文件路径、实施步骤和验证方式。

- **隔离式开发环境**
  - `using-git-worktrees` 在新分支和独立 Worktree 中工作。
  - 开始前执行项目初始化，并确认测试基线干净。
  - 可减少对主工作区及其他并行任务的影响。

- **两种计划执行模式**
  - `subagent-driven-development`：每个任务交给新的子代理执行，并在任务后分别审查，较为严格。
  - `executing-plans`：由当前会话依次完成全部任务，最后统一审查，成本较低。
  - 还支持 `dispatching-parallel-agents` 进行并行代理协作。

- **强制测试驱动开发**
  - `test-driven-development` 要求先写失败测试并确认失败，再写最少代码使其通过，最后重构和提交。
  - 测试先于实现，删除在测试之前编写的代码。
  - 附带编写高质量测试的参考指南。

- **系统化调试与完成前验证**
  - `systematic-debugging` 提供四阶段根因分析流程，并包含根因追踪、纵深防御和基于条件等待等方法。
  - `verification-before-completion` 要求在宣布问题解决前提供实际验证证据。

- **代码审查与反馈处理**
  - `requesting-code-review` 按严重程度报告问题，重大问题会阻止继续推进。
  - `receiving-code-review` 用于规范处理审查意见。
  - `subagent-driven-development` 中的审查同时关注规格符合度和代码质量。

- **分支收尾流程**
  - `finishing-a-development-branch` 会重新验证测试，并提供合并、创建 PR 或保留分支等选项。
  - 随后清理 Worktree，避免遗留开发环境。

- **会话故障诊断**
  - `diagnosing-superpowers` 可以分析技能误触发、未触发、代理偏离计划、重复工作或异常消耗 Token 等问题。
  - 它会读取会话记录并给出行级证据。
  - 还可导出去敏后的诊断包，供提交 Bug 报告使用。

- **技能扩展与元开发**
  - `writing-skills` 用于按照项目规范创建和测试新技能。
  - `writing-good-tests`、根因分析等配套文档使技能体系可继续扩展。

- **广泛的编程代理兼容性**
  支持的宿主包括：
  - Claude Code
  - Antigravity
  - Codex App / Codex CLI
  - Cursor
  - Devin CLI
  - Factory Droid
  - Gemini CLI
  - GitHub Copilot CLI
  - Grok Build CLI
  - Kimi Code
  - OpenCode
  - Pi
  - Qwen Code
  - Hermes Agent
  - Muse

  各宿主需要分别安装，既可通过官方或第三方插件市场安装，也可直接从 GitHub 仓库安装。不同平台提供的命令、插件机制和 Hook 能力不同，因此安装流程不统一。

- **隐私友好且可关闭的遥测**
  - 可选的视觉辅助功能会从网站加载 Prime Radiant 标识及 Superpowers 版本号。
  - 不包含项目内容、提示词或点击行为。
  - 可通过 `SUPERPOWERS_DISABLE_TELEMETRY`、`DISABLE_TELEMETRY` 或 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` 关闭。

- **开放的协作与质量保障**
  - 提供 Discord 社区、GitHub Issues 和版本发布订阅渠道。
  - 技能行为通过 Quorum 评测框架验证，插件基础设施也有独立测试。
  - 项目采用 MIT License。

## 3. 技术栈

- **核心形态：AI 编程代理插件与技能包**
  - 不是独立运行的 SaaS、Web 应用或后端服务。
  - 通过插件市场、插件包、扩展或宿主专用安装方式部署到不同编程代理中。

- **技能与指令层：Markdown 文档**
  - 核心技能以类似 `skills/<skill-name>/SKILL.md` 的结构组织。
  - 技能由自然语言指令、触发条件、流程步骤和参考文档组成。
  - `using-superpowers` 承担启动引导，各技能按任务上下文自动组合。

- **宿主集成层**
  - 使用各平台提供的插件市场、原生插件、扩展和 Hook API。
  - 典型机制包括 `SessionStart` Hook、启动时请求注入、上下文压缩后重新注入引导等。
  - 部分宿主的子代理和任务列表能力需要额外 companion package。

- **任务编排层**
  - 使用子代理驱动、当前会话内执行、并行代理等编排模式。
  - 依赖 Git 分支和 Git Worktree 实现隔离开发与并行工作。

- **脚本与配置**
  - 包含 Shell 脚本，例如用于版本更新的 `scripts/bump-version.sh`。
  - 使用 `.version-bump.json` 等 JSON 配置跟踪版本。
  - 通过环境变量控制遥测等可选行为。

- **测试与评测工具链**
  - 技能行为测试使用 `superpowers-evals` 中的 **Quorum eval harness**，仓库内对应 `evals/` 目录。
  - 插件基础设施测试位于 `tests/`。
  - 测试可通过相应的 `run-*.sh` 脚本或 `npm test` 执行，说明 Node.js/npm 至少用于测试工具链。

- **分发方式**
  - 支持官方市场、社区市场和 GitHub 仓库直装。
  - Pi 使用 Git 包安装；部分平台使用插件安装命令。
  - Muse 等平台还提供本地目录安装、审批和更新命令。

- **实现语言与框架**
  - README 没有披露 Superpowers 核心实现所使用的主要编程语言，也没有说明存在独立后端、数据库或 Web 框架。
  - 从公开结构看，其核心技术是 **Markdown 技能定义 + 宿主插件/Hook 集成 + Git 工作流 + 子代理编排**，而不是传统应用技术栈。

</details>

---

### 2. [anthropics/skills](https://github.com/anthropics/skills)
- 📅 **创建日期**：2025-09-22  
- 🔄 **最近更新**：2026-12-14  
- ⭐ **Stars**：113,853（日 +0｜周 +0｜月 +0）  
- 📝 **描述**：Public repository for Agent Skills  

<details>
<summary><b>📈 Star 与 Commit 历史趋势</b></summary>

![skills Star and Commit Trend](charts/anthropics_skills_trend.png)

> *橙色：累计 Stars｜蓝色：累计 Commits（次 Y 轴）*

</details>

<details>
<summary><b>📄 README 摘要</b></summary>

## 1. 这个项目是做什么的？

这是 Anthropic 官方维护的 **Claude Skills 示例与规范仓库**，用于展示 Claude 的 Skills（技能）系统能够实现哪些能力。

Skills 是一组可被 Claude **动态加载**的目录，其中可以包含：

- 任务说明与操作指南
- 可执行脚本
- 示例、模板及其他资源

其目标是让 Claude 按照可复用、标准化的方式完成特定任务，例如：

- 按企业品牌规范创建文档
- 按组织内部流程分析数据
- 自动化个人或团队工作
- 创作艺术、音乐和设计内容
- 测试 Web 应用、生成 MCP 服务器
- 处理通信、品牌和企业工作流

仓库既提供教学和演示性质的示例，也开放了 Claude 文档功能背后的较复杂实现，包括：

- `skills/docx`
- `skills/pdf`
- `skills/pptx`
- `skills/xlsx`

这些文档技能可直接作为复杂 Skill 的参考实现。

## 2. 关键功能与特点

### 技能分类丰富

仓库中的示例覆盖多个领域：

- **创意与设计**：艺术、音乐、设计等
- **开发与技术**：Web 应用测试、MCP 服务器生成等
- **企业与通信**：企业沟通、品牌管理、内部工作流等
- **文档处理**：Word、PDF、PowerPoint、Excel 的创建与编辑

### 标准化 Skill 结构

每个 Skill 都是一个独立目录，核心文件为 `SKILL.md`，包含：

- YAML frontmatter
  - `name`：唯一技能名称，通常使用小写字母和连字符
  - `description`：说明技能用途及适用场景
- Markdown 格式的详细指令
- 使用示例
- 最佳实践或约束指南

Skill 目录还可以按需加入脚本、模板和资源文件。

### 支持创建自定义 Skill

仓库提供：

- `./template`：Skill 模板，可作为新技能的基础
- `./spec`：Agent Skills 规范
- `./skills`：完整示例集合

最简 Skill 结构如下：

```markdown
---
name: my-skill-name
description: A clear description of what this skill does and when to use it
---

# My Skill Name

[Claude 激活技能后需要遵循的指令]

## Examples
- Example usage 1
- Example usage 2

## Guidelines
- Guideline 1
- Guideline 2
```

### 支持多个 Claude 使用入口

- **Claude Code**
  - 可将仓库注册为插件市场：
    ```bash
    /plugin marketplace add anthropics/skills
    ```
  - 支持安装 `document-skills` 和 `example-skills` 两组插件
  - 安装后可直接通过自然语言调用，例如让 Claude 使用 PDF Skill 提取 PDF 表单字段
- **Claude.ai**
  - 仓库中的示例技能已面向付费方案开放
  - 也支持上传自定义 Skill
- **Claude API**
  - 可调用 Anthropic 预置技能
  - 支持通过 Skills API 上传和管理自定义技能

### 面向生产场景的文档技能参考

`docx`、`pdf`、`pptx` 和 `xlsx` 技能不仅用于演示，还来源于 Claude 文档创建与编辑功能，适合研究较复杂、较成熟的 Skill 设计方式。

### 开放规范与生态扩展

- 遵循 Agent Skills 标准
- 可通过 `skills.sh` 浏览和发现技能
- 支持合作伙伴提供技能，README 中列出了 Notion Skills
- 仓库中许多技能采用 **Apache 2.0** 许可证

### 明确的演示免责声明

仓库强调这些 Skill 主要用于**演示和教育**：

- Claude 实际呈现的行为可能与示例描述不同
- 在用于关键业务前，应在自身环境中充分测试
- 不应直接假设示例技能可以无验证地投入生产

## 3. 技术栈

### 核心格式与标准

- **Agent Skills 规范**
- **Markdown**：编写 `SKILL.md` 中的说明、示例和规则
- **YAML frontmatter**：保存 `name`、`description` 等元数据
- **目录式封装**：每个 Skill 使用独立文件夹，并可附带脚本和资源

### 运行环境与集成

- **Claude Code**：通过插件市场机制安装和调用
- **Claude.ai**：直接使用或上传 Skill
- **Claude API**：通过 Skills API 集成预置及自定义技能
- **skills.sh**：技能发现与浏览平台

### 涉及的文件与协议类型

- DOCX
- PDF
- PPTX
- XLSX
- MCP（Model Context Protocol）服务器生成示例

### 语言与框架说明

README 没有指定该仓库的统一编程语言、构建系统或后端框架。其主体是面向 Claude 的 Markdown/YAML 技能定义；目录中虽然可以包含脚本，且部分技能涉及 MCP，但具体脚本语言需查看各个 Skill 目录才能确定。

</details>

---

### 3. [koala73/worldmonitor](https://github.com/koala73/worldmonitor)
- 📅 **创建日期**：2026-01-08  
- 🔄 **最近更新**：2026-12-14  
- ⭐ **Stars**：61,441（日 +0｜周 +0｜月 +0）  
- 📝 **描述**：Open-source real-time global intelligence dashboard, REST API, and MCP server — live geopolitics, conflicts, shipping chokepoints, markets, and country risk.  

<details>
<summary><b>📈 Star 与 Commit 历史趋势</b></summary>

![worldmonitor Star and Commit Trend](charts/koala73_worldmonitor_trend.png)

> *橙色：累计 Stars｜蓝色：累计 Commits（次 Y 轴）*

</details>

<details>
<summary><b>📄 README 摘要</b></summary>

## 1. 项目做什么？

**World Monitor** 是一个实时全球情报与态势感知仪表盘，将以下能力整合到统一界面中：

- **AI 新闻聚合**：汇集全球及区域新闻源，并自动生成新闻简报。
- **地缘政治监控**：跟踪冲突、军事活动、升级信号、国家风险和基础设施变化。
- **跨领域分析**：关联军事、经济、灾害、金融、能源和社会事件，识别可能相互影响的趋势。
- **金融与市场观察**：监控股票交易所、大宗商品、加密资产及综合市场指标。
- **多形态使用方式**：
  - Web 应用；
  - Windows、macOS、Linux 桌面应用；
  - 终端仪表盘和 CLI；
  - REST API、MCP Server；
  - Python、Ruby、Go 等语言 SDK。
- **多站点版本**：基于同一代码库提供 `world`、`tech`、`finance`、`commodity`、`happy`、`energy` 六种垂直版本。
- **自托管与本地运行**：可通过 Docker 一键部署完整服务栈，也可使用 Ollama 在本地运行 AI 能力。
- **官方站点**：正式站点为 [worldmonitor.app](https://www.worldmonitor.app)，README 明确要求不要将 fork 宣称为官方站点。

项目源代码采用 **AGPL-3.0-only** 许可；符合 AGPL 条款时可进行自托管、修改及商业使用，私有专有源码或官方品牌使用权则需另行授权。

## 2. 关键功能

### 情报与数据分析

- **精选新闻源**：覆盖全球和区域类别，并通过 AI 汇总为可快速阅读的简报。
- **跨流关联**：汇聚军事、经济、灾害和局势升级等信号，帮助发现跨事件关联。
- **国家不稳定指数（CII）**：
  - 提供实时 CII v14 分数；
  - 展示风险等级区间；
  - 展示约 24 小时的变化趋势；
  - 当前覆盖 31 个 Tier-1 国家。
- **金融雷达**：跟踪股票市场、商品、加密货币和市场综合指标。
- **专项面板**：各垂直版本提供大量领域专用面板，而不只是通用新闻列表。
- **数据源目录**：公开数据提供方、源等级、许可状态、采集方式及新鲜度跟踪方式。

### 可视化与交互

- **双地图引擎**：
  - 基于 `globe.gl + Three.js` 的 3D 地球；
  - 基于 `deck.gl + MapLibre GL` 的 WebGL 平面地图；
  - 两者共享统一的地图图层目录。
- **终端仪表盘**可在 Shell 中展示：
  - 世界地图；
  - 新闻与市场；
  - 冲突和军事飞行；
  - 网络安全与气候信息；
  - 预测市场和实时电视。
- 终端界面支持鼠标操作和多种配色主题，且无需 API Key。

### AI、版本与桌面支持

- **本地 AI**：可通过 Ollama 运行，无需依赖外部 AI API Key；具体新闻源或专业数据源仍可能需要独立凭据。
- **统一多版本架构**：World、Tech、Finance、Commodity、Happy、Energy 版本共享代码和发布流程。
- **原生桌面应用**：基于 Tauri 2，支持 Windows、macOS Apple Silicon、macOS Intel，以及 Linux x64/ARM64 AppImage。
- 桌面端使用同一套二进制程序，可在应用内切换不同站点版本。
- **多语言界面**：支持本地语言内容源和从右到左（RTL）布局。

### CLI、API、SDK 与智能体接入

- **官方 CLI / npm 包**：
  - `npx worldmonitor` 直接启动终端仪表盘；
  - `npm install -g worldmonitor` 或 `brew install worldmonitor` 全局安装；
  - `worldmonitor tools` 可列出 MCP 工具，无需 Key；
  - 支持类似 `worldmonitor risk IR --api-key wm_xxx` 的命令。
- **MCP Server**：
  - 地址为 `https://worldmonitor.app/mcp`；
  - 使用 Streamable HTTP；
  - `tools/list` 公开可用；
  - `tools/call` 使用 `X-WorldMonitor-Key` 或 OAuth 认证；
  - 支持 Agent Skills 扩展及 `skill://…` 资源读取。
- **REST API**：基础地址为 `https://api.worldmonitor.app`，并提供 OpenAPI 规范。
- **SDK**：提供零依赖的 Python、Ruby、Go 客户端；README 还列出了 npm、RubyGems、Go Modules、Cargo、PyPI 和 Homebrew 等安装渠道。
- **智能体生态**：
  - 提供 `llms.txt`、Agent Skills Manifest 和 API Catalog；
  - 支持 Google Antigravity 插件；
  - 准备 Gemini Custom Apps 与 Connected Apps 的 OAuth 接入。

### 部署、发布与支持

- **Docker 一键自托管**：
  - 安装脚本会克隆或复用仓库；
  - 自动生成所需密钥；
  - 启动仪表盘、Redis、AIS Relay 等服务；
  - 可初始化公共种子数据；
  - 默认访问 `localhost:3000`；
  - 支持 `--dir`、`--port`、`--no-seed`、`--no-build` 参数。
- 应用核心功能可在没有环境变量时启动，特定数据源凭据为可选项。
- 部署方式包括 **Vercel、Docker 和静态托管**。
- 所有站点版本、桌面程序和 npm 包统一从同一代码库及发布流程构建，当前均标记为稳定。
- 航空数据由 **Wingbits ADS-B** 服务提供；Web 应用和 API 由 Vercel 托管支持。

## 3. 技术栈

| 分类 | 技术 |
|---|---|
| **前端** | Vanilla TypeScript、Vite、globe.gl、Three.js、deck.gl、MapLibre GL |
| **桌面端** | Tauri 2、Rust、Node.js Sidecar |
| **AI / ML** | Ollama、OpenRouter、Transformers.js（浏览器端） |
| **API 契约** | Protocol Buffers、sebuf HTTP 注解、REST/OpenAPI、MCP Streamable HTTP |
| **部署与交付** | Vercel Edge Functions、Railway Relay、Docker、Tauri、PWA、静态托管 |
| **缓存与离线能力** | Redis（Upstash）、三级缓存、CDN、Service Worker |
| **开发运行时** | Node.js 24（由 `.nvmrc` 固定版本）、npm |
| **数据基础设施** | Redis、AIS Relay、实时数据源聚合与新鲜度跟踪 |
| **分发渠道** | npm、PyPI、RubyGems、Go Modules、Cargo、Homebrew，以及 Windows/macOS/Linux 桌面安装包 |
| **CLI 与 SDK** | TypeScript/Node.js CLI；Python、Ruby、Go 等零依赖 SDK |
| **开发命令** | `npm install`、`npm run dev`、`npm run typecheck`、`npm run build:full` |

</details>

---

### 4. [unslothai/unsloth](https://github.com/unslothai/unsloth)
- 📅 **创建日期**：2023-11-29  
- 🔄 **最近更新**：2026-12-14  
- ⭐ **Stars**：57,727（日 +0｜周 +0｜月 +0）  
- 📝 **描述**：Local UI to run and train LLMs and diffusion models. Supports GGUF, MLX, Qwen4, DeepSeek-V4.1, MiniMax-H3, Gemma 4, FLUX and more.  

<details>
<summary><b>📈 Star 与 Commit 历史趋势</b></summary>

![unsloth Star and Commit Trend](charts/unslothai_unsloth_trend.png)

> *橙色：累计 Stars｜蓝色：累计 Commits（次 Y 轴）*

</details>

<details>
<summary><b>📄 README 摘要</b></summary>

## 1. 项目做什么

**Unsloth** 是一个面向本地 AI 的桌面应用与开发平台，用于在个人电脑或服务器上**运行、训练、微调并部署各类 AI 模型**。项目强调让模型可以在本地环境中完成推理、训练、智能体协作、文件与桌面操作，以及 Web/API 服务。

项目提供三种使用形态：

- **Unsloth Desktop**：面向 Windows、macOS 和 Linux 的原生桌面应用，适合希望通过图形界面使用本地模型的用户。
- **Unsloth Studio**：基于浏览器的 Web UI，可进行模型运行、训练、数据集制作和部署，并支持局域网或公网访问。
- **Unsloth Core**：代码库版本，可通过 Python 环境集成到脚本、Notebook 或自动化工作流中。

典型工作流是：准备数据集或加载已有模型 → 微调/强化学习训练 → 导出为 GGUF、NVFP4、FP8 等格式 → 在 Desktop、Studio、命令行、智能体或 API 中运行。

---

## 2. 关键功能

### 模型运行与训练

- 支持运行和训练：
  - 大语言模型（LLM）
  - MLX 与 GGUF 模型
  - 扩散模型、图像和视频多模态模型
  - 决策模型
  - Embedding 模型
  - TTS、音频模型
- README 中列出的模型示例包括 Qwen、GLM、Kimi、MiniMax、DeepSeek、Gemma 等系列。
- 支持多 GPU，以及 NVIDIA、AMD、Intel GPU、普通 CPU 和 Vulkan 后端。
- 微调支持 LoRA、QLoRA、全量微调、预训练、监督微调、强化学习、GRPO、DPO 和 FP8。
- 官方宣称其训练速度最高可提升约 **2 倍**，同时减少约 **70% 的显存占用**，且不损失精度。

### 智能体、工具与计算机操作

- **Unsloth Start** 可用一条命令把 Claude Code、Codex 等智能体连接到本地模型：
  ```bash
  unsloth start claude --model unsloth/Qwen4-35B-A3B-GGUF:UD-IQ4_XS
  ```
- 支持的智能体或开发工具包括：
  - Claude Code
  - OpenAI Codex
  - Visual Studio Code
  - DeepSeek Harness
  - OpenCode
  - Hermes Agent
  - Pi
  - OpenClaw
- 支持 MCP、工具调用和代码执行。
- Claude Code 可使用 Bash、Read、Edit、Write 等本地工具。
- `--lean` 模式使用更短的上下文和说明，适合日常代码修改；Codex Lean 模式要求 Codex 0.147.0 或更高版本。

### 浏览器、桌面与文件操作

- 可让本地模型：
  - 编辑桌面应用
  - 修改文件和网站
  - 自动填写表单
  - 读取 PDF
- 提供沙箱机制，可限制模型执行命令时能够访问的文件范围。
- 支持私有且不限次数的 Web 搜索、深度研究、RAG 和自动上下文压缩。

### 图像、视频与多模态

- 支持图像和视频扩散模型以及多模态模型。
- 支持视觉模型训练，并提供 Qwen3.5 Vision、Gemma 4、Qwen-Image 等相关示例。
- 提供 Orpheus-TTS 等语音模型训练 Notebook。

### 部署与服务化

- 可导出或部署为：
  - GGUF
  - NVFP4
  - FP8
  - 其他模型格式
- 提供 OpenAI 兼容 API，便于现有客户端或云服务连接本地模型。
- 支持：
  - 局域网访问
  - 通过 Cloudflare Tunnel 建立安全公网 HTTPS 地址
  - nginx、Caddy、Cloudflare Named Tunnel 等反向代理
  - 自定义域名和自签名/正式 SSL 证书
  - HTTP 与 HTTPS 启动模式
- 对外开放服务时可配置管理员密码，支持无交互启动及密码重置。
- Studio 默认启用服务端工具，在公网暴露时应注意安全，或使用 `--disable-tools` 关闭。

### 数据集与训练资源

- Data Recipes 可从 PDF、CSV、DOCX 等文件构建训练数据集。
- 提供免费的 Colab Notebook，覆盖：
  - 标准微调
  - GRPO 强化学习
  - Embedding
  - TTS
  - 视觉与多模态训练
  - 决策模型
- 同时提供 Kaggle、Colab Notebook 和 Unsloth Studio Notebook。

### 安装与部署方式

- **原生桌面安装包**
  - Windows x64/ARM64：`.exe`
  - macOS：`.dmg`
  - Linux/Ubuntu x64/ARM64：`.deb`
  - Linux：`.AppImage`
- **脚本安装**
  - macOS、Linux、WSL：Shell 脚本
  - Windows：PowerShell 脚本
- **包管理器**
  - Homebrew：`brew install --cask unsloth`
  - Winget：`winget install --id UnslothAI.Unsloth -e`
- **Docker**
  - 通用镜像：`unsloth/unsloth`
  - 仅 Notebook/Core：`unsloth/unsloth:core`
  - AMD/ROCm 镜像：`unsloth/unsloth-rocm`
- 支持开发者版、Nightly 版和实验版源码安装，可通过 Git 拉取 `main` 分支更新。

---

## 3. 技术栈

### 核心开发与运行环境

- **Python**：Unsloth Core 和 Studio 的主要代码运行环境，推荐 Python 3.13，也支持通过 `UNSLOTH_PYTHON` 固定其他版本。
- **PyTorch**：模型训练和推理的核心深度学习框架。
- **torchao**：提供 PyTorch 优化能力；Windows 安装时需先安装，避免依赖解析到旧版本。
- **uv / venv**：用于创建隔离环境和管理 Python 依赖。
- **Jupyter Notebook / Google Colab / Kaggle**：提供交互式训练和免费实验环境。

### 推理与硬件加速后端

- **llama.cpp**：用于 GGUF 模型推理，可选择：
  - Vulkan
  - CPU
  - CUDA
  - ROCm
  - Auto
- **MLX**：用于 Apple Silicon 上的模型运行。
- **CUDA / NVIDIA**：支持 NVIDIA GPU 与多 GPU 配置。
- **ROCm / AMD**：支持 AMD GPU，并提供独立 Docker 镜像。
- **Intel GPU / NPU**：提供对应的安装和硬件适配指南。
- **Vulkan**：作为跨平台 GPU 推理后端，也可用于特定 AMD RDNA 4 显卡。
- 同时支持 CPU-only 部署，并为高核心数主机提供 `UNSLOTH_CPU_THREADS` 线程限制选项。

### 模型与数据类型

- 模型格式：
  - GGUF
  - MLX
  - NVFP4
  - FP8
- 模型类型：
  - LLM
  - 扩散模型
  - 图像/视频多模态模型
  - 决策模型
  - Embedding 模型
  - TTS/音频模型
- 训练范式：
  - LoRA / QLoRA
  - 全量微调
  - 预训练
  - SFT
  - RL / GRPO / DPO

### 客户端与接口

- 原生桌面应用：分别打包为 Windows EXE、macOS DMG、Linux DEB 和 AppImage。
- Web UI：Unsloth Studio。
- 命令行接口：
  - `unsloth studio`
  - `unsloth start`
  - `unsloth studio reset-password`
- **OpenAI 兼容 API**：用于对外提供本地模型服务。
- **MCP**：用于连接智能体工具和外部能力。
- 支持 Claude Code、OpenAI Codex、VS Code、DeepSeek Harness、OpenCode、Hermes、Pi、OpenClaw 等客户端。
- 可连接 ChatGPT/Codex 订阅、Claude 以及其他云模型提供商。

### 网络、部署与数据技术

- **HTTP/HTTPS** 本地服务，支持自定义证书和反向代理。
- **Cloudflare Tunnel** 用于公网安全访问。
- **nginx / Caddy** 支持自定义域名和代理部署。
- **Docker / Docker Compose 风格容器运行**：支持 GPU、主机目录、工作区、Hugging Face 缓存和 Studio 数据卷映射。
- **Hugging Face 缓存**：通过 `~/.cache/huggingface` 目录挂载复用模型与数据缓存。
- 数据输入支持 **PDF、CSV、DOCX** 等格式。
- 安装分发整合了 **Shell、PowerShell、Docker、Homebrew、Winget 和 Git 源码构建**。

</details>

---

### 5. [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)
- 📅 **创建日期**：2026-01-23  
- 🔄 **最近更新**：2026-12-14  
- ⭐ **Stars**：49,649（日 +0｜周 +0｜月 +0）  
- 📝 **描述**：The #1 agentic social search engine. AI agent skill that researches any topic across Reddit, X, YouTube, TikTok, HN, Polymarket & 15+ sources.  

<details>
<summary><b>📈 Star 与 Commit 历史趋势</b></summary>

![last30days-skill Star and Commit Trend](charts/mvanhorn_last30days-skill_trend.png)

> *橙色：累计 Stars｜蓝色：累计 Commits（次 Y 轴）*

</details>

<details>
<summary><b>📄 README 摘要</b></summary>

## 1. 项目做什么

`/last30days` 是一个面向 AI Agent 的“近 30 天社交与实时情报搜索技能”，本质上以 Agent Skill/插件形式安装到 Claude Code、Grok、Codex、Cursor、Copilot、Gemini CLI、OpenClaw 等宿主中。

它的工作方式是：

1. **并行检索多个平台最近 30 天的内容**，覆盖社交媒体、视频网站、开发者社区、预测市场、金融行情、新闻、招聘信息、专利和普通网页。
2. **按真实用户或市场行为进行排序**，主要参考点赞、投票、播放量、评论量、GitHub Stars、PR 活跃度、预测市场赔率及交易量等，而不是依赖编辑推荐或 SEO 排名。
3. **由 AI Agent Judge 筛选和综合内容**，过滤低质量、重复或无关信息，最终生成一份简洁的多来源情报简报。
4. **根据查询对象自动切换分析方式**：
   - 查询人物：近期动态、发言、GitHub 活动、社区评价。
   - 查询公司：招聘信号、专利信号、股票表现、产品方向和市场预期。
   - 查询话题：社区讨论、增长速度、媒体与研究信号。
   - 比较多个产品：生成带实时指标的横向对比表。
   - 发现模式：寻找正在快速增长但尚未成为主流的话题。
5. **强调“搜索人，而不是搜索编辑”**：例如从 Reddit 评论、X 帖子、YouTube 转录、GitHub 提交和招聘页面中拼出某个人或公司最近真正在做什么，这些信息通常不会集中出现在传统搜索引擎结果中。

典型用法包括：

```text
/last30days Peter Steinberger
/last30days Apple
/last30days OpenClaw vs Hermes vs Paperclip
/last30days what's exploding in AI agents?
/last30days Universal Epic Universe
```

项目以“社交相关度”而非“搜索相关度”为核心，目标是回答“最近 30 天真实发生了什么”，并给出可引用、可追溯、带有具体数字的结论。

---

## 2. 关键功能

### 多来源实时检索

项目支持非常广泛的数据源：

- **社交与社区**：Reddit、X/Twitter、Threads、Bluesky、Pinterest、StockTwits、Truth Social、Telegram。
- **视频与短视频**：YouTube、TikTok、Instagram Reels。
- **开发者与技术社区**：Hacker News、GitHub、DEV Community、Juejin、V2EX、arXiv、Techmeme、Digg。
- **金融市场**：Polymarket、Yahoo Finance。
- **商业与消费者信息**：LinkedIn、Meta Ads、Trustpilot、Amazon、DripStack。
- **中文及全球平台**：小红书、掘金、V2EX，以及 Perplexity。
- **公司与组织情报**：公司招聘官网、美国专利申请。
- **本地资料**：Markdown、文本文件，以及通过 `pdftotext` 读取的 PDF。
- **普通网页**：作为编辑报道和博客观点等补充信号。

Reddit、Hacker News、Polymarket、GitHub、专利和部分招聘页面可以零配置使用；X、YouTube、TikTok 等通常由首次运行向导协助配置。部分来源必须提供 API Key、登录会话、Token，或安装配套 CLI/MCP 服务。

### 基于真实参与度的信号排序

排序不只看内容出现时间或搜索关键词，而是综合：

- Reddit 投票和评论热度。
- X 点赞与讨论量。
- YouTube 播放量及完整转录内容。
- TikTok、Instagram 的播放和互动数据。
- Hacker News 分数及评论数。
- GitHub Stars、PR 数量、合并率、Release Notes 和 Issue/Discussion。
- Polymarket 的真实资金赔率、交易量及赔率变化。
- Yahoo Finance 的 30 日股价变化和最大单日波动。
- StockTwits 交易者情绪。
- arXiv、Techmeme 等研究或新闻时效信号。

因此，1,500 次 Reddit 投票的讨论通常会比无人关注的博客文章更具影响力，数百万人观看的 TikTok 也可能比新闻稿更能反映文化热度。

### AI 综合与可引用输出

AI Agent Judge 不只是拼接链接，而是负责：

- 对候选项进行相关性、内容价值和主题命名判断。
- 合并跨平台碎片，形成统一叙述。
- 提取 Reddit、X、YouTube、TikTok、Instagram 中值得引用的句子。
- 为引用附上来源和互动指标，并在需要时翻译。
- 在相关故事下单独显示 Polymarket 赔率及其变动。
- 为上市公司显示 30 日股价、相对 S&P 500 表现和最大单日波动。
- 对话题给出跨来源数字、增长势头标签和可直接执行的追问命令。

### “Secret Signals”提前发现能力

v4 的重点能力是发现企业尚未公开或尚未发布的信息：

- **Patent Secret Signals**：读取公司当月美国专利申请，筛出与公司既有行为不一致、或描述尚未发布产品的申请。
- **Jobs Page Secret Signals**：读取 Workday、Apple、Amazon、Google、Microsoft、Netflix、Oracle 等公司的招聘页面，通过岗位名称和职责推断尚未宣布的团队、产品或研究方向。
- 公司主题会自动解析其官网、股票代码等实体信息；相关查询还可以只输出招聘情报。

### 话题发现模式

在“what’s exploding…”类查询中，工具会：

- 扫描 Reddit 分类页、Hacker News 首页/最佳榜、Digg 榜单及已登录状态下的 X。
- 过滤垃圾内容、重复主题和低价值候选。
- 由 Agent Judge 对主题进行命名和筛选。
- 输出约 5～10 个按增长速度排序的话题。
- 为每个结果提供跨平台指标、势头标签及可继续执行的 `/last30days "<topic>"` 命令。

### 多种实际研究工作流

- **会前人物调查**：汇总近期任职、项目、PR、演讲和社区争议。
- **公司方向调查**：结合招聘、专利、股票、预测市场和新闻判断公司在做什么。
- **产品或工具比较**：并列展示架构、记忆、安全性、适用场景及实时 GitHub 数据。
- **事件与舆情跟踪**：汇总社交讨论、媒体内容和预测市场概率。
- **旅行规划**：查找设施状态、排队时间、停运项目及当地居民反馈。
- **快速学习**：从社区讨论中提炼最佳实践，并生成可直接使用的提示词或工作流。
- **本地资料研究**：将用户自己的文档和 PDF 纳入综合结果。

### 配置、安装与更新

- Claude Code 推荐通过 Marketplace 安装，可自动更新。
- Codex、Cursor、Copilot、Gemini CLI 等 50 多种 Agent Skills 宿主可使用：

```bash
npx skills add mvanhorn/last30days-skill -g
```

- 还支持 Grok 原生插件、Grok Bot、claude.ai Web、Claude Desktop、OpenClaw 等安装方式。
- 可通过命令行参数或 `INCLUDE_SOURCES` 选择来源，例如 `--search xhs`、`--search juejin`、`--search v2ex`、`--search devto`。
- 可通过 `--corpus` 或 `LAST30DAYS_CORPUS_DIRS` 指定本地资料目录。
- 可使用 `--hiring-signals` 只做招聘分析，使用 `--devto-tags` 限定 DEV Community 标签。

---

## 3. 技术栈

### Agent Skill 与插件架构

- 核心运行规范位于 `skills/last30days/SKILL.md`，README 明确将其视为命令行为和安装方式的“唯一事实来源”。
- 基于开放的 **Agent Skills** 规范，可跨不同 AI Agent 宿主运行。
- 支持宿主原生插件清单，包括 Claude Code 插件和 Grok 的 `.grok-plugin/` 体系。
- 支持 `.skill`、`.mcpb` 等技能包格式，以便上传 claude.ai 或安装到 Claude Desktop。
- 配置细节主要放在 `CONFIGURATION.md`，版本信息由 Releases、`CHANGELOG.md` 和 `changelog.d/` 管理。

### AI 与综合层

- 核心不是绑定某一个固定大模型，而是调用宿主中的 AI Agent 执行搜索规划、候选过滤、主题判断和综合写作。
- 支持 Perplexity 的：
  - Controlled Agent API
  - Search API
  - Deep Research
- 使用 **OpenRouter Sonar** 作为 Perplexity 的回退方案。
- README 未指定具体模型、编排框架或核心推理模型。

### 数据接入技术

项目采用“公开 API + 官方 API + 本地 CLI + MCP/浏览器会话 + 登录态搜索”的混合采集架构：

- 官方或平台 API：GitHub、X、Truth Social、Perplexity 等。
- 环境变量凭证：如 `X_BEARER_TOKEN`、`TRUTHSOCIAL_TOKEN`、`SCRAPECREATORS_API_KEY`。
- 本地辅助 CLI：
  - `digg-pp-cli`
  - `arxiv-pp-cli`
  - `techmeme-pp-cli`
  - `yahoo-finance-pp-cli`
  - `trustpilot-pp-cli`
  - `brightdata`
- MCP/浏览器集成：
  - `x-mcp` 浏览器插件
  - `xiaohongshu-mcp` 本地服务
- 本地文档处理：
  - Markdown、纯文本直接读取。
  - PDF 通过 `pdftotext` 转换。
- 多个来源支持公开、免 Key API；需要私有数据时则使用用户自己的凭证、订阅额度或登录会话。

### 安装、分发与更新

- **Node.js/npm 生态**：使用 `npx skills` 完成跨宿主安装和更新。
- **Marketplace 插件体系**：
  - Claude Code Marketplace
  - Grok Build/xAI Marketplace
  - OpenClaw ClawHub
- **包分发**：GitHub Releases 提供 `.skill` 和 `.mcpb` 等下载包。
- **版本与验证**：使用 GitHub Actions 的 `validate.yml` 工作流进行校验。
- **自动更新**：Claude Code 插件缓存会随新版本发布刷新；其他宿主可使用各自的 marketplace/CLI 更新命令。

README 没有明确说明该项目的核心实现语言、Web 后端框架、数据库或前端技术，因此不能确认它是否采用 Python、TypeScript/Node.js 或其他语言作为主要实现；目前能明确识别的是其 **Agent Skill 规范、插件式分发、AI Agent 综合层以及多 API/CLI/MCP 混合采集架构**。

</details>

---

### 6. [jingyaogong/minimind](https://github.com/jingyaogong/minimind)
- 📅 **创建日期**：2024-07-27  
- 🔄 **最近更新**：2026-12-14  
- ⭐ **Stars**：44,538（日 +0｜周 +0｜月 +0）  
- 📝 **描述**：🧠 两小时从 0 训出你的 64M 大模型。Train your own 64M LLM from scratch in 2 hours.  

<details>
<summary><b>📈 Star 与 Commit 历史趋势</b></summary>

![minimind Star and Commit Trend](charts/jingyaogong_minimind_trend.png)

> *橙色：累计 Stars｜蓝色：累计 Commits（次 Y 轴）*

</details>

<details>
<summary><b>📄 README 摘要</b></summary>

# MiniMind 项目 README 摘要

> **项目地址**：https://github.com/jingyaogong/minimind ｜ **许可证**：Apache 2.0（完全免费开源）
> **Slogan**：「大道至简」——用约 3 块钱服务器成本 + 2 小时训练，从 0 亲手训出一个约 64M 参数的超小语言模型。

---

## 一、项目是做什么的

MiniMind 是一个**从零实现的极小语言模型（LLM）训练与全流程复现项目**，同时也是一套面向 LLM 入门者的实践教程。

**核心定位：**

1. **从 0 训练，而非仅做推理/LoRA 微调**：作者认为仅停留在调用 `transformers`/`trl`/`peft` 的十几行抽象接口上，会让人与 LLM 底层机制隔绝，因此强调"用乐高自己拼飞机"——逐行读懂代码，亲手完成从数据到权重再到推理的全过程。
2. **降低 LLM 学习门槛**：以极低成本（单卡 3090、约 3 元 GPU 租用费）让个人开发者完整体验"从 0 到 1 构建语言模型"。
3. **极轻量模型**：主线最小版本体积约为 GPT-3 的 **1/2700**，让普通个人 GPU 也能快速训练与复现。
4. **开源大模型的极简结构与完整训练链路**：覆盖 MoE、数据清洗、预训练、SFT、LoRA、RLHF(DPO)、RLAIF(PPO/GRPO/CISPO)、Tool Use、Agentic RL、自适应思考、模型蒸馏的全过程代码。
5. **实验性扩展生态**（独立仓库/Discussion）：
   - [MiniMind-V](https://github.com/jingyaogong/minimind-v)：视觉多模态
   - [MiniMind-O](https://github.com/jingyaogong/minimind-o)：Omni 多模态
   - MiniMind-dLM：离散扩散语言模型
   - MiniMind-Linear：线性注意力模型（dLM / Linear 均可基于主线 AR 模型续训）

> 补充说明：README 中的"2 小时"特指 **SFT 阶段在单张 NVIDIA 3090 上跑完 1 epoch 的实测耗时**；"3 块钱"指对应时段的 GPU 租用成本。

---

## 二、关键特性

### 1. 模型与结构

- **主线 `minimind-3`**：Decoder-Only Transformer，结构对齐 **Qwen3 / Qwen3-MoE** 生态。
- 架构要点：**Pre-Norm + RMSNorm、SwiGLU 激活、RoPE 旋转位置编码（支持 YaRN 长文本外推）**；GQA 配置 `q_heads=8 / kv_heads=4`；`max_position_embeddings=32768`；`rope_theta=1e6`。
- **MoE 版本**：`minimind-3-moe` = 198M-A64M，**4 experts / top-1 routing**，兼容 Qwen3-MoE 风格配置（移除 shared expert）。作者说明：MoE 原生训练因 token 分桶 forward、kernel 调度开销，实际比同规模 dense 慢约 **50%**；若要提速需靠 Triton 自定义 kernel、DeepSpeed-MoE、Megatron-LM 等算子库优化。
- **已发布模型列表**：

| 模型 | 参数量 | Release |
|---|---|---|
| minimind-3 | 64M | 2026.04.01 |
| minimind-3-moe | 198M-A64M | 2026.04.01 |
| minimind2-small | 26M | 2025.04.26 |
| minimind2-moe | 145M | 2025.04.26 |
| minimind2 | 104M | 2025.04.26 |
| minimind-v1-small | 26M | 2024.08.28 |
| minimind-v1-moe | 4×26M | 2024.09.17 |
| minimind-v1 | 108M | 2024.09.01 |

### 2. 训练全链路（关键算法全部 PyTorch 原生实现）

- **Pretrain**（`train_pretrain.py`）→ 输出 `out/pretrain_*.pth`
- **全参数 SFT**（`train_full_sft.py`）→ 输出 `out/full_sft_*.pth`
- **LoRA**（脱离 peft 封装，从 0 实现）+ **LoRA 权重合并导出**（`scripts/convert_model.py`）
- **RLHF / DPO**（原生 PyTorch 实现）
- **RLAIF**：**PPO、GRPO、SPO**（均从 0 实现），并支持 rollout engine 与训练流程解耦
- **Agentic RL**：原生 `train_agent.py`，支持多轮 Tool-Use 场景下的 **GRPO / CISPO**
- **Adaptive Thinking**：思考链统一由 `chat_template + <think>` 与 `open_thinking` 自适应开关控制（已移除独立的 `train_reason.py`）
- **Tool Use / Tool Calling**：能力已混入主线 SFT 数据，默认 `full_sft` 即具备基础 Tool Call 能力
- **模型蒸馏**（白盒蒸馏原生实现）
- **检查点暂停/续训**：所有训练脚本支持 `--from_resume 1`，检查点存于 `./checkpoints/`（命名 `<权重名>_<维度>_resume.pth`），**支持跨不同 GPU 数量恢复**、wandb/swanlab 记录连续性

### 3. 数据集（全部开源，无需自行预处理）

核心文件均放在 `./dataset/`，统一 **jsonl** 格式：

| 文件 | 大小 | 用途 |
|---|---|---|
| `pretrain_t2t_mini.jsonl` ✨ | 1.2GB | 轻量预训练（快速复现，`max_seq_len≈768`） |
| `pretrain_t2t.jsonl` | 10GB | 主线预训练（`max_seq_len≈380`） |
| `sft_t2t_mini.jsonl` ✨ | 1.6GB | 轻量 SFT（快速训 Zero 模型，已混入 Tool Call 样本） |
| `sft_t2t.jsonl` | 14GB | 主线 SFT（已混入 Tool Call 样本） |
| `rlaif.jsonl` ✨ | 24MB | RLAIF：PPO/GRPO/CISPO 等 RL 训练 |
| `agent_rl.jsonl` | 86MB | Agentic RL 多轮 Tool-Use / CISPO / GRPO |
| `agent_rl_math.jsonl` | 18MB | Agentic RL 纯数学补充（RLVR 校验目标） |
| `dpo.jsonl` | 53MB | RLHF 偏好训练（源自 DPO-En-Zh-20k） |

- 数据来源：匠数大模型数据集、Magpie-Align、R1-Distill-SFT、COIG、Step-3.5-Flash-SFT 等；已做收集、蒸馏、清洗、去重、长度控制与格式统一。
- 主线含约 10 万条基于 `qwen3-4b` 合成的 tool call 数据、`qwen3` 系列 reasoning 数据。
- 遵守 Apache-2.0、CC-BY-NC-2.0 等协议的可传递性约束。

### 4. Tokenizer

- 自定义 `minimind_tokenizer`，**词表仅 6400**（对比：Yi 64K、Qwen2 151,643、ChatGLM 151,329、Mistral 32K、Llama3 128K），显著压缩 embedding / 输出层参数占比。
- 基于 **BPE + ByteLevel**，新增工具调用与思考标记（`<tool_call>`、`<tool_response>`、`<think>`），预留 buffer token。
- 中文约 1.5~1.7 字符/token，纯英文约 4~5 字符/token。
- 官方**不建议重训 tokenizer**（会破坏权重、数据、推理接口与社区生态兼容性）；跨 tokenizer 比较 PPL 时推荐用 **BPB（Bits Per Byte）**。

### 5. 推理与部署生态

- **CLI 推理**：`eval_llm.py`（支持 `--load_from` transformers 格式模型，或 `--weight full_sft` 加载 PyTorch 权重）
- **WebUI**：基于 **Streamlit** 的 `scripts/web_demo.py`，支持思考展示、工具选择、多轮 Tool Call
- **OpenAI 兼容服务端**：`serve_openai_api.py`，支持 `reasoning_content`、`tool_calls`、`open_thinking`，可接入 FastGPT、Open-WebUI 等第三方 Chat UI
- **第三方推理引擎兼容**：llama.cpp、vllm、ollama（如 `ollama run jingyaogong/minimind-3`、`vllm serve ...`）
- **模型托管**：Hugging Face 与 ModelScope 均有官方 Collection / 模型下载（`modelscope download --model gongjy/minimind-3`），并提供 ModelScope 在线体验 Studio

### 6. 训练与工程能力

- **单机单卡 / 单机多卡**：`torchrun --nproc_per_node N train_xxx.py`（DDP，可扩展多机多卡），也支持 DeepSpeed。
- **可视化**：wandb；2025 年 6 月后因国内网络环境默认切换为 **SwanLab**（API 与 wandb 基本兼容，通常只需 `import swanlab as wandb`）。
- **评测**：支持 C-Eval、C-MMLU、OpenBookQA 等第三方测评集；支持 **YaRN 实现 RoPE 长文本外推**。
- **框架兼容**：兼容 `transformers`、`trl`、`peft` 主流框架，以及 `LLaMA-Factory` 等训练框架。

### 7. 更新节奏（Changelog 要点）

- **2026-04-01（minimind-3）**：结构/Tokenizer/训练链路/推理接口与默认配置全面更新；对齐 Qwen3 生态；默认数据切换为 `pretrain_t2t(_mini)`、`sft_t2t(_mini)`、`rlaif`、`agent_rl(_math)`；移除 `train_reason.py`；新增 `train_agent.py`（Agentic RL 的 GRPO/CISPO）；rollout engine 解耦；新增 LoRA 权重合并导出。
- **2025-10-24**：新增 RLAIF（PPO/GRPO/SPO）；断点续训；新增 YaRN；Adaptive Thinking；chat_template 支持 Tool Calling 与 Reasoning 标签；SwanLab 替代 WandB。
- **2025-04-26**：模型命名对齐 Transformers 库；generate 重构并继承 `GenerationMixin`；支持 llama.cpp/vllm/ollama；词表标记改为 `<|im_start|><|im_end|>`；放弃维护 minimind-v1 系列。
- **2025-02-09**：代码几乎全部重构；免去数据预处理步骤，统一 jsonl；LoRA/DPO/白盒蒸馏从 0 实现；发布 minimind2-DeepSeek-R1 蒸馏模型。
- **2024-08-27**：项目首次开源。

---

## 三、技术栈

| 类别 | 技术选型 |
|---|---|
| 语言 / 运行环境 | Python 3.10.16、Ubuntu 20.04 |
| 深度学习框架 | **PyTorch（原生实现，不依赖第三方高层抽象）**、CUDA 12.2；支持 CPU / MPS 后端 |
| 参考硬件 | Intel i9-10980XE、128GB RAM、8× RTX 3090 (24GB) |
| 模型结构 | Decoder-Only Transformer、Pre-Norm + RMSNorm、SwiGLU、RoPE + YaRN、GQA、MoE（4 experts / top-1） |
| 分词 | 自研 `minimind_tokenizer`（BPE + ByteLevel，6400 词表，含 `<tool_call>` / `<think>` 等特殊标记） |
| 训练算法 | Pretrain、SFT、LoRA、DPO、PPO/GRPO/SPO/CISPO、Agentic RL、Distillation、Adaptive Thinking |
| 训练并行 | `torchrun` / DDP（多卡、多机扩展）、DeepSpeed |
| 数据格式 | 统一 JSONL（`{"text":...}` / `{"conversations":[...]}` / chosen-rejected 偏好对） |
| 生态兼容 | transformers、trl、peft、LLaMA-Factory |
| 推理部署 | llama.cpp、vllm、ollama、自研 `eval_llm.py` CLI、OpenAI 兼容 API 服务端 |
| Web 界面 | Streamlit（`web_demo.py`）、FastGPT / Open-WebUI 等第三方 Chat UI |
| 可视化 | wandb / SwanLab（API 兼容） |
| 模型分发 | Hugging Face、ModelScope（含 Studio 在线体验） |
| 潜在优化方向 | Triton 自定义 kernel、DeepSpeed-MoE、Megatron-LM（MoE 算子融合） |
| 许可 | Apache 2.0（数据遵循 Apache-2.0 / CC-BY-NC-2.0 等） |

---

### 一句话总结

MiniMind 用**纯 PyTorch 原生实现**的方式，把大语言模型从数据清洗、Tokenizer、预训练、SFT、LoRA、RLHF(DPO)、RLAIF(PPO/GRPO/CISPO/SPO)、Tool Use、Agentic RL、思考链到蒸馏部署的**全链路**完整开源，配合统一 JSONL 数据集与单卡 2 小时 / 3 元的极低复现门槛，为希望"从零理解 LLM 内部机制"的个人开发者提供了一套可复现、可理解、可扩展的起点。

</details>

---

### 7. [KeygraphHQ/shannon](https://github.com/KeygraphHQ/shannon)
- 📅 **创建日期**：2025-09-27  
- 🔄 **最近更新**：2026-12-14  
- ⭐ **Stars**：33,621（日 +0｜周 +0｜月 +0）  
- 📝 **描述**：Shannon is an AI pentester for web applications and APIs. It analyzes your source code, identifies attack vectors, and executes real exploits to prove vulnerabilities before they reach production.  

<details>
<summary><b>📈 Star 与 Commit 历史趋势</b></summary>

![shannon Star and Commit Trend](charts/KeygraphHQ_shannon_trend.png)

> *橙色：累计 Stars｜蓝色：累计 Commits（次 Y 轴）*

</details>

<details>
<summary><b>📄 README 摘要</b></summary>

### 1. 项目是做什么的？

**Shannon 是 Keygraph 开源的自主 AI 网络安全渗透测试代理**，主要面向 Web 应用及其后端 API。它不是传统的静态扫描器，而是将以下能力结合起来：

- 分析目标项目的源代码，识别架构、信任边界、接口、数据流和高风险资产。
- 对正在运行的应用进行实时侦察，发现运行时行为和潜在攻击路径。
- 通过浏览器自动化、命令行工具和专用安全智能体执行真实攻击。
- 只有成功复现并具备可验证 PoC 的漏洞才会进入最终报告，即 **“No exploit, no report”**。

其核心处理流程为：

`源码分析 + 运行态侦察 → 合并与去重漏洞候选 → 构建利用队列 → 实际漏洞利用 → PoC 验证 → 报告与 CI/CD 门禁`

项目定位是把渗透测试左移到软件开发生命周期中，在每次构建、发布或版本更新时对预发布环境执行自动化安全测试。它用于补充而非替代人类专家渗透测试员，可帮助安全团队覆盖数量庞大、测试频率不足的内部应用、API 和快速迭代服务。

开源 Shannon 是完整代理，可通过 CLI 在本地运行，也用于 CI/CD；该引擎同时支撑 Keygraph 的 Pro、Enterprise 和社区计划版本。

### 2. 关键功能

- **漏洞利用验证**
  - 仅报告可复现、已成功利用的漏洞。
  - 未能在运行环境中证明的候选项会被丢弃。
  - CI/CD 严重级别门禁只统计 `status: exploited` 的真实发现，单纯代码分析假设不会导致流水线失败。

- **智能体式代码安全分析**
  - 映射应用架构、信任边界、暴露接口、依赖关系、数据流和关键资产。
  - 针对高风险区域启动定向调查，而不是仅依赖规则匹配。

- **实时侦察与多阶段利用**
  - 同时覆盖运行态侦察和源码分析。
  - 合并、归并并去重两条分析路径产生的结果。
  - 专用智能体重点测试 Injection、XSS、SSRF、身份认证和权限控制问题。

- **完全自主执行**
  - 一条命令完成侦察、分析、漏洞利用、验证和报告生成。
  - 终端界面展示智能体进度与结果，同时隐藏底层编排日志。

- **认证和授权测试**
  - 支持用户名密码、登录流程、TOTP、邮件认证等认证场景。
  - 可配置关注区域、测试规则、授权范围和报告过滤条件。

- **可恢复工作区**
  - 扫描被中断后可从已有工作区继续。
  - 避免重复执行已完成的分析或利用步骤。
  - 支持直接扫描 Git worktree，并可针对较慢的模型端点调整运行限制。

- **CI/CD 集成**
  - 提供官方 GitHub Action 和 GitLab CI/CD 组件。
  - 支持拉取请求、版本发布和定时渗透测试。
  - 保存 PDF、Markdown、SARIF 报告以及扫描和智能体日志。
  - 能区分“扫描未完成”和“扫描完成但未发现问题”。
  - 可在达到指定严重级别且漏洞已被利用时阻止发布。
  - GitHub Action 可将 SARIF 发布到 GitHub Code Scanning。

- **多格式报告**
  - 生成带证据的 PDF、Markdown 和 JSON 报告。
  - 支持 SARIF 2.1.0；利用模式下默认启用。
  - 提供 Photoview 2.4.0 在 DeepSeek v4 Flash、Grok 4.6、Claude Opus 5 下的示例报告和 SARIF 文件。

- **模型提供商无关并支持 BYOK**
  - 支持 Anthropic、OpenAI、AWS Bedrock、兼容 API、LLM 网关及自定义模型配置。
  - 支持通过 Ollama、vLLM、LM Studio 运行本地模型。
  - 可配置自定义 Base URL，将模型请求代理到企业内部端点。
  - Keygraph 不代理模型流量；使用本地模型时，请求和数据可保留在自身环境中。

- **隐私与本地化**
  - 目标仓库以只读方式挂载到临时工作容器。
  - 扫描结果和报告保存在本地工作区。
  - 每次调用使用隔离的临时 Docker 容器和独立编排环境。

- **快速启动**
  - 交互式配置：
    ```bash
    npx @keygraph/shannon@latest setup
    ```
  - 对具有源码的目标启动测试：
    ```bash
    npx @keygraph/shannon@latest start \
      -u https://your-app.com \
      -r /path/to/your/repo
    ```

- **版本与商业能力**
  - Shannon 开源版采用 **AGPL-3.0**，可本地或 CI/CD 运行，用户自行承担模型调用费用。
  - 社区计划面向符合条件的美国非营利组织和早期创业团队。
  - Pro 为托管版本；Enterprise 支持客户环境自托管或完全隔离部署。
  - 增强商业版额外提供无需源码的黑盒测试、带可达性分析的 SCA、包含 Git 历史的密钥扫描、漏洞生命周期管理、修复 PR 与重测、Jira 同步、SSO、RBAC 和审计日志。

- **安全约束**
  - Shannon 会主动执行漏洞利用，只应用于自有或获得明确书面授权的系统。
  - 文档明确建议不要直接针对生产环境运行。
  - Anthropic、OpenAI 等提供商会对网络安全任务启用实时安全策略，首次扫描前需完成相应的网络安全验证；目前 xAI 模型因经常拒绝安全测试且没有验证机制而暂不支持。

### 3. 技术栈

| 技术类别 | 技术与实现 |
|---|---|
| CLI 运行时与分发 | Node.js 22+，通过 npm/npx 包 `@keygraph/shannon` 安装和运行 |
| 容器化 | Docker 是必需依赖；从 Docker Hub 拉取 Worker 镜像；每次扫描使用临时隔离容器 |
| 容器编排 | Docker Compose v2；GitHub Actions Runner 也要求提供 Docker 和 Docker Compose v2 |
| 安全分析引擎 | 智能体式源码安全分析、运行态侦察、漏洞候选合并与去重、专门的漏洞利用智能体 |
| 攻击执行 | 浏览器自动化、命令行工具以及对运行中 Web 应用/API 的实时 PoC 利用 |
| AI/LLM 接入 | Harness/Pi 支持目录中的模型提供商；Anthropic、OpenAI、xAI、AWS Bedrock、兼容 API、LLM 网关及自定义模型 |
| 本地模型 | Ollama、vLLM、LM Studio |
| 模型接入方式 | BYOK、自定义 Base URL、自定义模型配置；支持 OpenAI Codex 和 Claude Code 订阅令牌接入 |
| 平台支持 | Linux、macOS、Windows/WSL2，并支持 Docker 网络、本地应用和自定义主机名 |
| CI/CD | 官方 GitHub Action `KeygraphHQ/shannon-action@v1`、GitLab CI/CD 组件 |
| 报告与交换格式 | PDF、Markdown、JSON、SARIF 2.1.0；可发布到 GitHub Code Scanning |
| 数据存储 | 本地扫描工作区；仓库只读挂载到 Worker；扫描、报告和日志保留在本地或流水线制品中 |
| 开源许可 | AGPL-3.0 |

README 没有明确说明 Shannon 核心实现所使用的具体编程语言或 Web 框架，因此不能据此确认其底层是否采用 TypeScript、Python 或某个特定浏览器自动化框架。

</details>

---

### 8. [shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos)
- 📅 **创建日期**：2025-07-01  
- 🔄 **最近更新**：2026-12-14  
- ⭐ **Stars**：30,165（日 +0｜周 +0｜月 +0）  
- 📝 **描述**：Kronos: A Foundation Model for the Language of Financial Markets  

<details>
<summary><b>📈 Star 与 Commit 历史趋势</b></summary>

![Kronos Star and Commit Trend](charts/shiyu-coder_Kronos_trend.png)

> *橙色：累计 Stars｜蓝色：累计 Commits（次 Y 轴）*

</details>

<details>
<summary><b>📄 README 摘要</b></summary>

## 1. 项目做什么？

**Kronos 是一个面向金融市场 K 线（蜡烛图）数据的开源基础模型**，项目将其定位为“首个面向金融 K 线的开源基础模型”。它不是直接处理文本或普通时间序列，而是将金融行情视为一种“语言”，通过自回归方式学习 OHLCV 等市场数据的时序规律。

项目重点解决金融数据高噪声、多维连续、非平稳等特点带来的建模难题，采用两阶段框架：

1. **专用 Tokenizer**  
   将连续的、多维度的 K 线数据量化为具有层级结构的离散 Token。

2. **自回归基础模型**  
   使用 Decoder-only Transformer 在离散 Token 序列上进行预训练，通过生成式预测完成 K 线 forecasting，并可作为其他量化任务的统一基础模型。

模型训练数据来自全球 **45 家以上交易所**。目前公开论文和项目代码，并提供预训练模型、在线预测演示以及面向自有数据的微调流程。

---

## 2. 核心功能

### 预训练模型家族

项目在 Hugging Face Hub 上提供了多个不同规模的模型：

| 模型 | Tokenizer | 最大上下文 | 参数量 | 开源情况 |
|---|---|---:|---:|---|
| Kronos-mini | Kronos-Tokenizer-2k | 2048 | 4.1M | 已开源 |
| Kronos-small | Kronos-Tokenizer-base | 512 | 24.7M | 已开源 |
| Kronos-base | Kronos-Tokenizer-base | 512 | 102.3M | 已开源 |
| Kronos-large | Kronos-Tokenizer-base | 512 | 499.2M | 未开源 |

其中，Kronos-mini 上下文窗口更长；small 和 base 可直接通过对应 Tokenizer 从 Hugging Face Hub 加载。

### 简洁的预测 API

项目提供 `KronosPredictor`，封装了：

- 输入数据检查与预处理；
- 时间序列标准化；
- 模型推理；
- 预测结果反标准化；
- 预测结果整理为 `pandas.DataFrame`。

核心使用流程为：

1. 从 Hugging Face Hub 加载 Tokenizer 和模型；
2. 创建 `KronosPredictor`；
3. 准备历史 OHLCV 数据及历史、未来时间戳；
4. 调用 `predict()` 生成预测。

预测支持以下生成参数：

- `T`：采样温度；
- `top_p`：Nucleus Sampling 概率；
- `sample_count`：生成的预测路径数量，多条路径最终会被平均；
- `pred_len`：预测长度。

输入要求：

- `df` 必须包含 `open`、`high`、`low`、`close`；
- `volume` 和 `amount` 为可选字段；
- 必须提供与历史数据和未来预测区间对应的两个时间戳序列；
- small/base 模型最大上下文为 512，超长历史数据会由 `KronosPredictor` 自动截断。

### 批量与 GPU 并行预测

`predict_batch()` 可一次并行处理多条时间序列，适合：

- 多资产批量预测；
- 多个时间窗口同时推理；
- 利用 GPU 提升处理效率。

批处理要求所有序列具有相同的历史长度和预测长度，并包含必需的 OHLC 列；缺少 `volume` 或 `amount` 时会使用零值填充。每个序列会独立进行标准化和反标准化。

### 在线预测演示

项目提供 Live Demo，可视化 **BTC/USDT 未来 24 小时**的 Kronos 预测结果，便于快速了解模型效果和交互方式。

### 自有数据微调流程

项目提供了一套完整的微调示例，流程包括：

1. **配置实验参数**  
   在 `finetune/config.py` 中配置数据路径、预训练模型路径、训练区间、GPU 数量、epoch、batch size 等。

2. **准备数据**  
   使用 Microsoft Qlib 加载和处理中国 A 股日频数据，划分训练集、验证集和测试集，并保存为 Pickle 文件。

3. **分阶段微调**
   - 先微调 Tokenizer，使其适应特定领域的数据分布；
   - 再微调 Kronos Predictor 主模型。  
   
   两个阶段均支持通过 `torchrun` 进行多 GPU 训练，并保存最佳检查点。

4. **回测评估**  
   在测试集上生成预测信号，例如预测价格变化，并运行简单的 Top-K 策略回测，输出绩效分析和累计收益曲线。

### 示例与可视化

仓库提供：

- `examples/prediction_example.py`：包含数据加载、预测和绘图；
- `examples/prediction_wo_vol_example.py`：演示在没有 Volume 和 Amount 数据时进行预测；
- A 股微调、数据预处理、训练和回测脚本。

### 面向生产环境的注意事项

README 明确指出，该微调与回测流程属于教学演示，并非完整的生产级量化交易系统。生产应用通常还需要：

- 将模型原始信号接入投资组合优化；
- 中和市场 Beta、规模、价值等风格因子的风险暴露；
- 动态仓位管理、止损止盈和风险控制；
- 在回测中模拟交易成本、滑点和市场冲击；
- 针对不同数据源和格式改造数据加载及预处理逻辑。

项目采用 **MIT License**。README 还说明，项目论文已发布到 arXiv，微调脚本也已公开；部分 `finetune/` 目录中的代码注释由 AI 生成，可能存在不准确之处，应以代码本身为准。

---

## 3. 技术栈

### 核心语言与运行环境

- **Python 3.10+**
- 使用 `pip` 和 `requirements.txt` 管理依赖
- 依赖安装方式：

```bash
pip install -r requirements.txt
```

### 模型与训练框架

- **PyTorch**
- **Decoder-only 自回归 Transformer**
- **层级离散 Tokenizer**
- 使用 `torchrun` 启动多 GPU 分布式训练
- 模型训练流程涉及连续金融数据的量化、离散化、标准化与反标准化

README 没有完整列出 `requirements.txt`，因此无法从该文档确认所有底层依赖版本。

### 模型与权重管理

- **Hugging Face Hub**
- 使用 `from_pretrained()` 加载预训练 Tokenizer 和模型
- 模型、Tokenizer 和检查点通过 Hugging Face 或本地文件路径管理

### 数据处理

- **pandas**
  - 使用 `DataFrame` 保存 K 线数据；
  - 使用 `pandas.Series` 保存历史及未来时间戳。
- **Pickle**
  - 用于保存 Qlib 处理后的训练、验证和测试数据。
- **Qlib / pyqlib**
  - 负责 A 股示例中的行情数据准备、特征处理、数据划分及实验流程接入。
- 输入数据维度以 OHLCV 为核心，并可选支持成交额 `amount`。

### 量化与评估

- **Qlib 回测数据接口**
- 简单 Top-K 策略回测
- 基于预测价格变化生成交易信号
- 输出累计收益曲线及绩效指标

### 实验管理与可视化

- **Comet.ml**：可选的实验跟踪与指标管理工具；不使用时可设置 `use_comet = False`
- 提供图表绘制示例，用于比较真实行情与模型预测，以及展示策略与基准的累计收益
- Live Demo 提供网页端预测可视化，但 README 未披露其具体前端框架或部署技术栈

### 推理与硬件支持

- 支持 CPU/GPU 设备选择，示例使用 `cuda:0`
- `predict_batch()` 利用 GPU 并行处理多条序列
- 微调训练支持多 GPU
- Kronos-mini、small、base 已开放权重；large 虽列入模型家族，但 README 标注为未开源

</details>

---

### 9. [p-e-w/heretic](https://github.com/p-e-w/heretic)
- 📅 **创建日期**：2025-09-21  
- 🔄 **最近更新**：2026-12-14  
- ⭐ **Stars**：22,940（日 +0｜周 +0｜月 +0）  
- 📝 **描述**：Training-free language model modification: Remove censorship, suppress slop, reduce sycophancy, and more  

<details>
<summary><b>📈 Star 与 Commit 历史趋势</b></summary>

![heretic Star and Commit Trend](charts/p-e-w_heretic_trend.png)

> *橙色：累计 Stars｜蓝色：累计 Commits（次 Y 轴）*

</details>

<details>
<summary><b>📄 README 摘要</b></summary>

## 1. 项目用途

**Heretic** 是一个面向本地大语言模型的“免训练”行为修改工具。它不进行昂贵的大模型训练，而是通过数学变换、对比示例提示和可配置评分器，直接修改模型参数，从而定向调整模型的输出倾向。

主要目标包括：

- 默认移除审查、压制拒答行为。
- 减少低质量、模板化或“灌水”式回答。
- 降低迎合、奉承和谄媚倾向。
- 调整情绪表达倾向。
- 缩短回答长度。
- 减少幽默感。
- 通过自定义配置和插件实现其他行为目标。

项目强调可以在普通游戏电脑上运行。例如，README 给出的参考环境中，使用 RTX 3090 处理 `Qwen3-4B-Instruct-2507` 默认约需 30～40 分钟。

项目支持多种可在本地运行的模型，包括：

- 大多数稠密模型。
- 多种多模态模型。
- 多种 MoE（混合专家）架构。
- 多种较新的混合架构模型。

它还支持通过 `bitsandbytes` 动态进行 4-bit 量化，将显存需求降低到典型量化模型的水平，代价是可能损失少量准确率。

需要注意的是，**该仓库目前已经归档**，README 指向了归档相关 Issue。

---

## 2. 关键功能

### 行为修改与优化机制

Heretic 将以下两部分组合起来：

1. **Modifier（模型修改器）**：负责对模型权重或参数执行实际修改。
2. **Scorer（评分器）**：计算修改后模型的行为表现，供优化器判断参数组合是否理想。

整体流程为：

- 使用对比提示生成候选模型行为。
- 由一个或多个评分器计算分数。
- 使用基于 TPE 的超参数优化器寻找最优修改参数。
- 将最优参数交给模型修改器执行修改。

评分器可以配置为在优化过程中被最小化或最大化；多个评分器可同时进行协同优化，同一个评分器也可以用不同配置实例化多次。

### 可插拔评分器

评分器通过抽象基类 `Scorer` 扩展，核心方法是 `get_score`，同时还提供配置管理等辅助机制。

默认评分指标包括：

- **拒答率**：由 `keyword_rate.py` 实现。
- **KL 散度**：由 `kl_divergence.py` 实现，用于衡量修改前后模型行为偏移。

其他内置评分器位于 `src/heretic/scorers/`。用户可以：

- 编写自己的评分器。
- 在主 TOML 配置文件中启用评分器。
- 通过完整 Python 导入路径加载插件。
- 通过“插件文件路径 + 类名”的形式加载插件。
- 无须修改 Heretic 包源码即可接入自定义插件。

### 模型修改器

项目目前提供两种主要修改算法：

- **Arbitrary-Rank Ablation（ARA）**：Heretic 默认使用的修改器，专为该项目开发。
- **Directional Ablation / Abliteration**：经典拒答抑制方法，支持：
  - 按层灵活设置消融权重。
  - Projected abliteration。
  - Norm preservation，即 MPOA（范数保持的双投影消融）。

当前一次处理任务只能使用一个 modifier，但配置项本身允许未来扩展为多个。

### 简单易用的命令行流程

典型使用方式：

```bash
pip install -U heretic-llm
heretic Qwen/Qwen3-4B-Instruct-2507
```

默认会执行拒答压制。程序启动时会先进行硬件基准测试，以自动选择适合当前设备和显存条件的批处理大小。

处理完成后，可以选择：

- 保存处理后的模型。
- 上传到 Hugging Face。
- 直接与模型聊天测试。
- 运行标准评测基准。
- 组合执行上述操作。

### 配置系统

配置采用 TOML 文件：

- 默认从当前工作目录的 `config.toml` 加载。
- 也可通过 `HERETIC_CONFIG_FILE` 环境变量指定配置文件。
- 仓库提供多种预设：
  - `config.default.toml`：移除审查、压制拒答。
  - `config.noslop.toml`：减少低质量回答。
  - `config.nohumor.toml`：减少幽默。
  - `config.nosyco.toml`：减少迎合倾向。
  - `config.emotions.toml`：调整情绪倾向。
  - `config.terse.toml`：缩短回答。

Heretic 1.x 的配置与 2.x 不兼容，仓库提供了专门的迁移指南。

### 可复现模型与 Heretic Grimoire

Heretic 可以生成包含完整复现信息的模型仓库。上传至 Hugging Face 时，可选择加入：

- `reproduce` 目录。
- 人类可读的复现步骤。
- 机器可读的 `reproduce.json` 清单。
- 权重文件哈希等环境与产物信息。

复现命令为：

```bash
heretic --reproduce path/to/reproduce.json
```

程序会检查当前环境与原始环境是否一致，指出潜在的硬件、驱动、操作系统或依赖版本差异。环境完全相同时，可以复现逐字节一致的模型；随后还会校验权重文件哈希。

“Heretic Grimoire”是由这些复现清单组成的分布式模型库。可以通过以下命令将公开清单备份到本地：

```bash
heretic --collect-reproducibles path/to/target/folder/
```

该收集过程采用追加式备份策略，不会主动删除已有清单，即使对应模型已从 Hugging Face 消失。

### 其他特点

- 社区已经发布了数千个使用 Heretic 处理的模型。
- README 提及的外部对比评测显示，Heretic 在 MMLU、GSM8K 等标准指标上的表现可与竞争性消融工具相当或更优。
- 项目强调无需理解语言模型内部原理，普通用户也能快速使用。
- 项目代码以人工编写和人工审查为主，并采用相对精简的实现。
- GitHub Issue 中列有多个更早的消融技术实现作为参考，但 Heretic 为独立编写，并未复用这些项目的代码。

---

## 3. 技术栈

| 类别 | 技术与组件 |
|---|---|
| 开发语言 | Python 3.10+ |
| 深度学习框架 | PyTorch 2.6+ |
| 安装与分发 | 通过 PyPI 安装，命令为 `pip install -U heretic-llm` |
| 优化算法 | Optuna，提供基于 TPE 的超参数优化 |
| 模型处理 | 支持 PyTorch 本地模型；可选用 `bitsandbytes` 实现 `bnb_4bit` 动态量化 |
| 配置格式 | TOML；默认文件为 `config.toml`，也可由 `HERETIC_CONFIG_FILE` 指定 |
| 扩展机制 | Python 插件接口；支持完整导入路径和 `file.py:ClassName` 路径格式 |
| 默认评分器 | 拒答关键字率、KL 散度 |
| 默认修改器 | Arbitrary-Rank Ablation；另支持 Directional Abliteration |
| 模型与权重托管/分发 | Hugging Face 模型仓库与 Hub，支持模型上传、复现清单收集及模型获取 |
| 运行时优化 | 启动时自动进行硬件基准测试并选择批处理大小 |
| 硬件要求 | 以可在本地硬件上运行的模型为目标；支持消费级 GPU，并可选 4-bit 量化降低显存占用 |
| 测试与评测 | 支持与处理后的模型聊天、运行标准基准；外部对比使用过 MMLU、GSM8K 等 |
| 许可证 | GNU Affero General Public License v3.0 |
| 项目状态 | GitHub 仓库已归档 |

</details>

---

### 10. [stablyai/orca](https://github.com/stablyai/orca)
- 📅 **创建日期**：2026-03-17  
- 🔄 **最近更新**：2026-12-14  
- ⭐ **Stars**：17,389（日 +0｜周 +0｜月 +0）  
- 📝 **描述**：Orca lets you run a fleet of bots with your own subscription (e.g. Claude Code, Grok, Agy, Codex). Available on desktop, mobile and remote runtime.  

<details>
<summary><b>📈 Star 与 Commit 历史趋势</b></summary>

![orca Star and Commit Trend](charts/stablyai_orca_trend.png)

> *橙色：累计 Stars｜蓝色：累计 Commits（次 Y 轴）*

</details>

<details>
<summary><b>📄 README 摘要</b></summary>

## 1. 这个项目是做什么的？

**Orca 是一个开源的“智能体 IDE（Agent IDE）”和多智能体任务协作平台。**它将现有的终端式 AI 编程智能体整合进统一的图形化工作环境，让用户能够通过桌面端、命令行、Slack、Linear、GitHub 或手机向智能体下达任务，并持续查看、干预和验收其工作。

其核心理念是“自带一切”（Bring Your Own Everything）：

- 可使用自己的 Claude Code、Codex 或其他 CLI 智能体，而不是绑定某一家模型服务。
- 智能体既可以运行在本地，也可以运行在远程 Orca Server、SSH 主机或独立云端 VM 中。
- 可接入自己的代码仓库、工具、开发环境和第三方服务。
- 当智能体需要人工确认时，可以在 Orca 中直接接管，也可以通过手机远程回复。

典型工作流是：用户提交一个复杂任务，Orca 中的协调智能体将任务拆分给多个工作智能体；各智能体在隔离的 Git worktree 或远程环境中并行开发；完成后将代码差异、测试结果和 PR 汇总回来，由用户审查、反馈和修正，最终提交经过验证的 Pull Request。

## 2. 关键功能

### 智能体接入与任务执行

- **支持几乎所有 CLI 智能体**：只要智能体能在终端中运行，就能在 Orca 中使用。
- 明确列出的支持项包括 Claude Code、Codex、Grok、Cursor、GitHub Copilot、Muse、DeepSeek Harness、ZCode、OpenCode、MiMo Code、Amp、OpenClaude、Antigravity、Pi、oh-my-pi、Hermes Agent、Devin、Goose、Auggie、Autohand Code、Charm、Cline、CodeBuddy、Codebuff、Freebuff、Command Code、Continue、Droid、Kilocode、Kimi、Kiro、Mistral Vibe、Qwen Code 和 Rovo Dev 等。
- **原生聊天界面与终端模式**：既可使用 Chat UI，也可使用原始 CLI；会话可以在两者之间切换而不丢失上下文。
- **多智能体编排**：协调智能体可拆解大型任务、启动多个工作智能体，并为每个智能体创建独立工作区，最后汇总执行结果。

### Bots 与外部平台集成

- **Orca Bots** 可从 Slack、Linear、GitHub 接收任务，例如修复缺陷并最终产出经过测试的 PR。
- Bot 使用用户自己的 Claude Code 或 Codex 执行，不强制切换到另一套智能体。
- 用户可以在 Orca 中查看 Bot 的工作过程、审查改动，或在需要时接管。
- **原生 GitHub 与 Linear 支持**：集中查看 Issue，并直接从任务创建工作区。
- 支持 PR 检查失败、评审评论、PR 打开事件以及 Webhook 等反馈闭环。

### 运行、隔离与远程协作

- **Run Anywhere**：
  - 本地计算机运行；
  - 连接远程 Orca Server；
  - 在任意 SSH 主机运行；
  - 为每个 worktree 分配独立云端 VM。
- 智能体可以在笔记本休眠后继续执行。
- **并行 Worktrees**：为不同任务或智能体创建隔离的 Git 工作区，避免并行开发时相互干扰。
- **移动端配套应用**：
  - 收到智能体需要人工输入时的通知；
  - 在手机聊天中回复；
  - 远程查看并推动任务进度。
- 移动端包括 iOS、Android 和可直接下载的 APK。

### 代码审查、Git 与浏览器工作流

- **AI 产出审查**：
  - 查看代码差异；
  - 在具体变更行上添加批注；
  - 将针对性反馈直接发送回智能体。
- **Git 集成**：
  - 根据 diff 自动起草 Commit Message；
  - 创建 Pull Request；
  - 将失败的 CI 检查和 PR 评审意见回传给智能体修复。
- **Design Mode**：
  - 点击 Orca 内置浏览器中的页面元素；
  - 复制对应的 HTML、样式和 CSS Selector；
  - 直接粘贴到智能体聊天中用于修改页面。
- **Split Anything**：可将智能体会话、终端、浏览器和 diff 放在可自由调整的分栏布局中。

### CLI、自动化与扩展能力

- **Orca CLI** 可执行图形界面中的主要操作，包括：
  - 创建 worktree；
  - 启动工作智能体；
  - 控制浏览器和桌面应用；
  - 配置和运行自动化任务。
- **定时与事件触发 Bot**：
  - 每周指定时间运行；
  - PR 打开时运行；
  - CI 检查失败时运行；
  - Webhook 触发时运行。
- **自动化任务**：可定时执行依赖升级、Issue 分流、不稳定测试巡检等任务。
- **Computer Use**：在没有合适 CLI 或 API 时，智能体可以查看界面并操作桌面应用及外部浏览器。
- **移动模拟器**：可在智能体旁运行 iOS Simulator 或 Android Emulator，让智能体执行点击、输入和结果检查。
- **Bot Memory in Markdown**：
  - Bot 的角色定义和记忆分别保存在 `SOUL.md`、`MEMORY.md`；
  - 都是普通 Markdown 文件，用户可以直接阅读和修改。
- **文件拖放**：可将文件或图片直接拖入智能体提示词。
- **Jump Anywhere**：通过快捷键跨仓库、主机、工作区和标签页快速跳转。
- **富内容预览**：可直接在工作区中预览图片、PDF 和 Markdown。
- **语音输入**：通过快捷键讲话，将语音转写到智能体提示词或终端。
- **用量与账户管理**：查看智能体额度使用量、重置时间，并切换账户。
- **插件系统**：社区可提供主题、编辑器、语言支持和面板等扩展。

## 3. 技术栈

README 片段没有明确披露源代码所使用的编程语言、UI 框架、后端框架或数据库，因此无法可靠确认其是否采用 Electron、Tauri、React、TypeScript 等具体实现。不过，从项目公开内容可以确认以下技术平台和架构：

### 客户端与平台

- **桌面端**：
  - macOS：提供 Apple Silicon 与 Intel 两种 DMG 构建；
  - Windows：提供 `.exe` 安装程序；
  - Linux：提供 AppImage。
- **移动端**：
  - iOS；
  - Android；
  - 移动端作为桌面 Orca 的远程配套与通知客户端。
- **插件系统**：支持主题、编辑器、语言和面板等扩展。

### 智能体与执行技术

- 以 **CLI/终端智能体**为核心执行层，支持多个厂商和开源编码智能体。
- 使用 **Git worktree** 实现任务隔离和并行开发。
- 同时支持图形化聊天界面与原始终端会话。
- 具备浏览器嵌入与元素选择、桌面应用控制、移动模拟器控制能力。
- 可通过 CLI 驱动工作区、智能体、浏览器、桌面应用和自动化流程。

### 部署与基础设施

- 本地桌面部署；
- Remote Orca Server；
- SSH 远程主机；
- 每个 worktree 独立云端 VM；
- 支持 Homebrew Cask 和 Arch Linux AUR 分发，也提供 GitHub Release 构建产物。

### 外部集成

- GitHub、Linear、Slack；
- Git Commit、Pull Request、CI Check、Review Comment；
- Webhook 和定时调度；
- iOS App Store、Google Play 与 Android APK；
- 外部 CLI、SSH 主机及云端计算环境。

项目采用 **MIT 许可证**，定位是一个跨平台、可自托管、支持远程执行且对智能体厂商保持开放的智能体开发与协作工作台。

</details>

---

### 11. [pingdotgg/t3code](https://github.com/pingdotgg/t3code)
- 📅 **创建日期**：2026-02-08  
- 🔄 **最近更新**：2026-12-14  
- ⭐ **Stars**：13,986（日 +0｜周 +0｜月 +0）  
- 📝 **描述**：The best way to control Claude Code, Codex and more from any computer or phone  

<details>
<summary><b>📈 Star 与 Commit 历史趋势</b></summary>

![t3code Star and Commit Trend](charts/pingdotgg_t3code_trend.png)

> *橙色：累计 Stars｜蓝色：累计 Commits（次 Y 轴）*

</details>

<details>
<summary><b>📄 README 摘要</b></summary>

## 1. 项目做什么

**T3 Code 是一个面向 AI 编程代理的开源统一控制平面（control plane）**。它在本机运行 Claude Code、Codex 等编程代理，并通过一个统一、快速的多端界面管理会话和操作。

主要定位包括：

- 在电脑上启动一个编程任务，在线程中持续与代理交互。
- 通过手机或其他设备远程查看线程、审批命令和推进任务。
- 统一管理多个 AI 编程代理，不再为每个代理分别使用不同的终端或客户端。
- 直接复用用户已经登录和订阅的代理服务，**不转售 Token，也不充当模型服务商**。
- 支持让不同代理协作，例如在同一线程中切换模型，或将任务从 Claude 交给 Codex。
- 除内置支持的代理外，只要代理实现了 **ACP（Agent Client Protocol）**，原则上都可以接入。
- 还将 Git 工作流整合进代理会话，覆盖隔离工作区、查看差异、提交、推送和创建 PR。

简而言之，它相当于位于用户机器与多个编程代理之间的统一操作层：代理仍在本机执行，T3 Code 负责会话、权限审批、跨设备访问、代理切换和代码交付。

---

## 2. 关键功能

### 多代理统一管理

- 支持 Claude Code、Codex、OpenCode、Grok Build、Antigravity、Kiro、Pi、Muse Code、fx 等代理。
- 支持通过 ACP 接入其他代理。
- 所有代理集中在一个界面中。
- 可在线程中途切换模型。
- 支持代理间交接任务，例如让 Claude 完成一部分后交给 Codex 继续处理。
- 可通过 MCP 连接外部代理或工具。

### 跨设备体验

- 提供 macOS、Windows、Linux 桌面客户端。
- 提供 Web 客户端。
- 提供 iOS 和 Android 应用。
- 客户端连接同一个服务器，并显示相同的任务线程。
- 支持在电脑上开始任务，再从手机审批下一步命令或查看执行结果。

### 远程访问

- 代理可以运行在局域网内或远程机器上。
- 可通过局域网或 Tailscale 连接。
- 提供 **T3 Connect** 作为远程访问方案。
- 手机端可作为远程审批和监控终端，而不只是查看静态信息。

### 权限与审批

- 支持代理执行命令前由用户审批。
- 提供专门的权限模式配置。
- 远程场景下可在手机端批准下一步操作，适合耗时任务和无人值守工作流。

### Git 与代码交付

- 每个线程可以使用独立的 Git worktree，减少不同任务之间互相干扰。
- 可直接在界面中查看代码差异。
- 支持提交、推送以及一键创建 Pull Request。
- 将代理执行、代码审查和代码交付整合为连续流程。

### 性能与开放性

- 项目明确将性能视为核心功能，持续进行性能衡量，并把丢帧视为缺陷。
- 源代码采用 **MIT License**。
- 允许用户自行 Fork、重新编译和定制。
- MIT 许可仅覆盖源代码，不授予 T3 Code 名称、Logo、图标等商标权利；公开分发或 Fork 时必须替换品牌并明确声明为非官方项目。

### 安装与分发

桌面端支持：

- macOS：Homebrew Cask。
- Windows：WinGet 或 Scoop。
- Arch Linux：`yay`。
- Nix：Nix Profile。
- Debian、Ubuntu：下载 `.deb` 安装包。

其他运行方式：

- 通过 Shell 脚本安装 `t3` 命令。
- Windows PowerShell 提供对应安装脚本。
- 可用 `npx t3@latest` 临时运行。
- `t3` 命令可启动服务器并打开 Web 应用。

使用前提是本机至少安装并登录一个代理，例如：

- 安装 Claude Code 后执行 `claude auth login`。
- 安装 Codex CLI 后执行 `codex login`。

---

## 3. 技术栈

提供的 README **没有明确披露核心代码使用的编程语言或框架**，因此无法仅依据该文件判断桌面端采用 Electron、Tauri 还是原生实现，也无法确认后端、Web 前端和移动端的具体语言。文档链接中另有架构说明，但未包含在当前内容中。

可以确认的技术组成如下：

| 技术层 | 已披露信息 |
|---|---|
| 核心架构 | 本地服务器/控制平面 + 多个远程客户端；代理实际运行在用户机器上 |
| 客户端 | macOS、Windows、Linux 桌面端，Web 端，iOS 和 Android 移动端 |
| 代理接入层 | 支持多个原生代理提供方，并通过 ACP 实现通用代理接入 |
| 外部工具接入 | 使用 MCP 连接外部代理或工具 |
| 远程通信 | 局域网、Tailscale、T3 Connect |
| 代码版本管理 | Git、worktree、diff、commit、push、Pull Request |
| 命令行生态 | 提供 `t3` CLI；支持 `npx` 调用，说明至少提供了 npm 包分发形式 |
| 安装与分发 | Shell、PowerShell、Homebrew、WinGet、Scoop、Arch `yay`、Nix、Debian/Ubuntu `.deb` |
| 开源许可 | MIT License；商标和品牌另行管理 |

总体而言，该项目的核心技术路线是：**本地代理执行层 + 统一控制服务器 + 跨平台客户端 + ACP/MCP 集成 + Git 工作流 + 多种远程连接方式**。具体实现语言和框架需查阅仓库的架构文档、依赖清单或源码才能确认。

</details>

---

### 12. [jundot/omlx](https://github.com/jundot/omlx)
- 📅 **创建日期**：2026-02-13  
- 🔄 **最近更新**：2026-12-14  
- ⭐ **Stars**：13,340（日 +0｜周 +0｜月 +0）  
- 📝 **描述**：LLM inference server with continuous batching & SSD caching for Apple Silicon — managed from the macOS menu bar  

<details>
<summary><b>📈 Star 与 Commit 历史趋势</b></summary>

![omlx Star and Commit Trend](charts/jundot_omlx_trend.png)

> *橙色：累计 Stars｜蓝色：累计 Commits（次 Y 轴）*

</details>

<details>
<summary><b>📄 README 摘要</b></summary>

## 1. 项目做什么

**oMLX 是一个面向 Apple Silicon Mac 的本地大模型推理与管理平台**，目标是在 macOS 上提供兼具以下特点的 LLM 服务：

- **本地部署**：统一运行文本大模型、视觉语言模型（VLM）、OCR 模型、Embedding 模型、Reranker 和语音转录模型。
- **兼容主流 API**：提供 OpenAI 与 Anthropic 兼容接口，任意兼容客户端均可连接 `http://localhost:8000/v1`。
- **图形化运维**：通过原生 macOS 菜单栏应用和 Web 管理后台完成模型下载、加载、卸载、监控、聊天、基准测试及参数配置，无需频繁操作终端。
- **针对真实编码场景优化**：支持连续批处理、热/冷分层 KV 缓存、Claude Code 长上下文与长预fill优化，并可与 Codex、Copilot、OpenCode、OpenClaw 等编码代理集成。
- **单机与多机均可使用**：既可在单台 Mac 上管理多个模型，也支持实验性的多 Mac 分布式推理和双机预填加速。
- **多部署方式**：提供 macOS DMG 应用、Homebrew 后台服务以及源码安装；统一通过 `omlx start`、`stop`、`restart`、`serve` 管理服务。

运行环境要求为 **macOS 15 Sequoia、Python 3.11–3.13、Apple Silicon（M1～M5）**。

## 2. 关键功能

| 功能领域 | 主要能力 |
|---|---|
| **统一模型服务** | 同一服务器可同时提供 LLM、VLM、OCR、Embedding、Reranker 和语音转录服务；自动扫描模型目录下的子目录。 |
| **连续批处理** | 基于 `mlx-lm` 的 `BatchGenerator` 处理并发请求，最大并发数可通过 CLI 或管理后台调整。 |
| **分层 KV 缓存** | 采用类似 vLLM 的块式 KV Cache，结合前缀共享和 Copy-on-Write。热层保存在 RAM，冷层以 safetensors 格式写入 SSD；即使上下文发生变化或服务器重启，匹配前缀仍可恢复复用，无需从头计算。 |
| **KV 缓存压缩** | 提供 Affine4 和 Affine8 有符号 4/8 位缓存格式，使用 Metal TensorOps 加速解码注意力，并提供可移植的回退实现。 |
| **多模型内存管理** | 支持 LRU 自动淘汰、手动加载/卸载、模型固定、空闲 TTL 自动卸载，以及进程总内存上限控制；默认内存上限为系统内存减去 8GB。 |
| **单模型配置** | 可即时调整采样参数、Chat Template 参数、TTL、模型别名、模型类型覆盖等，无需重启服务。别名和目录名均可用于 API 请求。 |
| **配置档案（Profiles）** | 可保存并切换一组模型参数；还能以 `<模型>:<profile>` 形式暴露为独立 API 模型，复用同一引擎和内存，无需额外加载模型。 |
| **多模态支持** | VLM 支持多图聊天、Base64/URL/文件图片输入及带视觉上下文的工具调用；部分 MiMo 模型支持采样帧视频和 24kHz 音频，Qwen3.5/3.6/3.8 支持原生视频输入。 |
| **OCR 与语音识别** | 自动识别 DeepSeek-OCR、DOTS-OCR、GLM-OCR，并使用优化提示词；语音转录接口支持部分模型输出带说话人标签、时间范围和文本的分段结果。 |
| **管理后台** | `/admin` 提供实时监控、模型管理、聊天、基准测试和单模型设置；支持英语、韩语、日语、中文、法语、俄语、西班牙语和巴西葡萄牙语，所有 CDN 依赖均已本地化，可完全离线运行。 |
| **内置聊天界面** | 支持会话历史、模型切换、暗色模式、推理模型输出、VLM/OCR 图片上传，以及 PDF、DOCX、PPTX、TXT、MD 文档附件。 |
| **macOS 菜单栏应用** | 使用原生 Swift/SwiftUI 实现，可启停和监控服务器；提供按模型统计、使用时段热力图、跨重启保存的运行统计、崩溃自动重启和应用内自动更新。 |
| **模型下载器** | 可直接从管理后台搜索 Hugging Face、浏览模型卡并下载 MLX、GGUF 或全部格式；MLX 下载会保留必要文件，GGUF 下载会包含视觉投影器。 |
| **第三方集成** | 管理后台可一键配置 OpenClaw、OpenCode、Codex、Hermes Agent、Copilot、Pi、Mistral Vibe 和 DeepSeek Harness。`omlx launch codex`、`omlx launch copilot` 可向客户端注入服务器中的完整模型目录。 |
| **OpenAI/Anthropic 兼容 API** | 支持聊天与文本补全、Embedding、Rerank、模型查询、Tokenize/Detokenize、Anthropic Messages、音频转录等接口；同时支持流式 usage、`return_progress` 预填进度和 Anthropic adaptive thinking。 |
| **工具调用与结构化输出** | 支持 mlx-lm 支持的函数调用格式、JSON Schema、EBNF、正则约束和 MCP；可自动识别 Llama、Qwen、DeepSeek、Gemma、GLM、MiniMax、Mistral、Kimi、Longcat 等模型家族的专用工具调用标记。 |
| **性能基准测试** | 可一键测量 Prefill（PP）和文本生成（TG）速度，并执行部分前缀缓存命中测试，以反映真实请求场景下的性能。 |
| **外部推理引擎** | 可通过 Splash 的独立 Metal 引擎加载其支持的模型，包括模型目录中的 GGUF 文件；还可选择让 Splash 在单独进程中运行。 |
| **实验性多 Mac 推理** | 可将一个语言模型按内存容量拆分到多台 Mac，通过 MLX Pipeline Ranks、Ring 或 Thunderbolt RDMA/JACCL 协作；包含节点发现、SSH/运行时校验、分片规划、链路重平衡、实时分片与性能图等功能。 |
| **双机预填加速** | 辅助 Mac 可先处理长提示词的前几层，而主 Mac 继续持有模型、KV Cache 并执行解码；辅助节点也可为运行 NVIDIA GPU 的 Linux 主机，通过 `omlx-cuda-helper` 参与计算。 |
| **服务运维** | 支持前台运行、Homebrew 后台服务和 macOS 应用托管；默认模型目录为 `~/.omlx/models`、端口为 8000，并分别提供服务日志和结构化服务器日志。 |

## 3. 技术栈

| 技术层 | 技术与用途 |
|---|---|
| **操作系统与硬件** | macOS 15+、Apple Silicon（M1/M2/M3/M4/M5），依赖 Apple Metal 加速体系。 |
| **服务端语言** | Python 3.11–3.13；提供 pip、Homebrew 和 Makefile 安装流程。README 未明确具体 Python Web 框架。 |
| **核心推理框架** | **MLX / mlx-lm**，负责模型推理、批处理生成、Chat Template、工具调用及结构化输出。 |
| **原生桌面应用** | **Swift + SwiftUI**，实现 macOS 菜单栏应用、服务器生命周期控制、统计和自动更新；并非 Electron 应用。 |
| **原生计算内核** | 使用 **Metal** 编写和编译自定义原生内核，并使用 Metal TensorOps 执行 KV 压缩缓存的解码注意力。完整自定义内核构建需要 Xcode Metal Toolchain；官方 DMAG 镜像则提供预编译内核。 |
| **关键模型优化** | GLM-5.2、MiniMax M3、Qwen3.5 等模型依赖自定义内核；缺少内核时会回退到速度明显较慢的通用路径。 |
| **分布式推理** | MLX Pipeline Ranks、Ring 拓扑、Thunderbolt RDMA/JACCL；支持跨异构内存 Mac 的模型分片、计算与链路重平衡。 |
| **异构加速** | `omlx-cuda-helper` 可让 Linux + NVIDIA GPU 机器参与双机预填加速。 |
| **模型格式** | 主要支持 MLX 格式检查点；GGUF 可通过 Splash Metal 引擎间接提供；模型来源包括 Hugging Face。 |
| **缓存与存储** | RAM 作为热 KV Cache 层，SSD 作为冷 KV Cache 层，冷层数据使用 **safetensors** 格式持久化。 |
| **API 协议** | OpenAI API、Anthropic Messages API、SSE 流式响应、llama.cpp 风格预填进度、vLLM 风格 Tokenize/Detokenize，以及 MCP 工具协议。 |
| **结构化约束** | JSON Schema、EBNF、正则表达式 Grammar、模型专用 Reasoning Parser；支持 JSON、XML 等多种函数调用格式。 |
| **多模态依赖** | 使用 OpenCV（`opencv-python-headless`）处理 Qwen 系列原生视频输入；文档转换根据文件扩展名识别 PDF、DOCX、PPTX、TXT、MD 等类型。 |
| **管理前端** | Web 管理后台和内置聊天 UI，依赖已全部本地化以支持离线运行；README 未注明其具体前端框架。 |
| **安装与分发** | macOS `.dmg` 应用、Homebrew Tap、Git 源码、Make 安装目标；Homebrew 可注册为崩溃后自动重启的后台服务。 |
| **许可** | Apache License 2.0。 |

</details>

---

### 13. [LadybirdBrowser/ladybird](https://github.com/LadybirdBrowser/ladybird)
- 📅 **创建日期**：2024-05-30  
- 🔄 **最近更新**：2026-12-14  
- ⭐ **Stars**：11,194（日 +0｜周 +0｜月 +0）  
- 📝 **描述**：Truly independent web browser  

<details>
<summary><b>📈 Star 与 Commit 历史趋势</b></summary>

![ladybird Star and Commit Trend](charts/LadybirdBrowser_ladybird_trend.png)

> *橙色：累计 Stars｜蓝色：累计 Commits（次 Y 轴）*

</details>

<details>
<summary><b>📄 README 摘要</b></summary>

## 1. 项目做什么

Ladybird 是一个真正独立的网页浏览器，采用基于 Web 标准的新型浏览器引擎，目标是打造一个完整、可用于现代 Web 的浏览器。

项目目前仍处于 **Alpha（早期测试）阶段**，因此：

- 部分网站可能无法正常访问或运行；
- 浏览器可能偶尔崩溃；
- 用户可以在浏览器内部报告无法正常工作的网站；
- 崩溃后可以查看崩溃报告，并自行决定是否提交；
- 项目提供单独的隐私政策，说明崩溃报告等信息的处理方式。

Ladybird 当前支持：

- Linux；
- macOS；
- Windows（通过 WSL2）；
- 多种类 Unix 系统。

用户可以直接从官网下载 Linux/macOS 的 Alpha 版本，也可以按照项目提供的构建说明自行编译。

## 2. 关键特性

### 多进程架构

Ladybird 将浏览器工作拆分到多个进程中执行：

- **主 UI 进程**：负责浏览器界面和整体控制；
- **WebContent 渲染进程**：负责网页文档的渲染与脚本执行；
- **辅助进程**：分别处理网络、图像解码、图形合成、媒体播放等任务。

这种架构能够减少不同功能之间的相互影响，并提高浏览器整体的稳定性和安全性。

### 按网站隔离

来自不同网站的文档会运行在不同的渲染进程中。每个渲染进程都与系统其他部分进行沙箱隔离，避免恶意网页内容影响浏览器其他部分或宿主系统。

### 网络与图像处理进程隔离

图像解码和网络连接同样放在独立进程中完成，并且按网站分别隔离。这样可以增强浏览器抵御恶意内容的能力，提升网页加载和渲染过程的稳健性。

### 面向现代 Web 标准

项目以 Web 标准为基础构建新的浏览器引擎，目标是逐步支持现代网站所需的完整能力，包括：

- HTML/CSS 等网页内容的渲染；
- JavaScript 执行；
- WebAssembly；
- HTTP 网络访问；
- TLS 与加密通信；
- Unicode 和国际化支持；
- 图片、图形、音视频处理。

### 开发者与文档支持

项目提供：

- `Documentation/` 目录中的代码和技术文档；
- 独立的构建说明；
- 新贡献者入门文档；
- Issue 提交策略及详细的问题报告指南；
- Discord 社区用于讨论问题和参与开发。

项目采用 **2-clause BSD 许可证**。

## 3. 技术栈

Ladybird 的许多核心库目前继承自 **SerenityOS**，主要包括：

| 组件 | 作用 |
|---|---|
| **LibWeb** | Web 渲染引擎，负责网页内容解析与呈现 |
| **LibJS** | JavaScript 引擎 |
| **LibWasm** | WebAssembly 实现 |
| **LibCrypto / LibTLS** | 加密算法、密码学基础功能与传输层安全 |
| **LibHTTP** | HTTP/1.1 客户端 |
| **LibGfx** | 2D 图形库、图像解码和图像渲染 |
| **LibUnicode** | Unicode 字符处理、区域设置与本地化支持 |
| **LibMedia** | 音频和视频播放 |
| **LibCore** | 事件循环与操作系统抽象层 |
| **LibIPC** | 进程间通信 |

从架构上看，其核心技术方案包括：

- 基于 Web 标准的浏览器引擎；
- 多进程浏览器架构；
- 渲染进程沙箱；
- 按站点进行进程隔离；
- 网络、图形、媒体等功能的进程外处理；
- 基于 SerenityOS 核心库的跨平台实现。

所给 README 没有明确列出具体的编程语言或构建工具，因此仅凭该内容无法确认其主要实现语言及完整构建工具链。

</details>

---

### 14. [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything)
- 📅 **创建日期**：2026-03-08  
- 🔄 **最近更新**：2026-12-14  
- ⭐ **Stars**：6,898（日 +0｜周 +0｜月 +0）  
- 📝 **描述**："CLI-Anything: Making ALL Software Agent-Native" -- CLI-Hub: https://clianything.cc/  

<details>
<summary><b>📈 Star 与 Commit 历史趋势</b></summary>

![CLI-Anything Star and Commit Trend](charts/HKUDS_CLI-Anything_trend.png)

> *橙色：累计 Stars｜蓝色：累计 Commits（次 Y 轴）*

</details>

<details>
<summary><b>📄 README 摘要</b></summary>

## 1. 项目做什么

**CLI-Anything 是一个面向 AI Agent 的 CLI Harness 生成与分发框架**，目标是把原本主要面向人类用户、依赖 GUI 或专有接口的软件，转换成 AI Agent 可理解、可调用、可组合的命令行工具。

项目提供两条主要使用路径：

1. **使用现成 CLI**
   - 通过 **CLI-Hub** 浏览、搜索、安装、更新、卸载和启动社区生成的 CLI。
   - CLI-Hub 同时支持项目自己的 Harness，以及来自 PyPI、npm、Homebrew、系统工具等来源的第三方 CLI。

2. **为新软件生成 Agent-Native CLI**
   - 在 Claude Code、Cursor、Pi、OpenClaw、Codex、OpenCode、Hermes、GitHub Copilot CLI 等 Agent 平台中安装插件或 Skill。
   - 针对本地软件、代码仓库或内部工具运行七阶段 Harness 生成流程。
   - 自动形成结构化命令、可发现的帮助信息、Agent 技能定义及配套文档，使 Agent 能直接操作目标软件。

项目本身并不要求重写现有软件，而是通过 CLI 封装、原生 API、REST API、桌面自动化或 MCP 等方式，为不同软件建立统一的 Agent 调用层。

---

## 2. 关键功能

### Agent 原生 CLI 生成

- 通过七阶段生成流程，为原本没有 CLI 或难以被 Agent 使用的软件创建 Harness。
- 以 `HARNESS.md` 作为核心入口，并采用“渐进式披露”设计：
  - 核心说明集中展示；
  - 详细教程拆分到 `guides/`；
  - Agent 可根据任务按需加载，减少上下文占用。
- 自动生成 `SKILL.md`，让每个 CLI 都能被支持 SKILL 的 Agent 发现和安装。
- 所有 `SKILL.md` 统一放在顶层 `skills/` 目录，可通过一条 `npx skills add` 命令全局安装。

### CLI-Hub 集中注册表与包管理器

CLI-Hub 是项目的 CLI 发现、安装和生命周期管理中心，支持：

```bash
cli-hub list
cli-hub search <query>
cli-hub info <name>
cli-hub install <name>
cli-hub update <name>
cli-hub uninstall <name>
cli-hub launch <name> [args...]
```

主要能力包括：

- 浏览和搜索 CLI 注册表；
- 查看 CLI 详情、覆盖范围及安装信息；
- 安装、更新、卸载和启动 CLI；
- 支持 CLI-Anything 官方/社区 Harness 与公开第三方 CLI；
- 提供 Web Hub；
- 支持从 `pip`、`npm`、`brew`、捆绑工具和系统工具等不同来源安装；
- 注册表元数据、远程 `skill_md` 地址及安装来源检测。

### Agent 自主发现与安装

- 提供 **CLI-Hub Meta-Skill**，使 Agent 可以根据任务自行寻找并安装合适的 CLI。
- 可通过以下方式安装：

```bash
npx skills add HKUDS/CLI-Anything --skill cli-hub-meta-skill -g -y
```

- 兼容 OpenClaw、nanobot、Claude Code、Codex、Reasonix、Antigravity 等 SKILL-compatible Agent。
- Agent 可执行类似任务：

```text
在 CLI-Hub 中找到适合完成该任务的 CLI，并完成任务：...
```

### 面向 Agent 的统一接口规范

项目强调 CLI 作为人和 Agent 都能使用的通用接口：

- **结构化、可组合**：文本命令易于 LLM 理解和串联。
- **轻量、跨平台**：相较 GUI 或专用 SDK，依赖更少、通用性更强。
- **自描述**：通过 `--help` 自动提供命令文档。
- **结构化输出**：同时支持 JSON 和人类可读输出，降低 Agent 解析难度。
- **确定性**：保持命令行为稳定，便于规划、调用和验证。
- **Agent-First**：围绕自动发现、调用、错误处理和结果消费进行设计。

### 广泛的软件与工作流覆盖

项目已经或正在覆盖大量不同类型的软件，包括：

- **图像与创意设计**：GIMP、Inkscape、Krita、Sketch、Shotcut；
- **CAD、3D 与工程**：Blender、FreeCAD、QGIS、ArcGIS Pro、RenderDoc、Unreal Insights、UniMol Tools；
- **知识与文档管理**：Obsidian、Joplin、Zotero、Calibre；
- **办公与媒体**：LibreOffice、MuseScore、Rekordbox、VideoCaptioner、Kdenlive；
- **开发与自动化**：n8n、Godot、WireMock、Exa、OpenScreen、UEAtelier；
- **通信与服务集成**：Zoom、Novita AI、MiniMax 等。

演示场景可生成真实产物，包括 CAD 模型、3D 场景、流程图、游戏内容、字幕、图像、地图、视频和音乐文件等。

### 多 Agent 平台集成

- 以 Claude Code Marketplace 插件形式分发。
- 支持 Pi、OpenClaw、Cursor、OpenCode、Codex、Hermes、Reasonix、Qodercli、GitHub Copilot CLI 等平台。
- 同时提供插件、SKILL、CLI-Hub Meta-Skill 和独立 PyPI 包等不同接入方式。
- 部分 Harness 还采用 MCP 或应用内扩展方式，例如 ArcGIS Pro、UEAtelier 和 Safari 自动化。

### 工程质量与安全

- README 标示 **2,461 个测试通过**。
- 强调单元测试、端到端测试、冒烟测试和真实软件集成验证。
- 安全改进包括：
  - 防止路径穿越和符号链接逃逸；
  - Token 文件访问限制；
  - URL 校验与 DOM 清理；
  - 使用 `defusedxml` 处理不可信 XML；
  - 对写入、备份和敏感操作增加保护。
- 支持 macOS、Linux 和 Windows；部分流程针对 WSL、`cygpath` 和跨平台路径做了适配。

### 社区生态

- 社区成员可提交新的 CLI Harness、公开注册表条目或软件支持请求。
- 支持通过 PR 接入 CLI-Hub，合并后可获得社区贡献者身份。
- 提供中文、日文、德文文档，以及贡献指南、Skill 生成流程和测试规范。

---

## 3. 技术栈

### 核心开发栈

- **Python 3.10+**
- **Click 8.0+**：用于构建命令行接口。
- **Pytest**：核心测试框架。
- **Coverage / E2E 测试体系**：覆盖单元测试、端到端测试、冒烟测试及真实应用验证。
- **JSON + Human-readable 双输出模式**：兼顾 Agent 自动处理与用户直接阅读。

### CLI 与 Harness 结构

- **Command-line interface**
- **`HARNESS.md`**
- **`SKILL.md`**
- **`guides/` 渐进式文档目录**
- **七阶段 Harness Generator**
- **MCP、REST API、原生 CLI、桌面应用脚本和后端 API 适配层**

不同 Harness 会按目标软件组合使用相应技术，例如：

- Python 脚本和 Click 命令；
- 本地 REST API；
- SQLite / SQLCipher；
- `defusedxml`；
- 应用自带 CLI、插件或 MCP 接口；
- Windows、macOS、Linux 平台适配逻辑。

### 分发与安装体系

- **PyPI / pip**
  - 核心包：`cli-anything-hub`
- **npm / npx**
  - 用于安装 SKILL；
  - 同时可安装 npm 类型的公开第三方 CLI。
- **Homebrew**
  - 支持 CLI-Hub 公共注册表中的 brew 安装来源。
- **GitHub**
  - 托管源码、Issue、PR、Skill 文件；
  - 提供 Claude Code Marketplace 插件源。

### Agent 集成层

- SKILL-compatible Agent 协议；
- Claude Code 插件与 Marketplace；
- Pi Coding Agent 扩展；
- OpenClaw、Codex、Cursor、OpenCode、Hermes、Reasonix、Qodercli、GitHub Copilot CLI 等平台适配；
- CLI-Hub Meta-Skill；
- MCP、自定义 Agent Skill 和结构化 JSON 接口。

### 项目治理与文档

- **Apache 2.0 License**
- 多语言 README：中文、英文、日文、德文；
- GitHub Issue/PR 驱动的社区贡献流程；
- 配套技术报告与独立 CLI-Hub Web 前端。

</details>

---

### 15. [tt-a1i/archify](https://github.com/tt-a1i/archify)
- 📅 **创建日期**：2026-04-15  
- 🔄 **最近更新**：2026-12-14  
- ⭐ **Stars**：3,971（日 +0｜周 +0｜月 +0）  
- 📝 **描述**：Turn any idea, plan, or codebase into an interactive diagram or one-page answer: 10 diagram types, Architecture Diagnosis, Story video and PR walkthroughs. An Agent Skill for Claude Code, Codex, Cursor and more.  

<details>
<summary><b>📈 Star 与 Commit 历史趋势</b></summary>

![archify Star and Commit Trend](charts/tt-a1i_archify_trend.png)

> *橙色：累计 Stars｜蓝色：累计 Commits（次 Y 轴）*

</details>

<details>
<summary><b>📄 README 摘要</b></summary>

## 1. 项目是做什么的？

**Archify** 是一个免费、开源的 AI 可视化与交互式图表生成工具。它通过 Claude Code、Codex、Cursor、OpenCode 等 AI 编程代理，把用户的想法、问题、计划、代码仓库或 PR/MR 转换为可探索、可修改、可分享的**交互式 HTML 文件**。

主要用途包括：

- 用自然语言生成流程图、时序图、架构图、工作流图等。
- 读取代码仓库，生成有源码依据的系统架构图。
- 将复杂问题整理成“一页式答案”，结合文字、表格、步骤、代码和图表进行解释。
- 分析代码依赖、循环依赖、耦合关系和复杂度热点。
- 为图表添加引导式故事、旁白和视频。
- 解释 Pull Request 或 Merge Request 的变更，并在图上直接标出变化。

它既可以从一句描述开始，也可以分析真实代码库。其核心定位是：**将“内容理解与规划”转化为可交互、可验证、可分享的可视化成果**。

---

## 2. 核心功能

### 自然语言驱动的交互式图表

- 支持约 **10 种图表类型**，涵盖架构、工作流、时序、服务关系等场景。
- 用户可以继续通过对话修改内容，例如：
  - 添加认证流程；
  - 高亮缓存未命中路径；
  - 切换亮色或暗色主题；
  - 追踪某个节点的全部下游依赖。
- 图表支持节点详情、路径探索、范围过滤、上下游追踪和关系聚焦。

### 一页式 Explainer 答案

适合回答架构、性能、诊断、比较和报告类问题：

- **结论优先**，先给出答案及理由，再按问题拆分多个面板。
- 每个面板可包含步骤、表格、图表、代码和经过验证的图示。
- 引用内容使用编号来源；仓库代码片段会绑定到具体 commit。
- 单个 HTML 支持四种样式、亮色和暗色主题。
- 可导出 PNG、WebP、JPG 长图，也可通过浏览器打印为 PDF。
- 用户可以针对某个面板继续提问，让 AI Agent 只修改该面板。

### 源码支撑的仓库架构分析

- Agent 可以读取整个仓库并生成系统架构图。
- 图表组件和关系能够追溯到具体源码。
- 示例分析结果会固定在特定 commit，避免后续代码变化导致结论失真。
- 提供类型化 JSON 数据源、验证回执以及 Proof Lab 中的可复现实例。

### Architecture Diagnosis / Code Analysis

内置于 Archify Skill，无须额外安装，可分析：

- 依赖循环；
- 高耦合模块；
- 复杂度热点；
- 分层规则或架构边界违规；
- 各组件的问题数量及其对应源码。

支持分析的代码语言包括：

- JavaScript / TypeScript
- Python
- Java
- Go
- Rust
- C / C++

分析结果可呈现为依赖星图、2D 关系图或 3D 模型，并生成可交回给 AI Agent 执行的修复任务。

### Story 模式与视频导出

- 可为任意图表添加时间线、字幕和引导步骤。
- 多个图表可以编排为统一舞台页面。
- 可导出 **1080p、60 fps** 的 WebM 或 MP4 视频。

### PR / MR Walkthrough

- 解释 Pull Request 或分支中的变更。
- 直接在架构图上标记发生变化的位置。
- 可将亮色和暗色架构图附加到 GitHub PR 或 GitLab MR。
- 默认安装包含 `archify-pr` Skill，仅在存在实质性差异时提供相关能力。

### 自包含 HTML 与可扩展生态

- 最终产物通常是独立 HTML，下载后即可用浏览器打开。
- 查看和交互不要求安装 Archify；只有外部网站和地图链接需要联网。
- 用户或社区可在生成后继续添加链接、业务逻辑和交互。
- 社区案例已覆盖团队协作、旅行规划、法律引用检查、合同审查、事故复盘等场景。

### 主题、导出与分享

- 亮色、暗色主题一键切换。
- 静态图、动态图和分享卡片导出。
- Route Share Card 和 Reach Share Card 可生成 **1200×630 PNG**。
- 可通过 AI Agent 对产物继续迭代，形成“生成—修改—导出”的工作流。

### 兼容的 AI Agent

README 中列出的集成包括：

- Claude Code
- Codex CLI
- Cursor
- OpenCode
- GitHub Copilot
- Devin

项目采用 Agent Skill 形式分发，因此不绑定某一家模型 API；主要通过用户已经配置好的 AI 编程代理完成内容理解和图表生成。

---

## 3. 技术栈与实现形态

| 技术层 | 实现方式 |
|---|---|
| **核心形态** | AI Agent Skill。工作流由 `archify`、`archify-pr` 等 Skill 驱动，用户主要通过自然语言与代理交互。 |
| **安装与分发** | 支持读取 `llms.txt` 自动安装，也支持通过 `npx -y skills@latest add ...` 安装到不同 AI Agent；安装层使用 Node.js/npm 生态的 `skills` CLI。 |
| **Agent 集成** | Claude Code、Codex CLI、Cursor、OpenCode、GitHub Copilot、Devin；可通过全局规则文件配置 Explainer 的 `offer`、`on-demand`、`proactive`、`always-on` 等模式。 |
| **前端产物** | 明确采用自包含的浏览器端 HTML。节点卡片、路径追踪、主题切换、导出等能力在浏览器中运行；README 未披露是否使用 React、Vue、Svelte 等具体前端框架。 |
| **数据格式** | 类型化 JSON 数据源、HTML 可视化产物、源码引用信息以及验证回执。源码引用可固定到具体 commit。 |
| **代码分析语言** | JS/TS、Python、Java、Go、Rust、C、C++，用于仓库结构、依赖和复杂度分析。 |
| **协作平台集成** | GitHub Pull Request、GitLab Merge Request，可附加可视化变更说明。 |
| **媒体与导出** | PNG、WebP、JPG、PDF、1200×630 分享卡，以及 1080p/60 fps 的 WebM、MP4 视频。 |
| **仓库目录结构** | `archify/` 为核心 Skill；`archify/modules/code-analysis/` 为代码分析模块；`website/public/`、`docs/`、`examples/` 分别承载网站资源、文档和示例 HTML。 |
| **产品部署方式** | 核心产物以本地、自包含、离线可打开为主；官网和在线案例库是单独的 Web 服务。README 未描述核心生成过程是否依赖后端或数据库。 |
| **项目元数据** | 当前稳定版本为 `v3.3.5`，采用 Apache License 2.0。 |

总体技术路线可以概括为：**AI Agent Skill 负责理解与生成，JSON 保存结构化图谱，浏览器端自包含 HTML 负责交互和展示，专用代码分析模块负责仓库诊断**。README 中提到的 Mermaid、draw.io 和 D2 是竞品对比项，不能据此认定 Archify 使用了这些框架。

</details>

---

### 16. [hindsightai/hindsight](https://github.com/hindsightai/hindsight)
- 📅 **创建日期**：2025-10-30  
- 🔄 **最近更新**：2026-12-14  
- ⭐ **Stars**：3,670（日 +0｜周 +0｜月 +0）  
- 📝 **描述**：Hindsight: Agent Memory That Learns  

<details>
<summary><b>📈 Star 与 Commit 历史趋势</b></summary>

![hindsight Star and Commit Trend](charts/hindsightai_hindsight_trend.png)

> *橙色：累计 Stars｜蓝色：累计 Commits（次 Y 轴）*

</details>

<details>
<summary><b>📄 README 摘要</b></summary>

## 1. 项目做什么

**Hindsight 是一个面向 AI Agent 的长期记忆系统**，目标不只是保存和检索历史对话，而是让 Agent 能够持续吸收新信息、形成稳定认知，并在后续交互中复用这些经验。

它提供三个核心操作：

- **Retain（记忆写入）**：使用 LLM 从输入中提取事实、时间信息、实体和关系，经过规范化后写入记忆库，并建立实体、时间序列、稀疏/稠密向量索引及元数据。
- **Recall（记忆检索）**：并行执行语义向量检索、BM25 关键词检索、图关系检索和时间范围过滤，再通过倒数排名融合（Reciprocal Rank Fusion）与交叉编码器重排生成结果。
- **Reflect（反思推理）**：不只查找已有答案，而是综合多个记忆形成新连接，用于风险分析、原因总结、机会发现等需要深度推理的场景。

其记忆模型采用类似人类认知的分层结构：

- **World Facts**：世界事实。
- **Experiences**：Agent 自身经历。
- **Observations**：由多条记忆归纳出的、带证据支持的去重认知。
- **Mental Models**：针对某个问题的长期、持续更新的理解。
- **Pages**：由记忆库自动维护的活文档，可搜索并导出为 Markdown。
- **Decision Models**：以结构化类型结果代替自然语言，供检索、记忆整合、反思和页面更新等环节直接使用，从而减少 LLM 调用。
- **Banks**：按 `bank_id` 隔离的记忆库，可分别对应用户、项目、Agent 或其他业务实体。

项目支持从个人嵌入式使用到企业级部署：既可以在 Python 进程中无服务器运行，也可以通过 Docker、PostgreSQL、Kubernetes/Helm 或托管云服务运行。

---

## 2. 关键功能

### 记忆与检索能力

- 使用稀疏/稠密向量表示、实体关系图和时间序列组织记忆。
- Recall 同时使用四路检索：
  - 语义相似度；
  - BM25 精确关键词匹配；
  - 实体、时间和因果关系图检索；
  - 时间范围过滤。
- 使用 RRF 合并多路结果，再通过交叉编码器重排，并按 Token 限制裁剪。
- Observations 在后台自动整合相关事实：
  - 保存支持证据和原文引用；
  - 维护证据数量；
  - 新证据到来时修正或扩展原认知，而不是直接静默覆盖。
- Mental Models 可缓存已经形成的稳定答案；读取时无需再次检索或调用 LLM。
- Pages 可组织成类似 Wiki 的目录结构，并投影为普通 Markdown 文件。

### 集成方式

- 提供 Python、Node.js/TypeScript、Go 客户端及 CLI。
- 提供 REST API 和每个记忆库对应的 MCP Server：
  - `http://localhost:8888/mcp/{bank_id}/`
- MCP 客户端可以直接调用 `retain`、`recall` 和 `reflect`。
- 提供 LiteLLM Wrapper，只需少量代码即可让现有 LLM 客户端在调用前自动检索记忆、调用后自动保存对话：
  - 支持 OpenAI、Anthropic 等客户端；
  - 底层通过 LiteLLM 覆盖 100 多个模型；
  - 可按调用配置记忆库、召回预算、事实类型以及使用 Recall 或 Reflect。
- 提供 60 多种集成，包括：
  - Claude Code、Codex、Cursor、GitHub Copilot、Cline、Aider、Zed、OpenHands 等编程 Agent；
  - LangGraph/LangChain、LlamaIndex、CrewAI、Pydantic AI、OpenAI Agents SDK、Google ADK、AutoGen、Vercel AI SDK 等框架；
  - n8n、Zapier、Dify、Flowise 等低代码工具；
  - ChatGPT、Perplexity、Obsidian、Pipecat、Vapi 等应用。

### 编程 Agent 专用能力

`@vectorize-io/hindsight-coding-agents` 可以自动：

- 为每个代码仓库建立独立记忆库；
- 从 Git 历史和历史会话中摄取项目信息；
- 在 Agent 启动时注入相关长期项目记忆；
- 维护架构、开发规范和进行中工作等页面；
- 自动接入多个 CLI 编程工具，无需额外初始化命令。

此外还可以安装 Hindsight 文档 Skill，让 Claude Code、Cursor 等 AI 编程助手直接访问项目文档。

### 部署与平台支持

支持以下部署方式：

- Docker 单容器运行；
- Docker Compose 加外部 PostgreSQL；
- 裸机通过 pip 安装；
- Kubernetes + Helm；
- Python 嵌入式运行，无需独立服务器；
- Hindsight Cloud 托管服务，提供自动扩缩容、仪表盘、备份、团队协作和 99.9% SLA；
- Windows、隔离网络环境和企业部署。

数据库支持：

- `pg0` 嵌入式持久化；
- 外部 PostgreSQL；
- 企业场景的 Oracle AI Database。

平台覆盖 Linux x86_64/ARM64、macOS Apple Silicon/Intel 和 Windows x86_64；Intel Mac 的裸机安装需要使用 `hindsight-all-slim`。

### LLM 与模型兼容性

通过 `HINDSIGHT_API_LLM_PROVIDER` 支持 25 个以上模型提供方，包括：

- 托管服务：OpenAI、Anthropic、Gemini、Groq、Bedrock、Vertex AI、MiniMax、DeepSeek 等；
- 本地模型：Ollama、LM Studio、llama.cpp；
- 任意 OpenAI 兼容接口；
- LiteLLM、LiteLLM Router 等网关；
- 可直接使用 ChatGPT Plus/Pro、Claude Pro/Max、Cursor 和 GitHub Copilot 订阅。

### 性能与采用情况

- README 宣称 Hindsight 在 LongMemEval 长期记忆基准上达到当时领先水平，并提供按模型统计的准确率、延迟和成本数据。
- Hindsight 的部分基准结果由 Virginia Tech Sanghani Center 和 The Washington Post 独立复现；其他项目的数据由软件厂商自行报告。
- README 表示该系统已被部分 Fortune 500 企业及 AI 初创公司用于生产环境。

项目采用 **MIT License**，同时提供完整文档、Cookbook、集成目录、在线基准、论文及托管版本。

---

## 3. 技术栈

| 层级 | 技术与组件 |
|---|---|
| 服务端与嵌入式 API | Python/PyPI 包 `hindsight-api`、`hindsight-all`；提供 `hindsight-api` 命令及嵌入式 `HindsightServer` |
| Python SDK | `hindsight-client`，提供 `Hindsight`/`HindsightClient` 客户端 |
| Node.js/TypeScript SDK | npm 包 `@vectorize-io/hindsight-client`，另有嵌入式 npm 方案 |
| Go SDK | `github.com/vectorize-io/hindsight/hindsight-clients/go` |
| 命令行工具 | 独立 CLI，可通过 Shell 脚本安装 |
| API 与协议 | HTTP REST API、Model Context Protocol（MCP） |
| LLM 接入层 | LiteLLM、原生 OpenAI/Anthropic Wrapper、OpenAI-compatible API |
| LLM 提供商 | 25+ 托管、本地及网关型提供商 |
| 检索技术 | 稠密/稀疏向量检索、BM25、实体关系图、时间序列与时间过滤、RRF、Cross-Encoder 重排 |
| 记忆处理 | LLM 事实/实体/关系抽取、规范化、后台 Observation 整合、类型化 Decision Model |
| 存储 | `pg0` 嵌入式数据库、外部 PostgreSQL、Oracle AI Database |
| 部署与编排 | Docker、Docker Compose、Kubernetes、Helm、裸机 pip、Hindsight Cloud |
| 平台 | Linux、macOS、Windows，支持 x86_64 与 ARM64 |
| 前端/UI | 内置 Web UI，运行时默认监听 `9999` 端口；README 未披露具体前端框架 |
| API 服务端口 | 默认监听 `8888` 端口 |
| 集成生态 | 60+ 官方集成，覆盖编程 Agent、Agent 框架、低代码平台及应用 |
| 分发渠道 | PyPI、npm、Docker 镜像、OCI Helm Chart、托管 API |
| 开源许可 | MIT License |

README 没有明确披露核心服务使用的 Web 框架、前端框架或底层向量数据库实现，因此不能仅据此确定具体技术选型。

</details>

---

### 17. [cursor/plugins](https://github.com/cursor/plugins)
- 📅 **创建日期**：2026-01-23  
- 🔄 **最近更新**：2026-12-14  
- ⭐ **Stars**：1,619（日 +0｜周 +0｜月 +0）  
- 📝 **描述**：Cursor plugin specification and official plugins  

<details>
<summary><b>📈 Star 与 Commit 历史趋势</b></summary>

![plugins Star and Commit Trend](charts/cursor_plugins_trend.png)

> *橙色：累计 Stars｜蓝色：累计 Commits（次 Y 轴）*

</details>

<details>
<summary><b>📄 README 摘要</b></summary>

## 1. 项目用途

这是一个 **Cursor 官方插件仓库**，用于为 Cursor 提供面向开发工作流、第三方工具及 SaaS 服务的可安装扩展。

主要作用包括：

- 为 Cursor 增加代码审查、测试、持续学习、任务编排、文档可视化等工程能力。
- 让编码智能体能够调用 GitHub、Playwright、Google Workspace、CRM、ERP、金融交易、广告分析等外部服务。
- 支持通过插件创建应用、脚本和自动化流程，并扩展到语音、浏览器操作及多智能体协作。
- 每个插件都是独立目录，包含自己的 `.cursor-plugin/plugin.json` 清单文件；核心插件主要位于仓库根目录，第三方集成位于 `third_party/`。
- 插件作者既包括 Cursor，也包括 Eric Zakariasson、Lauren Tan、Dylan Gattey 等个人或团队。

仓库更接近一个 **插件集合与市场目录**，而不是单一应用。

## 2. 关键功能

### 插件体系与分发

- 每个插件均可独立安装、配置和维护。
- 插件清单提供 `name`、作者、分类和市场描述等元数据。
- 当前可见分类包括：
  - Developer Tools
  - Productivity
  - Integrations
  - Utilities
  - Finance and Legal
- 同时包含 Cursor 自研插件和社区或定制插件。

### 开发流程与代码质量

- **Teaching**：技能映射、练习计划和 学习复盘。
- **Continual Learning**：根据对话记录，以高信号要点持续更新 `AGENTS.md`。
- **Cursor Team Kit**：覆盖 CI、代码审查、发布、本地自动化和验证的团队工作流。
- **Thermos**：执行严格的安全性、正确性和代码质量审查，可使用并行子智能体，并支持生成可合并 PR 的流程。
- **pstack / dyl-stack**：强调少写代码但保证质量、根因分析、算法优先、简洁交付及并行智能体工作流。
- **Advisor**：在重大决策、遇到困难或任务完成前咨询更强的模型。
- **Ralph Loop**：使用 “Ralph Wiggum” 式迭代自引用 AI 循环持续推进任务。

### 插件与智能体开发

- **Create Plugin**：创建并校验新的智能体插件。
- **Agent Compatibility**：通过 CLI 扫描仓库兼容性，并由智能体检查启动流程、参数校验和文档是否与实际实现一致。
- **CLI for Agents**：提供适合编码智能体调用的 CLI 设计模式，包括参数、示例、管道、错误处理、幂等性和 `--dry-run`。
- **Cursor SDK**：使用 TypeScript SDK 构建应用、脚本和自动化。
- **Origin Apps**：用于构建 Cursor Origin API 应用，涵盖凭据、权限范围、Webhook、分页和错误处理，并提供将现有 GitHub App 迁移到 Origin 的规划能力。
- **Orchestrate**：将大型任务拆分给并行云端智能体，通过规划器、执行器、验证器和结构化交接进行协作。

### 审查、文档与可视化

- **PR Review Canvas**：按重要性分组渲染 PR 差异，形成审查画布。
- **Docs Canvas**：将文档渲染为可导航画布。
- **Excalidraw**：从对话中生成并导出手绘风格图表。
- **Power BI**：浏览工作区并渲染报表页面。

### 浏览器、语音与实时交互

- **Playwright**：在真实浏览器中导航、点击、截图和执行测试。
- **Grok Voice**：支持实时语音对话、语音转文字、文字转语音，以及基于日志的语音会话修复循环。

### 第三方生产力与协作服务

覆盖的代表性服务包括：

- **Google Workspace**：Gmail、Google Drive、Google Calendar、Google Docs、Google Sheets、Google Slides。
- **Microsoft 协作套件**：Teams、SharePoint。
- **项目与知识管理**：Todoist、Smartsheet、Wrike、Coda、Guru、Notion 类知识检索能力。
- **会议与笔记**：Zoom、Fireflies、Otter、Fathom、Circleback、Craft、Mem、Readwise。
- **国际协作套件**：Lark、Feishu、Lark Base，以及 WhatsApp Business、RingCentral Phone/Chat。
- **代码与研发平台**：GitHub，可管理仓库、Issue、PR 和 Actions。

### 数据、云与 AI 平台

- **Google Cloud BigQuery**：浏览数据集和表并执行 SQL。
- **Databricks Genie**：使用自然语言查询工作区数据。
- **Statsig**：管理功能开关、实验、动态配置和指标。
- **Google Analytics / Search Console**：运行 GA4 报表、配置属性、检查 URL、管理站点地图。
- **Vanta**：查询和修复合规测试、控制项、框架、风险及漏洞。

### CRM、销售、招聘与人力资源

- **CRM 与销售**：Salesforce、HubSpot、Attio、Zoho CRM、Lark Base、HighLevel。
- **招聘与人才**：Ashby、Gopuff 之外的招聘平台包括 Juicebox、Workable、Upwork，以及 Outreach、Amplemarket 等线索和招聘系统。
- **人力资源与薪酬**：Workday、Gusto、Rippling、Brex。
- **客户服务**：Intercom、Zoho Desk、ServiceNow。

### 营销、广告与 SEO

- **广告平台**：Google Ads、X Ads、Meta Ads、TikTok for Business。
- **SEO 与网站分析**：Semrush、Ahrefs、Similarweb、GoDaddy。
- **线索与外联**：Clay、Outreach、Amplemarket、Klaviyo、Customer.io、MailerLite、Brevo。
- **表单与用户研究**：Typeform、Jotform。

### 企业 ERP、财务与金融交易

- **ERP/财务系统**：QuickBooks、Zoho Books、SAP S/4HANA Cloud、Microsoft Dynamics 365 Sales、Business Central、Oracle Fusion Cloud ERP。
- **发票与支付**：Square、Docusign。
- **费用与财务数据**：Navan、Xero、Finary、Finance。
- **证券与交易**：Robinhood、Coinbase、eToro、Questrade、Interactive Brokers、Webull。
- **研究数据**：S&P Global、Daloopa、PitchBook、Meltwater。
- **交易指令通常先预览或起草，再由用户确认执行**；QuickBooks 还支持发票、应收应付、现金流、工资及融资等业务流程。

### 电商、通信与基础设施

- **电商**：Shopify，可查询商品、订单、客户、库存和销售情况。
- **通信**：Tailscale 让 Grok Bot 访问私有 Tailnet 中的 MCP 服务；Gopuff 通过官方 MCP Server 完成登录、搜索、购物车和下单。
- **可扩展服务调用**：ServiceNow 支持调用管理员在实例中发布的工具。

## 3. 技术栈

README 中明确或可以从功能描述确认的技术组成包括：

- **插件清单与配置**
  - 使用 JSON。
  - 每个插件包含 `.cursor-plugin/plugin.json`。
  - 清单承载插件名称、作者、分类和描述等市场元数据。

- **TypeScript**
  - `cursor-sdk` 明确提供 TypeScript SDK。
  - 可用于构建应用、脚本和自动化流程。
  - README 未给出其他插件是否也统一使用 TypeScript，因此不能确定整个仓库的唯一实现语言。

- **智能体与多智能体编排**
  - 支持 Agent、Skills、子智能体、规划器、执行器、验证器和结构化交接。
  - 包含 CLI 驱动的扫描与校验流程，以及迭代式 AI 循环。

- **外部 API 与 Webhook**
  - 大量插件通过第三方 SaaS API 查询数据、创建内容或执行操作。
  - Origin Apps 插件还明确涉及凭据、权限范围、Webhook、分页及错误处理。

- **MCP**
  - Tailscale 插件用于连接私有网络中的 MCP Server。
  - Gopuff 插件通过 Gopuff 官方 MCP Server 完成电商操作。

- **浏览器自动化**
  - Playwright 插件负责真实浏览器中的导航、点击、截图和测试。

- **内容渲染与可视化**
  - 包含 PR 差异画布、文档画布、Power BI 报表渲染和 Excalidraw 图表导出等能力。

- **领域连接器**
  - 技术上以大量针对具体 SaaS 的 API 适配器或工具封装为主，覆盖办公、代码托管、CRM、ERP、广告、金融、电商、云计算和合规平台。

README 没有提供仓库级构建工具、包管理器、测试框架、依赖管理方式或统一运行时信息；且提供的插件清单在 Tesla 条目处被截断，因此上述技术栈总结以可见内容为准。

</details>

---

### 18. [PurpleDoubleD/locally-uncensored](https://github.com/PurpleDoubleD/locally-uncensored)
- 📅 **创建日期**：2026-03-24  
- 🔄 **最近更新**：2026-12-14  
- ⭐ **Stars**：0（日 +0｜周 +0｜月 +0）  
- 📝 **描述**：The all-in-one local AI studio for your desktop: chat, image and video generation and a coding agent in one free, open source app. Windows and Linux. No Docker, no terminal, no cloud required.  

<details>
<summary><b>📄 README 摘要</b></summary>

## 1. 项目用途

**Locally Uncensored（LU）** 是一款开源的桌面及移动端本地 AI 工作台，目标是在一个应用中统一完成：

- 本地大模型聊天
- 图片与视频生成、编辑
- 编程助手与代码代理
- 通用工具型 AI Agent
- 本地语音对话
- AI 电脑操作
- 手机与电脑之间的远程访问

项目强调“安装即用”：本地模式下，聊天、图片、视频和代码等任务可以在自己的电脑或手机上运行，不要求用户配置 Docker、终端或配置文件，也不需要注册账号。应用会自动检测并安装所需的 AI 引擎，同时提供图形化的模型管理、下载和硬件适配提示。

除了本地模式，项目还提供可选的 **LU Cloud/LU Labs Cloud**：当本地显卡无法运行较大的模型时，可切换到托管 GPU；本地功能仍然免费，Cloud 支持积分包或订阅计划。

主要目标用户是希望从初次尝试到日常使用都能获得简单、本地化 AI 环境的个人开发者、创作者和普通用户。

## 2. 主要功能

### 统一工作区

应用将主要能力整合为同一窗口中的多个标签页：

- **Chat**：本地模型聊天
- **Create**：图片和视频创作
- **Code**：代码代理
- **Agent**：工具调用与自动化
- **Voice**：语音交互
- **Computer Control**：操作桌面应用

用户可以在不同工作模式之间切换并复用相同模型、角色和素材。

### 模型与运行环境管理

- 支持 Ollama、LM Studio 等已有本地 AI 引擎，也可以一键安装所需引擎。
- 内置模型管理器，根据显存和内存标记模型是否适合当前硬件。
- 支持一键下载模型，也可直接复用 Ollama、LM Studio 已保存的模型，避免重复复制。
- 文本聊天通常可在拥有 8 GB 内存的大多数电脑上运行。
- 图片生成一般需要 6–8 GB 显存，较大的视频模型通常需要 12 GB 以上显存。
- 支持本地模型与云端模型切换。

### Chat

- 支持直接回答、实时显示思考过程，以及可调“思考强度”的模型。
- 支持视觉模型，可上传图片并进行理解或问答。
- 支持通过本地索引与自己的文档对话。
- 支持跨会话记忆、角色切换及语音输入和朗读。
- 可导入 ChatGPT、Claude 和 Gemini 的历史对话。
- 长对话会自动将较早内容折叠为摘要，以减少上下文长度压力。
- 聊天中可直接生成图片。

### Create：图片与视频

应用内置并负责启动、修复和更新 **ComfyUI**，但不要求用户操作节点工作流。主要创作通道包括：

- 文生图
- 图片编辑与图生图
- 蒙版重绘
- 背景移除
- 文生视频与图生视频
- 图片动画化
- 视频延长与运动控制
- 数字人说话
- 音乐生成
- Character Studio

Character Studio 可在本地显卡上训练角色，并将结果直接放入本地 LoRA 目录。应用还提供：

- LoRA 选择器及强度调节
- 图片、视频等作品的统一图库
- 图片放大和物体移除功能；其中这两项仅支持云端执行

### Code：编程代理

- 自动建立代码仓库结构图。
- 只修改用户要求的代码范围。
- 应用修改前先展示差异，便于审查。
- 自动运行测试并读取失败信息。
- 提供带类型约束的 Git 工具。
- 支持项目级 `.lurules` 规则文件。
- 提供 Ask、Plan 和 Bypass 等会话模式。
- 集成文件浏览器、文件预览和多项目工作区。
- 可为任意消息之前的执行状态回退。
- 支持按计划运行任务的 watcher。
- 设置中提供由令牌保护的 **OpenAI 兼容本地 API**，可将本机模型提供给其他编程工具使用。

### Agent：工具型代理

Agent 模式可使用：

- 网页搜索与网页内容抓取
- 文件读写
- Shell 与代码执行
- 截图
- 图片和视频生成
- 用户自己的 MCP 服务器

长时间任务可转入后台代理执行，并通过面板查看运行状态。所有工具调用都经过用户可控的权限检查；被设为只读的运行过程不能写入文件。

### Voice 语音功能（Beta）

- 与当前聊天模型进行语音对话。
- 语音识别、声音生成和轮次判断均可在本地运行。
- 提供 15 种英文声音。
- 用户可通过说话打断模型回答。
- 语音模型可使用 Agent 工具，并沿用相同的权限控制。
- 可限制工具访问工作区目录或整台电脑。
- 当前仅支持本地模式，开启 Cloud 后会隐藏该功能。

### Computer Control 电脑控制（Beta）

- 模型通过屏幕画面理解界面，并控制鼠标和键盘。
- 默认关闭，首次在新会话中使用时需要授权。
- 默认每次操作前都会询问，也可以开启自主会话。
- 不操作终端、密码管理器和密码输入框。
- 发送、购买、删除以及无文字按钮等敏感操作必须由用户确认。
- 移动鼠标可以暂停自主会话，并提供快捷键随时停止。

### 移动端与远程访问

- 提供 Android APK；iPhone 版本正在等待 App Store 审核，Google Play 版本计划后续推出。
- 手机端可以离线运行模型并聊天，本地对话保留在设备中。
- 支持针对手机内文档进行问答，以及记忆和角色功能。
- 可选择使用 LU Cloud 的更大模型、图像、视频和听写能力。
- 可通过家庭 Wi-Fi 访问电脑上的 LU。
- 支持二维码与验证码配对、局域网访问和 Cloudflare Tunnel。
- 远程功能默认关闭，并会列出当前已连接设备。

### 比较、测试与更新

- 并排比较两个模型。
- 在本机对模型进行速度、成本和正确性基准测试。
- 通过带签名的更新通道接收更新。
- Windows、Linux、macOS 和 Android 均提供对应安装包。
- 支持 Windows、Linux、macOS、Apple Silicon，以及 Android 7.0 以上的 arm64 设备。
- macOS 版本当前处于 Beta，Intel Mac 暂不支持；部分远程访问和自动更新能力尚未完全验证。

## 3. 技术栈

### 应用与开发工具

- **Tauri**：用于构建跨平台桌面应用。
- **Node.js 与 npm**：项目依赖安装和开发脚本管理。
- **Web 前端**：README 中提供浏览器开发模式，具体前端框架未明确说明。
- **GitHub Actions**：自动构建各平台发布包并执行发布流程。
- **Minisign**：用于验证签名更新通道。

### 本地 AI 推理与生成

- **Ollama**
- **LM Studio**
- **其他可接入的本地模型引擎**
- **ComfyUI**：负责本地图片和视频生成工作流。
- **MCP（Model Context Protocol）**：用于接入用户自己的 Agent 工具服务。
- **OpenAI 兼容 API**：将本地模型统一暴露给其他编码工具。
- **Whisper、Parakeet**：用于语音听写或相关语音处理能力。

### 打包与分发

- **NSIS / MSI**：Windows 安装包。
- **AppImage / DEB / RPM**：Linux 安装包。
- **DMG**：macOS Apple Silicon 安装包，并使用 Apple Developer ID 签名和公证。
- **APK**：Android 安装包。

### 网络、云端与远程访问

- **LAN**：手机与电脑在同一局域网内通信。
- **Cloudflare Tunnel**：提供远程连接能力。
- **LU Cloud / LU Labs Cloud**：使用托管 GPU 运行大型聊天、图片和视频模型。
- 移动端与桌面端使用二维码、验证码和设备配对机制进行连接。

### 许可与质量保障

- **AGPL-3.0** 开源许可证。
- **CodeQL** 用于代码安全扫描。
- **OpenSSF Scorecard** 用于开源安全评估。
- **SignPath / SignPath Foundation** 为 Windows 代码签名提供支持。

</details>

---

### 19. [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills)
- 📅 **创建日期**：2026-01-02  
- 🔄 **最近更新**：2026-12-14  
- ⭐ **Stars**：0（日 +0｜周 +0｜月 +0）  
- 📝 **描述**：Teach your agent to use Obsidian and open formats including Markdown, Bases, JSON Canvas.  

<details>
<summary><b>📄 README 摘要</b></summary>

## 1. 项目用途

这是 Obsidian 官方维护的 **`obsidian-skills`** 项目，提供一组面向 Obsidian 的 **Agent Skills（智能体技能）**，用于增强 AI 智能体处理 Obsidian 知识库的能力。

这些技能遵循 [Agent Skills 规范](https://agentskills.io/specification)，因此可被支持该规范的多种智能体和开发工具使用，包括：

- Claude、Claude Code、ChatGPT、Codex、Dots
- Antigravity、Cursor、GitHub Copilot
- Grok Bot、Hermes Agent、Kiro、Muse、OpenCode 等

项目既能通过各平台的插件市场安装，也能直接从 GitHub 使用 `npx skills` 安装，或手动复制技能目录。其目标是让智能体能够创建、编辑、分析和同步 Obsidian 知识库内容，并支持 Markdown、Obsidian Bases、JSON Canvas 以及无界面运行等场景。

## 2. 主要功能

### Obsidian 内容创建与编辑

项目提供 7 个核心技能：

| 技能 | 主要能力 |
|---|---|
| `obsidian-markdown` | 创建和编辑 Obsidian Flavored Markdown，包括双链、嵌入、Callout、属性及其他 Obsidian 专属语法 |
| `obsidian-bases` | 创建和编辑 `.base` 文件，支持视图、筛选器、公式和汇总 |
| `json-canvas` | 创建和编辑 `.canvas` 文件，支持节点、边、分组及连接关系 |
| `obsidian-cli` | 通过 Obsidian CLI 操作知识库，也可用于插件和主题开发 |
| `obsidian-headless` | 使用 Obsidian Headless 在命令行中同步和发布知识库，无需启动桌面应用 |
| `defuddle` | 使用 Defuddle 从网页提取干净的 Markdown，去除页面杂项以节省模型 Token |
| `knap` | 使用 Knap 将 JSON 或 CSV 数据渲染为 Markdown 模板，并支持批量生成文件 |

### 多智能体与多平台支持

- **Claude / Claude Code**：支持从官方插件目录安装，也支持通过插件市场命令安装和更新。
- **ChatGPT / Codex / Dots**：可从 ChatGPT 插件目录安装，也可将本仓库添加到 Codex 插件市场。
- **Antigravity**：可直接通过 GitHub 仓库地址安装插件。
- **Grok Bot**：可从官方插件页面添加。
- **Muse**：可要求 Muse 从 GitHub 安装；但由于 Muse 运行在 Meta 云端，`obsidian-cli` 技能不可用，使用 Obsidian Headless 时需在云端登录并同步知识库。
- **Cursor、Hermes Agent、Kiro**：均可从各自市场或 CLI 安装。
- **GitHub Copilot、OpenCode 等其他智能体**：可通过 `npx skills add` 安装，或手动将 `plugins/obsidian/skills/` 下的目录复制到智能体的 skills 目录。

### 安装与更新便利性

- 提供针对不同智能体的独立安装方式。
- Claude Code 可通过以下命令更新插件：
  ```sh
  claude plugin update obsidian@obsidian-skills
  ```
- GitHub Copilot 等工具可使用：
  ```sh
  npx skills add https://github.com/obsidianmd/obsidian-skills
  ```
- 支持手动安装，适用于没有专用插件市场或安装命令的智能体。

### 发布与版本维护

- 使用 `./scripts/bump.sh` 统一更新所有清单中的插件版本：
  ```sh
  ./scripts/bump.sh patch
  ```
- 脚本支持 `major`、`minor`、`patch`，也可指定完整版本号，例如 `1.1.0`。
- Gemini CLI 会从最新 GitHub Release 安装，因此每次版本变更都需要发布带对应版本号的 Release。
- `Gemini release archive` 工作流会生成并附加 `obsidian-gemini.tar.gz`，其中包含真实的技能文件。
- Gemini CLI 要求 Release 中恰好只有一个附件，否则会回退到源代码压缩包，而源代码包不包含 Gemini 清单。
- 可在本地通过 `./scripts/package-gemini.sh` 构建 Gemini 安装包。

## 3. 技术栈

### 核心规范与生态

- **Agent Skills Specification**：项目采用的通用智能体技能格式，确保跨 Claude、ChatGPT、Cursor、Copilot 等平台兼容。
- **Obsidian 插件生态**：以插件包、插件市场、清单文件和版本化 Release 的形式进行分发。
- **GitHub**：作为技能源码、手动安装来源以及 Release 安装包的主要托管平台。

### Obsidian 数据与开发技术

- **Obsidian Flavored Markdown / `.md`**
  - Wikilinks
  - Embeds
  - Callouts
  - Properties
- **Obsidian Bases / `.base`**
  - Views
  - Filters
  - Formulas
  - Summaries
- **JSON Canvas / `.canvas`**
  - Nodes
  - Edges
  - Groups
  - Connections
- **Obsidian CLI**：命令行操作知识库，以及插件和主题开发。
- **Obsidian Headless**：无桌面应用环境下的知识库同步与发布。

### 辅助工具

- **Defuddle**：从网页提取净化后的 Markdown，降低噪声和 Token 消耗。
- **Knap**：基于 JSON/CSV 数据渲染 Markdown 模板并批量生成文件。

### 安装、构建与发布工具

- **Shell 脚本**：
  - `scripts/bump.sh`：批量更新各插件清单版本。
  - `scripts/package-gemini.sh`：构建 Gemini 技能压缩包。
- **插件市场命令**：Claude Code、Codex、Antigravity、Hermes、Kiro 等各自提供的 CLI 安装命令。
- **npx / Vercel `skills` CLI**：用于通用智能体的技能安装。
- **GitHub Actions**：通过 `Gemini release archive` 工作流自动生成发布归档。
- **归档格式**：`obsidian-gemini.tar.gz`，用于 Gemini CLI 的 Release 分发。
- **Manifest（清单文件）**：记录插件及技能元数据，并统一维护版本号。

</details>

---

