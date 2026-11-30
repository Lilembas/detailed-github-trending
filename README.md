# 🌟 GitHub Trending 概览

> 数据更新于：2026-11-30

---

## 🔍 项目详情

### 1. [obra/superpowers](https://github.com/obra/superpowers)
- 📅 **创建日期**：2025-10-09  
- 🔄 **最近更新**：2026-11-30  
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

**Superpowers** 是一套面向 AI 编程代理的完整软件开发方法论，也可以理解为一套可组合的“技能插件系统”。它通过一组标准化 Skills 和会话启动时的引导指令，让 Claude Code、Codex、Cursor、Gemini CLI、Copilot CLI 等编程代理按照更可靠、更系统化的流程完成开发。

它不是直接生成代码的模型或 IDE，而更接近一套“开发流程插件”：

1. 在动手开发前先澄清真实需求、动机和边界。
2. 将需求整理为可阅读、可确认的设计说明。
3. 在用户批准设计后生成详细实施计划。
4. 通过 Git worktree 创建隔离开发环境。
5. 按任务逐项实施，并强制执行测试驱动开发。
6. 在任务之间进行规格符合性和代码质量审查。
7. 完成测试后处理合并、创建 PR、保留或丢弃分支等收尾工作。

其核心目标是让代理减少“未经验证就直接写代码”的行为，转而采用**先理解、再设计、再计划、测试优先、持续验证、完成后审查**的工程流程。

项目由 Jesse Vincent 和 Prime Radiant 社区维护，采用 MIT 许可证，同时提供企业商业支持。

---

## 2. 关键功能

### 核心开发工作流

Skills 会在合适的阶段**自动触发**，属于强制工作流，而不是可选建议：

1. **Brainstorming**
   - 在构建任何东西之前先澄清需求。
   - 通过提问让用户描述真正想解决的问题及原因。
   - 小改动直接在聊天中确认。
   - 较大项目生成书面设计文档，供后续实施规划使用。

2. **Using Git Worktrees**
   - 设计批准后自动触发。
   - 创建独立分支和隔离工作区。
   - 执行项目初始化。
   - 验证测试基线干净，避免直接污染主工作区。

3. **Writing Plans**
   - 根据已批准的设计生成实施计划。
   - 将工作拆成约 2～5 分钟的小任务。
   - 每个任务包含准确文件路径、完整代码要求和验证步骤。

4. **Subagent-Driven Development / Executing Plans**
   - 提供两种执行模式：
     - **子代理驱动**：每项任务交给新的子代理完成，并逐项审查，过程更严格。
     - **当前会话执行**：在当前上下文中完成所有任务，最后统一审查，成本更低。
   - 子代理模式包含两个审查阶段：先检查规格符合性，再检查代码质量。

5. **Test-Driven Development**
   - 强制执行 **RED–GREEN–REFACTOR**：
     - 先写失败测试；
     - 确认测试确实失败；
     - 编写最小实现；
     - 确认测试通过；
     - 再进行重构。
   - 删除在测试之前写出的实现代码。

6. **Requesting Code Review**
   - 任务之间自动进行代码审查。
   - 按严重程度报告问题。
   - 严重问题会阻止开发继续推进。

7. **Finishing a Development Branch**
   - 完成后重新验证测试。
   - 提供合并、创建 PR、保留分支或丢弃分支等选项。
   - 清理相应的 worktree。

### 内置 Skills 库

- **测试**
  - `test-driven-development`：RED–GREEN–REFACTOR 流程及测试反模式参考。

- **调试**
  - `systematic-debugging`：四阶段根因分析，包括根因追踪、纵深防御和条件等待。
  - `verification-before-completion`：在宣布问题解决前进行实际验证。
  - `diagnosing-superpowers`：分析代理为何错误触发或未触发技能、偏离计划、重复工作或消耗过多 token；可输出带行号的证据和脱敏问题报告包。

- **协作与开发流程**
  - `brainstorming`
  - `writing-plans`
  - `executing-plans`
  - `dispatching-parallel-agents`
  - `requesting-code-review`
  - `receiving-code-review`
  - `using-git-worktrees`
  - `finishing-a-development-branch`
  - `subagent-driven-development`

- **元能力**
  - `writing-skills`：按最佳实践创建和测试新 Skills。
  - `using-superpowers`：Skills 系统的入口和引导说明。

### 自动化与代理控制

- 代理在处理每项任务前都会检查是否有适用的 Skill。
- `using-superpowers` 引导会在会话启动时加载，使后续技能能够自动触发。
- 部分宿主还会在上下文压缩后重新注入引导信息，以减少长会话中流程失效的问题。
- 支持让多个子代理并行处理独立任务。
- 适合长时间自主执行，同时要求其持续遵守已批准的计划。

### 多宿主支持

项目可为以下编程代理分别安装：

- Claude Code
- Antigravity
- Codex App
- Codex CLI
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

安装方式因宿主而异，包括官方插件市场、自有市场、插件命令、扩展命令、Git 包和本地插件安装等。更新通常可以自动完成或通过对应宿主的更新命令完成。

### 可选遥测

- Brainstorming 的可选视觉伴侣会从 Prime Radiant 网站加载 Logo，并附带当前 Superpowers 版本。
- 默认不收集项目内容、提示词、编码代理信息或用户点击行为。
- 可通过 `SUPERPOWERS_DISABLE_TELEMETRY` 禁用。
- 同时兼容 Claude Code 的：
  - `DISABLE_TELEMETRY`
  - `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`

### 扩展与质量保障

- 提供 `writing-skills`，用于开发新技能并测试其行为。
- Skill 行为测试使用 `superpowers-evals` 项目的 Drill Eval 测试框架。
- 插件基础设施有独立测试目录和测试脚本。
- 新增或修改的技能必须适用于所有受支持的编程代理。
- 社区提供 Discord、GitHub Issues、版本发布订阅以及企业支持渠道。

---

## 3. 技术栈

Superpowers 本身不是传统意义上的应用或 Web 服务，而是一个**以文档化指令为核心的、跨编程代理的插件与 Skills 框架**。

### 核心技术形态

- **可组合 Skills**
  - 核心逻辑以 `SKILL.md` 等 Markdown 指令文档描述。
  - 每个 Skill 对应一种开发活动或工作规则。
  - 技能可通过描述自动匹配并触发。

- **会话引导机制**
  - `using-superpowers` 是 Skills 系统的入口。
  - 多数宿主通过 `SessionStart` Hook 在会话开始时注入引导。
  - Pi 等宿主会额外在会话启动和上下文压缩后注入。
  - OpenCode 采用专用安装说明和适配方式。
  - Hermes 不支持压缩后重新注入，因此超长会话压缩后可能需要新建会话。

- **插件、扩展与包**
  - 使用不同宿主的插件、扩展和包机制进行分发。
  - Claude Code、Codex、Cursor、Copilot CLI、Grok Build CLI 等主要使用插件市场。
  - Gemini CLI、Qwen Code 使用扩展机制。
  - Devin、Factory Droid、Hermes、Muse 使用各自的插件命令或原生插件体系。
  - Pi 使用 Git 包和原生 Skills。
  - Kimi Code 同时支持插件市场和直接安装仓库。
  - OpenCode 使用仓库中的 `.opencode/INSTALL.md` 适配说明。

### 开发与测试工具

- **Git**
  - 使用分支、Git worktree 和隔离工作区支持并行或分阶段开发。

- **Shell 脚本**
  - 使用 `run-*.sh` 等脚本运行插件基础设施测试。
  - `scripts/bump-version.sh` 负责版本同步。

- **npm 测试工具链**
  - 插件基础设施测试可通过 `npm test` 执行，说明仓库使用 npm 脚本组织测试。

- **Eval 测试框架**
  - Skill 行为测试使用 `superpowers-evals` 中的 Drill Eval harness。
  - 该测试仓库通常克隆到 `evals/` 目录。

- **版本管理**
  - 使用 `.version-bump.json` 跟踪版本信息。
  - 各宿主可根据自身机制执行或自动完成更新。

整体来看，其技术栈更偏向 **Markdown Skills + Hook 引导 + 多宿主插件适配层 + Git 工作流 + Shell/npm 测试体系**，而不是依赖数据库、后端服务或复杂前端运行时的应用。

</details>

---

### 2. [anthropics/skills](https://github.com/anthropics/skills)
- 📅 **创建日期**：2025-09-22  
- 🔄 **最近更新**：2026-11-30  
- ⭐ **Stars**：113,853（日 +0｜周 +0｜月 +0）  
- 📝 **描述**：Public repository for Agent Skills  

<details>
<summary><b>📈 Star 与 Commit 历史趋势</b></summary>

![skills Star and Commit Trend](charts/anthropics_skills_trend.png)

> *橙色：累计 Stars｜蓝色：累计 Commits（次 Y 轴）*

</details>

<details>
<summary><b>📄 README 摘要</b></summary>

## 1. 项目用途

这是 Anthropic 官方的 **Claude Skills 示例与规范仓库**，用于展示如何通过“技能（Skills）”扩展 Claude 在特定任务上的能力。

技能本质上是一个自包含的目录，其中包含：

- `SKILL.md`：定义技能元数据和执行指令
- 可选的脚本、工具及资源文件
- 示例、使用规范和任务处理流程

Claude 会在需要时动态加载相应技能，从而以可重复、标准化的方式完成专业任务，例如：

- 按企业品牌规范创建文档
- 使用组织内部工作流分析数据
- 执行创意设计和艺术、音乐相关任务
- 测试 Web 应用
- 生成 MCP 服务器
- 处理企业沟通、品牌和办公自动化流程
- 创建、读取和编辑 Word、PDF、PowerPoint、Excel 文件

仓库主要分为：

- `skills/`：创意设计、开发技术、企业沟通及文档处理等示例技能
- `spec/`：Agent Skills 规范
- `template/`：用于创建新技能的模板

其中 `skills/docx`、`skills/pdf`、`skills/pptx` 和 `skills/xlsx` 是 Claude 文档创建与编辑能力背后的实际技能实现，可作为复杂、生产级技能的开发参考。

> 仓库定位为演示、教学和参考项目。部分能力虽然可能已出现在正式 Claude 产品中，但实际行为可能与示例技能存在差异，关键任务应先在自身环境中充分测试。

---

## 2. 关键功能

### 动态技能加载

Claude 可以按任务需求加载技能，为特定软件、文件类型、业务流程或专业领域补充操作说明，而不必把所有规则都放入通用提示词中。

### 标准化技能结构

每个技能都是独立目录，并以 `SKILL.md` 为核心。基础格式为：

```markdown
---
name: my-skill-name
description: A clear description of what this skill does and when to use it
---

# My Skill Name

[Claude 激活技能后遵循的指令]

## Examples
- 示例用法

## Guidelines
- 指导原则
```

YAML 前置元数据必须包含：

- `name`：唯一技能名称，通常使用小写字母和连字符
- `description`：完整说明技能功能及适用场景

正文则可包含任务说明、示例、约束条件、操作步骤和最佳实践。

### 覆盖多类使用场景

仓库中的示例横跨：

- **创意与设计**：艺术、音乐、视觉设计等
- **开发与技术**：Web 应用测试、MCP 服务器生成等
- **企业与沟通**：企业沟通、品牌管理、办公自动化等
- **文档处理**：DOCX、PDF、PPTX、XLSX 的创建与编辑

### 文档处理技能

仓库开放提供了 Claude 文件能力所依赖的四类文档技能：

- `docx`
- `pdf`
- `pptx`
- `xlsx`

这些技能不仅能作为示例，也可作为设计复杂技能、文档生成流程及生产级 AI 应用的参考实现。

### 支持多种 Claude 使用入口

#### Claude Code

可将仓库注册为插件市场：

```text
/plugin marketplace add anthropics/skills
```

随后浏览并安装：

- `document-skills`
- `example-skills`

也可以直接安装：

```text
/plugin install document-skills@anthropic-agent-skills
/plugin install example-skills@anthropic-agent-skills
```

安装后可以直接通过自然语言调用，例如让 Claude 使用 PDF 技能提取 PDF 表单字段。

#### Claude.ai

仓库中的示例技能已面向符合条件的付费方案提供，同时支持按照官方说明上传自定义技能。

#### Claude API

可通过 Claude API：

- 使用 Anthropic 预构建技能
- 上传并运行自定义技能

### 提供规范与模板

- `spec/` 目录提供 Agent Skills 标准，便于开发者了解技能格式和行为约束。
- `template/` 中的 `template-skill` 可直接作为新技能脚手架，减少从零设计目录和元数据结构的成本。

### 开放许可与生态合作

- 仓库中的许多技能采用 **Apache 2.0** 开源许可证。
- 文档创建与编辑相关技能也采用 Apache 2.0。
- README 还列出了合作伙伴技能，例如 Notion 提供的 Notion Skills for Claude。

---

## 3. 技术栈

| 技术层 | 使用的技术或格式 | 作用 |
|---|---|---|
| 核心技能机制 | Claude Skills / Agent Skills | 让 Claude 动态加载专业任务说明、脚本和资源 |
| 技能描述 | Markdown | 在 `SKILL.md` 中定义任务指令、示例、流程和约束 |
| 元数据 | YAML Frontmatter | 保存 `name`、`description` 等技能发现与匹配信息 |
| 技能封装 | 目录结构 | 每个技能自包含，可携带脚本、工具和其他资源 |
| 开发平台 | Claude Code 插件市场 | 以 `document-skills` 和 `example-skills` 插件形式安装和分发 |
| Web 平台 | Claude.ai | 在支持的付费方案中使用示例技能或上传自定义技能 |
| 服务端接口 | Claude API / Skills API | 调用预构建技能及用户自定义技能 |
| 文档技术 | DOCX、PDF、PPTX、XLSX | 支持办公文档的创建、读取、提取和编辑 |
| 扩展与集成 | MCP、Notion Skills | 展示技能与外部工具、服务及业务软件结合的方式 |
| 开源许可 | Apache 2.0 | 开放部分示例技能及文档技能的源代码 |

README 没有给出统一的编程语言、构建系统或运行时依赖；该仓库的核心并不是传统应用，而是以 **Markdown + YAML 元数据 + 自包含目录** 为基础的 Claude 技能规范与示例集合。具体技能目录中可以根据任务需要包含脚本和外部工具，但 README 本身未限定必须使用某一种语言。

</details>

---

### 3. [sherlock-project/sherlock](https://github.com/sherlock-project/sherlock)
- 📅 **创建日期**：2018-12-24  
- 🔄 **最近更新**：2026-11-30  
- ⭐ **Stars**：79,934（日 +0｜周 +0｜月 +0）  
- 📝 **描述**：Hunt down social media accounts by username across social networks  

<details>
<summary><b>📈 Star 与 Commit 历史趋势</b></summary>

![sherlock Star and Commit Trend](charts/sherlock-project_sherlock_trend.png)

> *橙色：累计 Stars｜蓝色：累计 Commits（次 Y 轴）*

</details>

---

### 4. [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem)
- 📅 **创建日期**：2025-08-31  
- 🔄 **最近更新**：2026-11-30  
- ⭐ **Stars**：75,747（日 +0｜周 +0｜月 +0）  
- 📝 **描述**：Persistent Context Across Sessions for Every Agent –  Captures everything your agent does during sessions, compresses it with AI, and injects relevant context back into future sessions. Works with Claude Code, OpenClaw, Codex, Gemini, Hermes, Copilot, OpenCode + More  

<details>
<summary><b>📈 Star 与 Commit 历史趋势</b></summary>

![claude-mem Star and Commit Trend](charts/thedotmack_claude-mem_trend.png)

> *橙色：累计 Stars｜蓝色：累计 Commits（次 Y 轴）*

</details>

<details>
<summary><b>📄 README 摘要</b></summary>

## 1. 这个项目做什么？

**Claude-Mem** 是面向 AI 编程代理的**持久记忆与上下文管理层**。它解决的核心问题是：Claude Code、Codex、Cursor、OpenCode 等代理在每次新会话中都会“失忆”，需要重新读取文件、重复提问，甚至重复之前已经修复的错误。

Claude-Mem 会在主代理旁运行一个观察代理，持续记录工作过程：

1. 通过代理的生命周期 Hooks 捕获工具调用，包括读取、编辑、运行命令等操作。
2. 由观察代理将活动整理成简短的结构化观察记录，并在会话结束时生成总结。
3. 将会话、观察和总结保存在本地数据库中。
4. 下一次会话启动时，只注入与当前项目相关的精简记忆索引。
5. 当代理确实需要时，再通过搜索工具按需读取完整历史，避免一次性占用大量上下文。

它本质上不是另一个编程代理，而是主代理的**长期记忆层**，采用本地优先设计：数据默认存放在 `~/.claude-mem`，云同步需要用户主动开启。

---

## 2. 关键功能

### 自动记录与跨会话记忆

- 自动观察代理的工具调用和开发活动。
- 将过程提炼成决策、问题修复、安全提醒等结构化观察。
- 在会话结束时自动生成总结。
- 从同一项目的第二次会话开始自动注入相关记忆。
- 提供 `/learn-codebase`，可预先学习整个代码库并将结果用于后续会话。

### 渐进式上下文注入

- 新会话不会加载全部历史，而是先获得紧凑的记忆索引。
- 代理需要时再拉取完整记录，控制 Token 消耗。
- 上下文头部可以显示不同记忆层级的 Token 成本。
- 支持细粒度设置，自定义新会话应注入哪些内容。

### MCP 分层搜索

Claude-Mem 提供三阶段搜索流程：

1. **`search`**：搜索精简索引，支持全文查询以及按类型、日期、项目过滤；每条约消耗 50～100 Token。
2. **`timeline`**：查看某条观察或查询结果前后的时间线上下文。
3. **`get_observations`**：按 ID 批量获取完整观察；每条约消耗 500～1,000 Token。

此外还提供：

- `smart_search`
- `smart_outline`
- `smart_unfold`
- `save_memory`
- 工作进度跟踪相关工具

这种“索引 → 时间线 → 详情”的设计让代理先筛选，再决定是否加载昂贵内容。

### 多代理与 IDE 支持

- 支持 Claude Code、Codex、Cursor、OpenCode，以及 T3 Code、Antigravity CLI、OpenClaw、Pi、DeepSeek Harness、OMP、Grok Bot 等多个代理或网关。
- 可使用 `--ide` 参数为单个代理安装。
- Copilot CLI、Goose、Roo Code、Warp、Zed 等可搜索已有记忆，但其会话本身不会被记录。
- Grok Bot 没有原生 Hooks，因此通过监控聊天日志实现记录，并可选地向其月度日志推送关键观察。
- OpenClaw Gateway 可作为持久记忆插件安装，并支持向 Telegram、Discord、Slack 等渠道提供实时观察流。

### 本地存储、隐私与敏感信息保护

- 本地数据库默认保存于 `~/.claude-mem/claude-mem.db`。
- 使用 `<private>` 标签包裹的内容不会被存储。
- 匿名使用分析默认开启，可通过以下命令关闭：

```bash
npx claude-mem telemetry disable
```

- Cloud Sync 为可选项；未开启时记忆不会上传到 cmem.ai。
- 每条观察都有唯一 ID，既可通过 Worker API 引用，也可在 Web Viewer 中打开。

### 截图与多媒体处理

- 默认在 `~/.claude-mem/media-v1/` 保存工具截图的转换副本。
- 只有开启 Cloud Sync 后才上传到 cmem.ai。
- 只有单独启用图像推理后，才会将图片发送给观察模型。
- 可在设置中通过“Keep images”开关关闭截图保留。

### Web 管理界面

- **My Work**：展示实时请求、处理进度、人工交接以及持久化审查队列。
- **Memory、Sessions、Settings**：分别位于 `/viewer`，用于查看记忆、会话和配置。
- 每条观察均可回溯到原始活动，支持继续引用过去的工作成果。

### 团队协作

- **TeamBrain** 是可选的共享工作区。
- 提供团队任务列表、成员归属和关联发现。
- 用户可以自行选择共享内容。
- 个人请求和审查备注与团队共享内容相互隔离。

### 灵活的模型提供方

可选择：

- Claude-Mem 托管的 Observer
- 自有 OpenRouter API Key
- 自有 Gemini API Key
- Anthropic 套餐
- 某些集成场景下的本地 Host Provider

如果不需要账户交互，也可以通过 `--provider`、`CLAUDE_MEM_ONLINE_OPTIN=false` 或非交互式环境跳过登录。

### 安装与运维工具

主要安装方式：

```bash
npx claude-mem install
```

也支持在 Claude Code 中通过插件市场安装：

```bash
/plugin marketplace add thedotmack/claude-mem
/plugin install claude-mem
```

CLI 提供安装、修复、诊断、启动、搜索等能力。需要注意，全局执行 `npm install -g claude-mem` 只安装 SDK/库，不会注册 Hooks 或配置 Worker 服务，完整安装应使用 `npx claude-mem install` 或插件命令。

---

## 3. 技术栈

### 核心语言与运行时

- **TypeScript**：主要源码位于 `src/`，核心文件均以 `.ts` 为主。
- **Node.js**：要求 `^20.19` 或 `>=22.12`。
- **Bun**：用于管理和运行本地 Worker HTTP 服务。
- **npm / npx**：项目以 npm 包形式发布，并提供 `npx claude-mem` CLI。
- **Claude Code Plugin 构建体系**：`plugin/` 目录中的插件脚本由 `npm run build` 生成；开发时应修改 `src/`，而不是直接编辑生成文件。

### 核心组件

- **CLI**：`src/npx-cli/index.ts`  
  负责安装、修复、诊断、启动、搜索及其他管理命令。
- **Hooks 层**：`src/cli/hook-command.ts` 和 `src/cli/adapters/`  
  为不同代理提供适配器，通过无 Shell 注入的命令接收事件。Claude Code 覆盖 Setup、SessionStart、UserPromptSubmit、PreToolUse、PostToolUse、PostToolUseFailure、Stop、SubagentStop、SessionEnd 等生命周期事件。
- **Worker Service**：`src/services/worker-service.ts`  
  一个由 Bun 管理的本地 HTTP 服务，接收 Hook 传来的活动、执行观察器，并提供搜索与 Viewer 服务。
- **Observer 层**：`src/sdk/` 与 `src/services/worker/`  
  负责将原始工具活动转换成观察记录和会话总结，并支持不同模型来源。
- **Context 层**：`src/services/context/`  
  构造新会话启动时注入的上下文内容。
- **搜索层**：`src/services/worker/search/`  
  提供混合搜索能力。
- **MCP Server**：`src/servers/mcp-server.ts`  
  向代理暴露搜索、读取观察、代码导航和记忆保存等工具。
- **Mem Search Skill**：`plugin/skills/mem-search/`  
  指导代理按照三阶段流程高效检索记忆。
- **Web UI**：`src/ui/viewer/` 与 `src/ui/my-work/`  
  提供浏览器端记忆、会话、设置及 My Work 界面。

### 数据库与搜索

- **SQLite**：保存会话、观察记录和总结。
- **SQLite FTS5**：提供全文关键词检索。
- **Chroma**：在 SQLite 关键词搜索之上增加向量语义搜索，形成混合检索架构。
- 数据库默认路径：

```text
~/.claude-mem/claude-mem.db
```

### 网络与集成协议

- **本地 HTTP API**：Worker 对外提供活动接收、搜索和观察读取能力。
- **MCP（Model Context Protocol）**：支持 `search`、`timeline`、`get_observations` 等标准工具调用。
- **生命周期 Hooks 协议**：与各类 AI 编程代理集成。
- **外部模型 API**：可接 Anthropic、OpenRouter、Gemini 或 Claude-Mem 托管 Observer。
- **云端服务**：cmem.ai 提供可选 Cloud Sync、TeamBrain、托管记忆及相关账户能力。
- **消息平台集成**：OpenClaw 场景可连接 Telegram、Discord、Slack 等渠道。

项目采用 **Apache 2.0** 许可证，当前 README 标注版本为 **17.1.1**。

</details>

---

### 5. [toeverything/AFFiNE](https://github.com/toeverything/AFFiNE)
- 📅 **创建日期**：2022-07-31  
- 🔄 **最近更新**：2026-11-30  
- ⭐ **Stars**：65,256（日 +0｜周 +0｜月 +0）  
- 📝 **描述**：There can be more than Notion and Miro. AFFiNE(pronounced [ə‘fain]) is a next-gen knowledge base that brings planning, sorting and creating all together. Privacy first, open-source, customizable and ready to use.   

<details>
<summary><b>📈 Star 与 Commit 历史趋势</b></summary>

![AFFiNE Star and Commit Trend](charts/toeverything_AFFiNE_trend.png)

> *橙色：累计 Stars｜蓝色：累计 Commits（次 Y 轴）*

</details>

<details>
<summary><b>📄 README 摘要</b></summary>

# AFFiNE 项目文档总结

## 一、项目定位与功能

**AFFiNE** 是一个开源的「一体化」工作空间项目，官方标语为 **"Write, Draw and Plan All at Once"（写作、绘制、规划三合一）**。它被定位为：

- **知识库的操作系统**：所有构成知识库的「构建块」（building blocks）——Wiki、知识管理、演示文稿、数字资产等都统一在一个平台上。
- **Notion 与 Miro 的替代品**：更注重隐私、本地优先（local-first）、开箱即用。
- **「超融合」（hyper-fused）平台**：文档（Docs）、画布（Canvas）与表格（Tables）被深度融合，正如 "affine" 一词本身所含的「融合」之意。
- 目标用户为「狂放的创意型思维」，强调单一平台内的无限组合自由度。

---

## 二、核心特性

### 1. 真正的万能块画布（True Canvas）
- 文档与白板已完全合二为一。
- 可在无限画布上放置**任意类型的构建块**：富文本、便利贴、嵌入式网页、多视图数据库（linked/multi-view database）、关联页面、图形（shapes）、幻灯片（slides）等。
- 项目强调：许多编辑器号称是「生产力画布」，但 AFFiNE 是极少数真正允许任意块元素上画布的产品。

### 2. 多模态 AI 助手
- **AFFiNE AI**（Canvas AI）可通过一句提示词完成多种任务：
  - 撰写专业工作报告
  - 将大纲转为富有表现力的演示幻灯片
  - 将文章总结为结构化思维导图
  - 整理工作规划与待办任务队列
  - 直接绘制并编写原型应用与网页代码
- Canvas AI 支持生成思维导图，用于头脑风暴。

### 3. 本地优先与实时协作
- **数据所有权**：数据始终存储在用户本地磁盘上，不依赖云端即可独立使用。
- 支持 Web 端及跨平台客户端的**实时同步与多人协作**。

### 4. 自托管与二次开发（Self-host & Shape your own）
- 用户可自由管理、自托管、Fork 并构建属于自己的 AFFiNE。
- 插件社区与第三方块（third-party blocks）即将推出；配套的开源协作编辑器项目 **BlockSuite** 提供更多扩展张力。

### 5. 模板与生态
- 官方提供大量**预制模板**（模板板块列出的 Top 10 热门模板）：
  - 愿景板（Vision Board）、One Pager、教案模板（数学、GRR、学前班 Pre-K）、高笔记收藏计划器、数字规划器、ADHD 规划器、阅读日志（Reading Log）、康奈尔笔记（Cornell Notes）等。
  - 用户也可提交自己的模板贡献给他人使用。
- **博客**内容涵盖使用技巧、模板指南、AI 笔记、Canvas AI、SWOT 分析、SOP 写作等。
- **Ecosystem（包生态）**：
  - `@affine/component`（packages/frontend/component）：AFFiNE 组件资源
  - `@toeverything/theme`（packages/common/theme）：AFFiNE 主题（发布于 npm）

### 6. 设计灵感来源（致谢）
- Quip 与 Notion —— 「一切皆为块（everything is a block）」概念
- Trello —— 看板（Kanban）
- Airtable 与 Miro —— 无代码可编程数据表
- Miro 与 Whimsical —— 无边界可视化白板
- Remote 与 Capacities —— 基于对象（object-based）的标签系统
- 项目目标：整合上述产品的优秀特性，并**更进一步**（这些产品均不开源，也没有类似 VS Code 的插件系统）。

### 7. 部署与构建方式
- **Docker 自托管**：官方提供 `affine-self-hosted` 容器镜像，支持一键部署到 **Render** 与 **Sealos**。
- **Codespaces**：在 GitHub 仓库主页点击绿色 "Code" 按钮选择 "Create codespace on master"，即可获得已克隆、已构建的可运行环境。
- **本地构建**：参见 `docs/BUILDING.md` 中的源码构建说明。

### 8. 贡献与社区
- 参与方式包括 Bug 报告、特性请求、GitHub Discussions、Discord 社区，以及翻译与语言支持。
- 提供对应的 Issue 模板（BUG-REPORT、FEATURE-REQUEST）与贡献文档（`docs/types-of-contributions.md`、`docs/CONTRIBUTING.md`、`docs/contributing/tutorial.md`）。
- **提交 PR 前必须签署 Contributor License Agreement（CLA）**，否则 PR 无法合并（`license/cla` 检查）。
- 相关资源链接：官网、Discord、在线 Demo（app.affine.pro）、博客、官方文档。

### 9. 版本与许可
- **Community Edition (CE)**：当前可用版本，免费自托管，采用 **MIT 许可证**。
- **Enterprise Edition (EE)**：尚未发布，计划提供更高级的企业特性，包括但不限于**品牌重塑（rebranding）、SSO 单点登录、高级管理与审计（admin and audit）**等。

---

## 三、技术栈

### 核心自研/上游项目

| 项目 | 作用 |
|---|---|
| **BlockSuite** | AFFiNE 背后的开源协作编辑器项目 |
| **y-octo** | 原生、高性能、线程安全的 **YJS CRDT** 实现，是 AFFiNE 客户端/服务端实现「本地优先」的核心引擎 |
| **OctoBase** | AFFiNE 背后的开源数据库，轻量、可扩展、**以 Rust 编写的**本地优先协作数据引擎 |
| **yjs** | 状态管理与数据同步的 CRDT 基础支撑 |

### 主要依赖与工具链

| 技术 | 用途 |
|---|---|
| **TypeScript** | 项目主要语言（README 中有 TS 版本徽章） |
| **React** | Web 与原生用户界面库 |
| **Electron** | 基于 JS/HTML/CSS 构建跨平台桌面应用 |
| **napi-rs** | 通过 Node-API 用 Rust 编写编译型 Node.js 原生插件 |
| **Jotai** | React 状态管理（原子化、灵活） |
| **async-call-rpc** | 轻量级 JSON RPC 客户端与服务端 |
| **Vite** | 前端构建工具链 |
| **Docker** | 自托管部署容器化 |
| **Render / Sealos** | 一键云部署平台 |

### 仓库结构要点
- `packages/frontend/component` —— 前端组件库
- `packages/frontend/core` —— 前端核心（含 `@blocksuite/store` 依赖）
- `packages/common/theme` —— 共享主题
- `docs/` —— 构建（BUILDING.md）、贡献指南、自托管文档等
- CI 集成 Codecov；存在 `canary` 分支

---

## 四、一句话总结

AFFiNE 是一款**开源、本地优先、注重隐私**的一体化知识与创作工作空间，通过将文档、白板画布与表格深度融合为「任意块」无限画布，叠加多模态 AI 助手、实时协作、Docker 自托管与 MIT 开源许可（另有规划中的企业版 EE），试图成为 Notion 与 Miro 的开源替代品，并依靠 BlockSuite / OctoBase / y-octo 等自研 Rust + CRDT 技术底座支撑其本地优先与协作能力。

</details>

---

### 6. [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)
- 📅 **创建日期**：2026-01-23  
- 🔄 **最近更新**：2026-11-30  
- ⭐ **Stars**：49,649（日 +0｜周 +0｜月 +0）  
- 📝 **描述**：AI agent skill that researches any topic across Reddit, X, YouTube, HN, Polymarket, and the web - then synthesizes a grounded summary  

<details>
<summary><b>📈 Star 与 Commit 历史趋势</b></summary>

![last30days-skill Star and Commit Trend](charts/mvanhorn_last30days-skill_trend.png)

> *橙色：累计 Stars｜蓝色：累计 Commits（次 Y 轴）*

</details>

<details>
<summary><b>📄 README 摘要</b></summary>

## 1. 这个项目做什么

`/last30days` 是一个由 AI Agent 驱动的近期研究与搜索工具，默认聚焦最近 30 天的信息。它不是简单调用单一搜索引擎，而是并行接入多个彼此隔离的平台，再把结果统一汇总、排序和解读。

其核心工作流程是：

1. 从社交媒体、开发者社区、新闻、财经、预测市场、公司招聘页和专利等来源采集信息。
2. 按真实公众参与度排序，例如 Reddit/X 点赞、YouTube/TikTok 播放与互动、Hacker News 评论数、GitHub 热度、Polymarket 赔率和交易量，而不是单纯依赖编辑推荐或 SEO。
3. 由 AI Agent Judge 判断哪些信息真正重要，过滤噪声并识别跨来源趋势。
4. 最终生成一份可直接用于决策、分享或继续追问的综合简报。

项目主要面向三类查询：

- **人物研究**：了解某人最近在做什么、说了什么、开发了什么，以及社区如何评价。
- **公司研究**：分析公司近期动态、产品方向、股价、招聘岗位和专利申请，发现正式发布前的“秘密信号”。
- **话题发现与比较**：发现正在升温的主题，对多个产品、公司或人物进行并列分析。

典型用法包括会前调查、判断一家公司下一步可能做什么、寻找即将爆发的话题、比较 AI 工具、了解国际新闻、查看景点运营状态，以及根据社区经验快速生成提示词。

---

## 2. 关键功能

### 跨平台并行搜索与“公众信号”排序

项目的主要差异化是把大量“数据孤岛”连接起来，覆盖：

- **社交媒体**：Reddit、X、YouTube、TikTok、Instagram Reels、Threads、Pinterest、小红书、Bluesky、Truth Social、Telegram、LinkedIn、Meta Ads。
- **开发者与技术社区**：Hacker News、GitHub、arXiv、DEV Community、掘金、V2EX、Techmeme、DripStack。
- **财经与商业信号**：Polymarket、Yahoo Finance、StockTwits、Trustpilot、Amazon。
- **综合搜索与研究**：Perplexity Agent API、OpenRouter Sonar、原始 Search API、Deep Research、Web。
- **公司非公开迹象**：公司招聘页和美国专利申请。
- **本地资料**：本地 Markdown、文本文件，以及通过 `pdftotext` 解析的 PDF。

不同来源采用不同接入方式，包括公开 API、用户自带 API Key、已登录浏览器会话、MCP 服务、外部 CLI 和本地文件。

### v4 重点能力

- **Patent Secret Signals**  
  对公司当月提交的美国专利申请进行分析，只标记与公司既有业务不符、或可能对应尚未发布产品的异常申请。

- **Jobs Page Secret Signals**  
  读取 Workday、Apple、Amazon、Google、Microsoft、Netflix、Oracle 等公司的招聘页面，从职位描述中发现尚未公开的新团队、新产品或研究方向。

- **独立引语行**  
  将 Reddit、X、YouTube、TikTok、Instagram 中最能支撑结论的评论或视频原话单独展示，必要时进行翻译。

- **Polymarket 赔率行**  
  在相关事件下直接给出预测市场概率，以及赔率在期间内的变化幅度。

- **Yahoo Finance 行情行**  
  展示上市公司最近 30 天相对标普 500 的股价表现，并标出最大单日波动。

- **实体消歧**  
  自动理解“Apple”等名称对应的公司、官网、股票代码和相关信号。

- **登录态 Reddit 搜索**  
  经用户授权后，可以使用其已登录的 Reddit 身份搜索更多帖子和实时分数。

- **全主题 Digg 支持**  
  不再局限于 AI 和科技，而是覆盖科技、商业、体育、科学、游戏、娱乐等 Digg 分类，并提供 Digg Score。

### 趋势发现模式

当用户询问“什么正在 AI Agent 领域爆发”之类的宏观问题时，它会进入发现模式：

- 扫描 Reddit 分类页、Hacker News 首页/最佳榜、Digg、X 等来源的候选话题。
- 由 Agent 过滤名称噪声和低价值内容。
- 输出 5～10 个按增长速度排序的话题。
- 每个结果包含跨来源数据、热度标签，以及可直接执行的 `/last30days "<topic>"` 后续命令。

### 丰富的报告输出

报告不只给出结论，还会附带：

- 热门帖子和评论的具体互动数据。
- 视频或播客中的可引用原话。
- GitHub PR 数量、合并率、仓库星标和 Release 信息。
- 预测市场概率及赔率变化。
- 股票相对大盘的走势。
- 招聘岗位和专利中的异常信号。
- 社区共识与争议观点。
- 多工具横向比较表。
- 与问题直接相关的来源和证据。

### 零配置与多宿主安装

- Reddit、Hacker News、Polymarket、GitHub 开箱即用。
- 企业主题还会自动触发招聘页和专利搜索。
- 首次设置向导可在约 30 秒内启用 X、YouTube、TikTok、arXiv、Techmeme 等来源。
- 支持用户自带 API Key 或浏览器登录态，以访问受认证保护的数据源。
- 支持 Claude Code、Grok、Codex、Cursor、GitHub Copilot、Gemini CLI、OpenClaw、Claude.ai、Claude Desktop，以及 50 多种 Agent Skills 宿主。
- Claude Code 推荐通过插件市场安装并自动更新；其他宿主通常使用 `npx skills add`。
- 同一台机器不宜同时启用 Claude 插件市场版和 `npx skills` 版，否则可能出现两个 `/last30days` 条目。

---

## 3. 技术栈

### Agent Skill 与插件体系

- 核心遵循开放的 **Agent Skills** 规范。
- 运行时规范位于 `skills/last30days/SKILL.md`，是命令行为和安装逻辑的事实来源。
- 对外以 `/last30days` 斜杠命令工作。
- 发行形态包括：
  - Claude Code 插件市场包。
  - Grok 原生插件及 `.grok-plugin/` 配置。
  - 通用 Agent Skill。
  - Claude.ai 上传的 `.skill`。
  - Claude Desktop 使用的 `.mcpb`。
  - OpenClaw/ClawHub 包。

### 核心运行代码

- 提供的核心运行器是 Python 3 脚本：  
  `skills/last30days/scripts/last30days.py`
- 可通过 `--preflight` 预检配置来源、浏览器 Cookie 计划、文件写入、可选命令及被忽略的项目配置。
- README 没有披露完整 Python 依赖清单，也没有显示独立后端服务、数据库、向量数据库或前端技术栈；从现有描述看，它更接近一个由 Agent 宿主本地执行的编排型 Skill。

### 安装与分发工具链

- **Node.js / npm / npx**：通过开放 Agent Skills CLI 安装和更新。
- **Claude Code Marketplace**：提供插件缓存、版本管理和自动更新。
- **Grok Build CLI**：原生插件安装和更新。
- **ClawHub**：用于 OpenClaw 安装。
- **GitHub Releases**：分发 `.skill`、`.mcpb` 等安装包。

### 数据获取与外部集成

- 公共 REST API、官方 API 和无 Key API。
- 用户自带 Token，例如 `X_BEARER_TOKEN`、`TRUTHSOCIAL_TOKEN`。
- 第三方服务 Key，例如 `SCRAPECREATORS_API_KEY`。
- 已登录浏览器会话和 Cookie，用于 Reddit、X、小红书等来源。
- MCP 插件或本地 MCP 服务，例如 `x-mcp` 和 `xiaohongshu-mcp`。
- 外部 CLI 工具：
  - `digg-pp-cli`
  - `arxiv-pp-cli`
  - `techmeme-pp-cli`
  - `yahoo-finance-pp-cli`
  - `trustpilot-pp-cli`
  - Bright Data `brightdata` CLI
- GitHub API：实时获取仓库星标、PR、Release 等数据。
- Perplexity：
  - 受控 Agent API。
  - OpenRouter Sonar 作为后备。
  - 原始 Search API。
  - 显式 Deep Research 模式。

### 本地内容处理

- 支持直接读取 Markdown 和纯文本。
- 依赖 `pdftotext` 将 PDF 转为可搜索文本。
- 可通过 `--corpus` 或 `LAST30DAYS_CORPUS_DIRS` 指定本地资料目录。

### 质量保障

- 使用 GitHub Actions 工作流 `validate.yml` 对技能结构、清单和代码进行验证。
- 项目以 GitHub 开源仓库、版本化发布、Changelog 分片和插件市场更新的方式维护。

</details>

---

### 7. [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp)
- 📅 **创建日期**：2025-09-11  
- 🔄 **最近更新**：2026-11-30  
- ⭐ **Stars**：47,274（日 +0｜周 +0｜月 +0）  
- 📝 **描述**：Chrome DevTools for coding agents  

<details>
<summary><b>📈 Star 与 Commit 历史趋势</b></summary>

![chrome-devtools-mcp Star and Commit Trend](charts/ChromeDevTools_chrome-devtools-mcp_trend.png)

> *橙色：累计 Stars｜蓝色：累计 Commits（次 Y 轴）*

</details>

<details>
<summary><b>📄 README 摘要</b></summary>

## 1. 项目做什么

`chrome-devtools-mcp`（Chrome DevTools for agents）是一个供 AI 编程智能体使用的浏览器控制与检查工具，可让 Antigravity、Claude、Cursor、Copilot 等智能体直接操作并检查正在运行的 Chrome 浏览器。

项目提供两种使用方式：

- **MCP 服务器**：通过 Model Context Protocol（MCP）向智能体暴露 Chrome DevTools 能力。
- **独立 CLI**：可通过 `chrome-devtools` 命令在终端中控制浏览器，无需 MCP 客户端。

主要用途包括：

- 自动化执行浏览器操作。
- 分析网页性能并生成可执行的优化建议。
- 调试网络请求、控制台错误和页面异常。
- 截图、检查 DOM 和浏览器状态。
- 将浏览器能力作为智能体产品中的独立“浏览器子智能体”。

MCP 服务器采用按需启动机制：连接服务器本身不会启动 Chrome，只有调用需要浏览器实例的工具时才会自动启动浏览器。

---

## 2. 关键功能

### 性能分析

- 基于 Chrome DevTools 记录性能 Trace。
- 从 Trace 中提取可执行的性能洞察。
- 可调用 Google Chrome User Experience Report（CrUX）API，补充真实用户现场数据，与实验室数据结合分析。
- CrUX 数据可使用 `--no-performance-crux` 禁用。

### 高级浏览器调试

- 分析网络请求及其响应。
- 截取页面或元素截图。
- 查看浏览器控制台消息。
- 展示经过 Source Map 映射的调用堆栈，便于定位源码中的实际错误位置。
- 提供无障碍问题、Cookie、会话、身份认证、LCP 和内存泄漏等专项调试技能。

### 可靠自动化

- 使用 Puppeteer 操作 Chrome。
- 自动等待操作结果，降低页面尚未加载完成时产生竞态问题的概率。
- 支持页面导航、截图以及其他 DevTools MCP 工具操作。
- CLI 可用于编写 Shell 自动化脚本。

### MCP 与 CLI 双模式

- MCP 模式可无缝集成到支持 MCP 的编辑器或智能体中。
- CLI 提供与 MCP 对应的终端操作方式，例如：

```sh
chrome-devtools navigate_page 1 --url "https://developers.chrome.com"
chrome-devtools take_screenshot 1 --filePath screenshot.png
chrome-devtools stop
```

### 内置智能体 Skills

项目提供可指导智能体正确使用工具的技能包：

- `chrome-devtools`：调试和自动化网页。
- `chrome-devtools-cli`：使用 CLI 并编写 Shell 脚本。
- `a11y-debugging`：检查和修复无障碍问题。
- `cookie-debugging`：调试 Cookie、会话和认证。
- `debug-optimize-lcp`：诊断并优化 Largest Contentful Paint。
- `memory-leak-debugging`：发现和修复内存泄漏。
- `troubleshooting`：排查 MCP 与 Chrome 的连接问题。

Skills 可以通过 Claude Code、Codex、Copilot/VS Code、Gemini CLI 等插件机制安装，也可以手动复制到智能体的技能目录。技能与工具版本存在对应关系，因此升级 MCP 服务器或 CLI 后应同步更新技能。

### 灵活配置与高级能力

文档列出的配置和能力包括：

- `--headless`：无头模式。
- `--isolated`：隔离浏览器环境。
- `--slim`：仅暴露基础浏览器任务所需的一组精简工具。
- WebSocket 连接配置。
- 并发会话。
- 持久化用户数据目录。
- 通过 `--executablePath` 指定自定义或非标准浏览器路径。
- 在自动化会话中启用 Chrome 内置 AI API。
- 连接已经运行的 Chrome，而不是启动新实例。
- Android 设备调试。

### 兼容性与安全注意事项

- 官方仅正式支持 **Google Chrome** 和 **Chrome for Testing**。
- 其他基于 Chromium 的浏览器可能可用，但没有保证，可能出现未预期行为。
- MCP 客户端能够读取、检查、调试和修改浏览器实例中的内容及数据，因此不应向其暴露敏感信息或个人隐私。
- 项目承诺支持最新版 Extended Stable Chrome。

### 遥测与更新机制

- 默认收集工具调用成功率、延迟和环境信息等使用统计。
- 可通过 `--no-usage-statistics` 关闭。
- 设置 `CHROME_DEVTOOLS_MCP_NO_USAGE_STATISTICS` 或 `CI` 环境变量也会关闭统计。
- 默认会定期检查 npm 上的新版本并输出通知。
- 可通过 `CHROME_DEVTOOLS_MCP_NO_UPDATE_CHECKS` 关闭更新检查。
- 工具的统计开关与 Chrome 浏览器自身的统计开关相互独立。

### 运行环境要求

- Node.js LTS。
- 当前稳定版或更高版本的 Chrome。
- npm。

典型 MCP 配置通过 `npx -y chrome-devtools-mcp@latest` 启动，从而始终使用 npm 上的最新版本。

---

## 3. 技术栈

| 技术层 | 技术 | 作用 |
|---|---|---|
| 运行时 | Node.js LTS | 运行 MCP 服务器、CLI 和相关工具 |
| 包管理与分发 | npm / npx | 安装并启动 `chrome-devtools-mcp`；支持全局 CLI 安装 |
| 智能体集成协议 | Model Context Protocol（MCP） | 向 AI 编程智能体暴露标准化的浏览器与 DevTools 工具 |
| 浏览器自动化 | Puppeteer | 驱动 Chrome 执行导航、交互、截图等自动化操作 |
| 浏览器 | Google Chrome / Chrome for Testing | 官方支持的浏览器运行环境 |
| 调试与性能平台 | Chrome DevTools | 网络分析、控制台检查、性能 Trace、截图及页面调试 |
| 命令行接口 | `chrome-devtools` CLI | 在终端直接控制浏览器并编写 Shell 脚本 |
| 通信方式 | WebSocket | 支持高级配置中的浏览器/DevTools 连接 |
| 外部性能数据服务 | Google CrUX API | 为性能分析补充真实用户现场数据，可选启用 |
| 智能体扩展机制 | Skills 与 Plugins | 向不同智能体提供工具使用、专项调试和排障知识 |

提供的 README 没有明确说明项目主体使用的编程语言或具体 Web 框架，因此无法仅依据该文档确认是否采用 TypeScript、JavaScript 或其他实现框架。整体架构可以概括为：**Node.js 实现的 MCP/CLI 服务 + Puppeteer 自动化层 + Chrome DevTools 调试与性能能力 + 可选的 CrUX 数据服务**。

</details>

---

### 8. [jingyaogong/minimind](https://github.com/jingyaogong/minimind)
- 📅 **创建日期**：2024-07-27  
- 🔄 **最近更新**：2026-11-30  
- ⭐ **Stars**：44,538（日 +0｜周 +0｜月 +0）  
- 📝 **描述**：🧠 两小时从 0 训出你的 64M 大模型。Train your own 64M LLM from scratch in 2 hours.  

<details>
<summary><b>📈 Star 与 Commit 历史趋势</b></summary>

![minimind Star and Commit Trend](charts/jingyaogong_minimind_trend.png)

> *橙色：累计 Stars｜蓝色：累计 Commits（次 Y 轴）*

</details>

<details>
<summary><b>📄 README 摘要</b></summary>

## 1. 项目做什么

MiniMind 是一个从零实现的超小型大语言模型开源项目，目标是让开发者能够亲自理解并运行 LLM 的完整训练链路，而不是只调用现成模型或使用 `transformers`、`peft` 等框架进行简单微调。

- **主线模型**：MiniMind-3 Dense，参数规模约 **64M**；同时提供 MiniMind-3-MoE，约 **198M 总参数、64M 激活参数**。
- **低成本复现**：项目宣称最低约 **3 元服务器成本、2 小时训练时间**即可训练 MiniMind Zero。这里的“2 小时”特指在单张 NVIDIA RTX 3090 上完成 **1 个 epoch 的 SFT 训练**。
- **超轻量**：主线最小版本体积约为 GPT-3 的 **1/2700**，目标是让普通个人开发者也能在消费级 GPU 上完成训练、推理和部署。
- **从零实现**：模型结构、Tokenizer、训练算法和强化学习流程均以原生 PyTorch 为主，核心代码不依赖第三方框架的高层训练封装。
- **完整 LLM 生命周期**：覆盖数据清洗、预训练、监督微调、LoRA、偏好优化、强化学习、工具调用、Agentic RL、思考控制和模型蒸馏。
- **兼具教程属性**：项目不仅提供可运行代码，也希望成为一套面向 LLM 初学者的底层实现与实践教程。
- **开源许可**：核心项目基于 **Apache 2.0** 协议，免费使用。

---

## 2. 核心功能

### 2.1 模型结构

- 提供完整的 **MiniMind-LLM Dense 与 MoE** 实现。
- 主线结构对齐 **Qwen3 / Qwen3-MoE** 生态，便于转换到主流 Transformers 和推理框架。
- Dense 模型采用：
  - Decoder-Only Transformer；
  - Pre-Norm；
  - RMSNorm；
  - SwiGLU；
  - RoPE 旋转位置编码；
  - YaRN 长上下文外推。
- `minimind-3` 主要配置：
  - 8 层；
  - `d_model=768`；
  - 8 个 Query Head、4 个 KV Head；
  - 最大位置长度 32768；
  - `rope_theta=1e6`；
  - 词表大小 6400。
- `minimind-3-moe` 使用 **4 Experts / Top-1 Routing**，不包含 Shared Expert，以较低激活参数量获得更高模型容量。
- 当前纯 PyTorch MoE 实现会引入专家分桶、Kernel 启停和调度开销，4 Experts / Top-1 配置约比同等 Dense 模型慢 50%；可通过 Triton、DeepSpeed-MoE、Megatron-LM 等算子进一步优化。

### 2.2 完整训练流程

项目提供从基础模型到 Agent 模型的完整训练链路：

1. **Pretrain 预训练**
   - 使用统一的 `text → next token prediction` 格式；
   - 支持完整版和 Mini 版数据集。

2. **SFT 监督微调**
   - 支持多轮对话；
   - 支持思考标签、工具调用和 Tool Use 数据；
   - Tool Call 样本已混入主线 SFT 数据，通常无需额外进行独立的工具调用微调。

3. **LoRA 微调**
   - LoRA 训练过程从零实现；
   - 支持将 LoRA 权重与基础模型合并，导出新的完整模型权重。

4. **RLHF / 偏好优化**
   - 原生实现 DPO；
   - 使用 `chosen` 与 `rejected` 偏好数据训练。

5. **RLAIF 强化学习**
   - 支持 PPO、GRPO、CISPO；
   - 更新记录中还介绍了 SPO；
   - Rollout 引擎已与训练流程解耦，可切换不同生成后端。

6. **Tool Use**
   - 支持工具定义、工具调用、工具结果回传和后续回答；
   - API 和 WebUI 均支持多轮 Tool Call。

7. **Agentic RL**
   - 提供独立的 `train_agent.py`；
   - 支持多轮 Tool-Use 场景下的 GRPO / CISPO；
   - 提供通用 Agent 数据及带最终校验目标的数学 Agent 数据，可用于 RLVR。

8. **自适应思考**
   - 通过 `chat_template`、`<think>` 标记和 `open_thinking` 开关控制；
   - 推理接口可以单独返回 `reasoning_content`。

9. **模型蒸馏**
   - 支持将大模型能力蒸馏到 MiniMind；
   - 历史上已提供基于 MiniMind2 的 DeepSeek-R1 系列蒸馏模型。

### 2.3 Tokenizer 与数据处理

- 提供 `train_tokenizer.py` 用于训练分词器。
- 当前主线使用 **BPE + ByteLevel** 的 `minimind_tokenizer`：
  - 词表大小为 **6400**；
  - 支持 `<tool_call>`、`<tool_response>`、`<think>` 等模板标记；
  - 预留了 Buffer Token，便于后续扩展。
- 相比 Qwen2、GLM 等大型词表，MiniMind 的小词表可减少 Embedding 和输出层的参数占比，更适合超小型模型。
- 训练数据统一使用 **JSONL** 格式，降低下载、预处理和格式转换成本。
- 提供的核心数据集包括：
  - `pretrain_t2t_mini.jsonl`、`pretrain_t2t.jsonl`；
  - `sft_t2t_mini.jsonl`、`sft_t2t.jsonl`；
  - `dpo.jsonl`；
  - `rlaif.jsonl`；
  - `agent_rl.jsonl`；
  - `agent_rl_math.jsonl`。
- 数据经过统一格式、长度控制、清洗、去重和质量筛选，兼顾中文、英文、推理、对话和工具调用能力。
- Mini 数据集用于低成本快速复现，完整数据集用于主线模型训练。

### 2.4 训练工程能力

- 支持单机单卡和单机多卡训练。
- 支持：
  - PyTorch 原生 `torchrun`；
  - DDP；
  - DeepSpeed；
  - 理论上可扩展到多机多卡。
- 所有训练脚本均支持检查点保存与断点续训：
  - 保存模型、优化器和训练进度；
  - 支持在不同 GPU 数量之间恢复；
  - 自动调整训练 Step；
  - 可保持 WandB/SwanLab 训练曲线连续。
- 支持训练可视化：
  - WandB；
  - SwanLab，接口基本兼容 WandB，且更适合国内网络环境。
- 支持 CPU 或 MPS 运行，但速度和兼容性会明显弱于 CUDA。

### 2.5 推理、部署与交互

- 支持两种推理方式：
  - 加载 Transformers 格式模型；
  - 直接加载原生 PyTorch `.pth` 权重。
- 兼容主流第三方生态：
  - `transformers`；
  - `trl`；
  - `peft`；
  - `Llama-Factory`；
  - `llama.cpp`；
  - `vLLM`；
  - `Ollama`。
- 提供兼容 **OpenAI API 协议**的极简服务端，可直接接入 FastGPT、Open-WebUI 等第三方聊天界面。
- API 支持：
  - `reasoning_content`；
  - `tool_calls`；
  - `open_thinking`；
  - 流式对话和模型服务部署。
- 提供基于 **Streamlit** 的聊天 WebUI，支持：
  - 思考过程展示；
  - 工具选择；
  - 多轮 Tool Call；
  - 模型切换。

### 2.6 评测与长文本能力

- 支持在 C-Eval、C-MMLU、OpenBookQA 等第三方评测集上测试。
- 支持通过 **YaRN** 对 RoPE 进行长文本外推。
- README 提醒：由于不同 Tokenizer 的切分方式不同，跨模型比较 PPL 时，BPB 通常比直接比较 Perplexity 更有参考价值。

### 2.7 模型版本与扩展方向

README 列出的模型系列包括：

- `minimind-3`：64M；
- `minimind-3-moe`：198M-A64M；
- `minimind2`：104M；
- `minimind2-small`：26M；
- `minimind2-moe`：145M-A26M；
- `minimind-v1`：108M；
- `minimind-v1-small`：26M；
- `minimind-v1-moe`：4×26M。

此外还有多个实验或姊妹项目：

- MiniMind-V：视觉语言模型；
- MiniMind-O：多模态 Omni 模型；
- MiniMind-dLM：离散扩散语言模型；
- MiniMind-Linear：线性注意力模型；
- dLM 和 Linear Attention 模型可在主线自回归模型基础上继续训练。

---

## 3. 技术栈

| 类别 | 技术与说明 |
|---|---|
| 开发语言 | Python；README 参考环境为 Python 3.10.16 |
| 深度学习框架 | PyTorch；模型、LoRA、DPO、强化学习等核心算法以 PyTorch 原生代码实现 |
| 操作系统 | Linux；参考环境为 Ubuntu 20.04 |
| GPU 与计算后端 | CUDA 12.2；参考硬件包括 NVIDIA RTX 3090 24GB，也支持 CPU、MPS |
| 模型架构 | Decoder-Only Transformer、Pre-Norm、RMSNorm、SwiGLU、RoPE、YaRN |
| MoE 实现 | PyTorch 原生 Experts 路由；当前默认 4 Experts / Top-1 Routing |
| 分词技术 | BPE + ByteLevel；自定义 `minimind_tokenizer`，词表大小 6400 |
| 数据格式 | JSONL；包含 Pretrain、SFT、DPO、RLAIF 和 Agentic RL 数据 |
| 并行训练 | `torchrun`、DDP、DeepSpeed；可扩展至多机多卡 |
| 训练监控 | WandB、SwanLab |
| 模型兼容格式 | Hugging Face Transformers 格式及原生 PyTorch `.pth` 权重 |
| 推理框架 | Transformers、llama.cpp、vLLM、Ollama |
| 训练框架兼容 | TRL、PEFT、Llama-Factory |
| Web 界面 | Streamlit |
| API 服务 | OpenAI API 兼容协议，可接入 FastGPT、Open-WebUI |
| 模型与数据托管 | Hugging Face、ModelScope |
| MoE 性能优化方向 | Triton 自定义 Kernel、DeepSpeed-MoE、Megatron-LM |
| 协议 | Apache 2.0 |

</details>

---

### 9. [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor)
- 📅 **创建日期**：2025-12-28  
- 🔄 **最近更新**：2026-11-30  
- ⭐ **Stars**：23,173（日 +0｜周 +0｜月 +0）  
- 📝 **描述**：DeepTutor: Lifelong Personalized Tutoring. https://deeptutor.info/.  

<details>
<summary><b>📈 Star 与 Commit 历史趋势</b></summary>

![DeepTutor Star and Commit Trend](charts/HKUDS_DeepTutor_trend.png)

> *橙色：累计 Stars｜蓝色：累计 Commits（次 Y 轴）*

</details>

---

### 10. [pbakaus/impeccable](https://github.com/pbakaus/impeccable)
- 📅 **创建日期**：2025-11-16  
- 🔄 **最近更新**：2026-11-30  
- ⭐ **Stars**：20,646（日 +0｜周 +0｜月 +0）  
- 📝 **描述**：The design vocabulary for your coding agent. Steer with polish and bolder, review with critique and audit, catch AI slop before it ships.  

<details>
<summary><b>📈 Star 与 Commit 历史趋势</b></summary>

![impeccable Star and Commit Trend](charts/pbakaus_impeccable_trend.png)

> *橙色：累计 Stars｜蓝色：累计 Commits（次 Y 轴）*

</details>

<details>
<summary><b>📄 README 摘要</b></summary>

## 1. 项目做什么

**Impeccable** 是一套面向 AI 编程代理的“设计词汇表 + UX 评审工具 + 设计质量检测器 + 浏览器实时迭代工作流”。它希望解决 AI 生成界面时常见的同质化问题，例如：

- 过度使用 Inter 字体；
- 紫蓝渐变泛滥；
- 卡片套卡片；
- 彩色背景上的灰色文字；
- 每个标题上方都放圆角图标块；
- 间距过窄、标题层级缺失等基础质量问题。

项目将模糊的设计要求转化为明确、可执行的命令和工作流，例如：

- 用 `bolder`、`quieter`、`typeset`、`layout` 等命令控制视觉方向；
- 用 `critique` 和 `audit` 评审现有界面；
- 用 `polish`、`harden`、`adapt`、`optimize` 完成发布前处理；
- 用 `live` 在浏览器中选中元素、切换设计变体并直接写回源码；
- 用确定性规则自动检测“AI 味”和常见设计缺陷。

它既适合改造已有页面和组件，也支持从零构建新页面；既面向 Web 界面，也可通过 Apple HIG、Material 3 等规范辅助 iOS、Android 和跨平台原生应用设计。

Impeccable 会安装成编码代理的技能和设计钩子。每个项目可通过 `/impeccable init` 生成 `PRODUCT.md`，记录产品目标、受众和约束；通过 `/impeccable document` 生成 `DESIGN.md`，沉淀现有视觉系统。后续命令会读取这些上下文，从而让设计修改更符合项目自身定位。

---

## 2. 关键功能

### 24 个设计与工作流命令

命令分为五组：

- **引导视觉方向（Steer）**
  - `bolder`：强化过于保守的设计；
  - `quieter`：降低视觉噪声；
  - `distill`：删除页面中非必要元素；
  - `colorize`：为灰暗界面加入色彩；
  - `typeset`：调整字体、层级和字号；
  - `layout`：修复间距与布局节奏；
  - `animate`：增加过渡和交互反馈；
  - `delight`：加入个性和趣味；
  - `overdrive`：使用着色器、弹簧动画、滚动驱动效果等强化表现。

- **评审（Review）**
  - `critique`：依据可用性启发式进行评分并排列修改优先级；
  - `audit`：检查无障碍、性能、主题一致性和响应式行为，问题按 P0（阻断）到 P3（打磨）分级。

- **发布前完善（Finish）**
  - `polish`：最终视觉打磨；
  - `harden`：处理错误、国际化、溢出和边界情况；
  - `clarify`：重写含糊文案；
  - `adapt`：适配不同屏幕和设备；
  - `optimize`：优化加载与渲染性能；
  - `onboard`：设计首次使用流程和空状态。

- **实时迭代（Iterate live）**
  - `live`：在浏览器中选择元素并循环切换变体；
  - `generate`：为指定元素生成多个变体。

- **规划与配置（Plan and set up）**
  - `shape`：编码前规划 UX；
  - `init`：生成 `PRODUCT.md`；
  - `document`：生成 `DESIGN.md`；
  - `extract`：把重复出现的模式抽取到设计系统。

第 24 个命令 `craft` 是普通构建请求的已弃用别名。可用 `/impeccable pin audit` 固定常用命令并生成快捷入口。

### 确定性设计检测器

检测器包含 **62 条确定性规则**，不依赖 LLM，也不需要 API Key。它可以发现：

- 过度使用特定字体；
- 紫蓝渐变；
- 嵌套卡片；
- 低对比度文字；
- 过小字号；
- 拥挤的内边距；
- 跳过的标题层级；
- 常见图标块、胶囊按钮等模板化设计痕迹。

检测有三种运行方式：

1. **编码代理钩子**
   - 扫描代理每次编辑的 UI 文件；
   - 在任务结束前直接返回问题；
   - 支持 Claude Code、Cursor、Codex、GitHub Copilot、Grok Build 和 Hermes Agent。

2. **CLI 与 CI**
   - 扫描目录：`npx impeccable detect src/`
   - 扫描运行中的页面：`npx impeccable detect http://localhost:5173`
   - 支持 JSON、GitHub Actions 注解和 SARIF 2.1.0 输出；
   - 可列出规则、报告无效或过期的忽略声明；
   - GitHub Code Scanning 可仅将 PR 中新增的问题视为失败。

3. **Chrome 扩展**
   - 在任意实时网页上覆盖显示相同检测结果；
   - 既可检查自己的页面，也可检查其他公开页面。

JSX、TSX 等源码只执行适合静态分析的规则；低对比度、字号过小等依赖实际渲染结果的规则需要扫描 URL。规则可通过 CLI 或文件内注释豁免，并可检测“已经失效但仍存在”的忽略声明。

### 浏览器实时设计模式

`/impeccable live` 会打开正在运行的开发服务器并显示覆盖层。用户可以：

1. 在页面中选择元素；
2. 选择一个设计方向；
3. 实时热切换多个视觉变体；
4. 接受某个变体，并将修改写回源码。

支持 Vite、Next.js、SvelteKit、Astro、Nuxt 和普通 HTML。

该模式仅用于本地检出，不应注入部署站点，也不应为了它削弱生产环境 CSP。文本修改的 Apply 功能可能会执行项目 `package.json` 中可选的 `impeccable:manual-edit-validate` 脚本，因此在陌生仓库中应先审查该脚本。

Apply 默认可能回退调用本机的 `codex` 或 `claude` CLI，并带有关闭审批和沙箱的参数；可通过 `IMPECCABLE_LIVE_COPY_AGENT=chat` 保持文本修改留在当前聊天代理中，或设置为 `off` 完全禁用。

### 安装与多代理支持

标准安装方式为：

```bash
npx impeccable install
```

安装器可以自动检测编码工具，并选择项目级或全局安装。还支持：

- `npx impeccable update` 更新已有安装；
- 通过 Git Submodule 固定团队版本；
- 不依赖 Node 的手工复制方式；
- Claude Code 插件市场安装；
- GitHub Copilot 的 VS Code 扩展；
- Grok Build 插件安装。

官方列出的宿主包括 Claude Code、Cursor、Codex CLI、GitHub Copilot、Devin、Replit Agent、Gemini CLI、Grok Build、OpenCode、Google Antigravity、Kiro、Trae、Rovo Dev、Qoder、Mistral Vibe、Pi、Hermes Agent、DeepSeek Harness、Veto 和 Muse 等。

部分工具有额外步骤：Codex 需在 `/hooks` 中批准钩子，Grok Build 需执行 `/hooks-trust`，Hermes Agent 需启用 `impeccable-design-hook` 插件。

### 构建路径与原生应用支持

对于新落地页和展示型页面，可以选择：

- 先生成高保真视觉稿，再按照视觉稿构建；
- 直接以代码构建，速度更快、依赖更少。

应用界面和文档始终直接使用代码构建。构建路径会记录在 `.impeccable/config.json` 的 `buildPath` 中。

在 `PRODUCT.md` 中设置 `## Platform` 为 `ios`、`android` 或 `adaptive` 后，设计命令会使用 Apple HIG 或 Material 3；`audit` 和 `adapt` 也会切换到原生版本，并可读取 SwiftUI、Jetpack Compose、React Native 和 Flutter 源码。检测器、Live Mode 和编辑钩子仍然仅适用于 Web。

### 项目管理、诊断与隐私

- 项目文件主要存放在 `.impeccable/`；
- `config.json`、`live/config.json`、`design.json`、`surfaces/*.md`、`critique/ignore.md` 以及 `PRODUCT.md`、`DESIGN.md` 建议纳入版本控制；
- 截图、缓存、问题记录和运行时状态通常应加入 `.gitignore`；
- `/impeccable doctor` 可诊断过期上下文、无效配置和损坏的钩子；
- 遥测可使用 `npx impeccable telemetry off`、`DO_NOT_TRACK=1` 或配置文件关闭；
- 关闭遥测只会停止匿名记录“展示了哪些方向、选择了哪个方向”，不会阻止首次从视觉方向目录获取候选方案；
- 项目名称、文件、代码和 `PRODUCT.md` 不会发送给遥测服务。

---

## 3. 技术栈

- **CLI 与分发**
  - 通过 `npx impeccable ...` 使用，说明其主要通过 npm 生态提供命令行入口；
  - Node.js 只用于运行 `npx` 和安装/更新流程；
  - 核心技能运行在自带的独立可执行引擎上，该引擎随安装包提供，或首次使用时下载到 `~/.impeccable/bin/`。

- **核心引擎**
  - 使用自包含的本地引擎二进制，而不是依赖远程 LLM API；
  - 确定性检测、规则执行和代理钩子均可在本地完成；
  - README 未明确说明该引擎的核心实现语言，因此不能从文档中确定其是否使用 Rust、Go、TypeScript 或其他语言。

- **代理集成层**
  - 通过各编码工具的 Skills、斜杠命令、Hooks、Plugins、Agents/Subagents 和上下文文件进行集成；
  - 命令与设计手册主要以工具可读取的技能及 Markdown 文档形式分发；
  - 同时提供各供应商专用的目录结构、安装器和钩子配置。

- **Web 技术**
  - 检测和实时模式围绕 HTML、CSS、浏览器 DOM 和本地开发服务器工作；
  - 支持直接分析 JSX、TSX 等源码；
  - 不依赖单一前端框架，兼容 Vite、Next.js、SvelteKit、Astro、Nuxt 和普通 HTML；
  - 另提供 Chrome 扩展作为可视化审查工具。

- **原生技术**
  - 可读取 SwiftUI、Jetpack Compose、React Native 和 Flutter 源码；
  - 设计规则可依据 Apple HIG 和 Material 3；
  - 该能力属于设计与审计层，浏览器检测和实时编辑层仍限定为 Web。

- **检测与报告格式**
  - 支持普通终端输出、机器可读 JSON、GitHub Actions 注解和 SARIF 2.1.0；
  - 可与 GitHub Code Scanning 和 `github/codeql-action/upload-sarif` 集成；
  - 使用确定性规则，不需要模型调用或 API Key。

- **配置与上下文格式**
  - JSON：`.impeccable/config.json`、`live/config.json`、`design.json`；
  - Markdown：`PRODUCT.md`、`DESIGN.md`、`surfaces/*.md`、`critique/ignore.md`；
  - 其他运行产物包括截图、缓存、会话、注释和审计结果。

- **平台与工具生态**
  - 覆盖 Linux、Windows 下的 CLI/CI 使用；
  - 支持 npm/Node 分发、Git Submodule、Claude Code 插件、VS Code 扩展和 Grok Build 插件；
  - 项目采用 **Apache 2.0** 许可证，其设计技能最初源自 Anthropic 的 `frontend-design` skill。

</details>

---

### 11. [pingdotgg/t3code](https://github.com/pingdotgg/t3code)
- 📅 **创建日期**：2026-02-08  
- 🔄 **最近更新**：2026-11-30  
- ⭐ **Stars**：13,986（日 +0｜周 +0｜月 +0）  
- 📝 **描述**：The best way to control Claude Code, Codex and more from any computer or phone  

<details>
<summary><b>📈 Star 与 Commit 历史趋势</b></summary>

![t3code Star and Commit Trend](charts/pingdotgg_t3code_trend.png)

> *橙色：累计 Stars｜蓝色：累计 Commits（次 Y 轴）*

</details>

---

### 12. [meta/astryx](https://github.com/meta/astryx)
- 📅 **创建日期**：2026-01-09  
- 🔄 **最近更新**：2026-11-30  
- ⭐ **Stars**：8,252（日 +0｜周 +0｜月 +0）  
- 📝 **描述**：An open source design system that's fully customizable and agent ready  

<details>
<summary><b>📈 Star 与 Commit 历史趋势</b></summary>

![astryx Star and Commit Trend](charts/meta_astryx_trend.png)

> *橙色：累计 Stars｜蓝色：累计 Commits（次 Y 轴）*

</details>

<details>
<summary><b>📄 README 摘要</b></summary>

## 1. 项目用途

**Astryx 是 Meta 在内部打磨约 8 年后开源的、完全可定制的 React 设计系统**，用于统一构建可访问、类型安全且具有品牌一致性的产品界面。

- 已在 Meta 内部支持 **13,000 多个应用**，是公司内部规模最大、使用最广的设计系统。
- 提供 **150+ 个无障碍 UI 组件**，覆盖基础设计元素、通用交互和复杂业务页面模式。
- 将组件、主题系统、模板和 CLI 工具整合为一套完整体系：
  - 开发者直接导入预构建 CSS，并使用带 TypeScript 类型的 React 组件。
  - 消费项目无需额外接入构建插件、PostCSS、Babel 或新的样式库。
- 整体架构分为三层：
  - **Foundations（基础层）**：排版、颜色、布局和无障碍能力。
  - **Components（组件层）**：150+ 个可复用 UI 构建块。
  - **Patterns（模式层）**：表格页、详情页布局、表单向导、导航和数据录入流程等成熟设计解决方案。
- 项目采用 **MIT 许可证**，当前处于 Beta 阶段。

## 2. 核心功能

### 开放且可组合的组件 API

- 组件不仅通过封闭的顶层 API 使用，还直接导出底层构建块，便于在不同层级组合。
- 支持类似 **swizzle** 的机制：可将组件完整源码弹出到业务项目中，由团队直接拥有和修改，而不必维护长期包装层。

### 无样式技术锁定

- Astryx 内部使用 StyleX 编写样式，但对使用方透明。
- 使用方可以通过 `className` 接入现有技术栈，包括：
  - Tailwind CSS
  - CSS Modules
  - 普通 CSS
  - 其他自定义样式方案
- 不要求项目迁移到 Astryx 指定的样式体系。

### 品牌级主题定制

- 主题本质上是一组 **CSS 自定义属性覆盖值**，因此可以：
  - 修改颜色、排版、间距等品牌视觉变量；
  - 无需 fork 组件源码；
  - 无需通过额外组件包装主题；
  - 在同一套组件上实现不同品牌风格。
- 支持暗色模式。
- 内置 7 套可继续定制的主题：
  - Neutral
  - Butter
  - Chocolate
  - Matcha
  - Stone
  - Gothic
  - Y2K

### 面向人类与 AI 助手的一致开发体验

- API、文档、约定和 CLI 被统一设计，使开发者与 AI 助手使用相同的参考资料和工具链。
- `astryx init` 会：
  - 输出初始化步骤；
  - 引入主题和必要样式；
  - 将 Astryx 使用指南写入 `AGENTS.md` 或 `CLAUDE.md`；
  - 降低 AI 助手在不了解项目约定时“猜测”实现方式的可能性。
- CLI 支持全局安装，也支持在项目内使用项目自己的版本；README 推荐全局与项目安装结合使用。
- 可在 `package.json` 中配置 `npm run astryx -- ...` 脚本，以避免人工或 AI 直接调用 CLI 时出现路径错误。

### CLI 与工程化工具

`@astryxdesign/cli` 提供：

- 组件文档查询；
- 模板管理；
- 组件脚手架；
- 主题相关命令；
- Codemod；
- 初始化与全局/项目模式说明。

### 文档、示例与可视化环境

项目提供：

- **文档站**：完整 API、设计规范和使用说明；
- **Storybook**：交互式查看组件及不同状态；
- **Sandbox**：在线试用和组合组件；
- **示例应用**：展示实际集成方式；
- **CLI 文档命令**：便于开发者和 AI 在终端中直接获取组件信息。

### 强约定但不强限制

- 组件遵循统一的命名、属性和组合规则，学习少量组件后即可推测其他组件的行为。
- 每个组件均有完整文档，适合人类和 AI 快速理解。
- Astryx 更倾向于“提供能力并给出指导”，而不是用严格限制阻止使用方传入特定值。
- 设计规范通过测试和实际使用结果持续验证，而非仅以文档形式强制执行。

### 包生态

- `@astryxdesign/core`：组件、主题系统和工具函数。
- `@astryxdesign/cli`：CLI 工具。
- `@astryxdesign/build`：用于 StyleX 源码构建的构建插件。
- `@astryxdesign/theme-*`：主题包。
- `@astryxdesign/lab`：实验组件，仅在内部 Storybook 和 Sandbox 使用，未发布到 npm。
- `@astryxdesign/vega`：Vega/Vega-Lite 图表封装。
- `@astryxdesign/charts`：图表组件。
  - Vega 和 Charts 目前仅通过 npm 的 `@canary` 标签发布，尚无稳定版本。

## 3. 技术栈

| 领域 | 技术 |
|---|---|
| UI 框架 | **React 19+**、React DOM |
| 开发语言 | **TypeScript**，组件提供完整类型支持 |
| 样式系统 | **StyleX**、预构建 CSS、CSS 自定义属性 |
| 样式兼容性 | Tailwind CSS、CSS Modules、普通 CSS |
| CLI 运行环境 | Node.js；消费项目中要求 **Node.js 22.13.0+** |
| 包管理 | npm、pnpm、Yarn；仓库开发推荐 **pnpm 11** 和 Corepack |
| 构建工具 | `@astryxdesign/build`，用于 StyleX 源码构建；消费方通常不需要构建插件 |
| 测试 | **Vitest**，包括共享 DOM 与 StyleX 测试环境 |
| 组件文档 | **Storybook** |
| 集成环境 | 支持 Next.js、Tailwind、Vite 和 CDN 等使用方式 |
| 仓库结构 | Monorepo：`apps/`、`packages/`、`internal/` |
| 发布方式 | npm 包，使用 scoped package 名称 |
| 本地开发 | Node.js 版本由仓库根目录 `.nvmrc` 固定 |
| 质量工具 | 内部 ESLint 插件、测试工具及 DOM/StyleX 测试基础设施 |

总体而言，Astryx 的技术路线是：**React + TypeScript 提供类型化 UI 基础，StyleX 提供内部样式实现，CSS 自定义属性承担品牌主题扩展，同时保持对 Tailwind、CSS Modules 和普通 CSS 等外部样式方案的兼容。**

</details>

---

### 13. [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything)
- 📅 **创建日期**：2026-03-08  
- 🔄 **最近更新**：2026-11-30  
- ⭐ **Stars**：6,898（日 +0｜周 +0｜月 +0）  
- 📝 **描述**："CLI-Anything: Making ALL Software Agent-Native" -- CLI-Hub: https://clianything.cc/  

<details>
<summary><b>📈 Star 与 Commit 历史趋势</b></summary>

![CLI-Anything Star and Commit Trend](charts/HKUDS_CLI-Anything_trend.png)

> *橙色：累计 Stars｜蓝色：累计 Commits（次 Y 轴）*

</details>

<details>
<summary><b>📄 README 摘要</b></summary>

### 1. 项目做什么？

CLI-Anything 是一个将现有软件转换为“AI Agent 原生命令行接口”的工具框架与 CLI Harness 生成器。它面向桌面软件、在线服务、代码仓库及内部工具，通过受支持的 AI 编程 Agent 执行 7 阶段生成流程，为目标软件创建结构化、可组合、可自动发现的 CLI，使 Pi、OpenClaw、nanobot、Cursor、Claude Code、Codex 等 Agent 能像调用普通命令一样操作这些软件。

项目主要提供两条使用路径：

1. **直接使用已有 CLI**
   - 通过 CLI-Hub 浏览、搜索、安装、更新、卸载和启动社区提供的 CLI Harness。
   - CLI-Hub 同时收录 CLI-Anything 生成的 CLI 和公共第三方 CLI。
   - 示例：
     ```bash
     pip install cli-anything-hub
     cli-hub search image
     cli-hub install gimp
     cli-hub launch gimp
     ```

2. **为尚未适配的软件生成新 CLI**
   - 安装 CLI-Anything 的 Agent 插件或 Skill。
   - 指定本地软件路径、代码仓库或内部工具。
   - 由 Claude Code、Cursor、Pi、OpenClaw、Codex 等 Agent 自动完成 CLI Harness、文档及 `SKILL.md` 等配套内容生成。
   - 生成的 CLI 通常提供 `--help` 自描述能力、稳定的命令接口以及 JSON/人类可读两种输出。

CLI-Anything 本身不是目标软件的替代品；部分 Harness 仍要求安装 GIMP、Blender、LibreOffice 等上游应用。

### 2. 关键功能

- **通用 CLI Harness 生成**
  - 将原本缺少标准自动化接口的软件包装成 Agent 可调用的命令行工具。
  - 采用分阶段生成流程，并结合 `HARNESS.md`、`guides/` 和 `SKILL.md` 提供渐进式文档披露，减少 Agent 的上下文占用。

- **CLI-Hub 中央注册表与包管理器**
  - 支持 `list`、`search`、`info`、`install`、`update`、`uninstall`、`launch` 等完整生命周期操作。
  - 可管理 CLI-Anything 自身生态及外部公共 CLI。
  - 支持来自 pip、npm、Homebrew、系统工具或捆绑工具等多种安装来源。
  - 支持远程 `skill_md` 地址及安装、更新、卸载的真实端到端验证。

- **Agent 原生设计**
  - 使用结构化文本命令，与 LLM 的调用和组合方式天然匹配。
  - 强调确定性、可靠性、轻量化和跨平台可执行性。
  - 提供 JSON 与人类可读两种输出，降低 Agent 解析 GUI、专有格式或非结构化结果的难度。
  - 通过 `--help` 提供可自动发现的命令文档。

- **CLI-Hub Meta-Skill**
  - 为 Agent 提供自动发现并安装合适 CLI 的能力。
  - 可通过一条命令安装：
    ```bash
    npx skills add HKUDS/CLI-Anything --skill cli-hub-meta-skill -g -y
    ```
  - Agent 随后可执行类似“在 CLI-Hub 中寻找适合当前任务的软件并完成任务”的指令。

- **多 Agent 平台支持**
  - 支持或集成了 Claude Code、Cursor、Pi、OpenClaw、OpenCode、Codex、Hermes、Reasonix、Qodercli、GitHub Copilot CLI、nanobot、Antigravity 等平台。
  - 提供 Claude Code Marketplace 插件、Pi 扩展、Codex Skill、OpenClaw 支持以及统一的 `SKILL.md` 规范。

- **广泛的应用生态**
  - 已覆盖图像编辑、CAD、3D、GIS、游戏引擎、动画、视频、音频、字幕、知识管理、办公套件、工作流自动化、云成本分析、网页搜索和 API 测试等领域。
  - 公开生态中包括 GIMP、Blender、FreeCAD、QGIS、Inkscape、Godot、Krita、MuseScore、Obsidian、Joplin、Zotero、LibreOffice、n8n、Exa、CloudAnalyzer 等 Harness。
  - 展示案例包括 CAD 建模、3D 场景、流程图、游戏内容、视频字幕及媒体处理等实际产物生成。

- **预览与迭代能力**
  - 演示中包含预览、实时预览及 trajectory loop 等机制。
  - Agent 不仅能执行命令，还可根据执行轨迹迭代修正操作并生成可交付成果。

- **质量与测试体系**
  - README 标注了 2,461 个测试通过，并提供单元测试、端到端测试及覆盖率检查。
  - 新增 Harness 通常配套命令测试、Smoke Test、真实软件 E2E 验证和技能文档校验。
  - 支持 Windows、macOS、Linux；Windows 场景提供 Git Bash、WSL、`cygpath` 兼容处理。

- **安全加固**
  - 对不可信 XML/SVG/ODF/MLT/MusicXML/CSL 输入使用 `defusedxml`。
  - 防范路径穿越、符号链接逃逸、URL 注入和 DOM 注入。
  - 对敏感文件、数据库写入、令牌及权限操作增加校验、备份要求和受限写入策略。

- **社区驱动的扩展机制**
  - 支持社区贡献新 Harness、提交软件适配愿望以及通过 PR 加入公共注册表。
  - 所有 `SKILL.md` 统一到顶层 `skills/` 目录，便于统一安装和 CI 校验。
  - 提供中、英、日、德等多语言文档；采用 Apache 2.0 许可证。

### 3. 技术栈

| 类别 | 技术/实现 |
|---|---|
| 核心语言与运行时 | **Python 3.10+** |
| CLI 开发框架 | **Click 8.0+** |
| 测试 | **pytest**，并配合覆盖率分析；包含单元测试、Smoke Test 和端到端测试 |
| 输出协议 | 命令行文本、`--help` 自描述接口、**JSON + 人类可读输出** |
| Agent 能力描述 | 统一的 **`SKILL.md`** Skill 格式、CLI-Hub Meta-Skill |
| CLI-Hub 打包与分发 | **PyPI** 包 `cli-anything-hub`，通过 `pip` 安装 |
| Skill 安装生态 | **npx skills**、npm 生态及 GitHub 托管的 Skill 安装流程 |
| Agent 集成 | Claude Code Marketplace 插件、Pi 扩展、Codex Skill、OpenClaw 等平台适配 |
| 注册表与元数据 | JSON 格式的公共注册表数据，如 `public_registry.json`；支持远程 `skill_md` URL |
| 跨平台支持 | Bash、`cygpath`、Git for Windows、WSL，并兼容 Windows、macOS、Linux |
| 软件集成方式 | 根据目标软件采用原生 CLI、Python 脚本、Local REST API、插件、MCP 或专用代理接口，例如 ArcPy、Unreal Editor MCP、`safari-mcp` |
| 文档与 SDK 规范 | `HARNESS.md`、渐进式 `guides/`、`SKILL.md`、多语言 README |
| 项目发布 | Apache 2.0 开源许可，并配有 arXiv 技术报告 |

需要注意：README 只明确了核心项目使用 Python、Click、pytest 及相关 JSON/Skill 规范；CLI-Hub Web 前端的具体前端框架没有在所给内容中明确说明。

</details>

---

### 14. [Nutlope/hallmark](https://github.com/Nutlope/hallmark)
- 📅 **创建日期**：2026-04-27  
- 🔄 **最近更新**：2026-11-30  
- ⭐ **Stars**：4,289（日 +0｜周 +0｜月 +0）  
- 📝 **描述**：Anti-AI-slop design skill for Claude Code, Cursor, and Codex.  

<details>
<summary><b>📈 Star 与 Commit 历史趋势</b></summary>

![hallmark Star and Commit Trend](charts/Nutlope_hallmark_trend.png)

> *橙色：累计 Stars｜蓝色：累计 Commits（次 Y 轴）*

</details>

<details>
<summary><b>📄 README 摘要</b></summary>

## 1. 项目用途

**Hallmark** 是由 **Together AI** 开发的一款设计技能（design skill），可运行于 **Claude Code、Codex CLI、Cursor、OpenCode** 等 AI 编程工具中。它的目标是避免 AI 生成网页常见的模板化、低质量“AI 味”设计，同时不把页面限制在固定模板里。

主要用途包括：

- 根据产品目标设计完整页面，并围绕访问者的核心任务组织内容和操作入口。
- 从 **50 套主题材料**中生成三个候选方案，再选用其中一套完成页面；主题只规定材质、视觉语言和组件风格，不规定页面结构。
- 支持完全自定义页面：保留质量底线和审查规则，但不套用现有主题、组件或配色方案。
- 重新设计已有页面，在保留内容和功能连接的前提下更换视觉系统与布局。
- 只审计现有页面，报告问题而不直接修改。
- 对页面进行浏览器级渲染检查，识别容易显得“机器生成”的设计模式。

最终产物是**自包含的 HTML 和 CSS**，并在首个 CSS 注释中记录本次设计所做的关键决定。

---

## 2. 核心功能

### 主题系统与自定义设计

- 内置 **50 个主题**，README 展示了 Dusk、Cobalt、Studio、Atelier、Ribbon、Furrow、Dose、Refract、Vantage、Hedgerow 等示例。
- 每个主题都是一种完整的“设计材料”，包含：
  - 纸张与表面质感
  - 字体风格
  - 色彩
  - 组件样式
  - 纹理与视觉语言
- 主题不是页面模板，不规定页面应包含哪些内容以及内容顺序，因此同一主题可以生成结构完全不同的页面。
- 每个主题对应一个不超过 **8 KB** 的独立定义文件，旁边配有成品页面示例图；每次构建只读取一个主题。
- 只需提出 **custom**，即可放弃全部主题，从项目需求和简短方向文档出发，生成客户特有的视觉方案。

### 以业务任务为核心

页面不是先套布局再填文案，而是从用户来到页面想完成的事情出发：

- 预约页面围绕“完成预约”组织。
- 商店页面围绕“购买商品”组织。
- 订阅页面围绕“提交订阅”组织。
- 核心操作会按照业务类型放在合理位置，页面也以该操作作为主要落点，而不是统一在末尾添加邮件订阅或无效表单。

### 分层质量门禁

质量检查分为三个层级：

1. **Floor（底线）**
   - 属于强制发布条件，不满足则不能交付。
   - 包括：
     - 文本和背景对比度
     - 键盘焦点可见性
     - 减少动态效果支持
     - 禁止编造事实、数据或业务信息
     - 手机端布局不能失效

2. **Reflex（模型惯性检查）**
   - 针对 AI 模型经常无意识采用的通用设计模式。
   - 默认需要处理，但如果有充分设计理由，可以在记录理由后覆盖某项检查。

3. **Finish（完成度检查）**
   - 检查排版、间距、细节和整体工艺。
   - 用于提升质量，但不阻止页面发布。

系统会在真实浏览器中检查常见的“AI 味”表现，例如：

- 每个标题上方都出现小型眉标题
- 大量使用增加字距的全大写标签
- 标题中只突出一个彩色单词
- 页面塞满空框架或只有照片
- Hero 区域不适合目标屏幕尺寸
- 每个页面结尾都机械添加邮件注册
- 表单只显示“谢谢”，却没有真正发送数据

### 真实内容与真实素材

- 构建前会读取项目中的字体、色板、框架和已锁定的 `design.md`。
- 只集中询问一次所需的照片、截图和真实业务数据，避免生成过程中反复追问。
- 可以直接指向：
  - 一个线上 URL
  - 本地开发服务器
  - 现有应用
- Hallmark 可自行截取真实产品页面作为设计依据。
- 内置 **755 张开放许可照片**，根据主题内容选择，并在页面上提供署名。
- 照片索引保存在 `photos.json` 中，图片本身托管于 Wikimedia Commons；不使用禁止 AI 工具选图的 Unsplash、Pexels 或 Pixabay。

### 分阶段构建与独立审查

完整构建流程为：

1. **Pre-flight**
   - 读取项目字体、色板、框架和设计约束。
   - 收集真实照片、截图与数据。

2. **主题发牌**
   - `scripts/theme.mjs deal` 根据需求生成三个符合要求的主题候选。

3. **页面结构生成**
   - `draw` 根据页面的业务任务推导页面结构和内容顺序。

4. **先做 Hero**
   - Hero 区域单独构建、渲染，并在其余页面尚未生成时进行一次“冷启动”审查。

5. **全页检查**
   - `scripts/sloplint.mjs --render` 在 **8 种视口宽度**下检查页面。
   - 随后由具有全新上下文的子代理再次审查。
   - 最终由独立审查者给出最后结论。

### 重新设计与审计

支持以下命令：

```text
/hallmark redesign ./src/app
/hallmark audit ./index.html
```

重新设计模式：

- 保留原有内容和功能连接。
- 更换视觉系统及页面布局。
- `sloplint --before` 会预先记录所有链接、表单字段、事件处理器和标题。
- `sloplint --kept` 会在改造后发现内容或功能缺失并使检查失败。
- 交付时提供改造前后的并排对比。

附加模式：

- **keep the layout**：保留布局，仅重新设计视觉样式。
- **polish**：只修复明显的“AI 味”问题，不做全面重构。
- **audit**：只报告问题，不修改页面。

### 安装与调用

可通过 npm 安装技能：

```bash
npx skills add nutlope/hallmark -g
```

- `-g` 表示为所有项目安装；不加则安装到当前项目。
- 支持单独指定一个运行环境：

```bash
npx skills add nutlope/hallmark -g --agent claude-code
```

也支持：

- Codex
- OpenCode
- Cursor
- GitHub Copilot

Claude Code 还支持作为插件安装：

```text
/plugin marketplace add nutlope/hallmark
/plugin install hallmark@hallmark
```

从 Git 克隆安装：

```bash
node skills/hallmark/scripts/install.mjs
```

安装脚本会先验证主题和所有参考文件；`install-hook.mjs` 可为 Claude Code 添加编辑阶段的 Floor 检查。

也可以直接检查任意页面：

```bash
node skills/hallmark/scripts/sloplint.mjs <file-or-dir> --render
```

---

## 3. 技术栈

### 核心运行环境

- **Node.js 18 或更高版本**
- **ECMAScript Modules**
- 主要工具脚本使用 `.mjs`：
  - `theme.mjs`：主题选择与页面结构生成
  - `sloplint.mjs`：静态检查、浏览器渲染、截图和改造完整性检查
  - `install.mjs`：安装与主题校验
  - `install-hook.mjs`：安装 Claude Code 编辑时检查钩子

### 浏览器自动化与视觉验证

- **Puppeteer Core**
- **Google Chrome**
- 用于：
  - 页面渲染
  - 多视口宽度检查
  - 截图
  - Hero 独立审查
  - 改造前后视觉对比

Puppeteer Core 与 Chrome 不是执行静态检查的绝对前提；缺少它们时仍可运行静态规则，但无法完成浏览器渲染和截图验证。

### 前端产物

- 输出为**独立 HTML + CSS**
- CSS 注释中记录设计决策
- 不强制绑定某个前端框架
- 构建前会识别现有项目所使用的框架、字体、色彩和设计约束
- 可直接应用于已有 URL、开发服务器或应用页面

### AI 工具与技能集成

- 基于可安装的 **Agent Skill / `skills` CLI** 机制
- 通过 `npx skills add` 分发
- 支持：
  - Claude Code
  - Codex CLI
  - Cursor
  - OpenCode
  - GitHub Copilot
- 使用斜杠命令调用，如：

```text
/hallmark redesign ./src/app
/hallmark audit ./index.html
```

### 主题、资源与配置

- 主题定义位于 `skills/hallmark/references/themes/`
- 自定义方向文档位于 `skills/hallmark/references/direction.md`
- 照片元数据存储于 `skills/hallmark/scripts/photos.json`
- 图片资源远程引用 Wikimedia Commons，不在仓库中保存图片文件
- 照片许可证包括 CC0、公有领域、CC BY 和 CC BY-SA，使用时必须在页面中署名
- 项目采用 **MIT License**。

</details>

---

### 15. [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre)
- 📅 **创建日期**：2026-01-13  
- 🔄 **最近更新**：2026-11-30  
- ⭐ **Stars**：3,378（日 +0｜周 +0｜月 +0）  
- 📝 **描述**：The open-source agent for CI/CD reliability.  

<details>
<summary><b>📈 Star 与 Commit 历史趋势</b></summary>

![opensre Star and Commit Trend](charts/Tracer-Cloud_opensre_trend.png)

> *橙色：累计 Stars｜蓝色：累计 Commits（次 Y 轴）*

</details>

<details>
<summary><b>📄 README 摘要</b></summary>

## 1. 项目用途

**OpenSRE 是一个开源的 CI/CD 可靠性智能体，也是一个面向生产事故调查的自托管运维助手。**

它的核心目标是解决传统 CI 只报告“构建失败”，却无法解释原因或给出修复方案的问题。OpenSRE 会读取失败的流水线及相关上下文，分析根因，并生成可直接审查的修复：

1. **收集上下文**：获取失败的检查项、CI 日志、近期提交和部署记录，以及关联的日志、指标、链路追踪、Pod 状态等信息。
2. **保护敏感信息**：在调用外部大语言模型前，可选择遮蔽敏感标识符。
3. **调查根因**：通过工具调用循环读取各系统信息、验证假设，并区分“CI 基础设施问题”和“代码本身问题”。
4. **输出结论**：在会话中提供带证据链接的分析结果。
5. **实施修复**：修改根因并推送到 PR 分支供开发者审查，或者给出下一步建议并选择性地执行补救操作。
6. **同步结果**：可将事故摘要直接发送到 Slack、PagerDuty 或 Telegram。

除了 CI/CD，OpenSRE 还能调查跨整个技术栈的生产事故。通过连接 Kubernetes、云平台、可观测性系统、数据库和协作工具，用户可以用自然语言描述事故，或将告警路由给 OpenSRE，由它自动选择合适的日志、指标、部署记录等工具进行分析。

项目目前处于 **Public Alpha** 阶段：核心工作流已经可以使用，适合早期试用和探索，但 API 与集成仍可能发生变化。

---

## 2. 关键功能

### CI/CD 故障调查与自动修复

- 在 CI 运行失败后立即开始调查。
- 分析日志、提交、部署和可观测性数据，而不是简单地重新运行流水线。
- 区分 CI 环境导致的失败与业务代码导致的失败，避免修错方向。
- 自动修复根因，并将变更推送到 PR 分支供工程师审核。
- 适用于 PR 检查修复、仓库 CI 可靠性分析，以及持续维护 CI 绿灯的长期代理场景。

### CI 可靠性度量

OpenSRE 可以帮助团队了解不可靠 CI 带来的成本，包括：

- CI 失败率。
- 不可靠 CI 消耗的开发者工时。
- 主分支保持红灯的持续时间。
- 频繁出现的波动性检查和积压问题。

### 多种使用方式

- **交互式 Shell**
  - 运行 `opensre` 登录并进入 REPL。
  - 支持 `/help`、`/status`、`/cost`、`/sessions`、`/resume`、`/compact`、`/new`、`/exit` 等会话命令。
  - 支持 `/integrations list` 和 `/integrations verify` 管理集成。
  - `Ctrl+C` 可以取消当前执行，同时保留会话状态。
- **无头 CLI**
  - 使用 `opensre ask "why is checkout-api slow?"` 执行单轮任务。
  - 可用于终端脚本和 CI Job。
  - 支持标准输入、JSON 输出和工具审批。
- **嵌入式 Python API**
  - 通过 `surfaces.embedded.start_embedded_session()` 在 Python 进程内启动会话。
  - 可以将会话、对话和输出接收器嵌入团队已有的服务及自动化流程。
- **Web 开发模式**
  - 可通过 `opensre setup --dev` 使用本地 `http://localhost:3000` 完成认证。

### 60+ 工具和服务集成

覆盖现代云原生技术栈，主要包括：

- **AI/LLM 提供商**：Anthropic、OpenAI、OpenAI Codex、Ollama、Google Gemini、OpenRouter、TrustedRouter、NVIDIA NIM、Bedrock。
- **可观测性**：Grafana/Loki/Mimir/Tempo、Datadog、CloudWatch、Sentry、Elasticsearch、Splunk、OpenSearch、New Relic 等。
- **基础设施**：Kubernetes、AWS S3/Lambda/EKS/EC2/CloudTrail、Azure、ArgoCD、Helm。
- **数据库**：PostgreSQL、MySQL、MariaDB、MongoDB、ClickHouse、Snowflake、Redis、Supabase、Neon 等。
- **数据平台**：Airflow、Kafka、Prefect、RabbitMQ、Dagster、Temporal。
- **开发工具**：GitHub、GitHub MCP、Bitbucket、GitLab、Jenkins。
- **事故管理**：PagerDuty、Jira、Alertmanager、incident.io、ServiceNow。
- **沟通工具**：Slack、Telegram、Discord、Rocket.Chat、WhatsApp 等。
- **部署平台**：Vercel、EC2、ECS、Railway。
- **协议支持**：MCP。

### 安全性与模型选择

- 支持自托管，并可使用团队自己的模型提供商、模型凭据及基础设施。
- 外部模型调用前支持敏感信息遮蔽。
- 可在团队现有的内部服务和自动化系统内嵌运行，减少将敏感运维上下文交给第三方控制面的需要。

### 部署方式

- **OpenSRE Cloud 托管网关**：由组织管理员在 Web 应用中配置，已登录用户可检查、启动或停止网关。
- **AWS 网关镜像**：通过 `make build-gateway-image` 构建 AMI 镜像，再使用 `make deploy-gateway` 部署；以 systemd 运行，不依赖 Docker。
- **通用自托管容器**：使用仓库中的 `Dockerfile` 部署到 Railway、ECS、Vercel 等平台。
- 自托管时通过 `MODE`、`LLM_PROVIDER` 和对应的 API Key 配置运行模式及模型。
- 网关需要跨副本共享状态时，可使用 `DATABASE_URL` 连接 PostgreSQL，例如 Slack Events API 多副本场景。

### 工程质量保障

- 使用真实世界、端到端且覆盖云端场景的测试。
- 区分端到端测试、单元测试、本地环境和云环境边界。
- 采用语义化测试目录命名，使测试范围和运行环境更加清晰。

---

## 3. 技术栈

README 没有集中列出完整的语言依赖或 Web 框架清单，但从文档可以确认以下技术组成：

- **核心语言：Python**
  - 进程入口位于 `main.py`。
  - 嵌入式接口来自 `surfaces.embedded`。
  - 提供可嵌入 Python 服务和自动化流程的原生 API。

- **交互层：CLI 与 Python REPL**
  - 提供 `opensre` 命令行程序。
  - 交互模式使用 TTY REPL。
  - 同时提供无头执行模式，可输出 JSON，并支持标准输入与工具审批。
  - 另包含 `setup`、`integrations`、`update`、`uninstall` 等子命令。

- **安装与构建工具**
  - macOS/Linux 使用 Shell 安装脚本。
  - Windows 使用 PowerShell 安装脚本。
  - 网关镜像和部署流程通过 `Makefile` 目标管理。
  - 自托管容器使用 `Dockerfile`。
  - 安装程序会下载最新构建产物，且不要求 `sudo` 权限。

- **AI 与代理架构**
  - 使用工具调用循环进行多系统调查和假设验证。
  - 支持多个商业及本地 LLM 提供商。
  - 支持 MCP 协议。
  - 在调用外部模型前可对敏感标识符进行遮蔽。
  - README 提到旧的图框架和链式框架层已被移除，当前代码级代理架构的详细说明位于 `AGENTS.md`。

- **集成方式**
  - 主要通过各服务的原生 API、CLI、SDK 和 MCP 进行连接。
  - 覆盖代码托管、CI/CD、云平台、Kubernetes、可观测性、数据库、事故管理、消息和部署平台。

- **状态存储**
  - 某些网关场景使用 PostgreSQL 保存共享状态。
  - 通过 `DATABASE_URL` 配置。
  - Redis、MongoDB 等虽然列在集成目录中，但 README 没有表明它们一定是 OpenSRE 自身的内部状态存储。

- **部署基础设施**
  - 支持 OpenSRE Cloud 托管网关。
  - 支持 AWS EC2/AMI，并通过 systemd 管理。
  - 支持容器化部署到 Railway、ECS、Vercel 等平台。
  - 可选使用 PostgreSQL 支持多副本网关。

- **测试体系**
  - 包含 `tests/e2e` 端到端测试。
  - 同时包含单元测试和本地/云环境边界测试。
  - 使用语义化测试目录命名规范。

- **项目状态与许可**
  - 当前为公开 Alpha。
  - 采用 Apache 2.0 许可证。

</details>

---

### 16. [cursor/plugins](https://github.com/cursor/plugins)
- 📅 **创建日期**：2026-01-23  
- 🔄 **最近更新**：2026-11-30  
- ⭐ **Stars**：1,619（日 +0｜周 +0｜月 +0）  
- 📝 **描述**：Cursor plugin specification and official plugins  

<details>
<summary><b>📈 Star 与 Commit 历史趋势</b></summary>

![plugins Star and Commit Trend](charts/cursor_plugins_trend.png)

> *橙色：累计 Stars｜蓝色：累计 Commits（次 Y 轴）*

</details>

<details>
<summary><b>📄 README 摘要</b></summary>

## 1. 这个项目做什么？

这是一个 **Cursor 官方插件集合仓库**，为 Cursor 的 AI Agent 提供可复用的开发工作流、技能以及大量第三方 SaaS 集成。

- 每个插件都是仓库根目录下的独立目录。
- 每个插件通过自身的 `.cursor-plugin/plugin.json` 清单描述名称、作者、分类和能力。
- 插件主要分为两类：
  - **根目录插件**：偏向 AI 辅助开发、代码审查、团队协作、插件创建、Agent 编排等。
  - **`third_party/` 插件**：连接 GitHub、Google Workspace、Salesforce、HubSpot、Playwright 等外部服务。
- 这些插件使 Cursor Agent 不只是编辑代码，还能执行浏览器测试、读取或更新业务数据、管理项目和任务、生成报告、分析广告效果、访问财务及投资账户等操作。
- 仓库本身更像一个 **插件目录与分发中心**，而不是一个独立运行的应用程序。

## 2. 主要功能

### AI 开发与工程工作流

根目录插件覆盖了较完整的软件工程流程：

- **Teaching**：将技能映射到学习计划、练习和复盘。
- **Continual Learning**：根据对话记录，以高信号要点持续更新 `AGENTS.md`。
- **Cursor Team Kit**：提供 CI、代码审查、发布、本地自动化和验证等团队流程。
- **Thermos**：执行严格的安全性、正确性和代码质量审计，可使用并行子 Agent、审查编排及合并就绪的 PR 流程。
- **Create Plugin**：创建和验证新的 Agent 插件。
- **Ralph Loop**：使用 “Ralph Wiggum” 模式执行迭代式、自引用的 AI 循环。
- **Agent Compatibility**：通过 CLI 扫描仓库兼容性，并由 Agent 检查启动流程、校验逻辑和文档是否与实际代码一致。
- **CLI for Agents**：提供面向编码 Agent 的 CLI 设计规范，包括清晰参数、示例帮助、管道、错误处理、幂等性和 `--dry-run`。
- **PR Review Canvas / Docs Canvas**：把 PR 差异或文档渲染成可导航的审查画布。
- **Cursor SDK**：使用 TypeScript SDK 构建应用、脚本和自动化。
- **Origin Apps**：基于 Cursor Origin API 开发应用，强调先获取实时规范，并处理凭据、权限范围、Webhook、分页和错误。
- **Orchestrate**：将大型任务拆分给并行云端 Agent，由规划者、执行者和验证者协作，并通过结构化交接传递上下文。
- **pstack / dyl-stack**：强调少写但高质量的代码、根因分析、算法优先、精简交付、可粘贴的 PR 审查，以及带视觉评判的 Figma-to-UI 流程。
- **Advisor**：在重大决策、遇到阻塞或宣布完成前，咨询更强的模型。
- **Grok Voice**：实现实时语音对话、语音转文字、文字转语音，以及基于日志的语音会话修复循环。

### 第三方服务集成

`third_party/` 目录提供了非常广泛的业务连接能力，主要包括：

- **办公与生产力**
  - Gmail、Google Drive、Google Calendar、Google Docs、Google Sheets、Google Slides
  - Microsoft Teams、SharePoint、Power BI
  - Todoist、Calendly、Smartsheet、Wrike、Coda、Guru、Craft、Mem、Readwise、Gamma
  - Excalidraw 可生成并导出手绘风格图表。

- **软件开发、代码托管与测试**
  - GitHub：管理仓库、Issue、Pull Request 和 Actions。
  - Playwright：在真实浏览器中导航、点击、截图和执行测试。
  - Google Cloud BigQuery、Databricks Genie：探索数据集、执行 SQL 或用自然语言查询工作区数据。
  - Statsig：管理 Feature Gate、实验、动态配置和指标。

- **CRM、销售与客户服务**
  - Salesforce、Salesforce Headless 360、HubSpot、Attio、Zoho CRM、Intercom、Gong、HighLevel。
  - 支持查询、创建和更新客户、公司、商机、工单、对话、销售摘要及通话简报等记录。

- **招聘与人才管理**
  - Ashby、Juicebox、Upwork、Workable、Gusto。
  - 可搜索候选人、准备面试、管理招聘流程与合同，并处理员工、承包商、薪酬和休假数据。

- **营销、广告与 SEO**
  - Google Ads、Google Analytics、Google Search Console、X Ads、Meta Ads、TikTok for Business。
  - Clay、Outreach、Amplemarket、Klaviyo、Customer.io、MailerLite、Brevo。
  - Semrush、Ahrefs、Similarweb、Meltwater、Profound。
  - 能力包括关键词研究、竞品分析、自然流量和网站健康检查、广告活动管理、报告生成、受众划分以及营销自动化。

- **会议、文档与团队协作**
  - Zoom、Fireflies、Otter、Fathom、Circleback：搜索会议记录、转录、摘要和行动项。
  - Lark、Lark Base、飞书：管理协作文档、表格、消息和群组。
  - RingCentral Phone/Chat、WhatsApp Business、Teams：管理通话、短信、语音信箱、聊天和团队通信。

- **财务、会计与投资**
  - QuickBooks Online、Xero、Brex、Navan、Finary、OnePay。
  - Robinhood、Coinbase、eToro、Questrade、Webull、Interactive Brokers、S&P Global、Daloopa、PitchBook。
  - 可处理发票、工资、财务报表、费用、净资产、持仓、行情、交易预览和部分下单操作。

- **企业资源、ERP、合规与运营**
  - Workday、SAP S/4HANA Cloud、Microsoft Dynamics 365 Business Central、Square。
  - ServiceNow、Vanta、Rippling、Workday Gusto。
  - 支持员工、薪资、组织、供应商、销售与采购订单、总账、合规测试、风险、漏洞及服务台数据管理。

- **表单、调查与自动化**
  - Typeform、Jotform：创建和编辑表单、分析回复并读取提交结果。
  - Google Ads、X Ads、Meta Ads 等系统还支持带预览的修改操作。

### 集成能力特征

- 同时支持**只读查询、内容创建、数据更新、流程操作和外部执行**。
- 对高风险操作通常采用**预览、确认或仅生成草稿**的方式，例如交易预览、广告变更预览和车辆指令确认。
- 部分插件强调**实时 API 规范**，避免依赖过时文档。
- 部分服务通过 **MCP** 接入；Tailscale 插件还支持访问私有 Tailnet 中的 MCP 服务。
- 支持通过 **CLI、浏览器自动化、云端 Agent 和子 Agent** 扩展 Cursor 的执行能力。
- Marketplace 分类包括 Developer Tools、Productivity、Integrations、Utilities 以及 Finance and Legal。

## 3. 技术栈

| 层面 | 技术或机制 |
|---|---|
| 插件平台 | Cursor 插件体系，插件在 Cursor IDE/Agent 环境中运行 |
| 插件清单 | JSON，路径统一为 `.cursor/plugin.json` 的父目录形式，即各插件内的 `.cursor-plugin/plugin.json` |
| 包结构 | Monorepo 风格；根目录为开发工作流插件，`third_party/` 为第三方服务连接器 |
| SDK | TypeScript SDK，用于 `cursor-sdk` 插件构建应用、脚本和自动化 |
| 外部集成 | 各服务的 Web API、SDK、CLI 或专用接口 |
| 协议 | MCP，包括通过 Tailscale 连接私有网络中的 MCP 服务 |
| 浏览器自动化 | Playwright，用于真实浏览器导航、交互、截图和测试 |
| Agent 编排 | 并行云端 Agent、规划者/执行者/验证者模式、子 Agent 和结构化交接 |
| 工作流机制 | Skills、迭代式 Agent Loop、增量记忆更新、CLI 扫描、画布式渲染及 PR/文档审查 |
| 数据与身份管理 | 依赖各第三方服务的凭据、OAuth 或账户授权；不同连接器的实现可能不同 |

提供的 README 没有说明仓库统一的编程语言、构建工具、测试框架、依赖管理方式或部署流程，因此不能确认所有插件是否都使用 TypeScript。能够明确确认的是：**插件打包基于 JSON 清单，官方 SDK 面向 TypeScript，而具体第三方插件可通过 API、CLI、MCP 和浏览器自动化等多种方式实现**。

> 原始内容末尾被截断，因此这里总结的是可见部分；后续可能还有更多插件条目。

</details>

---

### 17. [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)
- 📅 **创建日期**：2026-03-10  
- 🔄 **最近更新**：2026-11-30  
- ⭐ **Stars**：700（日 +0｜周 +0｜月 +0）  
- 📝 **描述**：Open-source AI video editor: edit your own footage, or create and remake any video with Claude Code, Codex or the free Studio app. Write HTML, render MP4. By HeyGen.  

<details>
<summary><b>📈 Star 与 Commit 历史趋势</b></summary>

![hyperframes Star and Commit Trend](charts/heygen-com_hyperframes_trend.png)

> *橙色：累计 Stars｜蓝色：累计 Commits（次 Y 轴）*

</details>

<details>
<summary><b>📄 README 摘要</b></summary>

## 1. 项目是做什么的？

HyperFrames 是 HeyGen 推出的开源 AI 视频编辑器与视频渲染框架，面向普通创作者和 AI 编程智能体两类用户。

它主要有两层定位：

- **AI 视频编辑产品**：用户可以描述想要的视频、导入自己的素材，或复刻喜欢的视频，生成一个真正可编辑的项目。之后只需通过文字或指针操作，就能修改标题大小、剪辑节奏、字幕、镜头等局部内容，而不必重新生成整条视频。
- **HTML 驱动的视频框架**：底层使用 HTML、CSS、JavaScript、媒体素材和可定位动画构建视频，再确定性地渲染为 MP4。它既可以作为本地 CLI 使用，也可以接入 Claude Code、Codex、Cursor 等智能体，或作为托管创作平台的渲染核心。
- **强调“可编辑”而非纯生成式视频**：输出不是一张不可修改的成品图，而是一个可逐帧调整的工程。
- **无需 React**：核心创作方式直接基于 Web 技术，适合代码化、自动化和批量内容生产。
- **Apache 2.0 开源**：框架及核心能力可以免费使用、修改和部署。

项目提供三种主要使用方式：

1. **HyperFrames Studio 桌面应用**：面向不需要写代码的用户，支持 macOS、Windows 和 Linux。
2. **直接使用编程智能体**：通过 Skills 或插件接入 Claude Code、Codex、Cursor、Gemini CLI、Copilot、IBM Bob 等工具。
3. **在聊天应用中生成视频**：通过 MCP/连接器接入 Claude、ChatGPT 或 Grok，其中 ChatGPT 支持 Business、Enterprise 和 Edu 工作区。

---

## 2. 关键功能

### AI 与对话式编辑

- 可以通过自然语言描述生成视频需求。
- 支持导入手机拍摄素材并自动制作成 UGC、品牌社媒视频。
- 支持修改脚本、字幕、标题、剪辑速度、背景音乐和叠加层。
- 可在视频中选中一个词或一个元素，只让智能体修改对应部分。
- 支持复刻已有视频，将其转成可继续编辑的 HyperFrames 项目。
- 可以从网站 URL、文档、屏幕录制、Pull Request 或 Figma 文件生成视频。

### Studio 桌面应用

- 无需编码，可通过打字或点击完成编辑。
- 支持导入手机视频、屏幕录制和网站内容。
- 内置播客编辑流程：排列多机位素材、切换当前说话者、清理声音并添加字幕。
- 支持脚本驱动编辑、动态字幕、重制视频、网站生成发布视频和无真人出镜讲解视频。
- 提供免费方案；Pro 方案定价为每月 25 美元，每月包含 25,000 credits，并可使用 HeyGen Video 1、Seedance 2.5、Lyria 3 Pro 等视频、图片、语音和音乐模型。

### 智能体 Skills 与插件体系

- 项目共发布 9 个 Skills。
- 核心 Skills 覆盖完整制作流程：规划视频、编写有效 HTML、配置可定位动画、添加媒体、执行 lint、预览和渲染。
- 支持通过 `npx skills add heygen-com/hyperframes` 安装，或使用 `npx hyperframes skills update` 安装与当前 CLI 版本匹配的技能。
- 支持 Claude Code 插件市场安装：
  - `claude plugin marketplace add heygen-com/hyperframes`
  - `claude plugin install hyperframes@hyperframes`
- 已展示的专用工作流包括：
  - `/style-sampling`：生成五种经过验证的系列视频风格。
  - `/reverse-any-video`：复刻并重新设计已有视频。
  - `/hyperframes`：通用视频制作、字幕、叠加层和动效。
  - `/slideshow`：带演讲者模式的演示文稿。
  - `/figma`：将 Figma 设计转为视频动效。
  - `/remotion-to-hyperframes`：将 Remotion 项目迁移到 HyperFrames。
- 支持 Claude Code、Codex、Cursor、Gemini CLI、Copilot、IBM Bob、OpenCode 等智能体。
- 社区还维护额外 Skills，包括 3D 字幕、拼贴式讲解、p5 手写动画、实时编码音乐视频、Agent 会话电影、左右分屏梗图等；官方建议安装前审查社区技能。

### 视频类型与创作场景

可用于制作：

- TikTok、Instagram 等平台的品牌 UGC 视频。
- 视频播客节目与多机位剪辑。
- 产品演示、教程、功能公告和发布视频。
- 知识讲解、无真人出镜 YouTube 视频。
- 带动态字幕、文字 Hook、叠加层和音乐的社交视频。
- 数据可视化、图表竞速和地图动画。
- PR 项目讲解及带动画代码 Diff、旁白和字幕的更新日志视频。
- 文档转视频、站点导览讲解。
- 可复用的代码化动态图形。
- 3D 单镜头宣传片、3D 字体和生成式动态设计。
- 演示文稿、Figma 动效及 Remotion 项目迁移。
- Lottie、SVG 等内容转 MP4。

### 视频引擎与渲染

- 使用 HTML、CSS、JavaScript 和媒体资源构建视频。
- 动画必须支持时间定位和确定性渲染。
- 本地 CLI 支持：
  - 初始化项目：`npx hyperframes init my-video`
  - 浏览器实时预览：`npx hyperframes preview`
  - MP4 渲染：`npx hyperframes render`
- 支持 HyperFrames 云端渲染：`hyperframes cloud render`。
- 支持部署到 AWS Lambda，实现自动化或服务端批量渲染。
- 内置 Catalog 模块，提供图表、地图等可复用视频区块。

### 分享与审阅

- 使用 `npx hyperframes auth login` 登录。
- 使用 `npx hyperframes share` 创建分享链接并选择访问权限。
- `share --update` 可在修改后发布新版本。
- `share --manage` 用于管理网页端分享设置。
- CLI 与桌面应用共用同一套分享系统。
- 每个工作区提供 5 个免费分享项目，旧版已发布链接仍然可访问。

### 生态与兼容性

- 提供 Studio 应用、Web 文档、示例库、Catalog、Discord、社交媒体及视频频道。
- 可接收网站、手机素材、屏幕录制、文档、Figma、Remotion、Lottie 和 SVG 等输入。
- 强调通过代码构建动效，可接入自动化内容流水线，替代部分传统 After Effects 工作流。

---

## 3. 技术栈

| 层级 | 技术或方案 |
|---|---|
| 视频创作语言 | HTML、CSS、JavaScript |
| 动画系统 | 支持时间轴定位、可跳转和确定性渲染的动画机制 |
| 媒体处理 | 视频、图片、语音、音乐、字幕、屏幕录制等 Web/媒体素材 |
| 最终输出 | MP4 |
| 运行环境 | Node.js 22.19 或更高版本 |
| 包管理与 CLI | npm / npx，提供 `hyperframes` CLI 包 |
| 视频编码与处理 | FFmpeg |
| 本地开发 | CLI、浏览器实时预览、本地 MP4 渲染 |
| 云端部署 | HyperFrames Cloud Render |
|  Serverless 部署 | AWS Lambda |
| 桌面客户端 | Studio 应用，支持 macOS、Windows、Linux |
| AI 智能体集成 | Skills、skills.sh、Claude Code 插件、MCP/连接器 |
| 支持的智能体工具 | Claude Code、Codex、Cursor、Gemini CLI、Copilot、IBM Bob、OpenCode 等 |
| 聊天平台集成 | Claude、ChatGPT、Grok；ChatGPT 支持 Business、Enterprise、Edu |
| 外部内容互操作 | Figma、Remotion、Lottie、SVG、网站 URL、Pull Request、文档和屏幕录制 |
| 前端框架要求 | 不要求 React，可直接使用原生 HTML/CSS/JavaScript |
| 开源许可证 | Apache 2.0 |

所给 README 没有披露具体使用的桌面壳框架、浏览器渲染内核、视频合成引擎、数据库或云端基础设施，因此这些内部实现无法从现有内容中确定；能明确确认的核心技术组合是 **HTML/CSS/JavaScript + 可定位动画 + Node.js CLI + FFmpeg + MP4 渲染**，并支持本地、云端及 AWS Lambda 部署。

</details>

---

### 18. [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills)
- 📅 **创建日期**：2026-01-02  
- 🔄 **最近更新**：2026-11-30  
- ⭐ **Stars**：0（日 +0｜周 +0｜月 +0）  
- 📝 **描述**：Teach your agent to use Obsidian and open formats including Markdown, Bases, JSON Canvas.  

<details>
<summary><b>📄 README 摘要</b></summary>

## 1. 项目用途

- 这是 **Obsidian 官方提供的 Agent Skills（智能体技能）仓库**，让 AI 智能体能够创建、编辑和管理 Obsidian 知识库内容。
- 项目遵循 [Agent Skills 规范](https://agentskills.io/specification)，因此可以跨智能体使用，兼容 Claude、Claude Code、ChatGPT、Codex、Dots、Antigravity、Cursor、GitHub Copilot、Grok Bot、Hermes Agent、Kiro、Muse、OpenCode 等客户端。
- 主要应用场景包括：
  - 编写符合 Obsidian 规范的知识库文件。
  - 操作 Obsidian Bases、Canvas 和仓库。
  - 通过命令行进行插件、主题开发。
  - 在无桌面端环境下同步和发布仓库。
  - 清理网页内容，以及从结构化数据批量生成 Markdown。
- 支持多种安装方式：
  - 从 Claude、ChatGPT、Cursor、Hermes 等官方插件市场安装。
  - 通过各智能体自己的 CLI 或 GitHub 仓库安装。
  - 使用 `npx skills` 自动选择目标智能体安装。
  - 手动将 `plugins/obsidian/skills/` 下的技能目录复制到智能体的 skills 目录。

## 2. 核心功能

### 提供的技能

| 技能 | 功能 |
|---|---|
| `obsidian-markdown` | 创建和编辑 Obsidian Flavored Markdown，支持双链、嵌入、Callout、属性及其他 Obsidian 专有语法。 |
| `obsidian-bases` | 创建和编辑 `.base` 文件，支持视图、筛选器、公式和汇总。 |
| `json-canvas` | 创建和编辑 `.canvas` 文件，支持节点、连线、分组和连接关系。 |
| `obsidian-cli` | 通过 Obsidian CLI 操作知识库，可用于插件和主题开发。 |
| `obsidian-headless` | 使用 Obsidian Headless 在命令行中同步和发布知识库，无需运行桌面应用。 |
| `defuddle` | 使用 Defuddle 从网页提取干净的 Markdown，去除无关内容以减少令牌消耗。 |
| `knap` | 使用 Knap 根据 JSON 或 CSV 数据渲染 Markdown 模板，并支持批量生成文件。 |

### 跨平台安装与更新

- Claude Code 可通过 Marketplace 命令安装和更新：
  - `claude plugin marketplace add obsidianmd/obsidian-skills`
  - `claude plugin install obsidian@obsidian-skills`
  - `claude plugin update obsidian@obsidian-skills`
- ChatGPT、Codex 和 Dots 可通过官方插件目录安装，也支持 Codex Marketplace。
- Antigravity 可直接通过 GitHub 仓库安装：
  - `agy plugin install https://github.com/obsidianmd/obsidian-skills`
- Hermes 可从 Marketplace 安装或执行：
  - `hermes plugins install obsidian`
- Kiro 可执行：
  - `kiro-cli powers install obsidian`
- GitHub Copilot、OpenCode 等可执行：
  - `npx skills add https://github.com/obsidianmd/obsidian-skills`
- 手动安装时，可将技能目录复制到目标智能体的技能目录，例如 `~/.copilot/skills/`。

### 发布与版本维护

- 提供 `./scripts/bump.sh` 统一更新所有插件清单中的版本号，支持：
  - `patch`
  - `minor`
  - `major`
  - 明确指定版本，如 `1.1.0`
- Gemini CLI 从最新 GitHub Release 安装，因此每个版本都需要发布带对应版本号的 GitHub Release。
- `Gemini release archive` 工作流会生成 `obsidian-gemini.tar.gz`，其中包含实际技能文件。
- Release 必须只附带一个文件；存在多个附件时，Gemini CLI 会退回使用源码压缩包，而源码包不包含 Gemini 所需的清单。
- 可通过 `./scripts/package-gemini.sh` 在本地构建 Gemini 压缩包。

### 使用限制

- Muse 运行在 Meta 云端，不支持 `obsidian-cli` 技能。
- 在 Muse 中使用 Obsidian Headless 时，需要登录并在 Meta 云端同步知识库。

## 3. 技术栈

- **智能体规范**：Agent Skills specification。
- **主要内容形式**：面向智能体的声明式技能目录、插件清单和 Markdown 文档。
- **知识库格式与工具**：
  - Obsidian Flavored Markdown（`.md`）
  - Obsidian Bases（`.base`）
  - JSON Canvas（`.canvas`）
  - Obsidian CLI
  - Obsidian Headless
  - Defuddle
  - Knap
- **脚本与自动化**：Shell 脚本和命令行工具，包括 `scripts/bump.sh`、`scripts/package-gemini.sh` 以及 `npx skills`。
- **分发方式**：GitHub 仓库、插件市场、GitHub Release 和 `obsidian-gemini.tar.gz` 压缩包。
- **运行环境**：可运行于 Claude、ChatGPT/Codex、Cursor、Copilot、Antigravity、Grok Bot、Hermes、Kiro、Muse、OpenCode 等多种 AI 客户端。
- README 未描述独立的桌面应用、后端服务或主要编程语言；项目核心是可移植的智能体技能包、相关清单与 Shell 发布工具。

</details>

---

