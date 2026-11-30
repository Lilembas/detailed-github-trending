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

## 1. 项目用途

**Superpowers** 是一套面向 AI 编程代理的完整软件开发方法论。它通过一组可组合的 **Skills（技能）** 和启动引导指令，让 Claude Code、Codex、Cursor、Gemini CLI 等编程代理在收到开发任务后自动遵循规范化流程，而不是直接生成代码。

核心工作流是：

1. **头脑风暴**：先澄清真正要解决的问题、需求和目标。
2. **输出并确认设计**：将理解分块展示给用户，小改动在对话中确认，大项目形成书面设计文档。
3. **制定实施计划**：把工作拆成约 2～5 分钟的小任务，明确文件路径、实现内容和验证步骤。
4. **隔离开发环境**：设计获批后，通过 Git Worktree 创建独立分支和工作区，并确认初始测试基线正常。
5. **执行开发**：
   - 使用子代理逐任务开发，并在每项任务后审查；
   - 或由当前代理按计划顺序实现，最后统一审查。
6. **强制测试驱动开发**：执行 RED-GREEN-REFACTOR，先看到测试失败，再写最小实现并确认测试通过。
7. **代码审查**：按严重程度报告问题，关键问题会阻止后续开发。
8. **完成分支**：验证测试，并提供合并、创建 PR、保留或丢弃分支等选项，同时清理工作区。

它强调代理可以长时间自主执行，同时不偏离已经确认的设计和计划。技能会在任务前自动检查并触发，这套流程属于**强制工作流，而不是可选建议**。

---

## 2. 关键功能

### 自动化技能编排

- 以 `using-superpowers` 作为引导技能，确保代理在会话开始时理解并加载相关技能。
- 代理在执行每项任务前都会检查适用技能。
- 支持通过扩展或钩子在会话启动、上下文压缩后重新注入引导信息；不同宿主环境的具体行为有所差异。
- 可以通过多个技能组合出完整的软件开发生命周期。

### 结构化开发流程

- **需求澄清优先**：在写代码前通过 `brainstorming` 明确需求、动机和设计。
- **书面设计确认**：复杂项目会生成可供实施者使用的设计文档。
- **细粒度计划**：`writing-plans` 将任务拆分为短小、可验证的步骤。
- **两种执行模式**：
  - `subagent-driven-development`：每个任务交给新的子代理，并进行规格符合性和代码质量两阶段审查，较为彻底。
  - `executing-plans`：在当前会话内执行全部任务，最后进行一次整体审查，成本较低。
- **并行开发**：支持并行子代理和多个 Git Worktree 开发分支。
- **分支收尾流程**：统一处理测试验证、合并、PR、保留和清理工作区。

### 严格的质量控制

- 强制采用测试驱动开发：
  1. 先写失败测试；
  2. 确认测试确实失败；
  3. 编写最小实现；
  4. 确认测试通过；
  5. 再进行重构。
- 要求删除先于测试编写的实现代码。
- 强调 YAGNI、DRY、降低复杂度和“先验证、后宣称完成”。
- 代码审查结果按严重程度分类，关键问题会阻断流程。
- 完成前通过 `verification-before-completion` 确认问题确实已经解决。

### 系统化调试与自诊断

- `systematic-debugging` 提供四阶段根因分析流程。
- 包含根因追踪、防御性编程和基于条件等待等技术。
- `diagnosing-superpowers` 可分析某个会话中技能误触发、未触发、偏离计划、重复工作或异常消耗 Token 等问题。
- 诊断结果可附带逐行证据，并导出经过清理的诊断包用于提交 Issue。
- `receiving-code-review` 用于规范处理审查意见。

### 技能库

项目提供以下类别的技能：

- **测试**
  - `test-driven-development`
- **调试与验证**
  - `systematic-debugging`
  - `verification-before-completion`
  - `diagnosing-superpowers`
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
- **元技能**
  - `writing-skills`
  - `using-superpowers`

### 多编程代理兼容性

支持为以下宿主分别安装：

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

安装方式因宿主而异，包括官方插件市场、第三方市场、Git 仓库、包管理器或宿主专用安装指令。如果同时使用多个宿主，需要分别安装。

部分宿主还提供：

- 原生 `SessionStart` 钩子；
- 会话压缩后的重新引导；
- 原生 Skills 支持；
- 可选的子代理和任务列表配套包；
- 插件审批、版本跟踪与更新命令。

例如 Pi 原生支持 Skills，不需要额外的兼容 `Skill` 工具；Hermes 不具备上下文压缩后的钩子，因此超长会话压缩后可能需要新建会话。

### 扩展、诊断与隐私控制

- `writing-skills` 提供创建和测试新技能的方法。
- 技能行为测试使用独立的 `superpowers-evals` Drill Eval 测试框架。
- 插件基础设施测试位于 `tests/`，通过相应的 `run-*.sh` 脚本或 `npm test` 执行。
- 视觉辅助功能默认从 Prime Radiant 网站加载带版本号的 Logo，用于粗略统计使用量。
- 遥测不包含项目内容、提示词、点击行为或具体开发内容，并且可以通过 `SUPERPOWERS_DISABLE_TELEMETRY` 禁用。
- 同时兼容 Claude Code 的 `DISABLE_TELEMETRY` 和 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` 退出选项。

---

## 3. 技术栈

Superpowers **不是传统的前端、后端或 SaaS 应用**，README 中没有给出独立运行时框架、数据库、容器或编程语言。其技术形态主要是面向 AI 编程代理的 **技能与插件系统**。

| 层面 | 技术与实现 |
|---|---|
| 核心形态 | 可组合的 Agent Skills、插件和工作流指令 |
| 技能定义 | 以 Markdown 指令文档为核心，例如 `skills/writing-skills/SKILL.md` |
| 引导机制 | `using-superpowers` 启动说明，以及各宿主提供的 `SessionStart`、插件钩子或会话后重注入机制 |
| 宿主适配 | 各平台的插件市场、插件 API、CLI 包管理器及宿主专用安装文档 |
| 开发隔离 | Git 分支与 Git Worktree |
| 自动化脚本 | Shell 脚本，如 `scripts/bump-version.sh`、测试目录中的 `run-*.sh` |
| 版本管理 | `.version-bump.json` 等 JSON 配置，并提供版本同步脚本 |
| 行为测试 | `superpowers-evals` 的 Drill Eval Harness，测试仓库克隆到 `evals/` |
| 插件测试 | `tests/` 目录中的插件基础设施测试，使用相关 Shell 脚本及 `npm test` |
| Node.js 工具链 | README 明确提到通过 `npm test` 执行测试，但未说明核心项目采用哪种 Node.js 框架 |
| 配置与安装文档 | Markdown、JSON、环境变量，以及各宿主的 CLI/插件配置 |
| 外部资源 | 视觉辅助 Logo 从 Prime Radiant 网站加载；可通过环境变量关闭 |
| 开源许可 | MIT License |

因此，从工程角度看，它更接近一个**跨 AI 编程代理的 Markdown 驱动插件与标准化开发流程框架**：核心逻辑由指令型 Skills 构成，外围使用插件适配层、Shell 工具、Git Worktree、JSON 配置以及 Eval 测试基础设施。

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

## 1. 项目做什么

这是 Anthropic 官方的 **Claude Skills（技能）示例与规范仓库**，用于展示如何通过动态加载的“技能包”，让 Claude 更稳定、可重复地完成特定任务。

每个技能都是一个独立目录，核心文件为 `SKILL.md`，其中包含：

- 技能的 YAML 元数据；
- Claude 激活技能后需要遵循的指令；
- 示例、准则及必要的脚本或资源；
- 对技能用途和触发场景的说明。

仓库涵盖多种场景，包括：

- 创意与设计：艺术、音乐、视觉设计；
- 开发与技术：Web 应用测试、MCP 服务器生成等；
- 企业与通信：品牌管理、沟通和企业工作流；
- 文档处理：DOCX、PDF、PPTX、XLSX 的创建与编辑。

其中 `skills/docx`、`skills/pdf`、`skills/pptx` 和 `skills/xlsx` 不仅是示例，也是在 Claude 文档能力背后实际使用的技能实现，可作为复杂、生产级技能的参考。

仓库还提供：

- Agent Skills 规范；
- 可直接复用的技能模板；
- Claude Code 插件市场配置；
- Claude.ai 与 Claude API 的使用入口；
- Notion 等合作伙伴提供的技能示例。

## 2. 关键功能

- **动态加载技能**  
  Claude 可根据任务按需加载技能，将通用模型转化为针对具体软件、组织规范或业务流程的专业执行者。

- **技能模块化与自包含**  
  每个技能独立存放在一个文件夹中，通过 `SKILL.md` 统一描述元数据、指令、示例和使用规则，便于复用、共享和测试。

- **多领域示例集合**  
  仓库覆盖创意设计、技术开发、企业通信和文档自动化等多种任务类型，可作为自定义技能的灵感与实现参考。

- **支持复杂文档工作流**  
  DOCX、PDF、PPTX、XLSX 技能展示了如何为生产级 AI 文档功能封装指令和资源。

- **提供 Agent Skills 标准与模板**  
  `spec` 目录保存 Agent Skills 规范，`template` 目录提供创建新技能的基础结构，降低开发门槛。

- **多种使用渠道**
  - **Claude Code**：可将仓库注册为插件市场，并安装 `document-skills` 或 `example-skills` 插件；
  - **Claude.ai**：仓库中的示例技能已面向付费方案提供，也支持上传自定义技能；
  - **Claude API**：可通过 Skills API 使用预构建技能或上传自定义技能。

- **简单的自定义技能格式**  
  基础技能只需要一个带 YAML frontmatter 的 `SKILL.md` 文件。必需元数据包括：
  - `name`：唯一名称，建议使用小写字母和连字符；
  - `description`：完整说明技能功能及适用场景。  
  Markdown 正文则用于定义指令、示例和指导准则。

- **插件化分发**  
  可通过以下方式将仓库接入 Claude Code：
  ```text
  /plugin marketplace add anthropics/skills
  ```
  随后安装对应插件，或直接执行：
  ```text
  /plugin install document-skills@anthropic-agent-skills
  /plugin install example-skills@anthropic-agent-skills
  ```

- **开放许可与免责声明**  
  仓库中的许多技能采用 Apache 2.0 许可证。官方明确说明这些技能主要用于演示和教育，实际 Claude 的行为可能与示例存在差异，关键任务应先在自身环境中充分测试。

## 3. 技术栈

- **核心技能格式**：Markdown
  - 使用 `SKILL.md` 保存技能说明；
  - 支持在 Markdown 中组织指令、示例、工作流和规范。

- **元数据格式**：YAML Frontmatter
  - 定义 `name`、`description` 等技能元数据；
  - 结构简单，易于解析和版本管理。

- **技能组织方式**：基于目录和文件的模块化封装
  - 每个技能独立目录；
  - 可附带脚本、参考资料及其他资源；
  - README 未指定这些脚本的统一编程语言或运行时。

- **规范与生态**
  - Agent Skills 开放规范；
  - Claude Code 插件市场及插件机制；
  - Claude.ai 技能系统；
  - Anthropic Claude Skills API。

- **协作与分发平台**：GitHub 仓库及 Claude Code Marketplace。

- **许可**：仓库中多数技能采用 Apache 2.0。

该仓库并不是一个传统的前端、后端或移动应用，因此 README 没有给出统一的编程语言、构建系统、框架或依赖清单；其技术重点是 **Markdown + YAML 的轻量技能描述格式、目录式资源打包，以及与 Claude 平台和 API 的集成**。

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

<details>
<summary><b>📄 README 摘要</b></summary>

## 1. 项目用途

**Sherlock** 是一个跨社交网络查找用户名的命令行工具。用户只需提供用户名，Sherlock 就会在 **400 多个社交平台**中检查是否存在同名账号，并汇总发现的账号链接。

主要使用方式：

```bash
sherlock user123
```

也可以一次检查多个用户名：

```bash
sherlock user1 user2 user3
```

每个用户的结果默认保存在以用户名命名的文本文件中，例如 `user123.txt`。README 展示的当前版本为 **0.16.0**。

## 2. 核心功能

- **批量用户名搜索**
  - 支持一次搜索一个或多个用户名。
  - 可使用 `{?}` 测试相似用户名变体，将其中的字符依次替换为 `_`、`-`、`.`。

- **多站点查询**
  - 默认覆盖 400 多个社交网络。
  - 可通过 `--site` 限定查询站点，并可重复使用该参数指定多个站点。
  - 可选择是否检查默认列表中的 NSFW 站点。

- **灵活的结果输出**
  - 默认生成以用户名命名的 `.txt` 文件。
  - 支持输出 CSV 和 Microsoft Excel `.xlsx` 文件。
  - 单个用户名可通过 `--output` 指定输出文件。
  - 多个用户名可通过 `--folderoutput` 指定输出目录。
  - `--print-found` 输出已找到账号的站点。
  - `--print-all` 同时输出未找到账号的站点。
  - 可禁用终端颜色，方便日志记录或脚本处理。

- **查询行为控制**
  - `--timeout` 设置 HTTP 请求超时时间，默认 60 秒。
  - `--proxy` 支持通过代理发送请求，例如 SOCKS5 代理。
  - `--local` 强制使用本地 `data.json` 站点数据。
  - `--json` 可从本地或在线 JSON 文件加载站点数据，也支持指定上游 PR 编号。
  - `--ignore-exclusions` 可忽略上游数据中的排除规则，但可能增加误报。

- **调试与自动化**
  - `--verbose` / `--debug` 显示详细调试信息和运行指标。
  - `--dump-response` 将 HTTP 响应输出到标准输出，便于定位问题。
  - `--browse` 可在默认浏览器中打开全部搜索结果。
  - `--version` 显示版本及依赖信息。

- **多种安装与运行方式**
  - 官方推荐通过 `pipx`、`pip` 或 `uv` 安装。
  - 支持 Docker：
    ```bash
    docker run -it --rm sherlock/sherlock
    ```
  - 支持通过 `dnf` 安装。
  - Debian、Ubuntu、Homebrew、Kali 和 BlackArch 另有社区维护的软件包，但不属于官方直接维护范围。
  - README 特别警告：面向 ParrotOS 和 Ubuntu 24.04 的第三方软件包可能无法正常工作，建议改用 `uv`、`pipx`、`pip` 或 Docker。

## 3. 技术栈与分发方式

- **主要语言/运行时：Python**
  - 项目以 Python 包 `sherlock-project` 的形式发布到 PyPI。
  - 可通过 `pipx`、`pip` 或 `uv` 安装，并提供 `sherlock` 命令行入口。
- **命令行界面**
  - 采用标准终端 CLI 形式，提供帮助、调试、过滤、输出和浏览等参数。
- **网络与数据处理**
  - 通过 HTTP 请求检查各社交平台上的用户名。
  - 支持代理、超时控制和原始响应导出。
  - 站点信息使用 JSON 数据维护，可加载本地或在线数据源。
- **数据导出**
  - 支持纯文本、CSV 和 XLSX；XLSX 面向现代 Microsoft Excel。
- **容器化**
  - 提供官方 Docker 镜像 `sherlock/sherlock`。
- **系统软件包**
  - 支持 `dnf`，并存在 Homebrew、Debian、Ubuntu、Kali、BlackArch 等社区打包方式。
- **许可证**
  - MIT License。
  - 项目由 Sherlock Project 维护，原始创建者为 Siddharth Dushantha。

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

## 1. 项目做什么

**Claude-Mem** 是一个面向 AI 编程代理的持久化记忆层，用于解决代理在不同会话之间“失忆”、重复读取代码、重复提问以及重复犯已修复错误的问题。

其工作方式是在主编程代理旁运行一个独立的观察代理（observer）：

1. 通过各编程代理的生命周期 Hooks，捕获代理读取、编辑和执行工具调用等行为。
2. 本地 Worker 将这些行为交给观察模型，由观察模型提炼成简短 observation，并在会话结束时生成总结。
3. 下一次进入同一项目时，自动注入与当前项目相关的紧凑记忆索引；只有当代理确实需要时，才继续加载完整记录。

项目采用“渐进式披露”策略：新会话不会一次塞入全部历史，而是先提供低成本索引，再按需检索时间线和完整详情，从而控制上下文与 Token 消耗。

Claude-Mem 当前文档所示版本为 **17.1.1**，采用 **Apache 2.0** 许可证。它既可以作为 Claude Code 插件，也可以作为 CLI、后台 Worker、SDK、MCP 搜索服务和 Web 查看器使用。

---

## 2. 关键功能

### 自动记忆与跨会话延续

- 自动观察代理的工具活动并生成结构化记录。
- 每个会话结束时生成摘要。
- 从同一项目的第二次会话开始自动注入相关记忆。
- 可通过 `/learn-codebase` 预先学习整个代码库；README 指出典型项目约需 5 分钟。
- 每条 observation 都有唯一 ID，可通过 Worker API 引用，也可在 Web 查看器中打开。

### 渐进式上下文注入

- 新会话先获得紧凑的历史索引，而不是全部完整记录。
- 上下文按层展开，仅在需要时获取详细信息。
- 可精细配置新会话需要注入哪些内容。
- 索引记录可显示各层的 Token 成本。

### MCP 记忆搜索

提供三个 MCP 工具，组成低 Token 消耗的三步搜索流程：

1. **`search`**：使用全文查询搜索记忆索引，可按 observation 类型、日期和项目过滤。
2. **`timeline`**：查看某个 observation 或查询结果前后的时间线上下文。
3. **`get_observations`**：按 ID 批量获取完整 observation。

典型示例为：

```typescript
search(query="authentication bug", type="bugfix", limit=10)
timeline(...)
get_observations(ids=[123, 456])
```

索引行通常约为 **50–100 Token**，完整记录约为 **500–1,000 Token**。因此先过滤再读取详情可以降低总体上下文消耗，但 README 明确说明该比例并非经过测量的召回率或端到端节省率。

除记忆搜索外，Worker 还提供：

- `smart_search`
- `smart_outline`
- `smart_unfold`
- `save_memory`
- 工作进度跟踪

### 多代理与 IDE 支持

安装器可以自动发现本机代理，并支持使用 `--ide` 单独安装。README 提到其支持 Claude Code、Codex、Cursor、OpenCode 等多种代理。

其中：

- Claude Code、OpenCode、T3 Code、Antigravity CLI、OMP、Pi、DeepSeek Harness、Grok Bot 等可接入捕获与召回能力。
- Copilot CLI、Goose、Roo Code、Warp 和 Zed 可以搜索已有记忆，但它们的会话本身不会被记录。
- OpenClaw Gateway 可通过独立安装脚本接入。
- T3 Code 集成支持 Codex 和 Claude Code provider，并可自动发现已启用的 provider。
- Grok Bot 没有宿主 Hooks，因此通过监控聊天日志文件工作；还可选将特定 observation 以 awareness 行写入其月度记忆日志。

### 安装与配置方式

推荐通过以下方式安装：

```bash
npx claude-mem install
```

也可以在 Claude Code 中通过插件市场安装：

```text
/plugin marketplace add thedotmack/claude-mem
/plugin install claude-mem
```

安装器会：

- 自动检测代理。
- 配置生命周期 Hooks。
- 准备本地运行环境。
- 启动浏览器进行代理、集成、技能、模型及使用分析设置。
- 必要时询问用户登录 Claude-Mem。
- 支持交互式、无人值守和 CI/非交互环境。

需要注意：直接执行 `npm install -g claude-mem` 只会安装 SDK/库，不会注册插件 Hooks，也不会配置 Worker 服务；完整安装应使用 `npx claude-mem install` 或 Claude Code 插件命令。

### 模型与记忆 Provider

可选的观察模型来源包括：

- Claude-Mem Observer
- 用户自己的 OpenRouter Key
- 用户自己的 Gemini Key
- Anthropic Plan

也可以通过 `--provider`、设置 `CLAUDE_MEM_ONLINE_OPTIN=false`，或在非交互环境中运行，从而跳过账户交互。

### Web 可视化与团队协作

- **My Work**：展示实时请求、执行进度、人工接管情况和保存的审查队列。
- **Viewer**：在 `/viewer` 下管理记忆、会话和设置。
- **TeamBrain**：可选的团队共享空间，支持团队工作列表、成员归属和关联发现；用户自行决定共享内容，个人请求和审查笔记保持隔离。
- 支持从 Claude Desktop 对话中搜索记忆。

### 隐私、安全与数据控制

- 记忆默认保存在本机 `~/.claude-mem`。
- SQLite 数据库位于 `~/.claude-mem/claude-mem.db`。
- Cloud Sync 为可选功能，用于将记忆备份到 `cmem.ai`；Worker 在写入时同步，不需要额外常驻同步守护进程。
- 使用 `<private>...</private>` 包裹的内容不会被存储。
- 工具截图默认转换为副本并保存在 `~/.claude-mem/media-v1/`。
- 只有启用 Cloud Sync 后，截图才会上传到 `cmem.ai`。
- 只有单独启用图像推理后，截图才会发送给观察模型。
- 匿名使用分析默认开启，可通过以下命令关闭：

```bash
npx claude-mem telemetry disable
```

- OpenClaw 集成还支持将实时观察信息推送到 Telegram、Discord、Slack 等渠道。

### 自动化运行

安装完成后无需人工持续维护：

- Hooks 自动把活动发送给 Worker。
- Worker 自动调用观察模型。
- 新会话自动召回相关记忆。
- 项目同时提供安装、修复、诊断、启动、搜索等 CLI 管理命令。

---

## 3. 技术栈

| 类别 | 技术与实现 |
|---|---|
| 主要语言 | **TypeScript**，核心源码位于 `src/`，并包含多个 `.ts` 模块 |
| Node.js 运行时 | 要求 Node.js `^20.19.0` 或 `>=22.12.0` |
| 包管理与分发 | **npm / npx**；提供 CLI、SDK、Claude Code 插件以及 OpenClaw Shell 安装脚本 |
| Worker 运行时 | **Bun** 管理的本地 HTTP Worker Service |
| 代理集成 | 各代理的生命周期 Hooks，并为 Claude Code、OpenCode 等提供独立适配器；Hook 命令不依赖外部 Shell 脚本 |
| 记忆观察层 | 独立的 Observer 模块和 Provider 抽象；支持 Claude-Mem Observer、Anthropic、OpenRouter、Gemini 等模型来源 |
| 存储 | **SQLite**，保存 sessions、observations、summaries 等数据 |
| 全文检索 | **SQLite FTS5** |
| 向量与语义检索 | **Chroma** 向量数据库，与 SQLite 关键词搜索组合成混合搜索 |
| 搜索协议 | **MCP（Model Context Protocol）**，通过 MCP Server 和 `mem-search` Skill 提供搜索、导航、保存记忆及工作跟踪工具 |
| Web 界面 | 内置 Viewer 与 My Work；分别通过 `/viewer` 和 `/` 提供访问。README 未明确披露具体前端框架 |
| 云端服务 | `cmem.ai` 提供可选 Cloud Sync、账户登录及 TeamBrain 协作能力 |
| 数据模型 | 以 session、observation、summary 为核心；observation 可按 ID 引用和批量获取 |
| 插件构建 | 源码位于 `src/`，构建后生成 `plugin/`；官方建议修改 `src/`，不要直接编辑生成脚本 |
| 平台集成 | Claude Code 插件市场、T3 Code、OpenCode、Antigravity CLI、OMP、Pi、DeepSeek Harness、Grok Bot、OpenClaw，以及 Telegram、Discord、Slack 等通知渠道 |

整体架构可概括为：**TypeScript CLI 与多代理 Hooks → Bun 本地 HTTP Worker → 多 Provider 观察模型 → SQLite FTS5 + Chroma 混合检索 → MCP 渐进式召回 → 本地 Web Viewer / 可选云同步与团队协作。**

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

## 1. 这个项目是做什么的？

**AFFiNE（README 中亦称 AFFiNE.Pro）** 是一个开源、注重隐私、采用本地优先（Local-first）架构的一体化工作空间，定位为 **Notion 与 Miro 的替代方案**。

它将多种知识与创作工具融合在同一个平台中，包括：

- 富文本文档与 wiki
- 无限画布和电子白板
- 表格及多视图数据库
- 演示文稿和幻灯片
- 任务、项目与知识管理
- 网页、数字资产及原型内容
- AI 辅助写作、整理、规划和创作

其核心理念是“**everything is a block**”：不同类型的内容都可以作为模块放入同一套块编辑器中，并能够在文档视图和无边界画布之间自由组合。

项目提供网页端、跨平台客户端、实时协作与同步，也支持通过 Docker 自行部署。当前可用的 **AFFiNE Community Edition（CE）** 可在 MIT 许可证下免费自托管；面向企业的 **Enterprise Edition（EE）** 尚未正式发布，计划提供品牌定制、SSO、高级管理和审计等能力。

---

## 2. 关键功能

### 统一的文档与无限画布

- 文档和白板完全融合，可在同一个工作空间中切换和组合内容。
- 画布支持多种块元素，包括：
  - 富文本
  - 便签
  - 嵌入式网页
  - 多视图数据库
  - 双向链接页面
  - 图形和形状
  - 幻灯片
- 适合头脑风暴、知识整理、演示制作、视觉化规划等场景。

### 多模态 AI 助手

AFFiNE AI 可以参与多种创作和工作任务，例如：

- 撰写专业工作报告。
- 将提纲转换为演示文稿。
- 将文章总结为结构化思维导图。
- 整理工作计划、任务列表和 backlog。
- 根据自然语言提示绘制或编码应用、网页原型。
- 通过 Canvas AI 在画布中生成思维导图。

README 未披露其底层大语言模型、推理框架或具体 AI 服务提供商。

### 本地优先与数据所有权

- 用户数据首先保存在自己的设备上，不依赖云端才能拥有或管理数据。
- 即使服务以云端形式提供，数据所有权仍以本地优先架构为基础。
- 强调隐私，并允许用户自行托管和管理数据。

### 实时同步与协作

- 支持网页端及跨平台客户端之间的实时同步。
- 支持多人实时协作编辑。
- 底层通过 CRDT 等技术处理并发编辑、状态合并和数据同步，适合分布式及离线优先场景。

### 自托管与二次开发

- 可使用 Docker 部署自己的 AFFiNE。
- 支持自行管理、Fork 源码并构建定制版本。
- 提供 Render、Sealos 等一键部署入口。
- 官方还提供：
  - `@affine/component` 组件资源包。
  - `@toeverything/theme` 主题包。
- 插件社区和第三方块支持在 README 中标记为“即将推出”，并非当前已经完整交付的能力。

### 模板与内容生态

官方提供可直接使用的预制模板，包括：

- 愿景板
- One Pager
- 数学及幼教课程计划
- 数字规划器
- ADHD Planner
- 阅读记录
- Cornell 笔记
- SWOT 分析
- SOP、旅行行程等

项目同时鼓励用户提交模板、文档、工具和其他 AFFiNE 生态项目。

### 开源社区协作

- 接受代码、测试、文档、翻译、模板和生态项目等不同形式的贡献。
- 提供 Bug 报告、功能建议和 GitHub Discussions 渠道。
- 贡献前需要签署 Contributor License Agreement（CLA）。

---

## 3. 技术栈

| 技术层 | 主要技术 | 作用 |
|---|---|---|
| 核心编辑器 | **BlockSuite** | AFFiNE 背后的开源协作编辑器，负责块编辑器、文档和画布能力 |
| 前端语言 | **TypeScript** | 主要业务与前端代码语言 |
| UI 框架 | **React** | 构建网页端及客户端用户界面 |
| 状态管理 | **Jotai** | React 状态管理 |
| 前端构建工具 | **Vite** | 本地开发、构建和前端工程化 |
| 桌面应用 | **Electron** | 使用 JavaScript、HTML 和 CSS 构建跨平台桌面客户端 |
| CRDT 同步 | **YJS** | 支持 Web 端状态管理和数据同步的 CRDT 基础库 |
| 高性能 CRDT 实现 | **y-octo** | 原生、高性能、线程安全的 YJS CRDT 实现，是本地优先客户端/服务器协作的重要核心 |
| 数据引擎 | **OctoBase** | 使用 Rust 编写的轻量级、可扩展、本地优先且支持协作的数据库 |
| 原生扩展桥接 | **napi-rs** | 通过 Node-API 构建 Rust 原生 Node.js 扩展 |
| 客户端/服务端通信 | **async-call-rpc** | 轻量级 JSON-RPC 客户端和服务端 |
| 自托管与部署 | **Docker** | 部署自托管版本，另有 Render、Sealos 等部署选项 |
| 工程结构 | **Monorepo / Packages** | 以多包形式组织前端组件、主题、核心逻辑及相关基础设施 |

整体技术路线可以概括为：**React + TypeScript 负责交互界面，BlockSuite 负责统一编辑器，YJS/y-octo 负责 CRDT 协作同步，Rust 编写的 OctoBase 负责本地优先数据层，Electron 覆盖桌面端，并使用 Docker 提供自托管部署。**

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

## 1. 这个项目做什么？

`/last30days` 是一个面向 AI Agent 的“最近 30 天”跨平台研究与情报检索技能。它不是传统由编辑筛选内容的搜索引擎，而是直接检索 Reddit、X、YouTube、Hacker News、GitHub、Polymarket 等平台，以用户的点赞、投票、评论、播放量、交易赔率等真实参与度作为信号，再由 AI Agent 进行交叉验证和综合判断，最终生成一份可引用的研究简报。

典型工作流程是：

1. 用户执行 `/last30days <人物、公司、主题或问题>`。
2. 系统识别研究对象及其上下文，例如自动将“Apple”解析为公司官网、股票代码和相关实体。
3. 并行检索多个平台最近 30 天的数据。
4. 按社区参与度、市场资金、开发者行为等指标对结果排序。
5. 由 AI Agent 评审候选信息，剔除旧闻、噪声和低价值内容。
6. 输出带有来源、数字、原话、赔率、股价变化及趋势判断的综合报告。

项目主要支持以下研究场景：

- **人物调查**：了解某人在最近一个月的工作、观点、项目和社区争议。
- **公司动态与发布前信号**：从招聘职位、专利申请和市场数据推断公司尚未公开的产品方向。
- **热点发现**：寻找正在快速增长、但尚未成为大众话题的主题。
- **产品或项目比较**：并排比较多个工具的架构、社区规模、活跃度及适用场景。
- **实时事件与旅行信息**：汇总新闻、社交讨论、预测市场和实际运营信息。
- **提示词与实践总结**：从社区讨论中提炼当前有效的技术工作流。

其核心理念是“搜索人，而不是搜索编辑”：社区里一万次真实互动通常比一篇无人关注的新闻稿更有信号价值，排序更强调社会相关性，而不是传统 SEO 相关性。

---

## 2. 关键功能

### 多平台并行检索

项目覆盖的来源非常广，并针对不同平台提取不同类型的高价值信号：

- **社区与开发者平台**
  - Reddit：高赞帖子、热门评论和真实 upvote 数；授权后可用登录账号搜索。
  - Hacker News：技术社区的 points、评论数和开发者共识。
  - DEV Community：开发者文章及热门评论。
  - Juejin：按点赞、评论、收藏、浏览量排序的中文技术文章。
  - V2EX：中文开发者论坛的热门主题与回复。

- **社交与视频平台**
  - X/Twitter：突发消息、专家线程和实时争论。
  - YouTube：搜索完整字幕，提炼可引用的关键句子。
  - TikTok：播放量、互动量及短视频观点。
  - Instagram Reels：口播转录、视觉文化与创作者信号。
  - LinkedIn：个人或公司的专业动态，长文章具有较高权重。
  - Threads、Pinterest、Bluesky、Truth Social、StockTwits：小众社交、交易者情绪及去中心化内容。
  - Xiaohongshu：中国生活方式、产品和创作者信号，需要本地登录浏览器插件或 MCP 服务。
  - Telegram：按指定频道检索公开帖子，不提供关键词发现。

- **金融与市场信号**
  - Polymarket：由真实资金支持的概率、成交量及赔率变化。
  - Yahoo Finance：30 天股价走势、相对 S&P 500 的表现和最大单日波动。
  - Meta Ads：品牌正在投放的广告创意、文案、优惠码和口播内容。
  - Trustpilot：企业 TrustScore、评论数量及客户反馈摘要。
  - Amazon：商品评分、价格和客户评论。

- **技术与研究来源**
  - GitHub：PR 提交速度、合并率、Stars、Release、Issues 和 Discussions。
  - arXiv：时间窗口内的新论文。
  - Techmeme：限定最近 30 天的科技新闻编辑视角。
  - Digg：覆盖 AI、科技、世界、商业、体育、科学、游戏和娱乐等主题，并按 Digg Score 排名。
  - Perplexity：受控 Agent API 合成、OpenRouter Sonar 回退、原始搜索结果及 Deep Research。
  - DripStack：金融新闻通讯和分析师文章。
  - 普通 Web：博客、评测和编辑报道，但仅作为多个信号之一。

- **企业“发布前”信号**
  - 读取公司自己的招聘页面，识别可能暗示新产品、新团队或新业务方向的职位。
  - 读取公司最近提交的美国专利申请，识别与公司既有业务不一致或尚未宣布的技术方向。
  - 支持 Workday、Apple、Amazon、Google、Microsoft、Netflix、Oracle 等公司的招聘页面。

- **本地资料**
  - 可加入本地 Markdown 和文本文件。
  - 当系统存在 `pdftotext` 时，还能解析 PDF。
  - 可通过 `--corpus` 或 `LAST30DAYS_CORPUS_DIRS` 启用。

### “真实参与度”排序，而非编辑排序

系统综合不同平台的可信参与指标：

- Reddit upvotes、评论热度
- X likes、转发和讨论量
- YouTube 播放量与字幕内容
- TikTok、Instagram 的播放及互动量
- Hacker News points 和评论数
- Polymarket 赔率、成交量及赔率移动
- GitHub PR、Stars、Release 和 Issues
- 招聘岗位与专利申请所体现的企业方向

README 没有公开完整的排序权重算法，但整体原则是优先采用大量真实用户关注或真实资金押注的信息。

### AI Agent 综合判断

- Agent 负责判断候选内容是否相关、是否值得进入最终报告。
- 对不同平台的重复信息进行归并，并优先保留有证据支撑的版本。
- 在“热点发现”模式下，Agent 还会负责过滤垃圾候选、生成选题名称，并给出播客或 X 长文角度。
- 最终结果强调“为什么现在值得关心”，而不仅是罗列搜索结果。

### v4 的企业秘密信号

v4 重点增强了“公司正在做什么、但尚未官宣”的识别能力：

- **Patent Secret Signals**：标记与公司既有业务不一致、或描述尚未发布产品的专利。
- **Jobs Page Secret Signals**：从职位名称、职责和团队方向中发现未公开项目。
- 职位和专利只有在具有异常性或透露新方向时才会被提升为“秘密信号”，避免普通结果造成噪声。

### 更适合引用和分享的报告

- 最佳 Reddit、X、YouTube、TikTok、Instagram 引文会单独成行，并注明其支持的论点。
- 视频中的口播内容也可被提取为引文。
- 必要时可以对引文进行翻译。
- Polymarket 赔率会显示在对应故事下，并附带赔率变化。
- 上市公司报告会并列展示 30 天股价、S&P 500 参照值和最大单日波动。
- 热点发现结果会提供跨来源数字、增长动能标签，以及可直接执行的 `/last30days "<topic>"` 后续命令。

### 多种使用模式

- 人物模式：追踪工作变动、项目、发言和社区影响。
- 公司模式：分析产品方向、招聘、专利、股票和市场预期。
- 主题模式：汇总社区正在讨论的问题。
- 发现模式：自动扫描 Reddit 分类页、HN 首页/最佳榜、Digg 和已登录的 X，输出 5～10 个按增长速度排序的选题。
- 对比模式：并排比较多个产品或项目。
- 招聘专项：通过 `--hiring-signals` 只输出招聘相关信号。

### 安装、认证与可配置性

- **零配置起步**：Reddit、Hacker News、Polymarket、GitHub 可直接使用；公司主题还可直接读取专利和招聘页面。
- 首次运行后，安装向导可快速解锁 X、YouTube、TikTok、arXiv、Techmeme 等来源。
- 支持用户自带 API Key、OAuth Token、浏览器登录会话和环境变量。
- 部分来源需要显式 `--search`、环境变量或额外 CLI。
- 提供 `--preflight` 预检模式，可在真正执行研究前查看配置来源、浏览器 Cookie 计划、计划写入内容和可选命令。
- 支持全局安装和项目级安装。
- 可安装于 Claude Code、Grok、Claude Desktop、claude.ai、OpenClaw，以及 Codex、Cursor、GitHub Copilot、Gemini CLI、Windsurf、Cline、Continue、Roo、OpenCode、Goose 等 50 多种 Agent Skills 宿主。

---

## 3. 技术栈

### 核心实现与规范

- **Agent Skills 规范**：项目以 `skills/last30days/SKILL.md` 作为运行时行为和命令规范的唯一事实来源。
- **Python 3**：核心脚本为 `scripts/last30days.py`，README 给出的本地执行方式是：
  ```bash
  python3 skills/last30days/scripts/last30days.py --preflight
  ```
- **Shell/CLI 工具编排**：大量来源通过外部命令、辅助 CLI 或系统工具调用。
- **Markdown 技能与插件清单**：除运行脚本外，还包含 Claude Code 插件、Grok 插件等宿主要求的清单和目录结构。
- **GitHub Actions**：使用 `validate.yml` 工作流持续验证项目。

### 分发与宿主集成

- **Node.js / npm / npx**：通过开放 Agent Skills CLI 分发：
  ```bash
  npx skills add mvanhorn/last30days-skill -g
  ```
- **Claude Code Marketplace**：以原生插件形式安装，并支持市场自动更新。
- **Claude Code Agent Skills 路径**：可使用 `npx skills ... -a claude-code` 安装。
- **Grok 原生插件**：通过 `.grok-plugin/` 清单和 Grok Marketplace 安装。
- **claude.ai Web**：上传打包后的 `.skill` 文件。
- **Claude Desktop**：使用对应平台的 `.mcpb` 扩展包。
- **OpenClaw**：通过 ClawHub 安装 `last30days-official`。
- **多宿主兼容**：同一技能可适配 Claude Code、Codex、Cursor、Copilot、Gemini CLI、Windsurf、Cline、Continue、Roo、OpenCode、Goose 等不同 Agent Harness。

### AI 与搜索层

- **AI Agent Judge**：由运行该技能的宿主 Agent 对多源候选进行筛选、评分和综合。
- **Perplexity Agent API**：用于受控的搜索与综合。
- **OpenRouter Sonar**：作为 Perplexity 不可用时的回退搜索模型。
- **Perplexity Search API**：提供未经综合的原始搜索结果。
- **Perplexity Deep Research**：用于显式的深度研究流程。
- README 没有声明项目绑定某一家基础模型，具体推理模型由所在 Agent 宿主或其搜索服务决定。

### 数据获取与认证层

- **官方 REST API**：用于 GitHub、Polymarket、arXiv、Techmeme、Yahoo Finance、YouTube、Reddit、X、LinkedIn、StockTwits、DEV Community 等。
- **浏览器会话与 Cookie**：用于需要登录状态的 Reddit、X、TikTok、Instagram、小红书等来源。
- **环境变量 Token / API Key**：例如 `X_BEARER_TOKEN`、`TRUTHSOCIAL_TOKEN`、`SCRAPECREATORS_API_KEY`。
- **辅助 CLI 适配器**：
  - `digg-pp-cli`
  - `arxiv-pp-cli`
  - `techmeme-pp-cli`
  - `yahoo-finance-pp-cli`
  - `trustpilot-pp-cli`
  - `brightdata` CLI
- **MCP / 浏览器插件集成**：例如 `x-mcp` 浏览器插件和 `xiaohongshu-mcp` 服务。
- **本地文本处理**：读取 Markdown、TXT；依赖 `pdftotext` 抽取 PDF 文本。
- **公开、无 Key API**：Reddit 评论、Hacker News、Polymarket、GitHub、arXiv、Techmeme、DEV Community、DripStack 等来源可免密钥使用。

### 架构形态

该项目并不是一个带独立前端、后端和数据库的传统 Web 应用，而是由以下部分组成的可安装研究技能：

- Agent Skill 规范与提示/行为定义
- Python 编排脚本
- 外部 API、CLI、浏览器会话和 MCP 适配器
- 宿主 Agent 提供的推理与综合能力
- 生成可引用、可继续追问的研究报告

README 未提及独立数据库、前端框架或长期运行的中心化服务；主要数据来自外部平台，核心价值在于跨来源检索、参与度信号聚合以及 Agent 综合判断。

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

## 1. 项目用途

**Chrome DevTools for agents**（npm 包名：`chrome-devtools-mcp`）是一套面向 AI 编码代理的浏览器工具，使 Antigravity、Claude、Cursor、Copilot、Codex、Gemini CLI 等代理能够控制并检查一个真实运行中的 Chrome 浏览器。

项目提供两种使用方式：

- **MCP Server**：通过 Model Context Protocol（MCP）向 MCP 客户端暴露 Chrome DevTools 能力，适合集成到编辑器或智能代理中。
- **`chrome-devtools` CLI**：直接从终端控制浏览器，便于人工操作或编写 Shell 自动化脚本。

核心用途包括：

- 自动执行页面导航、点击、输入等浏览器操作。
- 分析网络请求、浏览器控制台、页面截图和错误堆栈。
- 采集 Chrome 性能 Trace，分析页面性能问题。
- 辅助无障碍、Cookie/会话、LCP 和内存泄漏等专项调试。
- 支持将浏览器能力封装成产品中的“浏览器子代理”。

典型 MCP 配置通过 `npx chrome-devtools-mcp@latest` 启动。浏览器采用**按需启动**方式：仅连接 MCP Server 不会打开 Chrome，首次调用需要浏览器的工具时才会自动启动。

项目正式支持 **Google Chrome** 和 **Chrome for Testing**。其他 Chromium 内核浏览器可能可用，但没有兼容性保证。

---

## 2. 关键功能

### 浏览器自动化

- 基于 **Puppeteer** 控制 Chrome。
- 支持页面导航、表单操作及其他浏览器交互。
- 自动等待操作结果，降低因页面尚未就绪导致的自动化失败。
- 可通过 CLI 执行类似以下操作：
  - `navigate_page`
  - `take_screenshot`
  - `stop`

### 高级调试与检查

- 检查和分析网络请求。
- 捕获页面截图。
- 读取浏览器 Console 消息。
- 查看带 Source Map 映射的 JavaScript 堆栈。
- 排查 Cookie、Session、身份认证及连接问题。
- 审计并辅助修复无障碍问题。
- 查找和修复内存泄漏。
- 调试并优化 Largest Contentful Paint（LCP）。

### 性能分析

- 使用 Chrome DevTools 记录性能 Trace。
- 从 Trace 中提取可执行的性能洞察。
- 可将 Trace URL发送给 Google CrUX API，以结合真实用户数据进行页面性能评估。
- 可通过 `--no-performance-crux` 禁用 CrUX 数据查询。

### CLI 与 MCP 双接口

- MCP Server 适合集成到 AI 编码代理。
- CLI 适合终端操作、脚本自动化和不使用 MCP 的环境。
- CLI 全局安装后可使用：

```bash
npm i chrome-devtools-mcp@latest -g
```

### 内置 Skills

包内提供一组面向代理的技能说明：

| Skill | 用途 |
|---|---|
| `chrome-devtools` | 使用 MCP 工具调试和自动化页面 |
| `chrome-devtools-cli` | 使用 CLI 并编写 Shell 脚本 |
| `a11y-debugging` | 审计和修复无障碍问题 |
| `cookie-debugging` | 调试 Cookie、会话和认证 |
| `debug-optimize-lcp` | 调试并改善 LCP |
| `memory-leak-debugging` | 查找和修复内存泄漏 |
| `troubleshooting` | 排查 MCP 与 Chrome 的连接问题 |

Skills 可以通过 Claude Code、Codex、Copilot/VS Code、Gemini CLI 等插件机制安装，也可以手动复制到代理的 Skills 目录。升级 MCP Server 或 CLI 后应同步更新 Skills，避免代理继续使用已变更或不兼容的工具参数。

### 配置与高级能力

README 提到的常用服务器参数包括：

- `--headless`：无头模式。
- `--isolated`：隔离运行环境。
- `--slim`：仅暴露精简版基础浏览器工具。
- `--executablePath`：指定自定义或非标准浏览器路径。

高级用法还包括：

- 并发会话。
- 持久化用户数据目录。
- 通过 WebSocket 连接浏览器。
- 连接已经运行的 Chrome，而不是自动启动新实例。
- 在自动化会话中启用 Chrome 内置 AI API。
- 调试 Android 设备上的浏览器。

### 数据、隐私与更新行为

- MCP 客户端能够检查、调试和修改该浏览器实例中的数据，因此不应在页面中暴露不希望共享给代理的敏感信息或个人数据。
- **使用情况统计默认开启**，收集工具调用成功率、延迟和环境信息；可通过以下方式关闭：
  - `--no-usage-statistics`
  - `CHROME_DEVTOOLS_MCP_NO_USAGE_STATISTICS` 环境变量
  - `CI` 环境变量
- MCP 的使用统计与 Chrome 浏览器自身的使用统计相互独立。
- 默认会定期检查 npm 上的新版本；设置 `CHROME_DEVTOOLS_MCP_NO_UPDATE_CHECKS` 可关闭更新检查。

---

## 3. 技术栈

| 技术或组件 | 作用 |
|---|---|
| **Node.js LTS** | 运行 MCP Server 和 CLI 的基础运行时 |
| **npm / npx** | 包分发、依赖安装及通过 `npx` 启动服务 |
| **Model Context Protocol（MCP）** | AI 代理与浏览器工具之间的标准通信协议 |
| **Chrome DevTools** | 提供性能 Trace、网络、控制台、截图及调试能力 |
| **Google Chrome / Chrome for Testing** | 被控制和检查的目标浏览器 |
| **Puppeteer** | 执行可靠的 Chrome 自动化操作，并自动等待操作结果 |
| **Chrome DevTools MCP CLI** | 提供终端控制接口和 Shell 自动化能力 |
| **Google CrUX API** | 获取真实用户体验数据，与实验室性能数据进行对比 |
| **JSON 配置、命令行参数和环境变量** | 配置 MCP Server、隐私选项、更新检查及浏览器启动方式 |
| **插件与 Skills 机制** | 向不同 AI 代理提供工具使用规范和专项调试工作流 |

README 明确要求 **Node.js LTS、当前稳定版或更新的 Chrome，以及 npm**。文档没有说明项目主体使用的具体编程语言，因此不能仅根据该 README 断定其实现语言。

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

## 1. 项目是做什么的？

**MiniMind** 是一个从零实现、面向个人开发者的大语言模型训练与教学项目，目标是让用户不仅能调用或微调现有模型，还能亲手完成一个语言模型从数据、预训练、监督微调到强化学习的完整生命周期。

- 主线模型为 **MiniMind-3 Dense（64M）** 和 **MiniMind-3 MoE（198M-A64M）**，其中 MoE 每次约激活 64M 参数。
- 主线 Dense 模型约为 GPT-3 参数量的 **1/2700**，目标是在普通个人 GPU 上也能完成训练与复现。
- 核心算法均使用 **PyTorch 原生代码从零实现**，不依赖 Transformers、TRL、PEFT 等框架的高层训练封装。
- 项目同时也是一套 LLM 入门教程，覆盖模型结构、Tokenizer、数据处理、训练、推理、评测和部署。
- 强调低成本复现：
  - “2 小时”指在单张 NVIDIA RTX 3090 上完成 **SFT 阶段 1 个 epoch** 的实测时间，并非完整预训练耗时。
  - “3 块钱”指上述训练时段对应的云 GPU 租用成本。
- 项目采用 **Apache 2.0** 协议，免费且完全开源。
- 除主线 LLM 外，还衍生出：
  - **MiniMind-V**：视觉语言模型。
  - **MiniMind-O**：多模态 Omni 模型。
  - **MiniMind-dLM**：离散扩散语言模型。
  - **MiniMind-Linear**：线性注意力模型。

典型使用流程为：

1. 下载预训练和 SFT 数据。
2. 从零进行预训练。
3. 进行全参数 SFT。
4. 按需继续执行 LoRA、DPO、RLAIF、Tool Use、Agentic RL 等训练。
5. 通过 CLI、WebUI 或 OpenAI 兼容 API 进行推理和部署。

---

## 2. 关键功能

### 模型与架构

- 提供完整的 **Decoder-Only Transformer** 实现。
- MiniMind-3 主线结构对齐 **Qwen3 / Qwen3-MoE** 生态，便于转换到主流框架和推理引擎。
- 主要架构组件：
  - Pre-Norm。
  - RMSNorm。
  - SwiGLU。
  - RoPE 旋转位置编码。
  - YaRN 长上下文外推。
- MiniMind-3 默认配置：
  - 参数量：64M。
  - 8 层。
  - `d_model=768`。
  - 8 个 Query Head、4 个 KV Head。
  - 最大位置长度：32768。
  - `rope_theta=1e6`。
  - 词表大小：6400。
- MiniMind-3-MoE：
  - 总参数约 198M，激活参数约 64M。
  - 默认采用 **4 Experts、Top-1 Routing**。
  - 去除 Shared Expert。
  - 由于当前使用原生 PyTorch 实现，专家分桶和调度会带来额外开销，速度约比同规模 Dense 模型慢 50%；后续可通过 Triton、DeepSpeed-MoE、Megatron-LM 等算子库优化。

### 完整训练链路

项目覆盖大语言模型的主要训练阶段：

- **Pretrain**：从零进行下一 Token 预测训练。
- **Full SFT**：全参数监督微调。
- **LoRA**：从零实现低秩适配，并支持将 LoRA 权重与基础模型合并导出。
- **RLHF / DPO**：基于 `chosen` 与 `rejected` 回复进行偏好优化。
- **RLAIF**：提供原生 PPO、GRPO、CISPO，以及更新日志中提到的 SPO 等实现。
- **Tool Use**：将工具调用能力混入主线 SFT 数据，默认全量 SFT 模型即可具备基础 Tool Call 能力。
- **Agentic RL**：通过 `train_agent.py` 支持多轮工具使用场景下的 GRPO / CISPO。
- **自适应思考**：通过 `chat_template`、`<think>` 标记和 `open_thinking` 动态控制是否输出思考过程。
- **模型蒸馏**：提供原生白盒蒸馏流程。
- **Rollout Engine 解耦**：RLAIF 和 Agentic RL 的生成后端可灵活替换。

### Tokenizer 与数据

- 提供 `train_tokenizer.py` 作为 Tokenizer 训练示例。
- 当前主线使用统一的 `minimind_tokenizer`：
  - 词表大小为 **6400**。
  - 基于 BPE 与 ByteLevel。
  - 支持 `<tool_call>`、`<tool_response>`、`<think>` 等特殊模板标记。
- 小词表可以显著减少 Embedding 层和输出层的参数占比，更适合超小模型；代价是对中文的压缩效率低于 Qwen2、ChatGLM 等更大词表。
- 训练数据统一使用 JSONL 格式，主要包括：
  - `pretrain_t2t.jsonl`：完整预训练数据。
  - `pretrain_t2t_mini.jsonl`：轻量预训练数据。
  - `sft_t2t.jsonl`：完整 SFT 数据。
  - `sft_t2t_mini.jsonl`：轻量 SFT 数据。
  - `dpo.jsonl`：DPO 偏好数据。
  - `rlaif.jsonl`：PPO、GRPO、CISPO 等强化学习数据。
  - `agent_rl.jsonl`：多轮 Tool-Use Agentic RL 数据。
  - `agent_rl_math.jsonl`：带最终校验目标的数学与 RLVR 数据。
- 数据已覆盖收集、蒸馏、清洗、去重、长度控制和格式统一等处理流程。
- 主线 SFT 数据包含约 10 万条基于 Qwen3-4B 合成的 Tool Call 数据，以及 Qwen3 系列 Reasoning 数据。
- Mini 数据集适合低成本快速复现；完整数据集更适合复现主线模型效果。

### 训练工程能力

- 所有训练脚本均支持检查点保存与断点续训。
- 断点信息包含模型、优化器和训练进度。
- 支持跨不同 GPU 数量恢复训练，并自动调整 Step。
- 可恢复同一个 WandB/SwanLab 实验记录。
- 支持单机单卡、单机多卡 DDP，以及 DeepSpeed。
- 可通过 `torchrun --nproc_per_node N` 启动多卡训练。
- 支持 WandB 和 SwanLab 训练可视化，国内网络环境下默认推荐 SwanLab。
- 支持 CPU、MPS 和 CUDA；不同后端在速度与兼容性上存在明显差异。

### 推理、部署与生态兼容

- 可直接加载 Transformers 格式模型。
- 支持 PyTorch 原生权重方式推理。
- 兼容以下推理和训练生态：
  - `transformers`
  - `trl`
  - `peft`
  - `Llama-Factory`
  - `llama.cpp`
  - `vLLM`
  - `Ollama`
- 提供兼容 **OpenAI API 协议**的极简服务端。
- API 支持：
  - `reasoning_content`
  - `tool_calls`
  - `open_thinking`
- 可接入 FastGPT、Open-WebUI 等第三方聊天界面。
- 提供基于 **Streamlit** 的聊天 WebUI，支持：
  - 思考过程展示。
  - 工具选择。
  - 多轮 Tool Call。
- 模型和数据集可从 ModelScope、Hugging Face 获取，并提供 ModelScope 在线体验。

### 评测与实验性扩展

- 支持在 C-Eval、C-MMLU、OpenBookQA 等第三方评测集上测试。
- 支持通过 YaRN 实现 RoPE 长文本外推。
- 提供离散扩散语言模型 dLM 和线性注意力模型实验分支。
- 实验模型可基于主线自回归模型继续训练。
- 已发布模型覆盖 26M、64M、104M、108M、145M 和 198M-A64M 等规模，包括 Dense 与 MoE 版本。

---

## 3. 技术栈

| 层级 | 技术与用途 |
|---|---|
| 开发语言 | Python，参考环境为 Python 3.10.16 |
| 深度学习框架 | PyTorch；核心模型、LoRA、DPO、RLAIF、蒸馏等算法均原生实现 |
| GPU 平台 | NVIDIA CUDA，参考版本 CUDA 12.2 |
| 操作系统 | Ubuntu 20.04 |
| 模型架构 | Decoder-Only Transformer、Pre-Norm、RMSNorm、SwiGLU、RoPE、YaRN |
| MoE 架构 | 4 Experts、Top-1 Routing、Qwen3-MoE 风格配置，无 Shared Expert |
| Tokenizer | 自定义 `minimind_tokenizer`，BPE + ByteLevel，词表大小 6400 |
| 训练数据 | JSONL；预训练、SFT、DPO、RLAIF、Agentic RL 数据集 |
| 分布式训练 | `torchrun`、DDP、DeepSpeed，支持单机多卡及多机扩展 |
| 训练可视化 | WandB、SwanLab |
| 检查点机制 | PyTorch 权重与训练状态保存，支持跨 GPU 数量断点续训 |
| 模型接口 | Transformers 格式、自定义 CLI、OpenAI 兼容 API |
| Web 界面 | Streamlit |
| 第三方训练生态 | Transformers、TRL、PEFT、Llama-Factory |
| 第三方推理生态 | llama.cpp、vLLM、Ollama |
| 长上下文技术 | RoPE、YaRN |
| 模型与数据托管 | Hugging Face、ModelScope |
| 参考硬件 | Intel i9-10980XE、128GB RAM、NVIDIA RTX 3090 24GB；文档示例使用 8 张 RTX 3090 |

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

<details>
<summary><b>📄 README 摘要</b></summary>

## 1. 项目是做什么的？

**DeepTutor** 是一个面向长期学习与个性化教学的开源 AI 辅导平台，采用 Apache 2.0 许可证。它的目标不是单纯的“与模型聊天”，而是把资料导入、检索、学习、练习、评估和进度追踪整合成一个持续运转的学习系统。

主要定位包括：

- 根据用户资料、知识库、学习记录和掌握程度提供个性化辅导。
- 通过统一的智能体循环完成问答、解题、深度研究、课程生成和知识检索。
- 将书籍、文档、课程、文件夹以及外部知识源组织成结构化学习空间。
- 同时提供桌面端、Web/移动端界面、CLI、Docker 部署以及 TutorBot 即时通信集成。
- 面向学习者、教师或辅导者、监护人及团队协作等多种使用场景。

## 2. 核心功能

### 个性化智能辅导

- 提供基于智能体循环的对话式教学，支持流式输出、工具调用和多模态理解。
- 包含 Auto、Deep Research、Solve、Question 等工作模式，可在同一会话中切换不同任务。
- 通过三层记忆体系 L1/L2/L3 保存对话、知识和长期学习状态。
- 支持用户画像、账户级学习记录、监护人账户及用户之间的数据隔离。
- 对模型调用、文件解析、检索、Embedding、缓存和任务执行进行统一管理与用量统计。

### 掌握度评估与结构化学习

- Guided Learning 和 Mastery Path 会根据知识掌握情况设置严格的工具或内容访问门槛。
- 提供掌握路径、每日练习、分组测评、题库和学习仪表盘。
- 测验结果可进入题库，并导出至 Anki、日历等工具。
- 记录学习进度、学习日志、评估结果和历史对话，支持全局搜索。
- 规划式学习路径可以附带完整来源，并支持生成、审批和后续辅导。

### 知识库与 RAG 检索

- 支持将任意文件夹作为内容工作区，并按文件夹组织书籍、资料和学习状态。
- 可导入 PDF、EPUB、DOCX、XLSX、Markdown、图片等不同格式。
- 提供文档级、页面级引用，支持把原始图表或图片发送给视觉模型。
- 支持普通向量检索、LightRAG、GraphRAG、PageIndex、关联知识库等不同检索方式。
- 可连接 GitHub 仓库、Obsidian、IMA、MarginNote 4、Kiwix、WeKnora 等知识来源。
- 支持索引发布、来源追踪、自托管检索服务，以及知识库错误文档的单独修复。
- 提供网页搜索、全历史对话搜索，以及可越过当前知识库进行外部检索的工具。

### 阅读、书籍与课程

- “Immersive Reading” 可将文档放在对话旁阅读，并按页展示引用和批注。
- 支持 EPUB 忠实渲染、注释、页面导航、选中文本朗读和文档编辑。
- Books 功能可流式生成书籍、预览目录与内容结构、估算生成成本、跟踪阅读进度并导出 Markdown。
- Courses 支持 Little Tutor、Ask Questions 等互动学习入口。
- 支持旁白视频课程、块式笔记本、可视化目录和 Dito 等工具。

### 研究、可视化与多媒体

- Deep Research 可生成研究报告，并明确标记内容不完整的结果。
- Visualize、Math Animator 和科学工具可生成图表、公式动画、视觉练习及交互式内容。
- 支持多模态图像输入、原始资料视觉练习以及视频学习。
- 对话支持代码块、LaTeX 公式、Markdown 表格、主题化代码展示和可靠的流式输出。

### 智能体、插件与外部工具生态

- “My Agents/Partners”允许用户创建具有独立人格、知识库、技能和私有记忆的智能体。
- 可在对话中实时调用 Claude Code、OpenAI Codex、Gemini CLI、Kimi、opencode、MiMo、Antigravity CLI 等外部智能体。
- 支持 MCP 服务、插件、CLI Apps、Skills 和 ClawHub 社区技能安装。
- TutorBot 可接入约 15 种即时通信渠道，并在渠道中提供流式回复。
- Partner 聊天支持分支、恢复、删除、回放执行轨迹以及 Markdown 导出。

### 产品体验、安全与部署

- 提供 macOS Apple Silicon、macOS Intel 和 Windows x64 桌面安装包。
- 支持响应式 Web 界面、移动端布局和独立 CLI。
- 支持 Docker Compose、根less Podman、单端口代理及容器化部署。
- 通过工具沙箱、凭据隔离、默认拒绝的 MCP 权限、管理员控制及 OAuth 登录增强安全。
- 提供回收站、会话恢复、永久删除确认、失败任务恢复和索引检查点。
- 支持十余种界面语言，包括简体中文、繁体中文、英语、日语、西班牙语、法语、阿拉伯语、俄语等。

## 3. 技术栈

| 技术层 | README 中可确认的技术与组件 |
|---|---|
| 产品形态 | macOS DMG、Windows x64 安装程序、响应式 Web/移动界面、CLI、Docker/Compose 部署 |
| 核心运行环境 | 支持 Python 3.14+；提供可独立安装的 RAG 扩展依赖 |
| 前端与桌面端 | README 片段未明确披露具体前端框架或桌面壳技术，因此不推断 React、Next.js、Electron 或 Tauri 等实现 |
| 大模型接入 | OpenAI 兼容接口及云端原生工具调用；支持 Gemini、OpenAI Codex OAuth、Atlas Cloud、Novita AI、Eden AI、DashScope 等提供商，并支持 Lemonade 等本地模型服务 |
| Embedding | 支持通用 Embedding 配置及 NVIDIA NIM Embedding |
| 智能体架构 | 单一智能体循环、Auto/Research/Solve/Question 模式、外部编码智能体、MCP 服务、后台任务模型、插件与技能框架 |
| RAG 与检索 | LlamaIndex、LightRAG/LightRAG Server、GraphRAG、PageIndex/PageIndex OSS、FAISS、关联知识库及可组合检索角色 |
| 文档解析 | Apache Tika、MinerU、LiteParse、PyMuPDF4LLM；支持多模态图片提取和多种办公文档格式 |
| 搜索 | 原生搜索、Serply，以及 Doubao、Bocha、Zhipu、Firecrawl、Qianfan、Aliyun IQS 等网页搜索提供商 |
| 数据与会话 | PocketBase 用户会话、按用户隔离的存储、资源归属、回收站、后台任务和学习状态持久化 |
| 接口协议 | HTTP/SSE API、SSE 流式响应、MCP、OAuth，以及插件提供的扩展接口 |
| 内容格式 | Markdown、PDF、EPUB、DOCX、XLSX、图片、书籍/课程结构及问答引用 |
| 语音与多媒体 | Gemini 原生语音、选中文本语音、旁白视频、视觉模型与多媒体附件 |
| 部署与安全 | Docker Compose、rootless Podman、代理层、工具沙箱、凭据隔离、最小权限 MCP、管理员权限控制 |
| 扩展生态 | Skills、ClawHub、第三方插件、CLI Apps、101 个可由导师执行的命令行应用，以及多种 IM 渠道适配 |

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

## 1. 项目用途

**Impeccable** 是一套面向 AI 编程代理的设计技能与质量检查工具，用于指导代理生成、评审和优化 UI，减少千篇一律的“AI 风格”设计。

它并不是前端组件库或新的设计框架，而是一个可安装到 Claude Code、Cursor、Codex CLI、GitHub Copilot、Gemini CLI 等多种编程代理中的“设计语言与工作流层”，主要解决以下问题：

- 用更明确的命令表达设计意图，例如增强视觉表现、降低设计噪声、优化排版和布局。
- 对现有页面或组件进行 UX、无障碍、性能、主题及响应式审查。
- 通过确定性规则自动检测常见设计问题，例如：
  - Inter 字体过度使用
  - 紫蓝渐变泛滥
  - 卡片套卡片
  - 彩色背景上的灰色文字
  - 每个标题上方都放置圆角图标块
  - 内边距不足、标题层级缺失等
- 在浏览器中实时选择元素、切换设计变体，并将选中的结果写回源代码。
- 在终端、CI 或浏览器扩展中独立运行设计检测器，不依赖大模型或 API Key。
- 通过 `PRODUCT.md`、`DESIGN.md` 持久化产品和视觉设计上下文，使后续修改保持一致。

典型使用流程是：

1. 在项目中运行 `npx impeccable install`。
2. 在代理中运行 `/impeccable init`，生成 `PRODUCT.md`。
3. 可选运行 `/impeccable document`，生成 `DESIGN.md`。
4. 使用具体命令和明确目标进行设计操作，例如：
   - `/impeccable critique the pricing cards`
   - `/impeccable polish settings`
   - `/impeccable quieter the landing page`
   - `/impeccable harden checkout`
   - `/impeccable redo this hero section`

项目采用 Apache 2.0 许可证，最初基于 Anthropic 的 `frontend-design` 技能发展而来。

---

## 2. 核心功能

### 2.1 24 条设计与审查命令

命令覆盖从设计规划、实现、评审到上线前收尾的完整流程：

- **指导设计**
  - `bolder`：增强过于保守的设计表现。
  - `quieter`：降低过度张扬的视觉噪声。
  - `distill`：移除页面中不必要的元素。
  - `colorize`：为灰暗界面加入色彩。
  - `typeset`：处理字体、层级和字号。
  - `layout`：调整间距、结构和视觉节奏。
  - `animate`：增加过渡及交互反馈。
  - `delight`：注入个性和细节。
  - `overdrive`：使用着色器、弹簧动画、滚动驱动效果等强化视觉表现。

- **评审与检查**
  - `critique`：按照可用性启发式原则进行评分，并按优先级排列问题。
  - `audit`：检查无障碍、性能、主题、响应式行为等技术质量问题，问题分为 P0 至 P3。

- **发布前完善**
  - `polish`：进行上线前最终视觉打磨。
  - `harden`：处理错误状态、国际化、溢出和边界情况。
  - `clarify`：重写含义不清的文案。
  - `adapt`：适配不同屏幕尺寸和设备。
  - `optimize`：优化加载和渲染性能。
  - `onboard`：设计首次使用流程和空状态。

- **实时迭代**
  - `live`：在浏览器中选择元素并循环切换不同设计变体。
  - `generate`：为指定元素批量生成变体，无需手动选取。

- **规划与配置**
  - `shape`：在编码前规划 UX。
  - `init`：创建 `PRODUCT.md`。
  - `document`：创建 `DESIGN.md`。
  - `extract`：将重复出现的模式提取到设计系统。

另有已弃用的 `craft`，作为普通构建请求的别名。

常用命令可以固定为快捷方式，例如 `/impeccable pin audit` 会创建 `/audit`。

### 2.2 产品与设计上下文

`init` 会读取现有代码，只询问无法从项目中推断的信息，并生成：

- `PRODUCT.md`：记录产品目标、用户、用途和约束。
- `DESIGN.md`：记录已有视觉系统、品牌规范和设计语言。

后续命令会读取这些文件，从而减少每次重新解释产品背景的需要，也让改动更符合原有品牌风格。

### 2.3 确定性设计检测器

检测器包含 **62 条确定性规则**，不调用 LLM，也不需要 API Key，主要用于发现视觉俗套和常见质量问题。

支持三种运行方式：

1. **编程代理内自动检测**
   - 设计 Hook 会扫描代理编辑的每个 UI 文件。
   - 在代理宣布工作完成前返回检查结果。
   - 支持 Claude Code、Cursor、Codex、GitHub Copilot、Grok Build 和 Hermes Agent。
   - 这是最推荐的方式，因为不必依赖用户手动记得运行检测。

2. **终端或 CI**
   - 扫描本地目录：
     ```bash
     npx impeccable detect src/
     ```
   - 扫描已渲染网页：
     ```bash
     npx impeccable detect https://example.com
     ```
   - 输出机器可读 JSON：
     ```bash
     npx impeccable detect --json .
     ```
   - 输出 GitHub Actions 注解：
     ```bash
     npx impeccable detect --github src/
     ```
   - 输出 SARIF 2.1.0：
     ```bash
     npx impeccable detect --sarif src/
     ```

   CI 可结合 GitHub Code Scanning，将问题展示在 Pull Request 中，并只阻断该 PR 新增的问题。

3. **Chrome 扩展**
   - 在任意实时网页上叠加相同检测结果。
   - 可用于自己的项目，也可用于检查其他公开页面。

检测器还支持：

- 按规则 ID 查看全部规则。
- 报告无效或过期的忽略声明。
- 全局允许特定值，例如允许品牌字体。
- 在单个文件中禁用某条规则。
- 检查本地 HTML 背景图片与文字的对比度。
- 跳过仅作为容器背景装饰的图片。
- 不主动抓取远程图片。

### 2.4 浏览器实时模式

`/impeccable live` 会：

- 打开正在运行的开发服务器。
- 在页面上显示覆盖层。
- 允许用户选择 DOM 元素。
- 按指定方向生成并热切换多个变体。
- 将接受的变体写回源代码。

支持的开发框架和页面类型包括：

- Vite
- Next.js
- SvelteKit
- Astro
- Nuxt
- 普通 HTML

Live Mode 仅修改本地检出，不适合注入已部署网站，也不应为了启用它而削弱生产环境的 CSP。

“Apply”还可将暂存的文案修改发送给当前聊天代理。若没有聊天代理轮询，则会调用本机的 `codex` 或 `claude` CLI。该路径可能以绕过审批和沙箱的方式运行，因此应在可信仓库中使用，并通过：

- `IMPECCABLE_LIVE_COPY_AGENT=chat`：保持在当前聊天代理中。
- `IMPECCABLE_LIVE_COPY_AGENT=off`：禁用 Apply。

### 2.5 两种构建路径

对于新的落地页和展示型页面，`init` 可选择：

- **高保真设计稿优先**：先生成完整视觉稿，再按设计稿实现；效果更强，但更慢。
- **直接编写代码**：速度更快、资源开销更小。

应用界面和文档类页面始终直接使用代码构建。该选择会保存到 `.impeccable/config.json`，也可临时覆盖。

### 2.6 原生应用支持

在 `PRODUCT.md` 中将 `## Platform` 设置为：

- `ios`
- `android`
- `adaptive`

之后，设计命令可参考 Apple HIG 或 Material Design，`audit` 和 `adapt` 也会切换到原生平台规则。

原生审计可读取：

- SwiftUI
- Jetpack Compose
- React Native
- Flutter

但设计检测器、Live Mode 及其 `generate` 功能、自动编辑 Hook 仍然只适用于 Web，因为它们依赖浏览器中的 HTML 和 CSS。

### 2.7 安装、诊断与维护

- `npx impeccable install`：自动检测已安装的编程工具，可选择项目级或全局安装。
- `npx impeccable update`：更新已有安装。
- `/impeccable doctor`：检查过期上下文、无效配置和损坏的 Hook。
- 支持 Git Submodule 固定版本，供整个团队统一使用。
- 也支持不使用 Node.js 的手动复制方式。
- 可选安装设计 Hook，但 Codex、Grok Build 和 Hermes Agent 需要额外授权或启用步骤。

### 2.8 项目文件与 Git 策略

运行数据写入 `.impeccable/`。其中以下文件适合提交到仓库：

- `config.json`
- `live/config.json`
- `design.json`
- `surfaces/*.md`
- `critique/ignore.md`
- `PRODUCT.md`
- `DESIGN.md`

截图、缓存、评审输出、会话状态等通常保持本地。README 提供了对应的 `.gitignore` 配置。

---

## 3. 技术栈与实现形态

README 没有披露 Impeccable 核心引擎的完整内部源码技术栈，但可以确认以下技术和集成栈：

### 核心与分发

- **Node.js / npm**
  - Node.js 主要用于通过 `npx` 运行安装器、更新器和 CLI。
  - 核心技能本身不依赖 Node.js 持续运行。

- **自包含原生引擎二进制**
  - 技能附带独立的执行引擎二进制。
  - 如果安装包中未包含，则首次使用时下载到：
    ```text
    ~/.impeccable/bin/
    ```
  - 规则检测不依赖 LLM 或云端 API。

- **Git**
  - 支持 Git Submodule 固定版本。
  - 项目上下文、配置及忽略规则采用适合版本控制的方式管理。

### 配置与上下文格式

- **Markdown**
  - `PRODUCT.md`
  - `DESIGN.md`
  - `surfaces/*.md`
  - `critique/ignore.md`

- **JSON**
  - `.impeccable/config.json`
  - `.impeccable/live/config.json`
  - `.impeccable/design.json`
  - JSON 检测输出和本地运行状态

- **YAML**
  - GitHub Actions 示例使用 YAML 编排 CI 检测和 SARIF 上传。

### Web 检测与实时编辑

- **HTML、CSS**
  - 是渲染页面检测、对比度检查和 Live Mode 的主要输入。

- **JavaScript / TypeScript**
  - JSX、TSX 源文件可执行不依赖浏览器渲染的模式规则。
  - 低对比度、字号过小等规则需要扫描实际渲染页面。

- **浏览器自动化**
  - 扫描 URL 时使用本机安装的 Chrome 或 Edge。
  - 可针对本地开发服务器运行检测。

- **前端框架兼容**
  - Vite
  - Next.js
  - SvelteKit
  - Astro
  - Nuxt
  - 普通 HTML

### CI 与代码扫描

- **GitHub Actions**
  - 使用 `actions/checkout@v4` 获取代码。
  - 使用 `github/codeql-action/upload-sarif@v3` 上传 SARIF。

- **SARIF 2.1.0**
  - 将检测结果接入 GitHub Code Scanning。
  - 支持 PR 级问题展示、审核关闭及仅阻断新增问题。

- **GitHub Actions Annotations**
  - `--github` 模式可直接在单次 Actions 运行中标出问题。

- **JSON**
  - `--json` 模式用于机器消费和自定义工作流集成。

### 代理与工具集成

项目通过各工具原生的 Skill、Command、Hook、Plugin 或扩展机制进行集成，支持：

- Claude Code
- Cursor
- Codex CLI
- GitHub Copilot
- Devin
- Replit Agent
- Gemini CLI
- Grok Build
- OpenCode
- Google Antigravity
- Kiro
- Trae / Trae China
- Rovo Dev
- Qoder
- Mistral Vibe
- Pi
- Hermes Agent
- DeepSeek Harness
- Veto
- Muse

具体集成形式包括：

- Agent Skill 文件
- Slash Command
- 设计编辑 Hook
- 插件
- GitHub Copilot 的 VS Code 扩展
- Chrome 扩展
- 本地 CLI 和 GitHub Actions

### 原生移动端技术栈

原生设计和审计支持读取：

- **Swift / SwiftUI**
- **Kotlin / Jetpack Compose**
- **React Native**
- **Flutter**

其中 `adaptive` 模式允许一个 React Native 或 Flutter 项目分别遵循 iOS 与 Android 的平台规范。

### 隐私与外部服务

- 默认会从 `impeccable.style` 的视觉方向目录获取设计方向。
- 可通过以下方式关闭匿名遥测：
  ```bash
  npx impeccable telemetry off
  ```
- 也可设置：
  ```bash
  DO_NOT_TRACK=1
  ```
- 或在 `.impeccable/config.json` 中设置：
  ```json
  {
    "telemetry": false
  }
  ```
- 关闭遥测不会阻止视觉目录请求，只会停止记录展示和选择了哪些视觉方向；项目名称、代码、文件及 `PRODUCT.md` 不会被发送。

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

**Astryx** 是 Meta 开源的、完全可定制的设计系统，面向现代前端开发以及“开发者与 AI 编程助手协同开发”的工作方式。它源自 Meta 内部历时八年的设计系统，目前支撑 Meta 内部 **13,000 多个应用**，现处于 **Beta** 阶段。

项目将以下能力整合为一套统一的开发体系：

- **150+ 个可访问的 React 组件**
- **品牌级主题定制与暗色模式**
- **可直接交付的页面和业务模板**
- **主题、组件脚手架、文档、代码迁移等 CLI 工具**
- **统一的组件 API、设计规范和开发约定**

普通项目只需导入预构建 CSS，并使用带完整类型支持的 React 组件，**无需额外接入构建插件或新的样式库**。其目标不仅是提供 UI 组件，还包括让人类开发者和 AI 助手基于同一套 API、文档与工具链进行开发。

Astryx 的整体架构分为三层：

- **Foundations**：排版、颜色、布局和无障碍等视觉与可访问性基础能力。
- **Components**：150+ 个可复用 UI 组件。
- **Patterns**：表格页、详情页布局、表单向导、导航、数据录入流程等经过验证的交互模式。

## 2. 核心特性

### 完全开放、可组合的组件实现

- 基础组件和组合能力直接导出，不封闭在高层组件 API 后面。
- 开发者可以在任意层级组合组件。
- 通过 **swizzle** 将组件完整源码弹出到项目中并自行维护，避免只能通过包装组件进行修改。

### 无样式技术锁定

- Astryx 内部使用 StyleX 编写样式，但对使用者不可见。
- 消费者可以通过 `className` 使用：
  - Tailwind CSS
  - CSS Modules
  - 普通 CSS
  - 项目已有的其他样式方案
- 无需迁移现有项目的样式体系。

### 基于 CSS 自定义属性的主题系统

- 主题本质上是的一组 CSS 自定义属性覆盖。
- 设计师可以调整颜色、排版、品牌样式等，而不需要：
  - Fork 组件源码
  - 包装组件
  - 修改组件内部实现
- 提供 7 套开箱即用主题：`neutral`、`butter`、`chocolate`、`matcha`、`stone`、`gothic`、`y2k`。
- 支持品牌主题定制和暗色模式。

### 面向人类与 AI 的一致开发体验

- API、组件规范、文档和 CLI 被统一设计。
- CLI 的 `init` 命令可以：
  - 输出初始化步骤
  - 配置样式与主题
  - 将 Astryx 使用指南写入 `AGENTS.md` 或 `CLAUDE.md`
- 开发者与 AI 助手可以依赖同一份组件参考和行为约定，减少猜测与实现偏差。
- CLI 还提供组件文档查询、模板、脚手架、主题管理和 codemod 等能力。

### 易于接入现有项目

最小接入流程通常包括：

1. 安装核心包、主题包和 StyleX peer dependency。
2. 运行 `astryx init` 完成初始化。
3. 导入必要 CSS。
4. 使用主题 Provider 包裹应用。

不需要配置 PostCSS、Babel 或额外构建插件。支持 Next.js、Tailwind、Vite 和 CDN 等使用场景。

CLI 既可以安装在项目本地，也可以全局安装；README 推荐同时使用两种方式，以确保开发者和 AI 工具在不同目录中都能稳定调用。对于自动化调用，还建议在 `package.json` 中添加固定 CLI 路径的 npm script。

### 强调约定而非强制限制

- 组件提供能力和默认设计建议，但不会用严格限制阻止开发者传入自定义值。
- 所有组件遵循一致的命名、属性和组合规则。
- 每个组件都有完整文档，降低陌生组件的学习成本。
- 设计规范和 API 约定通过实际测试持续验证，而不是仅作为口号维护。

### 文档与交互式开发资源

项目提供：

- 官方文档站
- 在线 Storybook
- 在线 Sandbox/Playground
- 组件 API 文档
- 贡献指南与设计、API 评审规范
- Discord 社区支持

### 成熟度与发布状态

- 项目当前为 **Beta**。
- 核心包、CLI、构建包和主题包正常发布。
- `@astryxdesign/lab` 包含实验性组件，目前仅供内部 Storybook 和 Sandbox 使用，未发布到 npm。
- `@astryxdesign/vega` 和 `@astryxdesign/charts` 仅通过 `@canary` dist-tag 发布，尚无稳定版本。

## 3. 技术栈

| 范畴 | 技术与说明 |
|---|---|
| UI 框架 | **React 19+**，并将 `react`、`react-dom` 作为 `@astryxdesign/core` 的 peer dependencies |
| 开发语言 | TypeScript；组件提供完整 TypeScript 支持 |
| 样式系统 | **StyleX**（`@stylexjs/stylex`），用于 Astryx 源码样式构建；使用者通常直接使用预构建 CSS |
| 主题机制 | CSS 自定义属性，可覆盖品牌色、排版、间距等设计变量 |
| 样式扩展 | 标准 `className`，兼容 Tailwind CSS、CSS Modules 和原生 CSS |
| 包管理 | npm、pnpm、Yarn；仓库开发推荐 **pnpm 11** 与 Corepack |
| CLI 运行时 | Node.js；消费项目中的 CLI 要求 **Node.js 22.13.0+** |
| 构建工具 | `@astryxdesign/build`，为 StyleX 源码构建提供插件；普通消费者无需配置构建插件 |
| 测试 | Vitest，包括主题 Showcase DOM 测试，并复用根目录 `ui` 项目的 DOM 与 StyleX 测试环境 |
| 组件文档与预览 | Storybook |
| 代码规范 | ESLint，包含项目内部 ESLint 插件 |
| 应用集成 | 支持 Next.js、Tailwind、Vite、CDN 等常见 React 项目环境 |
| 仓库结构 | pnpm monorepo：`apps/` 存放示例应用、文档站和 Storybook；`packages/` 存放发布包；`internal/` 存放测试工具、ESLint 插件和内部测试 |

主要发布包包括：

- `@astryxdesign/core`：组件、主题系统和工具函数。
- `@astryxdesign/cli`：CLI 工具。
- `@astryxdesign/build`：StyleX 源码构建插件。
- `@astryxdesign/theme-*`：7 套可定制主题。

项目采用 **MIT License**。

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

## 1. 项目做什么

**CLI-Anything** 是一个面向 AI Agent 的 CLI（命令行工具）生成与分发框架，目标是把原本主要面向人类图形界面操作的软件，封装成 **Agent-Native（智能体原生）** 的命令行接口。

它不是某个单一应用，而是一套由以下部分组成的工具链：

- **CLI-Hub 中央注册中心与包管理器**：用于发现、搜索、安装、更新、卸载和运行已有 CLI。
- **CLI Harness 生成器**：通过 7 阶段流程，为尚未支持的软件、代码库或内部工具生成完整的 CLI Harness。
- **Agent Skill 体系**：每个生成的 CLI 都可附带 `SKILL.md`，让 Claude Code、Codex、OpenClaw、Cursor、Pi 等智能体理解其能力、参数和使用约束。
- **测试、文档与注册表基础设施**：提供单元测试、端到端测试、渐进式文档、公共注册表和贡献流程。

项目主要有两种使用路径：

1. **直接使用已有 CLI**：通过 CLI-Hub 安装社区已经生成的 Harness 或公共第三方 CLI。
2. **为新软件生成 CLI**：使用 CLI-Anything 插件或 Skill，让 AI 编码智能体分析目标软件并生成对应 Harness。

生成的 Harness 通常包括：

- 可执行命令及参数体系；
- 结构化 JSON 输出和人类可读输出；
- `--help` 自描述接口；
- Agent 可发现的 `SKILL.md`；
- REPL、安装脚本和配置说明；
- 单元测试、E2E 测试及冒烟验证；
- 与目标软件的 CLI、API、REST、MCP 或插件接口适配。

项目覆盖的场景非常广，包括 CAD、3D 建模、图像编辑、GIS、知识管理、办公文档、浏览器自动化、工作流、游戏开发、视频字幕和代码工具等。部分 Harness 只是软件适配层，因此仍可能需要用户自行安装 GIMP、Blender、LibreOffice 等上游应用。

---

## 2. 关键功能

### CLI-Hub：统一 CLI 注册中心与包管理器

CLI-Hub 可以通过一条命令管理大量 CLI：

```bash
pip install cli-anything-hub
```

主要能力包括：

- `cli-hub list`：浏览注册表；
- `cli-hub search <query>`：按关键词搜索；
- `cli-hub info <name>`：查看 CLI 详情；
- `cli-hub install <name>`：安装；
- `cli-hub update <name>`：更新；
- `cli-hub uninstall <name>`：卸载；
- `cli-hub launch <name> [args...]`：启动已安装 CLI。

注册表同时收录：

- CLI-Anything 社区生成的 Harness；
- 公共第三方 CLI；
- 来自 `pip`、`npm`、`brew`、系统预装或内置工具等不同来源的软件。

CLI-Hub 还提供网页界面及 `cli-hub-meta-skill`，使 Agent 可以自主查找适合当前任务的软件并完成安装。

### 七阶段 CLI Harness 生成流程

当 CLI-Hub 中没有合适工具时，可以通过 CLI-Anything 生成新的 Harness。该流程面向本地或在线目标软件，强调：

- 自动分析软件功能和可自动化接口；
- 生成结构化、可组合的命令；
- 生成 Agent Skill 文档；
- 补齐测试、配置、示例和渐进式说明；
- 通过单元测试、E2E 或冒烟测试验证行为。

### 面向 Agent 的命令设计

项目认为 CLI 是人与 Agent 都能使用的通用接口，其主要优势包括：

- **结构化、可组合**：适合 LLM 理解和串联复杂工作流；
- **轻量、跨平台**：相较 GUI 或专用 SDK，依赖和运行开销更少；
- **自描述**：`--help` 可被 Agent 自动发现；
- **输出稳定**：JSON 输出降低自然语言解析的不确定性；
- **结果确定、可预测**：便于 Agent 规划后续操作；
- **支持链式调用**：可将多个 CLI 操作组合成复杂任务。

### 多平台 Agent 集成

项目提供插件、Skill、扩展和命令入口，已列出或强调支持：

- Claude Code；
- Cursor；
- Pi Coding Agent；
- OpenClaw；
- nanobot；
- OpenCode；
- Codex；
- Hermes；
- Reasonix；
- Qodercli；
- GitHub Copilot CLI；
- 其他兼容 `SKILL.md` 的 Agent 平台。

其中 Claude Code 可通过 GitHub Marketplace 安装：

```bash
/plugin marketplace add HKUDS/CLI-Anything
/plugin install cli-anything
```

通用 Skill 安装方式为：

```bash
npx skills add HKUDS/CLI-Anything --skill <skill-name> -g -y
```

所有 Skill 统一存放在顶层 `skills/` 目录，并有专门的校验 CI。

### 可执行的 Agent 工作流与真实产物

项目不仅提供命令，还展示了 Agent 使用生成式 CLI 完成实际任务的流程，包括：

- Preview；
- Live Preview；
- Trajectory Loop；
- CAD 模型构建；
- 3D 场景生成；
- 图表和流程图绘制；
- 游戏玩法实现；
- 视频字幕生成等。

README 标示已有 **18 个应用演示**，重点强调从自然语言任务到可交付产物之间的完整链路。

### 公共注册表与社区扩展机制

- 社区开发者可以通过 PR 提交新的 CLI Harness；
- 用户可以提交“希望支持某软件”的 Wishlist；
- 公共注册表使用 `public_registry.json` 管理元数据；
- 注册表支持远程 `skill_md` 地址；
- 提供贡献指南、Skill 校验、Skill 生成器和根级验证 CI；
- 项目包含中、英、日、德等多语言文档。

### 质量与安全

项目持续为各 Harness 增加：

- 单元测试；
- 端到端测试；
- 冒烟测试；
- 测试覆盖率检查；
- 安装、更新、卸载等完整生命周期验证。

README 徽章标示 **2,461 个测试通过**。

安全方面的改进包括：

- 防止 Token 文件路径穿越和符号链接逃逸；
- 使用 `defusedxml` 解析不可信 XML、SVG、ODF、MLT、MusicXML、CSL 等内容；
- 浏览器 Harness 增加 URL 校验和 DOM 清理；
- 数据库写入、强制覆盖、文件权限等操作增加备份或保护措施；
- 改进可执行文件定位和 Windows 跨平台兼容。

---

## 3. 技术栈

| 层面 | 技术与实现 |
|---|---|
| 核心语言 | **Python 3.10+** |
| CLI 框架 | **Click 8.0+** |
| 核心分发方式 | **PyPI / pip**，核心包为 `cli-anything-hub` |
| Agent Skill 分发 | `SKILL.md` + **`npx skills` / npm skills 生态** |
| Agent 集成 | GitHub Marketplace 插件、各编码 Agent 的扩展或 Skill、REPL 配置 |
| 输出协议 | **JSON + 人类可读文本** |
| 测试 | **pytest**、覆盖率统计、单元测试、E2E 测试、Smoke Test |
| 生成物文档 | `HARNESS.md`、`SKILL.md`、按需加载的 `guides/`、命令文档 |
| 注册表 | `public_registry.json`、CLI-Hub 网页前端、注册表安装与更新流水线 |
| 软件适配方式 | 原生 CLI、Python API、REST API、本地插件、MCP；例如 ArcPy、Blender、GIMP、LibreOffice、Obsidian API 等 |
| CI/自动化 | GitHub Actions 风格的 Skill 校验、测试、PyPI 发布和包刷新流程 |
| 项目协议 | **Apache 2.0** |

从 README 可以确认，项目的核心栈以 **Python + Click + pytest** 为主，Agent 侧则采用跨平台的 `SKILL.md`、插件和 Marketplace 机制。CLI-Hub 网页前端的具体前端框架，以及是否直接依赖某个特定 LLM SDK，在所给内容中没有明确说明；因此不宜将 React、LangChain 等技术视为该项目的既定核心栈。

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

Hallmark 是由 Together AI 开发的一套 **AI 编程助手设计技能（design skill）**，可安装到 Claude Code、Codex CLI、Cursor、OpenCode 等工具中，用于设计、重构或审查网页。

它的核心目标是避免 AI 生成页面常见的“模板化设计”和“AI 味”，例如：

- 每个标题上方都加眉标题
- 滥用全大写、字距过大的标签
- 标题中只突出一个彩色单词
- 页面由空框架或整页照片构成
- 首屏无法覆盖目标设备屏幕
- 每页结尾都放置邮件订阅
- 表单只显示感谢信息，却没有真实提交逻辑

Hallmark 的原则是：**先建立不可妥协的质量底线，再让设计自由发挥**。它会根据网页要完成的核心任务来组织页面，而不是套用固定的信息架构，并结合真实浏览器渲染、自动化检查和独立审查来判断页面是否显得机器化。

项目既支持从提示词全新生成页面，也支持基于真实 URL、开发服务器或现有应用进行设计，还能保留内容和功能连接，对已有页面进行重新设计。

## 2. 核心功能

### 五十套主题系统

- 内置 50 种视觉主题，每种主题都被视为一种“设计材料”，包含字体、色彩、表面、组件、纹理和成品页面参考图。
- 构建时只读取其中一套主题文件；每套主题文件不超过 8 KB。
- 同一主题配合不同提示词，可以产生不同页面，因为主题规定视觉语言，而不规定页面内容和结构。
- 构建流程会先从适合需求的候选中“发牌”三套主题，再由页面任务决定页面结构。

### 面向任务而非模板的页面设计

- 页面围绕访问者真正要完成的任务构建：
  - 预订页用于完成预订
  - 商店用于销售
  - 新闻订阅页用于订阅
- 核心操作会放在该类页面最合理的位置，并在页面结尾形成明确行动。
- 支持通过 `custom` 完全放弃预设主题，仅保留质量底线、检查规则和简短设计方向，从客户需求中发展独立视觉方案。

### 分层质量门槛

检查分为三层：

- **Floor**：绝对不能发布的问题，包括对比度、键盘焦点、减少动画偏好、虚构事实、手机布局损坏等。
- **Reflex**：AI 经常无意识采用的设计模式；有充分理由时可以覆盖，但必须记录理由。
- **Finish**：字体、间距、细节等工艺质量检查，不阻止页面发布。

### 真实浏览器检查

- `sloplint --render` 会在 8 种视口宽度下渲染页面，检查响应式布局和机器化设计特征。
- 首屏会在其余页面完成前单独构建、渲染并以“新上下文”进行冷审。
- 完成页面后，再由独立子代理以全新视角复审，避免模型沿用自己的设计假设。

### 真实内容与素材

- 构建前会读取项目中的字体、色板、框架和锁定的 `design.md`。
- 如果缺少照片、截图或真实业务数据，会主动向用户索取，避免编造内容。
- 可以指向真实 URL、开发服务器或应用，自动截取产品界面作为页面素材。
- 提供 755 张开放许可照片，按主题选择并在页面上标注来源和许可信息。

### 重新设计与审查

支持以下命令：

```bash
/hallmark redesign ./src/app
/hallmark audit ./index.html
```

- **Redesign**：保留原页面的内容和功能连接，重做视觉系统及布局。
- **Audit**：只检查和报告问题，不修改页面。
- `keep the layout` 表示保留布局、只改变视觉风格。
- `polish` 表示只修复明显的 AI 设计痕迹。
- `sloplint --before` 会预先记录所有链接、表单字段、事件处理器和标题。
- `sloplint --kept` 会验证重新设计后这些内容是否仍然存在，缺失时直接失败。
- 交付时可提供改造前后的并排对照。

### 标准化构建流程

1. **预检**：读取项目并确认字体、配色、框架、已有设计规范和真实素材。
2. **选择主题**：从匹配提示词的三套主题中选择一套。
3. **规划页面结构**：根据页面任务推导页面“解剖结构”。
4. **单独完成首屏**：渲染并冷审，确认后再制作其他区域。
5. **全页验证**：在多种宽度下执行浏览器检查，再由独立代理复审。

最终产物是独立的 HTML 和 CSS 文件，并在首个 CSS 注释中记录该页面做出的设计决策。

## 3. 技术栈

### 运行环境

- **Node.js 18 或更高版本**
- 使用 Node.js 的 **ES Modules**，核心脚本采用 `.mjs` 文件：
  - `theme.mjs`：主题选择与页面结构生成
  - `sloplint.mjs`：静态检查、浏览器渲染和改造保留项检查
  - `install.mjs`：安装及主题、引用文件校验
  - `install-hook.mjs`：为 Claude Code 添加编辑时 Floor 检查
- 命令行与脚本调用基于 **Shell、npm/npx**

### 前端与输出

- 生成结果采用 **自包含 HTML 和 CSS**
- README 未限定 React、Vue 等具体前端框架，因此其核心能力是框架无关的
- 可以读取目标项目已有框架和设计规范，但自身输出不依赖特定 UI 框架
- 参考指令和设计方向主要以 **Markdown** 保存
- 主题素材以独立主题文件保存，每套不超过 8 KB，并配有参考图片
- 照片库索引使用 **JSON**：`photos.json`

### 浏览器自动化

- `sloplint --render` 和页面截图依赖：
  - **Puppeteer Core**
  - 本地安装的 **Google Chrome**
- 未安装 Puppeteer Core 和 Chrome 时，静态检查仍可运行，但无法执行真实浏览器渲染和截图检查

### AI 开发工具集成

- **Claude Code**
  - 安装位置：`~/.claude/skills/hallmark`
  - 调用：`/hallmark <prompt>`
  - 可作为 Claude Code 插件安装并通过 `/hallmark:hallmark` 调用
- **Codex CLI**
  - 安装位置：`~/.agents/skills/hallmark`
  - 调用：`$hallmark <prompt>`
- **Cursor**
- **OpenCode**
- 安装命令：

```bash
npx skills add nutlope/hallmark -g
```

`-g` 表示为所有项目全局安装；也可以使用 `--agent` 指定单一工具，或从仓库克隆后运行：

```bash
node skills/hallmark/scripts/install.mjs
```

### 许可与素材体系

- 项目代码采用 **MIT License**
- 照片来自 **Wikimedia Commons**，仓库本身不保存图片文件
- 每张照片分别采用 CC0、公共领域、CC BY 或 CC BY-SA 等许可
- Hallmark 会在使用照片的页面上提供署名
- 不使用 Unsplash、Pexels、Pixabay 等禁止 AI 工具自动选图的图库网站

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

**OpenSRE** 是一个面向 **CI/CD 可靠性与生产事故调查**的开源智能代理，当前处于 **Public Alpha** 阶段，采用 **Apache 2.0** 许可证。

它的核心目标是解决传统 CI 只告诉你“构建失败”，却无法解释原因或给出修复方案的问题。OpenSRE 可以：

- 读取失败的 CI 检查、构建日志及相关上下文。
- 关联近期提交、部署记录、日志、指标和链路追踪信息。
- 在多个系统中调用工具验证故障假设。
- 区分 **CI/基础设施导致的失败** 与 **代码本身导致的失败**。
- 定位根因后生成修复，并推送到 PR 分支供开发者审核；也可以只提供建议，或按配置执行自动修复操作。
- 统计 CI 失败率、不可靠 CI 造成的开发者工时损失，以及主分支保持失败状态的时长。
- 将调查过程扩展到生产事故：用户可以用自然语言描述故障，也可以将告警路由给 OpenSRE，让它检查日志、指标、Pod 状态和部署历史。
- 在会话中返回带证据链接的分析结论，并将摘要发送到 Slack、PagerDuty 或 Telegram。

项目既可作为独立 CLI 使用，也可嵌入团队现有的 Python 服务、自动化脚本或 CI 作业中；支持使用自有基础设施和自有模型进行自托管。

---

## 2. 关键功能

### CI/CD 故障调查与自动修复

当 CI 运行失败、收到告警或用户提出问题时，OpenSRE 会自动执行以下流程：

1. 获取失败检查、CI 日志、近期提交、部署记录及相关可观测数据。
2. 在调用外部 LLM 前，可选择对敏感标识符进行脱敏。
3. 使用工具调用循环跨多个系统推理和验证假设。
4. 区分 CI 环境问题与代码缺陷。
5. 输出附带证据链接的调查结果。
6. 修复根因并推送到 PR 分支，或给出下一步建议并可选执行补救措施。
7. 将最终摘要直接发布到 Slack、PagerDuty 或 Telegram。

### CI 可靠性分析

项目不仅用于单次排障，还用于分析仓库整体的 CI 可靠性，包括：

- CI 失败率。
- 不稳定 CI 消耗的开发者工时。
- 主分支处于失败状态的时间。
- 持续维护 CI 健康的代理工作流。
- 针对 PR 失败检查进行分析和修复。

### 多种使用方式

- **交互式 CLI/REPL**
  - 运行 `opensre` 后可使用自然语言描述事故。
  - 支持 `/help`、`/status`、`/cost`、`/sessions`、`/resume`、`/compact`、`/new`、`/exit` 等会话命令。
  - 支持 `/integrations list` 和 `/integrations verify` 等集成管理命令。
  - `Ctrl+C` 可以取消当前执行，同时保留会话状态。
- **无头 CLI**
  - 通过 `opensre ask "why is checkout-api slow?"` 执行单轮代理任务。
  - 可用于终端脚本或 CI 作业，并支持标准输入、JSON 输出和工具审批。
- **Python API**
  - 通过 `surfaces.embedded.start_embedded_session()` 在同一进程中启动会话。
  - 可将会话、对话和自定义输出接入现有服务及自动化系统。
- **安装与维护命令**
  - 提供 `opensre setup --dev`、`opensre integrations setup`、`opensre update` 和 `opensre uninstall`。

### 广泛的集成生态

项目宣称可连接 **60 多个工具和服务**，覆盖现代云原生技术栈：

- **AI/LLM 提供商**：Anthropic、OpenAI、OpenAI Codex、Ollama、Google Gemini、OpenRouter、NVIDIA NIM、AWS Bedrock 等。
- **可观测性**：Grafana、Loki、Mimir、PromQL、Tempo、Datadog、CloudWatch、Sentry、Elasticsearch、Splunk、New Relic、OpenSearch、Azure Monitor 等。
- **基础设施**：Kubernetes、AWS S3/Lambda/EKS/EC2/CloudTrail、Azure、ArgoCD、Helm。
- **数据库**：PostgreSQL、MySQL、MariaDB、MongoDB、ClickHouse、Redis、Snowflake、Azure SQL、Supabase 等。
- **数据平台**：Apache Airflow、Kafka、Prefect、RabbitMQ、Dagster、Temporal。
- **开发和代码托管**：GitHub、GitHub MCP、Bitbucket、GitLab、Jenkins。
- **事故管理**：PagerDuty、Jira、Alertmanager、incident.io、ServiceNow。
- **沟通与文档**：Slack、Google Docs、Discord、Telegram、Rocket.Chat、WhatsApp。
- **代理部署平台**：Vercel、AWS EC2、ECS、Railway。
- **协议**：MCP。

路线图中还包括 Linear、Microsoft Teams、Notion 和 Confluence。

### 多种部署模式

- **OpenSRE Cloud 托管网关**
  - 由组织管理员在 Web 应用中配置。
  - 已登录用户可以检查、启动或停止网关，无需在本地管理基础设施凭据。
- **网关镜像模式**
  - 使用 `make build-gateway-image` 构建 AWS AMI 镜像。
  - 使用 `make deploy-gateway` 部署。
  - 网关安装到服务器镜像中，由 systemd 管理，目前用于 Telegram 网关。
- **自托管容器**
  - 可部署到 Railway、ECS、Vercel 等平台。
  - 通过 `Dockerfile`、`MODE`、`LLM_PROVIDER` 和对应的 API Key 进行配置。
  - 当 Slack Events API 等场景需要多副本共享状态时，可配置 `DATABASE_URL` 使用 PostgreSQL。

### 隐私、安全与扩展能力

- 可在数据发送给外部 LLM 前对敏感标识符进行脱敏。
- 支持完全自托管，并可使用组织自己的模型和基础设施。
- 支持 MCP，便于接入外部工具和扩展代理能力。
- 社区贡献友好，并提供 Good First Issue、贡献指南、本地环境说明和开发文档。

### 工程质量保障

- 使用真实、基于云环境的端到端测试场景。
- 通过语义化测试目录命名，明确区分端到端测试、单元测试、本地环境和云环境边界。

---

## 3. 技术栈

README 中可以确认的技术栈和组件如下：

### 核心实现与接口

- **Python**
  - 提供 `main.py` 作为进程入口映射。
  - 提供可嵌入式 Python API，如 `surfaces.embedded`。
  - 支持在 Python 服务和自动化流程中原生调用代理。
- **CLI / TTY**
  - 主体交互方式是终端 CLI 和 REPL。
  - 提供交互式命令、无头单轮执行、标准输入、JSON 输出和工具审批能力。
- **Web 应用**
  - 提供开发模式命令 `opensre setup --dev`，本地认证服务运行于 `http://localhost:3000`。
  - README 摘要未明确具体前端框架。

### AI 与代理架构

- **LLM 工具调用循环**
  - 代理通过跨系统调用工具收集信息、验证假设并执行修复。
- **多模型提供商适配**
  - 支持 Anthropic、OpenAI、Gemini、Ollama、Bedrock、OpenRouter、NVIDIA NIM 等。
- **可选数据脱敏层**
  - 在向外部 LLM 发送上下文前处理敏感标识符。
- **代码级代理架构**
  - 旧有图结构和链式框架层已经移除，当前架构可参考仓库中的 `AGENTS.md`。

### 部署与基础设施

- **Docker**
  - 仓库提供 `Dockerfile`，用于自托管容器部署。
- **AWS EC2 / AMI / systemd**
  - 提供基于服务器镜像和 systemd 的网关部署方式。
- **容器及 Serverless 平台**
  - 支持 Railway、ECS、Vercel。
- **PostgreSQL**
  - 可作为需要共享状态的网关后端数据库。
- **Make**
  - 使用 `make build-gateway-image` 和 `make deploy-gateway` 等目标完成构建与部署。

### 集成与通信

- **MCP 协议**
- **各云平台和第三方服务的原生 API**
- **Webhooks / Events API**
  - 例如 Slack Events API 等事件驱动集成。
- **Git 与代码托管平台 API**
  - GitHub、GitLab、Bitbucket 等。

### 测试与持续集成

- **GitHub Actions**
  - README 展示了主分支 CI 工作流状态。
- **端到端测试、单元测试与云端场景测试**
  - 测试目录位于 `tests/e2e`，并通过语义化命名区分测试范围和环境边界。

README 摘要没有展示完整的依赖清单，因此无法仅凭该内容确认具体版本以及是否采用某个 Web、CLI 或数据库框架。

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

## 1. 这个项目做什么

这是一个 **Cursor 官方插件集合仓库**，为 Cursor AI 编程助手扩展开发流程、外部工具和 SaaS 服务能力。它不是单体应用，而是一个插件目录：

- 每个插件都是仓库根目录下的独立目录。
- 每个插件包含自己的 `.cursor-plugin/plugin.json` 清单文件。
- 插件通过名称、作者、分类和描述等信息出现在插件市场中。
- 仓库包含 Cursor 官方插件，以及由 Eric Zakariasson、Lauren Tan、Dylan Gattey 等作者提供的插件。
- 插件覆盖软件开发、代码审查、团队协作、知识管理、办公效率、CRM、营销、财务、数据分析、交易和浏览器自动化等场景。
- `third_party/` 目录集中存放大量第三方服务集成。

整体目标是把 Cursor 从单纯的代码生成工具扩展为能够执行多步骤工程任务、操作外部系统并连接企业数据的 Agent 工作平台。

> 所提供内容末尾已被截断，因此以下总结覆盖 README 中可见的插件和说明。

## 2. 关键功能

### 2.1 开发流程与 Agent 工程

- **Create Plugin**
  - 创建和验证新的 Agent 插件。
  - 提供插件脚手架生成与结构检查能力。

- **Continual Learning**
  - 根据对话记录增量更新 `AGENTS.md`。
  - 只保留高信号、可执行的要点，形成持续学习的项目记忆。

- **Cursor Team Kit**
  - 覆盖 CI、代码审查、发布交付、本地自动化和结果验证。
  - 用于建立标准化的团队研发流程。

- **Thermos**
  - 提供高强度分支审查。
  - 深入检查安全性与正确性，使用严格代码质量标准。
  - 支持并行子 Agent、Thermos 编排，以及可选的“达到合并状态”的 PR 流程。

- **Ralph Loop**
  - 使用 Ralph Wiggum 技术建立迭代式、自引用的 AI 执行循环。
  - 适合让 Agent 持续执行任务、修复问题并重复验证。

- **Agent Compatibility**
  - 通过 CLI 扫描代码仓库兼容性。
  - 启动、参数校验和文档等 Agent 会检查实现与项目真实情况是否一致。

- **CLI for Agents**
  - 提供面向编码 Agent 的 CLI 设计模式。
  - 涵盖清晰参数、带示例的帮助信息、管道组合、错误处理、幂等性和 `--dry-run`。

- **Orchestrate**
  - 将大型任务拆分给多个云端 Agent 并行执行。
  - 包含规划者、工作执行者和验证者角色，以及结构化交接机制。

- **Cursor SDK**
  - 使用 TypeScript SDK 构建应用、脚本和自动化流程。

- **Origin Apps**
  - 支持基于 Cursor Origin API 构建应用。
  - 强调先获取实时 API 规范，再处理凭据、权限范围、Webhook、分页和错误。
  - 包含规划现有 GitHub App 迁移的技能。

- **Advisor**
  - 在重大决策、遇到困难或准备宣布任务完成前，咨询更强的模型进行复核。

### 2.2 代码审查、文档与可视化

- **PR Review Canvas**
  - 将 Pull Request 差异转换为审查画布。
  - 按重要性对变更内容分组，便于快速识别风险。

- **Docs Canvas**
  - 将文档渲染成可导航的画布，改善大型文档的浏览和理解体验。

- **Excalidraw**
  - 根据对话生成手绘风图表，并支持导出。

- **Gamma**
  - 生成演示文稿、文档和网页。

- **Power BI**
  - 浏览 Power BI 工作区并渲染报表页面。

### 2.3 学习、编码方法论与团队风格

- **Teaching**
  - 提供技能映射、练习计划和-learning 复盘。

- **pstack**
  - 强调少写代码但提高质量。
  - 提供严谨、可并行化且具有较高可信度的 Agent 工作流。

- **dyl-stack**
  - 在 pstack 基础上加入特定编码风格：
    - 优先解决根因而非症状式补丁。
    - 先明确算法，再做工程设计。
    - 输出简洁且经过验证的交付结果。
    - 支持适合直接粘贴的 PR 审查结果。
    - 提供从 Figma 到 UI 的实现及视觉评判流程。

### 2.4 语音与实时交互

- **Grok Voice**
  - 为应用加入实时语音对话、语音转文字、文本转语音朗读。
  - 通过日志驱动语音会话的诊断和修复循环。

### 2.5 第三方 SaaS 与业务系统集成

插件支持的操作类型包括搜索、读取、创建、修改、删除、审批、交易、生成报告和启动自动化流程等。主要领域包括：

- **办公与协作**
  - Gmail、Google Drive、Google Calendar、Google Docs、Google Sheets、Google Slides。
  - Microsoft Teams、SharePoint。
  - Slack 替代品 Lark、飞书及 Lark Base。

- **代码与浏览器**
  - GitHub：仓库、Issue、PR 和 Actions。
  - Playwright：在真实浏览器中导航、点击、截图和测试。

- **CRM、销售与客户支持**
  - Salesforce、Salesforce Headless 360、HubSpot、Attio、Zoho CRM。
  - Gong、Intercom、HighLevel、Docusign。
  - Outreach、Amplemarket、Clay、Circleback、Profound。

- **招聘与人才管理**
  - Ashby、Workable、Upwork、Juicebox、Workday、Rippling。

- **营销、广告与 SEO**
  - Google Ads、Google Analytics、Google Search Console。
  - X Ads、Meta Ads、TikTok for Business。
  - Semrush、Ahrefs、Similarweb、Meltwater、GoDaddy、Hunter。

- **任务、项目和知识管理**
  - Todoist、Smartsheet、Wrike、Coda、Guru。
  - Fireflies、Otter.ai、Fathom、Zoom、Microsoft Teams。
  - Craft、Mem、Readwise。

- **企业业务与 ERP**
  - Microsoft Dynamics 365 Business Central。
  - SAP S/4HANA Cloud。
  - Square、Workday、Gusto、ServiceNow、Vanta。

- **财务、支付与投资**
  - QuickBooks、Xero、Brex、Finance、Finary、Navan。
  - Robinhood、Coinbase、eToro、X Money、OnePay、Questrade、Webull。
  - Interactive Brokers。
  - S&P Global、Daloopa、PitchBook 等金融数据和研究工具。

- **数据、分析与基础设施**
  - Google Cloud BigQuery：浏览数据集、表并运行 SQL。
  - Databricks Genie：以自然语言查询工作区数据。
  - Statsig：管理功能开关、实验、动态配置和指标。
  - Tailscale：访问私有网络中的 MCP 服务。

- **电商、通信与设备**
  - Shopify：查询商品、订单、客户、库存和销售数据。
  - Gopuff：搜索商品、管理购物车和下单。
  - WhatsApp Business、RingCentral Phone、RingCentral Chat。
  - Tesla：查看车辆和能源站点，并在用户确认后发送命令。

部分敏感操作支持预览、草稿或明确确认机制，例如广告变更、证券交易、加密货币交易和 Tesla 设备命令。

## 3. 技术栈

### 明确可见的技术组成

- **Cursor Agent Plugin 体系**
  - 使用 `.cursor-plugin/plugin.json` 作为插件清单。
  - 每个插件以独立目录封装，便于单独维护、分发和加入插件市场。

- **JSON**
  - 插件元数据、名称、作者、分类和描述等通过 JSON 清单定义。

- **TypeScript**
  - `cursor-sdk` 明确使用 TypeScript SDK。
  - README 没有说明整个仓库的主要实现语言，因此不能据此断定所有插件均基于 TypeScript。

- **Agent 原生能力**
  - 插件以 Skills、Agent、子 Agent、工作流、规划与验证角色等形式提供能力。
  - 部分插件支持多 Agent 并行执行及结构化任务交接。

- **MCP**
  - 支持通过 MCP Server 暴露工具。
  - 例如 Tailscale 用于访问私有网络中的 MCP 服务，Gopuff 使用官方 MCP Server，ServiceNow 支持调用管理员发布的工具。

- **CLI**
  - 用于仓库兼容性扫描及代码库检查。
  - `cli-for-agent` 专门总结面向 Agent 的 CLI 交互和可靠性设计规范。

- **浏览器自动化**
  - Playwright 插件提供真实浏览器导航、交互、截图和测试能力。

- **外部 API 与 SaaS SDK**
  - 大量第三方插件通过 GitHub、Google Workspace、Salesforce、HubSpot、QuickBooks、SAP、BigQuery、Statsig 等平台提供的 API 或专用集成接口工作。

### 仓库层面可确认的工程结构

- 根目录按插件划分独立目录。
- 第三方服务插件集中放在 `third_party/`。
- 属于多插件仓库，而不是所有功能共享一个单体代码库。
- README 未披露统一的构建系统、包管理器、测试框架、CI/CD 实现或主要编程语言；这些信息需要结合各插件目录中的清单及源码进一步确认。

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

## 1. 项目做什么

**HyperFrames** 是 HeyGen 推出的开源 AI 视频编辑器与视频渲染框架，面向普通创作者和 AI 编程智能体，主要包含两种形态：

- **HyperFrames Studio 桌面应用**：通过自然语言描述、导入自己的素材或复刻现有视频来生成视频；生成结果是可继续编辑的真实项目，而非只能重新生成的扁平化成品。用户可以让智能体修改标题、剪辑节奏、字幕、配色等，甚至精确到单帧。
- **开源渲染框架**：将 **HTML、CSS、JavaScript、媒体素材及可定位动画**确定性地渲染为 MP4。它既可通过 CLI 在本地使用，也可作为云端或 AWS Lambda 渲染工作流的底层引擎。

项目支持从脚本、网站、文档、屏幕录制、手机素材、Figma 文件或 Remotion 项目生成视频，典型定位是：

> 用 HTML 编写视频内容，再将其渲染为 MP4，并让 AI Agent 参与创作和修改。

---

## 2. 关键功能

### 三种使用方式

1. **HyperFrames Studio**
   - 无需编程，导入素材后通过输入指令或直接指向画面元素进行编辑。
   - Pro 版可使用内置 Agent，也支持接入 Claude Code、Codex 等外部编程智能体。
   - 提供免费版；Pro 版定价为每月 25 美元，并增加 HeyGen Video 1、Seedance 2.5、Lyria 3 Pro 等视频、图像、语音和音乐模型，以及每月 25,000 credits。

2. **AI 编程智能体**
   - 支持 Claude Code、Codex、Cursor、Gemini CLI、Copilot、OpenCode、IBM Bob 等。
   - 可通过 Skills 教 Agent 完成视频规划、HTML 编写、动画接线、素材添加、检查、预览和渲染。
   - 也可作为 Claude Code 插件安装。

3. **聊天式生成（Beta）**
   - 可通过 HyperFrames MCP/连接器在 Claude、ChatGPT、Grok 等聊天界面中生成视频。
   - ChatGPT 连接器面向 Business、Enterprise 和 Edu 工作区。

### 可编辑的 AI 视频编辑

- 根据文字描述、脚本或主题生成视频。
- 导入手机拍摄素材并制作社交媒体视频。
- 通过修改脚本完成口播视频的重新剪辑。
- 快速调整标题大小、剪辑速度、字幕、叠层和动画等具体元素。
- 复刻喜欢的视频，并将其转换为可继续修改的 HyperFrames 项目。
- 支持动画字幕、背景音乐、文本 Hook、Overlay 和快速修改。

### 丰富的视频类型与工作流

涵盖的主要场景包括：

- TikTok、Instagram 等平台的品牌 UGC 视频。
- 多机位视频播客，自动切换说话者、降噪并添加字幕。
- 根据网站 URL 或屏幕录制生成产品演示、教程、功能发布和 Launch 视频。
- 根据主题、脚本或配音生成无真人出镜的 YouTube 讲解视频。
- 社交媒体动态字幕、图表竞速、地图动画和数据可视化。
- PR 演示、Changelog 视频、代码 Diff 动画、旁白和字幕。
- 文档转视频、网站导览和站点说明视频。
- 基于代码制作可复用的 Motion Graphics，用于自动化内容流水线。
- 带演讲者模式的演示文稿。
- 从 Figma 文件生成动画。
- 将 Remotion 项目迁移到 HyperFrames。

### Skills 与视频组件目录

项目提供 **9 个官方 Skills**：

- `/hyperframes`：核心视频制作流程及影片、字幕、叠层、动画、视觉风格规范。
- `/style-sampling`：抽取并应用经过验证的系列视频风格。
- `/reverse-any-video`：复刻视频并继续编辑。
- `/slideshow`：制作带演讲者模式的演示文稿。
- `/figma`：从 Figma 生成动画。
- `/remotion-to-hyperframes`：迁移 Remotion 项目。

另有社区维护的 Skills，例如 3D 字幕、拼贴式讲解、手写与绘制动画、实时编码音乐视频、Agent 会话电影、双屏梗图等；官方提示社区 Skill 使用前应自行审查。

此外还有可复用的 **Catalog Blocks**，用于数据图表、地图等视频组件。

### 预览、渲染与分享

- CLI 支持项目初始化、浏览器实时预览和 MP4 渲染。
- 支持本地渲染、云端渲染及 AWS Lambda 部署。
- 通过 `npx hyperframes auth login` 登录后，可使用 `npx hyperframes share` 分享视频并控制访问权限。
- `share --update` 可在编辑后生成新版本，`share --manage` 可管理网页端设置。
- CLI 与桌面端共用同一分享系统，每个 Workspace 提供 5 个免费项目。

### 常用命令

```bash
# 安装官方 Skills
npx skills add heygen-com/hyperframes

# 安装与当前 CLI 版本匹配的 Skills
npx hyperframes skills update

# 创建项目
npx hyperframes init my-video

# 浏览器实时预览
npx hyperframes preview

# 渲染 MP4
npx hyperframes render

# 云端渲染
hyperframes cloud render
```

---

## 3. 技术栈

| 层面 | 技术与说明 |
|---|---|
| 视频内容模型 | **HTML、CSS、JavaScript**，使用媒体资源和可定位（seekable）动画描述视频 |
| 核心渲染方式 | 将网页式时间轴和动画确定性地渲染为 **MP4** |
| 视频处理工具 | **FFmpeg** |
| 运行时 | **Node.js 22.19+** |
| CLI/包管理 | npm 包 `hyperframes`，主要通过 `npx` 使用 |
| 智能体集成 | Skills、Claude Code 插件、Codex、Cursor、Gemini CLI、Copilot、OpenCode 等 |
| 聊天与外部工作流 | MCP/连接器，可连接 Claude、ChatGPT、Grok；也支持云端渲染 API 和 AWS Lambda |
| 桌面客户端 | 面向 macOS、Windows 和 Linux 的 Studio 应用 |
| 内容复用 | Catalog Blocks、官方与社区 Skills、HTML/CSS/JavaScript 动画组件 |
| 支持的导入/转换方向 | HTML 转视频、SVG/Lottie 转 MP4、Remotion 项目迁移、Figma 动画生成 |
| 授权 | 开源框架采用 **Apache 2.0 License** |
| 框架依赖 | README 明确表示 **不要求 React**；也未要求使用大型前端框架 |

README 没有披露 Studio 后端的具体语言、数据库、浏览器内核或内部渲染引擎实现，因此不能仅凭现有内容进一步确定这些技术选型。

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

该项目是 **Obsidian 官方提供的 Agent Skills 技能集合**，用于让 AI 编程助手或智能代理更专业地操作 Obsidian 及其知识库。

所有技能均遵循 [Agent Skills 规范](https://agentskills.io/specification)，因此可跨多个智能代理使用，包括 Claude Code、Claude、ChatGPT、Codex、Dots、Antigravity、Cursor、GitHub Copilot、Grok Bot、Hermes Agent、Kiro、Muse、OpenCode 等。

主要目标包括：

- 创建和编辑 Obsidian 原生内容与文件格式。
- 通过命令行访问、同步和发布 Obsidian Vault。
- 支持插件、主题以及 Obsidian CLI 相关开发工作。
- 清理网页内容并转换为适合 AI 处理的 Markdown。
- 根据 JSON、CSV 等结构化数据批量生成 Markdown 文档。

项目同时提供官方插件市场安装、CLI 安装、通用 `npx skills` 安装以及手动复制技能目录等多种分发方式。

## 2. 核心功能

### Obsidian 内容与文件格式支持

项目包含 7 个主要技能：

| 技能 | 功能 |
|---|---|
| `obsidian-markdown` | 创建和编辑 Obsidian Flavored Markdown（`.md`），支持 Wiki 链接、嵌入、Callout、Properties 等 Obsidian 专属语法。 |
| `obsidian-bases` | 创建和编辑 Obsidian Bases（`.base`），支持视图、筛选器、公式和汇总。 |
| `json-canvas` | 创建和编辑 JSON Canvas（`.canvas`）文件，支持节点、连线、分组和连接关系。 |
| `obsidian-cli` | 通过 Obsidian CLI 操作 Vault，并支持插件、主题等 Obsidian 开发任务。 |
| `obsidian-headless` | 使用 Obsidian Headless 在命令行中同步和发布 Vault，无需运行桌面客户端。 |
| `defuddle` | 使用 Defuddle 从网页提取干净的 Markdown，去除导航、广告等干扰内容，从而节省模型 Token。 |
| `knap` | 使用 Knap 根据 JSON 或 CSV 数据渲染 Markdown 模板，支持批量文件生成。 |

### 多智能体安装与兼容

- **Claude / Claude Code**
  - 可从 Claude 官方插件目录安装。
  - Claude Code 支持通过 `claude plugin marketplace add` 和 `claude plugin install` 安装。
  - 可在 Claude Code 会话内使用 `/plugin` 命令安装。
  - 后续可通过 `claude plugin update obsidian@obsidian-skills` 更新。
- **ChatGPT / Codex / Dots**
  - 可从 ChatGPT 插件目录安装。
  - Codex 可执行 `codex plugin marketplace add obsidianmd/obsidian-skills`。
- **Antigravity**
  - 通过 `agy plugin install` 直接从 GitHub 仓库安装。
- **Grok Bot**
  - 从 Grok Bot 官方插件页面添加。
- **Cursor**
  - 从 Cursor Marketplace 安装。
- **Hermes Agent**
  - 从 Hermes Marketplace 安装，或执行 `hermes plugins install obsidian`。
- **Kiro**
  - 执行 `kiro-cli powers install obsidian`。
- **GitHub Copilot、OpenCode 等其他代理**
  - 使用 `npx skills add https://github.com/obsidianmd/obsidian-skills`。
  - 也可将 `plugins/obsidian/skills/` 下的技能目录手动复制到代理的 skills 目录，例如 `~/.copilot/skills/`。
- **Muse**
  - 可要求 Muse 从 GitHub 仓库安装技能。
  - 由于 Muse 运行在 Meta 云端，`obsidian-cli` 技能不可用；使用 Obsidian Headless 时，需要在 Meta 云端登录并同步 Vault。

### 发布与版本维护

- 提供 `./scripts/bump.sh` 脚本，统一更新所有 manifest 中的插件版本。
- 支持：
  - `patch`
  - `minor`
  - `major`
  - 显式版本号，例如 `1.1.0`
- Gemini CLI 从最新 GitHub Release 安装，因此每个版本都需要发布对应标签的 Release。
- `Gemini release archive` 工作流会自动附加 `obsidian-gemini.tar.gz`，其中包含真实技能文件。
- 每个 Release 必须只附加一个文件；若存在多个附件，Gemini CLI 会回退到源码归档，而源码归档不包含 Gemini manifest。
- 可在本地运行 `./scripts/package-gemini.sh` 构建 Gemini 安装包。

## 3. 技术栈

- **技能协议**：Agent Skills specification。
- **智能代理与开发工具集成**：
  - Claude Code / Claude
  - ChatGPT / Codex / Dots
  - Cursor
  - GitHub Copilot
  - Antigravity
  - Grok Bot
  - Hermes Agent
  - Kiro
  - Muse
  - OpenCode
  - Vercel `npx skills`
- **Obsidian 技术与格式**：
  - Obsidian Flavored Markdown（`.md`）
  - Obsidian Bases（`.base`）
  - JSON Canvas（`.canvas`）
  - Obsidian CLI
  - Obsidian Headless
  - Obsidian 插件与主题开发
- **内容处理与模板工具**：
  - Defuddle：网页正文提取及 Markdown 清理。
  - Knap：基于 JSON/CSV 的 Markdown 模板渲染与批量文件生成。
- **工程与发布工具**：
  - Shell 脚本：`bump.sh`、`package-gemini.sh`
  - 插件 manifest
  - GitHub Release
  - GitHub Actions 工作流
  - Gemini tar.gz 发布包
  - 通用 skills 目录结构及跨客户端安装机制

README 未说明核心技能具体使用的编程语言或框架；从现有信息看，技术栈主要由 Agent Skills 规范、Obsidian 文件格式与 CLI、CLI 工具、Shell 发布脚本以及各智能代理的插件市场组成。

</details>

---

