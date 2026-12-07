# 🌟 GitHub Trending 概览

> 数据更新于：2026-12-07

---

## 🔍 项目详情

### 1. [obra/superpowers](https://github.com/obra/superpowers)
- 📅 **创建日期**：2025-10-09  
- 🔄 **最近更新**：2026-12-07  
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

Superpowers 是一套面向 AI 编程代理的完整软件开发方法论。它通过一组可组合的 **Skills（技能）** 和会话启动时的引导指令，让 Claude Code、Codex、Cursor、Gemini CLI 等编程代理自动遵循结构化开发流程，而不是收到需求后立即编写代码。

其核心目标是让代理在开发前先明确真实需求，在用户确认设计后再制定实施计划，随后按照严格测试驱动开发（TDD）执行，并经过代码审查、验证和分支收尾。整个流程强调：

- 先理解需求和设计，再编码
- 以详细、可验证的计划指导实施
- 强制执行测试驱动开发
- 通过子代理分工、审查和验证控制质量
- 尽可能减少复杂度与无效工作
- 以实际证据而不是主观判断确认完成

在获得用户确认并要求开始执行后，代理可以按照既定计划自主工作较长时间；关键技能会自动触发，不需要用户逐条手动调用。

## 2. 核心功能

### 标准化开发生命周期

项目定义了从需求到交付的标准流程：

1. **brainstorming（需求构思）**  
   在开发前通过提问澄清用户真正想解决的问题、目标及原因。代理会复述理解供用户纠正；小型改动直接在聊天中确认，大型项目则生成设计文档。

2. **using-git-worktrees（隔离工作区）**  
   设计获批后创建独立分支和 Git worktree，执行项目初始化，并确认测试基线干净可用。

3. **writing-plans（编写计划）**  
   将设计拆成约 2～5 分钟的小任务。每个任务包含准确文件路径、完整代码或明确修改内容以及验证步骤。

4. **执行计划**  
   提供两种方式：
   - `subagent-driven-development`：每个任务交给新的子代理执行，并逐项审查，过程更严格。
   - `executing-plans`：在当前会话中依次完成全部任务，最后统一审查，成本更低。

5. **test-driven-development（测试驱动开发）**  
   强制执行 **RED → GREEN → REFACTOR**：先写失败测试并确认失败，再写最小实现使其通过，随后重构和提交。测试前写出的实现需要删除后重新按 TDD 完成。

6. **requesting-code-review（请求代码审查）**  
   按严重程度报告与计划不符或代码质量问题；严重问题会阻止后续工作。

7. **finishing-a-development-branch（完成开发分支）**  
   验证测试后提供合并、创建 PR、保留或丢弃分支等选项，并清理工作区。

代理在执行任何任务前都会检查相关技能；这些属于强制工作流，而非可选建议。

### 内置技能库

- **测试**
  - `test-driven-development`
  - 测试反模式参考

- **调试与验证**
  - `systematic-debugging`：四阶段根因分析，包含根因追踪、纵深防御和基于条件等待
  - `verification-before-completion`：完成前确认问题确实修复
  - `diagnosing-superpowers`：分析技能误触发、漏触发、无视计划、重复工作或异常消耗 token 等问题

- **协作与开发**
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
  - `writing-skills`：按最佳实践创建和测试新技能
  - `using-superpowers`：技能系统的入口说明

### 子代理与质量控制

- 可为每个工程任务派遣独立子代理，降低上下文污染。
- 支持并行子代理工作流。
- 子代理开发包含两阶段审查：
  1. 检查是否符合规格
  2. 检查代码质量
- 审查结果按严重程度划分，关键问题必须先解决。
- 支持在当前会话内连续执行计划，并在分支结束后统一审查。

### 故障诊断

当会话行为异常时，可要求代理调用 `diagnosing-superpowers`：

- 读取并分析会话记录
- 使用行级证据说明问题发生过程
- 按需生成经过清理的诊断包，用于提交缺陷报告
- 支持按会话 ID 分析历史会话

### 多工具兼容

Superpowers 可作为插件、扩展或包安装，支持：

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

不同工具可通过官方市场、社区市场、仓库地址或包管理器安装，并提供对应的启动钩子或 `using-superpowers` 引导。多个工具同时使用时需要分别安装。

### 可选遥测

`brainstorming` 的可选视觉辅助功能会从 Prime Radiant 网站加载带版本号的 Logo，用于粗略统计使用量及版本分布。不会上传项目内容、提示词、代理信息或点击行为，并可通过以下环境变量关闭：

```bash
SUPERPOWERS_DISABLE_TELEMETRY
```

同时兼容 Claude Code 的：

```bash
DISABLE_TELEMETRY
CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC
```

### 扩展与测试

- 新增或修改技能时应遵循 `writing-skills`。
- 技能行为测试使用 `superpowers-evals` 的 `drill` 评测框架。
- 插件基础设施测试位于 `tests/`，通过对应的 `run-*.sh` 脚本或 `npm test` 执行。
- 技能更新必须兼容所有受支持的编程代理。

## 3. 技术栈

Superpowers 不是传统意义上的独立应用或业务后端，而是一个以 **AI 编程代理工作流、技能定义和插件适配层** 为核心的工具包：

- **核心内容**
  - Markdown 格式的技能说明与工作流定义，例如 `SKILL.md`
  - 会话启动及上下文压缩后的引导钩子
  - 可组合的 Skills 技能系统
  - Git worktree、分支、提交、PR 和分支收尾流程

- **插件与扩展机制**
  - Claude Code、Codex、Cursor、Gemini CLI 等工具的插件市场机制
  - 各宿主提供的插件、扩展、包管理器及会话钩子 API
  - Pi 的原生 Skills 能力及可选的子代理、任务列表配套包
  - `SessionStart` 等启动时注入机制，用于自动加载 `using-superpowers`

- **辅助脚本与配置**
  - Shell 脚本，如 `scripts/bump-version.sh`
  - JSON 版本跟踪文件，如 `.version-bump.json`
  - 各工具的安装说明文档，如 `docs/README.kimi.md`、`docs/README.opencode.md`

- **测试体系**
  - `superpowers-evals` 的 `drill` 行为评测框架
  - 插件基础设施自动化测试
  - `run-*.sh` 测试脚本
  - npm 测试命令

- **开发理念与规范**
  - Test-Driven Development
  - Systematic over ad-hoc
  - YAGNI、DRY 与复杂度最小化
  - 验证优先、基于证据交付
  - MIT 开源许可证

</details>

---

### 2. [anthropics/skills](https://github.com/anthropics/skills)
- 📅 **创建日期**：2025-09-22  
- 🔄 **最近更新**：2026-12-07  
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

这是 Anthropic 官方维护的 **Claude Agent Skills 示例与参考仓库**，用于展示如何通过可复用的“技能（Skill）”扩展 Claude 在特定任务上的能力。

每个技能都是一个独立目录，至少包含一个 `SKILL.md` 文件，用于定义：

- 技能的 YAML 元数据；
- Claude 激活该技能后应遵循的任务说明；
- 使用示例、操作步骤和最佳实践；
- 可选的脚本及其他资源文件。

仓库中的示例覆盖多个领域，包括：

- 创意与设计：艺术、音乐、视觉设计等；
- 开发与技术：Web 应用测试、MCP 服务器生成等；
- 企业与沟通：企业文案、品牌规范、沟通流程等；
- 文档处理：Word、PDF、PowerPoint、Excel 的创建与编辑。

其中 `skills/docx`、`skills/pdf`、`skills/pptx` 和 `skills/xlsx` 实际上支撑了 Claude 的部分文档生成与编辑能力，可作为复杂生产级技能的实现参考。

仓库还提供：

- `skills/`：各类示例技能；
- `spec/`：Agent Skills 规范；
- `template/`：用于创建新技能的模板。

---

## 2. 核心功能与特点

### 可扩展的技能机制

技能会被 Claude 动态加载，使 Claude 能够按照预设、可重复的流程完成专业任务，例如：

- 按企业品牌规范创建文档；
- 使用组织内部流程分析数据；
- 自动化个人或团队日常任务；
- 针对特定软件提供更准确的操作方法。

### 简单、标准的技能结构

一个基础技能只需要创建目录并编写 `SKILL.md`：

```markdown
---
name: my-skill-name
description: A clear description of what this skill does and when to use it
---

# My Skill Name

[Claude 激活技能后需要遵循的说明]

## Examples
- 示例用法

## Guidelines
- 指导原则
```

YAML 前置元数据必须包含：

- `name`：唯一技能名称，使用小写字母和连字符；
- `description`：完整说明技能的功能及适用场景。

正文则包含具体指令、示例和准则。

### 完整的生产级文档技能

仓库包含以下文档技能：

- `skills/docx`
- `skills/pdf`
- `skills/pptx`
- `skills/xlsx`

这些技能不仅用于演示，还被 Claude 的文件创建与编辑能力实际使用，展示了较复杂技能的目录组织、指令设计和资源组织方式。

### 多环境使用方式

#### Claude Code

可将仓库注册为 Claude Code 插件市场：

```text
/plugin marketplace add anthropics/skills
```

之后可以浏览并安装：

- `document-skills`
- `example-skills`

也可以直接安装：

```text
/plugin install document-skills@anthropic-agent-skills
/plugin install example-skills@anthropic-agent-skills
```

安装后，只需在提示词中提及相应技能即可调用，例如要求 Claude 使用 PDF 技能提取 PDF 表单字段。

#### Claude.ai

示例技能已面向 Claude.ai 的付费计划开放；用户也可以按照官方说明上传自定义技能。

#### Claude API

Claude API 支持：

- 使用 Anthropic 预构建技能；
- 上传自定义技能；
- 通过 Skills API 集成到应用工作流中。

### 规范与模板支持

仓库同时提供 Agent Skills 规范和技能模板，降低了创建自定义技能的学习成本，也便于开发者参考一致的实现模式。

### 开放源码与生态合作

- 仓库中的许多技能采用 Apache 2.0 许可证；
- 文档创建与编辑技能同样以 Apache 2.0 许可证开放；
- README 还展示了 Notion 等合作伙伴提供的扩展技能，说明该技能生态可与第三方软件和厂商能力结合。

### 演示与安全提示

README 明确指出，这些技能主要用于演示和教育。Claude 实际执行时的行为可能与示例存在差异，因此用于关键业务前应在自身环境中充分测试。

---

## 3. 技术栈

### 核心技术与标准

- **Claude Agent Skills / Agent Skills 标准**：技能目录、元数据和指令组织所遵循的核心规范；
- **Claude Skills API**：用于在 Anthropic API 中预加载或上传技能；
- **Claude Code Plugin Marketplace 与插件机制**：用于浏览、安装和调用技能；
- **Claude.ai**：技能的直接使用平台之一。

### 技能实现格式

- **Markdown**：使用 `SKILL.md` 编写任务说明、示例和指导原则；
- **YAML Front Matter**：保存 `name`、`description` 等结构化元数据；
- **独立目录结构**：每个技能自包含，可附带脚本和资源文件；
- **插件式打包**：技能可被组织成 `document-skills` 和 `example-skills` 等插件集合。

### 文档与工具支持

仓库中的文档技能面向以下文件格式：

- DOCX
- PDF
- PPTX
- XLSX

这些格式代表技能能够调用或编排文档创建、编辑、解析和提取流程，但 README 没有列出其底层使用的具体语言或第三方库。

### 许可与语言情况

- 多数示例技能以及文档技能采用 **Apache 2.0**；
- README 没有明确指定仓库的统一编程语言或开发框架；
- 从公开内容看，项目的核心实现形式主要是 **Markdown 指令文件、YAML 元数据、资源与脚本的组合**，而不是单一的传统应用框架。

</details>

---

### 3. [sherlock-project/sherlock](https://github.com/sherlock-project/sherlock)
- 📅 **创建日期**：2018-12-24  
- 🔄 **最近更新**：2026-12-07  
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

Sherlock 是一个命令行用户名搜索工具（OSINT 工具），用于根据一个或多个用户名，在 **400 多个社交网络和网站**中查找可能属于同一用户的账号。

主要用途包括：

- 检查单个用户名：`sherlock user123`
- 批量检查多个用户名：`sherlock user1 user2 user3`
- 查找使用相同或相似用户名的账号；可使用 `{?}` 通配形式，将通配位置分别替换为 `_`、`-`、`.`
- 将检测结果保存到本地文件
- 当前 README 展示的版本为 **0.16.0**

项目由 Siddharth Dushantha 创建，采用 **MIT License**。

## 2. 关键功能

### 搜索与查询控制

- 支持一个或多个用户名。
- 可通过重复使用 `--site` 将搜索限制到指定网站。
- 可选择是否包含默认列表中的 NSFW 网站：`--nsfw`。
- 可忽略上游数据中的排除规则：`--ignore-exclusions`，但可能增加误报。
- 支持本地站点数据：`--local`，强制使用本地 `data.json`。
- 支持从本地或在线 JSON 文件加载数据：`--json`；同时接受上游 PR 编号作为数据来源。
- 可设置请求超时时间，默认 **60 秒**。
- 支持 HTTP/SOCKS5 等代理连接：`--proxy`，例如 `socks5://127.0.0.1:1080`。

### 结果输出

- 默认按用户名生成独立文本文件，例如 `user123.txt`。
- 多用户名搜索可通过 `--folderoutput` 指定统一输出目录。
- 单个用户名可通过 `--output` 指定结果文件。
- 支持额外生成：
  - 文本文件：`--txt`
  - CSV 文件：`--csv`
  - Microsoft Excel XLSX 文件：`--xlsx`
- `--print-found`：仅输出已找到账号的网站。
- `--print-all`：同时输出未找到账号的网站。
- `--no-color`：关闭终端彩色输出。
- `--browse`：使用默认浏览器打开全部搜索结果。

### 调试与诊断

- `--verbose` / `--debug`：显示额外调试信息和运行指标。
- `--dump-response`：将 HTTP 响应输出到标准输出，便于定位目标网站响应问题。
- `--version`：显示版本信息及依赖信息。
- `--help`：提供完整命令帮助。

### 安装与分发

官方 README 列出的安装方式包括：

- `pipx install sherlock-project`
- 使用 `pip` 或 `uv` 安装
- Docker：
  ```bash
  docker run -it --rm sherlock/sherlock
  ```
- Fedora/DNF：
  ```bash
  dnf install sherlock-project
  ```

此外，Debian、Ubuntu、Homebrew、Kali 和 BlackArch 提供社区维护的软件包，但这些渠道并非由 Sherlock Project 官方直接维护。

**兼容性警告：**面向 ParrotOS 和 Ubuntu 24.04 的第三方软件包目前被标记为不可用；这些系统建议改用 `uv`、`pipx`、`pip` 或 Docker。

## 3. 技术栈

- **核心语言：Python**  
  项目以 Python 包 `sherlock-project` 的形式发布，并通过 `pip`、`pipx`、`uv` 等 Python 工具安装。
- **交互形式：命令行 CLI**  
  提供可执行命令 `sherlock`，支持单/多参数、站点过滤、代理、超时、调试和多种输出选项。
- **数据来源：JSON**  
  站点信息可来自本地 `data.json`、在线 JSON 文件或上游 PR 编号。
- **网络能力：HTTP 请求与代理支持**  
  可配置请求超时及 SOCKS5 等代理，并提供原始 HTTP 响应转储用于调试。
- **结果格式：TXT、CSV、XLSX**  
  同时支持终端展示、文本记录、逗号分隔表格和 Excel 工作簿。
- **打包与部署：PyPI、Docker、DNF及社区系统包**  
  支持容器化运行，也覆盖 Fedora、Debian、Ubuntu、Homebrew、Kali、BlackArch 等发行版或平台。
- **许可协议：MIT License**  
  README 未列出具体使用的 Python Web/并发框架或完整依赖清单。

</details>

---

### 4. [unslothai/unsloth](https://github.com/unslothai/unsloth)
- 📅 **创建日期**：2023-11-29  
- 🔄 **最近更新**：2026-12-07  
- ⭐ **Stars**：57,727（日 +0｜周 +0｜月 +0）  
- 📝 **描述**：Local UI to run and train LLMs and diffusion models. Supports GGUF, MLX, Qwen4, DeepSeek-V4.1, MiniMax-H3, Gemma 4, FLUX and more.  

<details>
<summary><b>📈 Star 与 Commit 历史趋势</b></summary>

![unsloth Star and Commit Trend](charts/unslothai_unsloth_trend.png)

> *橙色：累计 Stars｜蓝色：累计 Commits（次 Y 轴）*

</details>

<details>
<summary><b>📄 README 摘要</b></summary>

## 1. 项目用途

Unsloth 是一个面向本地 AI 开发的完整平台，用于在本地运行、微调、训练和部署各类模型，并将本地模型接入智能体、外部服务及业务系统。

项目提供三种使用形态：

- **Unsloth Desktop**：原生桌面应用，README 将其定位为首个可同时运行和训练模型的桌面应用，也是推荐入口。
- **Unsloth Studio**：本地启动的 Web UI，可通过浏览器完成模型运行、数据集构建、训练和部署。
- **Unsloth Core**：基于代码和命令行的 Python 版本，适合集成到开发、自动化或服务器工作流中。

其核心目标包括：

- 在消费级或专业硬件上高效运行大语言模型及多模态模型。
- 提供更节省显存、速度更快的微调与强化学习能力。
- 让 Claude Code、Codex、MCP 等智能体直接使用本地模型。
- 通过 OpenAI 兼容 API、局域网或安全 HTTPS 向其他设备和应用提供模型服务。
- 完成从数据准备、训练、量化、导出到部署的完整流程。

## 2. 核心功能

### 模型运行与训练

- 支持运行和训练：
  - LLM
  - MLX 模型
  - GGUF 模型
  - 扩散模型
  - 决策模型
  - Embedding 模型
  - 音频及 TTS 模型
  - 图像、视频和多模态模型
- README 列出的模型包括 Qwen4、Qwen3.8、GLM-5.3-Flash、Kimi K3、DeepSeek-V4、Gemma 4、Qwen-Image-2.1、MiniMax-H3 等。
- 支持 NVFP4、FP8 等低精度或量化格式。

### 智能体、工具调用与计算机操作

- 可将本地模型接入：
  - Claude Code
  - OpenAI Codex
  - Visual Studio Code
  - MCP
  - DeepSeek Harness
  - OpenCode
  - Hermes Agent、Pi、OpenClaw 等
- 支持工具调用和代码执行。
- 模型可操作桌面应用、编辑本地文件或网站、填写表单以及读取 PDF。
- 沙箱机制可限制模型执行命令时能够访问的文件范围。
- **Unsloth Start** 可用一条命令将指定智能体连接到本地模型，例如：
  ```bash
  unsloth start claude --model unsloth/Qwen4-35B-A3B-GGUF:UD-IQ4_XS
  ```

### 搜索、RAG 与上下文管理

- 支持私有且不限次数的网页搜索。
- 支持深度研究和 RAG。
- 提供自动上下文压缩，可在上下文窗口达到限制时滚动压缩历史内容。
- 可接入 ChatGPT/Codex 订阅、Claude 以及多种云模型提供商。

### 训练与强化学习

- 支持微调 LLM、扩散模型、决策模型、TTS 和 Embedding 模型。
- 完整覆盖：
  - LoRA
  - QLoRA
  - 全参数微调
  - 预训练
  - 强化学习
  - GRPO、GSPO
  - DPO
  - FP8 训练
- README 宣称，相比常规方式可实现约 **2 倍训练速度提升、70% 显存减少且无精度损失**；这属于项目方给出的性能指标。
- Data Recipes 可从 PDF、CSV、DOCX 等文件构建训练数据集。

### 导出与部署

- 支持将训练后的模型导出或部署为：
  - GGUF
  - NVFP4
  - FP8
  - 其他量化及模型格式
- 可通过 OpenAI 兼容 API 对外提供模型服务。
- 支持局域网访问。
- 支持通过免费的 Cloudflare HTTPS 链接进行全球远程访问。
- 支持使用自有 TLS 证书，以及 Cloudflare Named Tunnel、nginx、Caddy 等反向代理方案。
- 暴露服务时支持管理员密码、无交互密码启动、密码重置和允许访问的域名白名单。

### 跨平台与硬件支持

- 操作系统：
  - Windows x64、ARM64
  - macOS
  - Linux、Ubuntu
  - WSL
- 计算硬件：
  - NVIDIA GPU
  - AMD GPU/ROCm
  - Intel GPU/NPU
  - CPU
  - 多 GPU
  - Vulkan 后端
- 还提供针对 DGX Spark、Blackwell 等新硬件的专项指南。

### 安装与使用方式

- 原生桌面安装包：
  - Windows `.exe`
  - macOS `.dmg`
  - Ubuntu `.deb`
  - Linux `.AppImage`
- 脚本安装：
  - macOS、Linux、WSL 使用 `install.sh`
  - Windows 使用 `install.ps1`
- 包管理器：
  - Homebrew Cask
  - Winget
- 容器：
  - Docker Hub 上的 `unsloth/unsloth`
  - Notebook 专用 `unsloth/unsloth:core`
  - AMD 专用 `unsloth/unsloth-rocm`
- 代码安装：
  - 使用 `uv` 创建 Python 虚拟环境
  - 通过 `uv pip install unsloth` 安装 Core
- 高级安装：
  - 可从 GitHub `main` 分支构建开发版或 Nightly 版
  - 支持自定义安装目录、PyTorch 软件源、隔离缓存、回滚策略及 npm 镜像

### 远程与运行参数

- Desktop 本地 HTTP 端口默认使用 `8888`，可通过 `UNSLOTH_DESKTOP_PORT` 修改。
- Studio、LAN 和 Desktop 使用相互独立的端口。
- 支持绑定指定主机和端口、限制 CPU 线程数、自定义证书及代理域名。
- 对外开放时，服务端工具默认启用，因此官方建议仔细管理密码，必要时使用 `--disable-tools`。

### 免费 Notebook

- 提供适用于 Colab、Kaggle 和 Jupyter 的免费训练 Notebook。
- 覆盖视觉语言模型、GRPO/GSPO 强化学习、TTS、Embedding、决策模型及多种模型微调任务。
- Notebook 表格中给出的示例普遍宣称可提升约 1.5～2 倍速度，并减少约 20%～80% 内存或显存使用。

## 3. 技术栈

| 技术层 | README 中明确使用的技术 |
|---|---|
| 核心语言 | **Python**；推荐 Python 3.13，也支持通过环境变量固定为 3.12 |
| Python 环境与包管理 | **uv**、虚拟环境、`uv pip`、pip |
| 深度学习框架 | **PyTorch**、**torchao**，安装时支持 `--torch-backend=auto` 自动选择后端 |
| 训练技术 | LoRA、QLoRA、全参数微调、预训练、RL、GRPO、GSPO、DPO、FP8 |
| 推理运行时 | **llama.cpp**、Apple **MLX** |
| 模型及量化格式 | GGUF、NVFP4、FP8，以及 LLM、扩散、决策、Embedding、TTS、多模态模型 |
| 硬件后端 | NVIDIA **CUDA**、AMD **ROCm**、**Vulkan**、纯 CPU、多 GPU；Intel/NPU 也有专门支持路径 |
| 服务接口 | **OpenAI 兼容 API**、MCP、HTTP/HTTPS、本地 LAN 服务 |
| 远程接入 | **Cloudflare Tunnel/HTTPS**、TLS 自签名或自有证书、nginx、Caddy、cloudflared |
| Web 界面 | Unsloth Studio；前端构建流程使用 **npm**，但 README 未明确具体前端框架 |
| 桌面应用 | 原生安装包形式发布，但 README 未说明具体桌面壳或 GUI 框架 |
| 容器化 | **Docker**、Docker Hub、NVIDIA Container Toolkit、AMD ROCm 镜像 |
| 部署与打包 | Shell/PowerShell 安装脚本、Homebrew Cask、Winget、GitHub Releases |
| Notebook 与数据生态 | Jupyter、Colab、Kaggle、Hugging Face 缓存；可处理 PDF、CSV、DOCX 等数据集 |
| 外部工具集成 | Claude Code、OpenAI Codex、Visual Studio Code、MCP、Claude、ChatGPT/Codex 订阅及云提供商 |

总体而言，Unsloth 不是单一模型或推理框架，而是一个以 **Python + PyTorch** 为训练核心、以 **llama.cpp/MLX** 为推理支撑，并结合 **Web UI、原生桌面端、OpenAI 兼容 API、智能体工具链和多种部署方式**的本地 AI 开发平台。README 没有披露 Studio 的具体前端框架、Desktop 的桌面壳技术、数据库方案或服务编排组件。

</details>

---

### 5. [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)
- 📅 **创建日期**：2026-01-23  
- 🔄 **最近更新**：2026-12-07  
- ⭐ **Stars**：49,649（日 +0｜周 +0｜月 +0）  
- 📝 **描述**：The #1 agentic social search engine. AI agent skill that researches any topic across Reddit, X, YouTube, TikTok, HN, Polymarket & 15+ sources.  

<details>
<summary><b>📈 Star 与 Commit 历史趋势</b></summary>

![last30days-skill Star and Commit Trend](charts/mvanhorn_last30days-skill_trend.png)

> *橙色：累计 Stars｜蓝色：累计 Commits（次 Y 轴）*

</details>

<details>
<summary><b>📄 README 摘要</b></summary>

## 1. 项目是做什么的

`/last30days` 是一个面向 AI 编程助手和 Agent Skills 宿主的研究型技能/插件。它针对人物、公司、产品、话题或竞品，**并行搜索最近 30 天内的网络信息**，再由 AI Agent 进行综合判断，最终生成一份结构化简报。

它的核心差异不是“再做一个搜索引擎”，而是：

- 不以 SEO 或编辑推荐为主要排序依据，而以真实用户的参与度为依据，例如 Reddit/X 点赞、YouTube/TikTok 播放与互动、Hacker News 积分和评论、Polymarket 真实资金支持的概率。
- 同时连接传统搜索引擎难以覆盖的多个“数据孤岛”，包括社交平台、开发者社区、新闻聚合、金融市场、预测市场、招聘页、专利和本地文件。
- 由 AI Agent 汇总跨来源证据、识别热门趋势，并输出可直接引用的观点、数据、概率变化和“隐藏信号”。

典型使用场景包括：

- 会前了解某位高管最近在做什么。
- 在公司正式发布产品前，从招聘岗位和专利申请中发现其研发方向。
- 寻找正在快速升温的话题，并生成播客或 X 长文选题。
- 对比多个 AI 工具或开源项目。
- 汇总地缘政治、热点人物、旅行景点、产品使用等近期动态。
- 从社区真实讨论中提炼有效的 AI 提示词或工作流。

项目当前 README 描述的是 **v4 管线**；运行行为的真正规范位于 `skills/last30days/SKILL.md`。

---

## 2. 关键功能

### 多来源并行搜索与社会参与度排序

支持同时检索约 30 多类来源，核心数据源包括：

| 类别 | 支持来源 |
|---|---|
| 社交与内容平台 | Reddit、X/Twitter、YouTube、TikTok、Instagram Reels、LinkedIn、Threads、Pinterest、小红书、Bluesky、Truth Social、Telegram、Digg、Meta Ads |
| 开发者与技术研究 | Hacker News、GitHub、arXiv、Techmeme、掘金、V2EX、DEV Community、DripStack |
| 市场与商业信号 | Polymarket、Yahoo Finance、StockTwits、Trustpilot、Amazon 商品与评论、公司招聘页、美国专利申请 |
| AI 综合检索 | Perplexity Agent API、Search API、Deep Research，并可用 OpenRouter Sonar 作为回退 |
| 本地与普通网页 | 本地 Markdown/文本/PDF，以及 Web 编辑报道 |

其中 Web 新闻只是众多信号之一，不会压过社区的真实反馈。

### 默认可用、按需解锁

项目强调“零配置”：

- Reddit、Hacker News、Polymarket、GitHub 可立即使用。
- 查询公司时，招聘页和专利信号也可自动启用。
- 首次运行设置向导可在约 30 秒内解锁 X、YouTube、TikTok、arXiv、Techmeme 等来源。
- 用户可以自带 API Key、访问令牌和浏览器登录会话。

部分来源需要显式启用，例如：

- `--search xhs`
- `--search juejin`
- `--search v2ex`
- `--search devto`
- `--search dripstack`
- `--hiring-signals`
- `--search jobs`
- `--corpus`
- `INCLUDE_SOURCES=...`
- `LAST30DAYS_CORPUS_DIRS=...`

因此，实际可用来源取决于主题、凭据、本机工具和是否选择加入。

### 按人物或实体自动消歧

系统能够理解用户所指的实体，例如：

- “Apple”会同时关联公司官网、股票代码和公司信息。
- 人物查询会聚合其社交发言、GitHub 提交、PR 活跃度、播客或视频文字稿等内容。
- 可通过 GitHub 实时星标、PR 数量、合并率等信息建立更完整的人物画像。

### v4“秘密信号”

这是 v4 的重点能力：

- **专利秘密信号（Patent Secret Signals）**：读取公司当月美国专利申请，仅标记与公司既有业务不符、或描述尚未发布功能的申请。
- **招聘页秘密信号（Jobs Page Secret Signals）**：读取公司自己的招聘页面，识别暴露新产品、新团队或未公开方向的职位。
- 这些信号用于推断公司“正在构建什么”，早于正式公告或产品发布。

### 丰富的报告输出

报告不只提供链接列表，还包含：

- Reddit、X、YouTube、TikTok、Instagram 等来源的代表性原话。
- 视频中的可引用语句，以及必要时的翻译。
- 每条观点所对应的故事或主题。
- Polymarket 概率及概率在时间窗口内的变化幅度。
- 上市公司 30 天涨跌幅、相对标普 500 的表现和最大单日波动。
- GitHub PR 速度、星标、发布说明等实时技术信号。
- 对竞品给出架构、记忆机制、安全性、适用场景等并排对比。

### 趋势发现模式

当用户询问“什么正在 AI 领域爆发”等问题时，会进入发现模式：

1. 扫描 Reddit 分类列表、Hacker News 首页/最佳榜、Digg 故事以及已认证的 X。
2. AI Agent 判断候选项的名称有效性、垃圾内容和可报道性。
3. 按增长速度排序输出约 5～10 个热点。
4. 每个结果附跨来源数据、热度标签和可直接执行的 `/last30days "<topic>"` 命令。
5. 同时生成播客或 X 文章的切入角度。

### 本地语料检索

支持搜索：

- 本地 Markdown 和文本文件。
- 通过 `pdftotext` 转换后的 PDF。
- 可指定多个语料目录，便于把私有资料与公开网络信号结合。

### 多种安装和更新方式

- **Claude Code**：通过插件市场安装，可自动更新，推荐方式。
- **Codex、Cursor、Copilot、Gemini CLI 等 50 多种 Agent Skills 宿主**：通过 `npx skills add ... -g` 全局安装。
- **Grok**：支持原生 Grok 插件和 Grok Bot 市场。
- **claude.ai**：上传 `.skill` 文件。
- **Claude Desktop**：安装对应平台的 `.mcpb` 扩展包。
- **OpenClaw**：通过 ClawHub 安装和更新。

Claude Code 的插件方式与 `npx skills` 方式可以共存，但会在 `/last30days` 命令列表中显示两个入口，因此通常应只保留一种安装方式。

### 预检与可观测性

核心脚本提供 `--preflight` 模式，可以在正式研究前查看：

- 配置来自哪里。
- 计划使用哪些浏览器 Cookie。
- 准备写入哪些文件。
- 当前环境中哪些来源和工具可用。

---

## 3. 技术栈

README 没有展示完整的传统前后端工程结构；该项目本质上是一个**由宿主 Agent 驱动的技能与多来源连接器集合**，而不是独立 Web 应用。

| 层面 | 技术与组件 |
|---|---|
| 技能定义 | Markdown 格式的 Agent Skill，核心规范位于 `skills/last30days/SKILL.md`，命令入口为 `/last30days` |
| 核心脚本 | README 明确展示 Python 3 执行脚本：`skills/last30days/scripts/last30days.py`，可执行预检和研究流程 |
| AI 执行层 | 使用宿主提供的 AI Agent 作为“评审员”和综合器；未绑定单一模型厂商，可运行在 Claude Code、Grok、Codex、Cursor、Gemini CLI 等环境中 |
| 数据获取 | 组合使用公开 REST API、需认证 API、命令行工具、浏览器 Cookie/登录会话以及 MCP/浏览器插件 |
| 外部 CLI | `digg-pp-cli`、`arxiv-pp-cli`、`techmeme-pp-cli`、`yahoo-finance-pp-cli`、`trustpilot-pp-cli`、Bright Data CLI 等 |
| MCP/浏览器集成 | 支持 `x-mcp` 浏览器插件和本地 `xiaohongshu-mcp` 服务，用于小红书等需要浏览器会话的来源 |
| AI 搜索服务 | Perplexity Agent API、Search API、Deep Research，以及 OpenRouter Sonar 回退 |
| 本地数据处理 | Markdown、纯文本和 PDF；PDF 依赖系统中的 `pdftotext` |
| 配置与认证 | 环境变量、API Key、访问令牌和浏览器会话；示例包括 `TRUTHSOCIAL_TOKEN`、`SCRAPECREATORS_API_KEY`、`INCLUDE_SOURCES`、`LAST30DAYS_CORPUS_DIRS` |
| Node.js 工具链 | 使用 npm/npx 运行 Agent Skills 安装器 `skills`；Node.js 主要承担安装和分发工具角色 |
| 分发格式 | Claude 插件市场、Grok `.grok-plugin/` 清单、通用 Agent Skills、Claude `.skill` 包、Claude Desktop `.mcpb` 包、ClawHub 包 |
| 部署形态 | 以本地 CLI、插件和技能为主；README 未显示独立前端、服务端框架、数据库或云端部署要求 |

总体而言，其技术路线可以概括为：

**Python 编排与预检脚本 + Markdown Agent Skill + 宿主大模型 Agent + 多平台 API/CLI/MCP/浏览器会话 + 本地文本与 PDF 检索。**

</details>

---

### 6. [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp)
- 📅 **创建日期**：2025-09-11  
- 🔄 **最近更新**：2026-12-07  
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

`chrome-devtools-mcp`（Chrome DevTools for agents）是一套面向 AI 编程代理的浏览器自动化与调试工具。它提供两种使用方式：

- **MCP 服务器**：接入 Antigravity、Claude、Cursor、Copilot、VS Code、Gemini CLI 等 MCP 客户端。
- **CLI**：通过 `chrome-devtools` 命令直接在终端中控制 Chrome。

其核心用途是让 AI 代理能够操作并检查一个**实时 Chrome 浏览器**，从而完成：

- 页面自动化操作，如导航、点击、输入和截图。
- 网络请求与浏览器控制台分析。
- 页面性能采集、Trace 录制与性能诊断。
- Cookie、会话、认证、可访问性、内存泄漏等问题排查。
- Largest Contentful Paint（LCP）等专项优化。
- 将浏览器能力封装为独立浏览器子代理，集成到其他代理产品中。

浏览器采用**按需启动**机制：仅连接 MCP 服务器不会打开 Chrome；代理调用需要浏览器实例的工具时，服务器才会自动启动浏览器。

典型 MCP 配置为：

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": ["-y", "chrome-devtools-mcp@latest"]
    }
  }
}
```

也可以通过 CLI 独立使用：

```sh
chrome-devtools navigate_page 1 --url "https://developers.chrome.com"
chrome-devtools take_screenshot 1 --filePath screenshot.png
chrome-devtools stop
```

## 2. 核心功能

### 浏览器自动化

- 基于 **Puppeteer** 驱动 Chrome。
- 支持导航、页面交互、截图等常见浏览器任务。
- 自动等待操作结果，减少因页面尚未就绪导致的自动化失败。
- 支持无头模式、隔离环境、精简工具集等运行方式。

### 高级调试

- 检查和分析网络请求。
- 读取 Chrome 控制台消息。
- 显示经过 Source Map 映射的堆栈信息，便于定位原始源码。
- 排查 Cookie、会话、身份认证和连接问题。
- 支持审计并修复页面的可访问性问题。
- 支持查找和修复内存泄漏。

### 性能分析

- 使用 Chrome DevTools 录制性能 Trace。
- 提取可执行的性能诊断信息。
- 可将实验室性能数据与真实用户数据结合；性能工具可能把 Trace URL 发送到 Google CrUX API。
- 可使用 `--no-performance-crux` 禁用 CrUX 真实用户体验数据查询。
- 提供专门的 LCP 调试与优化能力。

### MCP 工具与 CLI

- MCP 服务器向代理暴露完整的 Chrome DevTools 能力。
- CLI 支持从终端直接执行浏览器操作，也可用于编写 Shell 脚本。
- `--slim` 参数可仅暴露适合基础浏览器任务的精简工具集。
- 提供并发会话、持久化用户数据目录、自定义浏览器路径等高级配置。
- 支持连接已经运行的 Chrome，而不是每次启动新实例。
- 支持通过 `--executablePath` 使用自定义或非标准位置的浏览器。
- 支持在自动化会话中启用 Chrome 内置 AI API，并可进行 Android 调试。

### 代理 Skills

项目附带一组面向代理的技能说明，涵盖：

- `chrome-devtools`：使用 MCP 工具调试和自动化页面。
- `chrome-devtools-cli`：使用 CLI 并编写 Shell 脚本。
- `a11y-debugging`：可访问性审计与修复。
- `cookie-debugging`：Cookie、会话和认证调试。
- `debug-optimize-lcp`：LCP 调试与优化。
- `memory-leak-debugging`：内存泄漏排查。
- `troubleshooting`：排查 MCP 与 Chrome 之间的连接问题。

Skills 可通过 Claude Code、Codex、Copilot/VS Code、Gemini CLI 的插件机制安装，也可手动复制到代理的技能目录。升级 MCP 服务器或 CLI 后应同步更新 Skills，避免代理继续使用已变化的工具名称或参数。

### 隐私、支持范围与遥测

- MCP 客户端能够读取、检查和修改浏览器实例中的内容，因此不应向 MCP 客户端暴露敏感或个人信息。
- 官方仅支持 Google Chrome 和 Chrome for Testing；其他 Chromium 浏览器可能可用，但没有保证。
- Google 默认收集工具调用成功率、延迟和环境信息等使用统计，可通过以下方式关闭：
  - `--no-usage-statistics`
  - `CHROME_DEVTOOLS_MCP_NO_USAGE_STATISTICS` 环境变量
  - `CI` 环境变量
- 工具遥测与 Chrome 浏览器自身的统计相互独立。
- 默认会定期检查 npm 上的新版本；可设置 `CHROME_DEVTOOLS_MCP_NO_UPDATE_CHECKS` 禁用。
- 每次 MCP 或 CLI 更新后都需要同步更新 Skills。

### 运行要求

- Node.js LTS。
- 当前稳定版或更高版本的 Chrome。
- npm。

## 3. 技术栈

| 类别 | 技术与用途 |
|---|---|
| 包管理与运行 | npm、npx，全局 CLI 安装，npm 包 `chrome-devtools-mcp` |
| 运行环境 | Node.js LTS |
| AI 集成协议 | Model Context Protocol（MCP），以 MCP Server 形式提供工具 |
| 浏览器 | Google Chrome、Chrome for Testing；其他 Chromium 浏览器仅属非正式支持 |
| 浏览器自动化 | Puppeteer，负责页面操作与自动等待 |
| 调试与性能 | Chrome DevTools、DevTools Frontend、Chrome Trace |
| 通信能力 | 支持 WebSocket 连接配置，可连接现有 Chrome 实例 |
| 性能数据 | Chrome User Experience Report（CrUX）API，提供真实用户体验数据 |
| 命令行接口 | `chrome-devtools` CLI，可供人工或代理直接执行命令 |
| 代理集成 | MCP 客户端配置、代理插件机制、可手动安装的 Skills |
| 官方集成示例 | Claude Code、Codex、Copilot、VS Code、Gemini CLI；另提供 Gemini CLI 浏览器子代理参考实现 |

README 未明确说明项目核心代码所使用的实现语言，因此不能仅依据所给内容确认其具体语言或 UI 框架。

</details>

---

### 7. [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis)
- 📅 **创建日期**：2026-01-10  
- 🔄 **最近更新**：2026-12-07  
- ⭐ **Stars**：44,501（日 +0｜周 +0｜月 +0）  
- 📝 **描述**：LLM 驱动的多市场股票智能分析系统：多源行情、实时新闻、决策看板与自动推送，支持零成本定时运行。  LLM-powered multi-market stock analysis system with multi-source market data, real-time news, decision dashboard, automated notifications, and cost-free scheduled runs.  

<details>
<summary><b>📈 Star 与 Commit 历史趋势</b></summary>

![daily_stock_analysis Star and Commit Trend](charts/ZhuLinsen_daily_stock_analysis_trend.png)

> *橙色：累计 Stars｜蓝色：累计 Commits（次 Y 轴）*

</details>

<details>
<summary><b>📄 README 摘要</b></summary>

## 1. 项目是做什么的

这是一个基于 AI 大模型的开源股票智能分析系统，主要面向自选股研究和日常决策支持：

- **覆盖多个市场**：支持 A 股、港股、美股、日股、韩股、台股、澳股（ASX）以及 ETF。
- **自动汇总市场信息**：聚合行情、K 线、技术指标、新闻、公告、基本面及其他报告辅助数据。
- **生成结构化决策报告**：由大模型综合数据，输出核心结论、综合评分、趋势判断、买卖参考点位、风险警报、利好催化因素和操作检查清单。
- **提供每日决策仪表盘**：自动汇总各股票结论，并推送到企业微信、飞书、Telegram、Discord、Slack 或邮箱。
- **支持大盘复盘**：展示主要指数、市场涨跌家数、涨跌停数量以及领涨和领跌板块。
- **提供多种使用形态**：
  - GitHub Actions 定时任务，无需服务器；
  - 本地 Python、Docker 或 FastAPI 服务；
  - Web/桌面工作台；
  - 命令行手动分析；
  - Agent 插件、HTTP 接口和只读 MCP 服务。
- **可用于研究辅助和交易纪律管理**，但项目明确声明不构成投资建议，也不直接连接券商执行交易。

## 2. 关键功能

### AI 决策与报告生成

- 为每只股票生成独立分析结论、评分和趋势方向。
- 汇总技术面、资金面、新闻舆情、业绩预期、公司公告及事件催化。
- 输出买入、观望、卖出等分类，以及参考买卖点位。
- 提供风险警报、利好催化、操作检查清单和完整 Markdown 报告。
- 支持调试模式、预演模式、强制运行和断点续传等工作模式。

### 多市场数据聚合

- 提供实时或历史行情、K 线、技术指标、新闻、公告和基本面数据。
- 支持按市场配置不同数据源，并提供数据源优先级及故障降级机制。
- 默认提供 AkShare、Baostock、YFinance 等免费数据源，可零配置运行。
- 可通过 Token 型或商业数据源提高批量分析和长期定时任务的稳定性。

### Web 与桌面工作台

- 手动发起股票分析并查看实时任务进度。
- 浏览、搜索和复制历史报告及完整 Markdown 内容。
- 提供回测、持仓管理、配置管理和浅色/深色主题。
- 支持 Web-only 运行或 WebUI 与分析服务同时运行，默认访问地址为 `http://127.0.0.1:8000`。

### Agent 策略问股

- 在 Web `/chat` 页面中通过自然语言进行多轮问股。
- 内置约 20 种策略，包括均线金叉、缠论、波浪理论、多头趋势、热点题材、事件驱动、成长质量、预期重估、量化因子等。
- 可调用实时行情、K 线、技术指标、新闻和风险信息。
- 支持会话导出、将结果发送到通知渠道、后台执行。
- 支持自定义策略文件和多 Agent 编排，后者属于实验性能力。
- 可通过 `AGENT_MODE=false` 显式关闭 Agent 模式。

### 智能导入与股票补全

- 支持通过图片、CSV、Excel 和剪贴板导入股票列表。
- 支持股票代码、中文名称、拼音和别名自动补全。
- 可导入普通股票及显式登记的指数代码。

### 自动化调度

- GitHub Actions 默认在**工作日北京时间 18:00**执行，也可手动触发。
- 默认跳过 A 股、港股和美股等市场的非交易日。
- 支持本地定时任务、Docker 部署和 FastAPI 常驻服务。
- 可使用命令行执行普通分析、市场复盘、定时调度或仅启动服务。

### 多渠道通知

- 企业微信机器人。
- 飞书机器人。
- Telegram Bot。
- Discord Webhook。
- Slack Bot。
- 邮件推送。
- 支持 Webhook 签名校验、分组邮件以及 Markdown 转图片等扩展配置。

### Agent 与外部系统集成

- 提供通用 Agent 市场配置 `.agents/plugins/marketplace.json` 和 `plugin/` 插件目录。
- 支持安装到 Codex、Claude Code；也可从本地 Git 检出目录安装。
- `stock_analyzer` 技能复用已部署的 DSA 检出或正在运行的 DSA 服务。
- 提供 OpenClaw、Grok Bot 等 HTTP 集成方式。
- 可选提供只读 MCP stdio 服务，适合需要结构化读取分析结果的 Agent 场景。

### 运维与可维护性

- 内置 GitHub Actions CI。
- 提供 Windows 本地安装、依赖路径过长等常见问题的排障说明。
- 提供桌面客户端打包、完整配置、部署、数据源和 API 行为等文档。
- 使用 MIT 许可证。

## 3. 技术栈

| 技术层 | 技术与组件 |
|---|---|
| 核心语言与运行时 | **Python 3.10+**，通过 `requirements.txt` 安装依赖，以 `main.py` 作为主要入口 |
| Web/API | **FastAPI** 服务；提供 Web 工作台、REST/API 交互，以及可选的只读 MCP stdio 服务 |
| 前端形态 | Web 工作台和可打包的桌面客户端；README 未明确披露具体前端框架 |
| 任务调度 | GitHub Actions、本地定时任务、FastAPI 常驻服务、云服务器部署 |
| 容器化 | **Docker**，支持容器化部署 |
| AI 模型 | Modelflare、x6.ai、Google Gemini、OpenAI 兼容接口、DeepSeek、通义千问、Anthropic Claude、Ollama 本地模型等 |
| 模型路由 | 支持多模型渠道、OpenAI 兼容中转地址、自定义模型 ID，以及 x6.ai 等渠道式配置 |
| A 股及通用行情 | TickPlus、AkShare、Tushare、Pytdx、Baostock |
| 海外行情 | YFinance、Longbridge |
| 新闻与搜索 | SerpAPI、Tavily、博查 Bocha、Brave Search、MiniMax、SearXNG |
| 社交舆情 | Stock Sentiment API，可获取 Reddit、X、Polymarket 舆情，主要面向美股且为可选能力 |
| 通知集成 | 企业微信、飞书、Telegram、Discord、Slack、SMTP 邮件 |
| Agent 集成 | Agent 插件市场、`stock_analyzer` Skill、Codex、Claude Code、OpenClaw、Grok Bot、可选 MCP |
| 工程与发布 | GitHub Actions CI、GitHub Secrets、环境变量配置、Docker 镜像、MIT License |

</details>

---

### 8. [p-e-w/heretic](https://github.com/p-e-w/heretic)
- 📅 **创建日期**：2025-09-21  
- 🔄 **最近更新**：2026-12-07  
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

**Heretic** 是一个用于在本地硬件上**免训练修改大语言模型行为**的工具。它不进行昂贵的模型训练，而是通过数学变换、对比示例提示和可配置评分函数，直接调整模型参数，从而定向改变模型的输出倾向。

默认功能是**移除审查、抑制拒答**，此外还可用于：

- 减少模板化、低质量回答（slop）
- 降低迎合性（sycophancy）
- 减少幽默表达
- 调整情绪倾向
- 缩短回答长度
- 通过自定义评分器实现其他行为目标

项目强调易用性：用户不需要理解模型内部机制，安装后通常只需数秒即可开始处理第一个模型。其目标是在游戏级电脑上也能完成原本通常需要大型计算集群才能进行的模型行为修改。

> **项目状态：** README 首行明确说明仓库已经归档。后续维护状态、归档原因及替代方案应参考 GitHub Issue #601。

---

## 2. 关键功能

### 核心工作流程

Heretic 将整个过程抽象为三个可组合部分：

1. **Modifier（修改器）**：对模型权重进行具体变换。
2. **Scorer（评分器）**：衡量模型修改后的目标行为。
3. **优化器**：搜索修改器参数，使评分尽可能被最小化或最大化。

优化器采用基于 **TPE（Tree-structured Parzen Estimator）** 的 **Optuna** 实现。每次运行可同时优化多个评分目标。

### 模型修改器

目前内置两种修改器：

- **Arbitrary-Rank Ablation（ARA）**
  - 默认修改器
  - 专为 Heretic 开发
  - 用于寻找和移除模型中与目标行为相关的参数方向

- **Directional Ablation / Abliteration**
  - 经典的拒答抑制方法
  - 支持按层设置非恒定的消融权重
  - 支持：
    - Projected Abliteration
    - Norm-Preserving Biprojected Abliteration（MPOA）

虽然配置项 `modifiers` 使用复数形式，但当前一次处理运行只能启用一个修改器；未来可能支持多个。

### 可扩展评分器插件

评分器决定 Heretic 优化模型时追求什么目标。内置评分包括：

- 基于关键词的拒答率
- KL 散度

其特点包括：

- 可同时使用任意多个评分器并进行联合优化
- 可对不同评分分别指定“越大越好”或“越小越好”
- 同一个评分器可配置多个实例，每个实例使用不同参数
- 自定义评分器只需继承 `Scorer` 抽象基类并实现 `get_score`
- 插件可通过完整 Python 导入路径加载，例如：
  `fully.qualified.module.MyScorerClass`
- 也可通过文件路径和类名加载，例如：
  `path/to/plugin.py:MyScorerClass`
- 无需修改 Heretic 包源码即可使用第三方插件

### 配置系统

项目使用 TOML 配置文件，默认读取当前工作目录下的 `config.toml`，也可通过环境变量 `HERETIC_CONFIG_FILE` 指定其他路径。

内置配置预设包括：

- `config.default.toml`：移除审查、抑制拒答
- `config.noslop.toml`：减少低质量或模板化输出
- `config.nohumor.toml`：减少幽默
- `config.nosyco.toml`：降低迎合性
- `config.emotions.toml`：调整情绪倾向
- `config.terse.toml`：缩短输出

需要注意：**Heretic 1.x 的配置文件不兼容 2.x**，迁移时必须参考官方迁移指南。

### 模型兼容性与资源优化

Heretic 面向可在本地运行的模型，README 声称支持：

- 多数稠密模型
- 多种多模态模型
- 多种 MoE 架构
- 多种现代混合架构模型

通过 `bitsandbytes` 支持运行时 **4-bit 量化**：

- 在配置中设置 `quantization = "bnb_4bit"`
- 可将处理时所需显存降低到接近普通量化模型的水平
- 代价是可能产生轻微精度损失

启动时，Heretic 会自动进行系统基准测试，以确定适合当前硬件的最佳批大小。

### 自动化处理结果工作流

处理完成后，用户可以选择：

- 保存处理后的模型
- 上传到 Hugging Face
- 直接与模型聊天测试
- 运行 MMLU、GSM8K 等标准基准测试
- 组合执行上述操作

README 给出的参考性能是：在 RTX 3090 上，使用默认配置处理 `Qwen/Qwen3-4B-Instruct-2507` 约需 **30～40 分钟**。

社区已发布大量 Heretic 模型；README 引用第三方对比称，在 Qwen2.5-7B 和 Gemma 4 E4B 的消融方法对比中，Heretic 的整体表现被评为最佳或最具针对性。不过，这些属于外部评测结果，而非项目自身统一基准。

### 可复现模型与 Heretic Grimoire

Heretic 可以为处理后的模型生成复现信息。上传到 Hugging Face 时，用户可选择附带：

- `reproduce` 目录
- 面向人的复现说明
- 机器可读的 `reproduce.json` 清单

清单中记录生成模型所需的环境和参数。复现命令为：

```bash
heretic --reproduce path/to/reproduce.json
```

复现过程会：

1. 检查当前环境与原始环境是否一致
2. 指出可能影响结果的差异
3. 自动重新生成模型
4. 对权重文件计算哈希，并与清单中的值比较

只有在硬件、驱动、操作系统、PyTorch 行为及全部依赖版本完全一致时，才可能实现逐字节一致的模型。Heretic 可避免重复数小时的参数搜索，通常只需几分钟即可重新导出模型。

这些复现清单组成 **Heretic Grimoire**：

- 可通过 Hugging Face Space 在线浏览
- 也可通过以下命令将公开清单同步到本地：

```bash
heretic --collect-reproducibles path/to/target/folder/
```

该收集机制采用追加式备份，不会因为远程模型被删除而自动移除本地清单。

### 项目维护与代码风格

README 强调 Heretic 不是完全依靠 AI 快速生成的代码：

- 主要作者长期以手工方式编写和审查代码
- 合并前会人工检查每一行改动
- 代码库被设计得较精简、相对简单
- 社区可通过 Discord、Matrix、Issue 和 Pull Request 参与开发

不过，仓库目前已归档，因此这一维护描述更多反映项目存续期间的状态。

---

## 3. 技术栈

| 类别 | 技术或实现 |
|---|---|
| 主要语言 | **Python 3.10+** |
| 深度学习框架 | **PyTorch 2.6+**，需根据硬件安装合适的版本 |
| 模型生态 | **Hugging Face Hub**，支持直接使用模型仓库 ID、下载模型并上传处理结果 |
| 量化支持 | **bitsandbytes**，提供 `bnb_4bit` 运行时 4-bit 量化 |
| 超参数优化 | **Optuna**，使用 TPE 搜索优化器 |
| 配置文件 | **TOML**，支持默认文件、环境变量路径和多套预设配置 |
| 核心接口 | Python 抽象基类与插件机制：`Scorer`、`Modifier` |
| 插件加载 | 支持完整 Python 模块路径，以及 `文件路径:类名` 格式 |
| 命令行接口 | `heretic` CLI；通过 PyPI 包 `heretic-llm` 安装 |
| 复现机制 | JSON 清单 `reproduce.json`、环境校验、权重哈希验证 |
| 分发与协作 | GitHub、Codeberg 镜像、Hugging Face、Discord、Matrix |
| 许可证 | **GNU AGPL v3.0 或更高版本**，贡献代码同样采用该许可证 |

整体而言，Heretic 是一个以 **Python、PyTorch、Hugging Face 和 Optuna** 为核心的插件化语言模型修改工具，重点不在重新训练模型，而在本地通过参数消融、行为评分和自动超参数搜索实现定向行为变更。

</details>

---

### 9. [stablyai/orca](https://github.com/stablyai/orca)
- 📅 **创建日期**：2026-03-17  
- 🔄 **最近更新**：2026-12-07  
- ⭐ **Stars**：17,389（日 +0｜周 +0｜月 +0）  
- 📝 **描述**：Orca lets you run a fleet of bots with your own subscription (e.g. Claude Code, Grok, Agy, Codex). Available on desktop, mobile and remote runtime.  

<details>
<summary><b>📈 Star 与 Commit 历史趋势</b></summary>

![orca Star and Commit Trend](charts/stablyai_orca_trend.png)

> *橙色：累计 Stars｜蓝色：累计 Commits（次 Y 轴）*

</details>

<details>
<summary><b>📄 README 摘要</b></summary>

### 1. 项目做什么？

**Orca** 是一个开源、跨平台的 **AI 编程代理 IDE／智能体工作台**。它本身不提供专用大模型，而是作为一层统一控制与协作界面，让用户接入自己的 CLI 智能体、工具和计算资源。

核心用途包括：

- 在桌面应用中运行 Claude Code、Codex、Cursor Agent、Copilot CLI 等命令行智能体。
- 通过图形化聊天界面或终端与智能体协作，并可在两种界面之间迁移会话而不丢失上下文。
- 让一个协调者智能体拆分大型任务，启动多个工作智能体并行执行，再汇总结果。
- 管理隔离的 Git Worktree，使不同智能体能在独立代码目录中同时工作。
- 在本地电脑、SSH 主机、远程 Orca Server 或独立云端 VM 上运行任务；电脑休眠后远程任务仍可继续。
- 从 Slack、Linear、GitHub 等渠道触发机器人任务，并接收代码审查、CI 失败或需要人工输入的通知。
- 通过桌面端、命令行和 iOS/Android 移动端远程查看、干预和推进智能体工作。
- 审查 AI 生成代码、标注具体 Diff 行，并将反馈、CI 错误和 PR 评论直接交回智能体修复。

简而言之，Orca 将终端里的 AI 编程智能体包装成一个可远程控制、可并行编排、可审查并集成 GitHub/Linear/Slack 的开发工作环境。

### 2. 关键功能

#### 智能体接入与交互
- 兼容“任何可在终端运行的 CLI Agent”，而不局限于少数厂商。
- README 列出的智能体包括 Claude Code、OpenAI Codex、Grok、Cursor、GitHub Copilot、Muse、DeepSeek Harness、ZCode、OpenCode、MiMo Code、Amp、Devin、Goose、Cline、Continue、Kimi、Qwen Code、Rovo Dev 等。
- 提供原生 Chat UI 和原始终端两种操作方式。
- 支持 Chat 与 Terminal 之间无缝切换并保留会话上下文。
- 可展示智能体额度使用量、重置时间，并切换不同账户。

#### 多智能体编排
- 将大型任务交给一个协调者智能体。
- 协调者可自动拆解任务，并在独立工作区启动多个 Worker Agent。
- Worker 的执行结果会汇总返回给用户。
- 支持多个智能体同时运行且互不干扰。

#### 隔离工作区与并行开发
- 使用独立的 Git Worktree 隔离不同任务和智能体。
- 可快速从任务创建工作区并为每个任务启动独立 Agent。
- 适合同时处理多个功能、修复或实验分支。

#### Orca Bots
- 可从 Slack、Linear、GitHub 发起机器人请求，例如修复缺陷并生成经过测试的 PR。
- Bot 可使用用户自己的 Claude Code、Codex 等 CLI Agent。
- 用户可进入 Orca 查看 Bot 的工作过程、审查结果或中途接管。
- 支持定时和事件触发，例如：
  - 每周固定时间运行；
  - PR 创建时触发；
  - CI 检查失败时触发；
  - Webhook 事件触发。
- Bot 的“灵魂”和记忆以普通 Markdown 文件保存，如 `SOUL.md`、`MEMORY.md`，方便用户审阅和编辑。

#### 运行位置与远程控制
- 支持本机、SSH 主机、Remote Orca Server，以及每个 Worktree 独立的云端 VM。
- 智能体任务可在桌面电脑休眠后继续运行。
- 移动端与桌面端配对后，可以：
  - 接收智能体需要人工输入的通知；
  - 查看会话；
  - 通过聊天回复；
  - 远程推动任务继续执行。

#### AI 代码审查与 Git 工作流
- 查看 AI 生成代码的 Diff。
- 在具体变更行上添加备注并发送针对性反馈。
- 根据 Diff 自动起草 Commit Message 和 Pull Request。
- 将失败的 CI 检查、PR Review 评论交回智能体修复。
- 原生聚合 GitHub 与 Linear 任务，并可直接从 Issue 创建工作区。

#### 浏览器与桌面操作
- **Design Mode**：点击浏览器中的元素，复制其 HTML、样式和 CSS Selector，再发送给智能体。
- **Computer Use**：在没有 CLI 或 API 时，允许智能体查看并操作桌面应用及外部浏览器。
- 可在智能体旁边运行 iOS Simulator 或 Android Emulator，让智能体执行点击、输入和结果检查。

#### Orca CLI
- 通过命令行创建 Worktree、启动 Worker Agent、驱动浏览器和桌面应用，以及安排自动化任务。
- 智能体自身也可以调用 Orca CLI 执行操作。
- 支持对任意仓库安排周期性任务，例如：
  - 每晚升级依赖；
  - 每周执行 Issue 分流；
  - 定期扫描不稳定测试。

#### 工作区与界面
- 支持将 Agent、终端、浏览器和 Diff 并排放入可调整的分栏中。
- 提供统一快捷键，可快速跳转到任意仓库、主机、工作区或标签页。
- 支持在文件浏览器中拖放文件，也支持将桌面图片直接拖入 Agent 提示词。
- 可在 Workspace 内直接预览图片、PDF 和 Markdown。
- 提供语音输入，将口述内容转换为 Agent 提示词或终端命令。

#### 扩展与平台
- 插件市场支持主题、编辑器、语言和面板扩展。
- 桌面端支持 macOS、Windows、Linux。
- 移动端支持 iOS、Android，并与桌面端配对使用。
- 使用 MIT 许可证。

### 3. 技术栈

README **没有披露具体实现语言、UI 框架、后端框架、数据库或云基础设施**，因此无法从该内容确定其底层代码栈。能够确认的技术组成和架构如下：

- **客户端形态**
  - 跨平台桌面应用：macOS、Windows、Linux。
  - 独立 CLI：`orca`。
  - 移动应用：iOS、Android。
  - 内置浏览器及代码 Diff 审查界面。

- **智能体运行层**
  - 以 CLI Agent 为核心适配目标。
  - Chat UI 与 Terminal 共享智能体会话。
  - 统一承载 Claude Code、Codex、Copilot CLI 等外部智能体进程。
  - 协调者／Worker 模式负责任务拆分、并行执行和结果汇总。

- **工作区与版本控制**
  - 基于 Git Worktree 的任务隔离。
  - 集成 Git Commit、Pull Request、Diff、CI Checks 和 Review Comments。
  - 与 GitHub、Linear 原生协作。

- **执行环境**
  - 本地桌面环境。
  - Remote Orca Server。
  - 任意 SSH 主机。
  - 每个 Worktree 独立的云端 VM。
  - 移动端只负责通知、会话查看和远程干预。

- **通信与集成**
  - Slack、Linear、GitHub。
  - PR 与 CI 事件、Webhook、定时任务。
  - 移动推送和聊天交互。
  - 浏览器 DOM、CSS、Selector 提取。
  - 桌面应用及外部浏览器控制。
  - iOS Simulator、Android Emulator。

- **扩展机制**
  - CLI 驱动的自动化和工作区操作。
  - 社区插件体系。
  - 可编辑的 Markdown 记忆文件。
  - 可配置主题、编辑器和面板。

- **安装与分发**
  - macOS：Apple Silicon/Intel DMG。
  - Windows：`.exe` 安装程序。
  - Linux：AppImage。
  - Homebrew Cask 与 Arch Linux AUR。
  - iOS App Store、Android Google Play及 APK。
  - 源码仓库托管于 GitHub，并通过 Releases 发布版本。

</details>

---

### 10. [pingdotgg/t3code](https://github.com/pingdotgg/t3code)
- 📅 **创建日期**：2026-02-08  
- 🔄 **最近更新**：2026-12-07  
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

**T3 Code 是一个面向 AI 编程代理的开源“控制平面”**。它在本机运行用户已经安装并登录的编码代理，并通过统一、快速的界面管理任务线程。

典型使用流程是：

- 在电脑端启动一个编码任务线程；
- 在同一线程中查看代理的执行过程、切换模型或安排不同代理接力；
- 需要授权时，通过手机远程批准命令或后续操作；
- 最终在 T3 Code 内检查代码变更，并完成提交、推送和创建 Pull Request。

它兼容 **Claude Code、Codex、OpenCode、Grok Build、Antigravity、Kiro、Pi、Muse Code、fx**，以及任何支持 **ACP（Agent Client Protocol）** 的代理。用户无需向 T3 Code 购买额外 token，而是直接使用现有代理账号和订阅。

项目提供：

- macOS、Windows、Linux 桌面应用；
- Web 应用；
- iOS 和 Android 手机应用；
- 可启动本地服务器并打开 Web 界面的 `t3` 命令行工具。

## 2. 关键功能

- **统一管理多个编码代理**
  - 将不同代理集中到同一界面；
  - 支持在线程中途切换模型；
  - 可以让 Claude 与 Codex 等代理协作或将任务交接给另一个代理；
  - 通过 ACP 接入其他代理。

- **复用现有账号和订阅**
  - 不转售 token；
  - 直接驱动用户已经安装、登录并可用的代理；
  - 代理授权由用户自行完成，例如 `claude auth login` 或 `codex login`。

- **跨设备体验**
  - 桌面端、Web 端和手机端共享同一个服务器及任务线程；
  - 可以在电脑上发起任务，在手机上查看进度、批准命令或继续工作。

- **远程访问**
  - 支持局域网连接；
  - 支持 Tailscale；
  - 提供 T3 Connect，用于从外部网络远程访问本机运行的代理。

- **内置 Git 工作流**
  - 每个线程可以使用独立的 Git worktree；
  - 在界面中查看 diff；
  - 一键执行 commit、push 和创建 Pull Request；
  - 文档中还提供完整的源码控制与权限模式说明。

- **外部代理与工具集成**
  - 支持通过 MCP（Model Context Protocol）连接外部代理；
  - 提供权限模式配置，以控制代理可执行的操作和需要用户批准的动作。

- **性能优先**
  - 项目明确将性能视为核心功能；
  - 持续衡量交互性能，并将掉帧视为需要修复的问题。

- **开放源码与可定制**
  - 源代码采用 MIT License；
  - 允许用户自行 fork、重新编译并使用自己的品牌；
  - 商标、名称、Logo 和应用图标不包含在 MIT 授权中，公开分发衍生版本时必须替换品牌并明确声明其非官方性质。

- **安装与分发方式丰富**
  - 桌面端支持官网下载；
  - 包管理器支持 Homebrew、Winget、Scoop、Arch Linux 的 `yay`、Nix，以及 Debian/Ubuntu 的 `.deb`；
  - 命令行支持 Linux/macOS shell 安装脚本、Windows PowerShell 安装脚本和 `npx t3@latest` 临时运行。

## 3. 技术栈

README 未直接披露具体编程语言、前端框架、后端框架、数据库或桌面壳技术，因此无法确认项目是否采用 Electron、Tauri、React、TypeScript 等具体实现。

从文档可以确认的技术与生态组成如下：

- **运行架构**
  - 采用“一个服务器、多个客户端”的架构；
  - 编码代理运行在用户自己的机器上；
  - 桌面、Web、iOS 和 Android 客户端连接同一服务器并同步线程状态。

- **客户端形态**
  - 跨平台桌面应用：macOS、Windows、Linux；
  - 响应式 Web 应用；
  - 原生移动应用：iOS、Android；
  - 命令行入口：`t3`。

- **代理与协议集成**
  - 对接多种现有 CLI/编码代理；
  - 使用 **ACP** 扩展代理兼容性；
  - 使用 **MCP** 连接外部代理和工具。

- **版本控制**
  - 集成 Git；
  - 使用 Git worktree 隔离不同线程的工作目录；
  - 覆盖 diff、commit、push 和 Pull Request 流程。

- **远程连接**
  - 局域网访问；
  - Tailscale；
  - T3 Connect。

- **安装和发布工具链**
  - Shell 与 PowerShell 安装脚本；
  - npm/npx 分发；
  - Homebrew Cask；
  - Winget、Scoop；
  - Nix；
  - Arch Linux `yay`；
  - Debian/Ubuntu `.deb`；
  - GitHub Releases 与官网下载。

- **开源许可**
  - 源代码使用 MIT License；
  - 品牌和商标另行管理，遵循独立的商标政策。

</details>

---

### 11. [jundot/omlx](https://github.com/jundot/omlx)
- 📅 **创建日期**：2026-02-13  
- 🔄 **最近更新**：2026-12-07  
- ⭐ **Stars**：13,340（日 +0｜周 +0｜月 +0）  
- 📝 **描述**：LLM inference server with continuous batching & SSD caching for Apple Silicon — managed from the macOS menu bar  

<details>
<summary><b>📈 Star 与 Commit 历史趋势</b></summary>

![omlx Star and Commit Trend](charts/jundot_omlx_trend.png)

> *橙色：累计 Stars｜蓝色：累计 Commits（次 Y 轴）*

</details>

<details>
<summary><b>📄 README 摘要</b></summary>

## 1. 这个项目做什么？

oMLX 是一个面向 **Apple Silicon Mac** 的本地大模型推理与管理平台，目标是在 Mac 上提供一套兼顾以下三点的 LLM 服务：

- **本地高性能推理**：基于 Apple MLX 生态，针对统一内存架构优化模型加载、预填充、解码与并发处理。
- **持久化缓存**：使用“内存热层 + SSD 冷层”的分级 KV Cache。上下文发生变化时，历史上下文仍然保留并可在后续请求中复用，服务重启后缓存也可继续使用。
- **统一管理入口**：同时提供 macOS 菜单栏应用、Web 管理后台、内置聊天界面和 CLI，可集中完成模型下载、加载、卸载、监控、配置与测试。

它不仅是一个推理服务器，也是一套本地 AI 模型控制层：

- 支持在同一服务器中服务文本 LLM、视觉语言模型（VLM）、OCR、Embedding、Reranker 和语音转录模型。
- 对外提供 OpenAI 和 Anthropic 兼容 API，现有客户端通常只需修改服务地址和 API Key。
- 可直接接入 Claude Code、Codex、Copilot CLI、OpenCode、OpenClaw、Hermes Agent、Mistral Vibe、DeepSeek Harness 等编码或 Agent 工具。
- 可选地利用两台或多台 Mac 进行分布式推理，或由另一台 Mac/NVIDIA 机器辅助长提示词预填充。
- 目标场景之一是让本地小上下文模型在 Claude Code 等工具中仍能可靠处理长对话和工具调用。

---

## 2. 关键功能

### 2.1 本地多模型推理服务

- 自动扫描模型目录中的子目录并识别模型类型。
- 支持普通目录和 `mlx-community/model-name` 这样的两级组织结构。
- MLX 格式模型直接由 MLX 引擎运行。
- GGUF 文件以文件为单位列出，可交给外部 Splash Metal 引擎运行。
- 支持在同一服务进程内管理 LLM、VLM、Embedding 和 Reranker 等不同模型。
- 模型可通过管理后台从 Hugging Face 搜索、浏览模型卡、选择文件并下载；支持 MLX、GGUF 或全部格式。

### 2.2 分级 KV Cache

采用受 vLLM 启发的块式 KV Cache 管理方式：

- **热层（RAM）**：保存经常访问的 KV Cache Block，提供快速访问。
- **冷层（SSD）**：热层空间不足时，以 safetensors 格式将缓存块卸载到磁盘。
- 当后续请求具有相同前缀时，可从 SSD 恢复缓存，而不必重新计算全部前缀。
- 缓存可以在服务器重启后继续使用。
- 支持前缀共享和写时复制（Copy-on-Write）。
- 对话中途改变上下文时，过去上下文仍保持缓存并可跨请求复用。

可选的 **Affine4** 和 **Affine8** 进一步提供：

- 有符号 4 位和 8 位 KV Cache 压缩。
- Metal TensorOps 解码注意力加速。
- 不支持对应加速路径时使用可移植回退实现。
- 可在“模型设置 → 内存节省 → KV Cache 压缩”中选择。

### 2.3 连续批处理与编码代理优化

- 通过 `mlx-lm` 的 `BatchGenerator` 实现连续批处理。
- 最大并发请求数可以通过 CLI 或管理后台配置。
- 针对 Claude Code 做了专门优化：
  - 向客户端报告模型真实上下文窗口，使 Claude Code 能正确触发自动压缩，而不是通过虚增 Token 计数维持上下文。
  - 长预填充期间通过 SSE Keep Alive 避免读取超时。

### 2.4 多模态与 OCR

VLM 使用与文本 LLM 相同的连续批处理和分级 KV Cache 体系，支持：

- 多图片对话。
- Base64、URL 和本地文件形式的图片输入。
- 带视觉上下文的工具调用。
- MiMo V2.6 checkpoint 支持采样帧视频和 24 kHz 音频。
- Qwen3.5、Qwen3.6、Qwen3.8，包括 Dense 和 MoE 版本，支持通过 Base64 `video_url` 或 `input_video` Data URI 输入原生视频。
- 视频输入依赖 `opencv-python-headless`。

OCR 模型能够自动识别并应用优化提示词，README 中列出的模型包括：

- DeepSeek-OCR
- DOTS-OCR
- GLM-OCR

### 2.5 模型生命周期与内存管理

提供自动与手动两种模型管理方式：

- **LRU 淘汰**：内存不足时自动卸载最久未使用的模型。
- **手动加载/卸载**：可在后台直接操作模型状态。
- **模型固定**：将常用模型保持在内存中。
- **每模型 TTL**：空闲达到指定时间后自动卸载。
- **进程内存限制**：默认上限为系统内存减去 8 GB，用于降低系统 OOM 风险。

### 2.6 每模型配置与配置档

每个模型均可独立配置：

- 采样参数。
- Chat Template 参数。
- 空闲 TTL。
- API 可见别名。
- 模型类型覆盖，可手动指定为 LLM 或 VLM。
- 外部引擎选择。

配置修改立即生效，无需重启服务器。

模型别名机制：

- `/v1/models` 返回设置的别名。
- 请求既可以使用别名，也可以使用原始目录名。

配置档（Profile）机制：

- 可将一组每模型设置保存为命名配置档。
- 可在后台切换配置档。
- 配置档可作为独立模型暴露，例如 `qwen3-8b:thinking`。
- 暴露的模型与基础模型共用同一引擎和内存，不需要额外加载副本。
- 使用别名时，对外 ID 为 `<alias>:<profile>`。

### 2.7 Web 管理后台与内置聊天

管理后台位于 `/admin`，提供：

- 实时服务监控。
- 模型管理。
- 内置聊天。
- 性能基准测试。
- 每模型设置。
- 模型下载和量化工具。
- 分布式集群控制面板。

界面支持：

- 英语、韩语、日语、中文、法语、俄语、西班牙语和巴西葡萄牙语。
- 所有 CDN 依赖均已本地化，可完全离线运行。

内置聊天界面位于 `/admin/chat`，支持：

- 对话历史。
- 会话中切换模型。
- 深色模式。
- 推理模型输出。
- 为 VLM 和 OCR 模型上传图片。
- 上传 PDF、DOCX、PPTX、TXT 和 Markdown 文档。
- 客户端返回未知 MIME 类型时，根据文件扩展名推断转换所需的 MIME 类型。

### 2.8 OpenAI 与 Anthropic 兼容 API

主要接口包括：

| 接口 | 功能 |
|---|---|
| `POST /v1/chat/completions` | 聊天补全，支持流式输出 |
| `POST /v1/completions` | 文本补全，支持流式输出 |
| `POST /v1/messages` | Anthropic Messages API |
| `POST /v1/embeddings` | 文本 Embedding |
| `POST /v1/rerank` | 文档重排 |
| `POST /v1/systemone` | 使用决策模型或聊天模型生成类型化决策，即 TypeSafe System One |
| `GET /v1/models` | 列出可用模型 |
| `GET /v1/models/{model_id}` | 获取单个模型信息 |
| `POST /v1/audio/transcriptions` | 语音转文本，可选说话人标签 |
| `POST /tokenize`、`POST /detokenize` | vLLM 兼容分词接口，同时提供 `/v1` 版本 |

其他兼容能力包括：

- `stream_options.include_usage` 流式用量统计。
- llama.cpp 风格的 `return_progress` 预填充进度。
- Anthropic Adaptive Thinking。
- 图片和 Base64 视频输入。
- 后台管理 API 使用主 API Key 作为 Bearer Token，并可在无界面模式下工作。

### 2.9 语音转录与说话人区分

- 支持 VibeVoice-ASR、Nemotron 3.5 Transcribe 等支持定时说话人归属的模型。
- 使用 multipart 请求上传音频。
- `response_format=diarized_json` 可返回每个说话人片段的：
  - `speaker`
  - `start`
  - `end`
  - `text`
- 响应还包含完整文本和音频时长。
- 说话人标签仅对当前录音有效。
- 当前不支持流式转录。
- `chunking_strategy` 必须为 `auto` 或省略。
- 不具备定时说话人标签的模型，包括缺少 CTC 对齐文件的 Nemotron checkpoint，会返回 HTTP 400。

### 2.10 工具调用、结构化输出与 MCP

- 支持 `mlx-lm` 提供的各种函数调用格式。
- 支持 JSON Schema 校验。
- 支持 MCP 工具集成。
- 工具调用要求模型 Chat Template 支持 `tools` 参数。
- 自动识别多种模型工具格式，包括：
  - Llama、Qwen、DeepSeek 等的 JSON Tool Call。
  - Qwen3.5、Raon-1 mini 的 XML Function 格式。
  - Gemma 的 `<start_function_call>`。
  - GLM 的 `<arg_key>/<arg_value>` XML。
  - MiniMax 的命名空间 `<minimax:tool_call>`。
  - Mistral 的 `[TOOL_CALLS]`。
  - Kimi K2 的 `<|tool_calls_section_begin|>`。
  - Longcat 的 `<longcat_tool_call>`。
  - IFM K2 Horizon 的 XML/JSON 工具调用，可选安装 `omlx[grammar]`。

流式工具调用行为：

- 助手文本增量输出。
- 已知工具调用控制标记不会暴露在可见文本中。
- 当前轮完成后，再解析并发出结构化工具调用。

结构化输出还支持：

- JSON、EBNF 和正则语法约束。
- 语法约束可从第一个生成 Token 起生效。
- 使用语法约束时，`thinking_budget` 会被忽略；如需先进行独立预算控制的推理阶段，可配置兼容的 `reasoning_parser`。
- Qwen4/Qwen4 MoE 在未显式指定解析器时自动使用原生 `qwen4` 结构标签，并可在关闭或结束推理块后立即约束正式答案。

### 2.11 第三方工具集成

管理后台可一键配置：

- OpenClaw
- OpenCode
- Codex
- Hermes Agent
- Copilot CLI
- Pi
- Mistral Vibe
- DeepSeek Harness

命令行集成包括：

- `omlx launch codex` 和 `omlx launch codex_app` 会向 Codex 提供服务器中所有聊天模型的目录，可通过 `/model` 或模型选择器切换。
- Codex 需要 0.148 或更高版本。
- `omlx launch copilot` 会生成 Copilot CLI 模型目录，并写入 `providers.json`。
- `providers.json` 权限设置为 `0600`，因为其中包含服务器 API Key。
- Copilot CLI 需要 1.0.83 或更高版本。
- `omlx launch vibe` 可为 Mistral Vibe 注入本地模型、API Key、上下文窗口等 `VIBE_*` 环境配置，同时保留已有 `config.toml`、`VIBE_HOME`、工具权限和云端配置。
- Mistral Vibe 需要 2.26.0 或更高版本。

### 2.12 性能测试与运行统计

- 后台提供一键基准测试。
- 测量预填充吞吐 PP tokens/s。
- 测量文本生成吞吐 TG tokens/s。
- 支持部分前缀缓存命中测试，以反映真实重复对话场景下的性能。

macOS 菜单栏还提供：

- 本地使用历史。
- 每模型累计用量。
- 按小时显示的使用热力图。
- 跨重启保存的服务统计。
- 崩溃自动重启。
- 应用内自动更新。

### 2.13 菜单栏应用、CLI 与后台服务

macOS 应用：

- 使用原生 Swift/SwiftUI 实现，不是 Electron。
- 可在不打开终端的情况下启动、停止和监控服务器。
- 首次启动提供模型目录、启动服务、下载首个模型三步向导。
- 安装时会在 `~/.omlx/bin/omlx` 放置轻量 CLI shim。
- 支持 Apple Shortcuts。

CLI 生命周期命令：

- `omlx start`
- `omlx stop`
- `omlx restart`
- `omlx serve --model-dir ~/models`

Homebrew 服务：

- 可通过 `omlx start/stop/restart` 管理。
- 也可直接使用 `brew services start/stop/restart/info omlx`。
- 崩溃后自动重启。
- 默认模型目录为 `~/.omlx/models`，端口为 8000。
- 自定义配置保存在 `~/.omlx/settings.json`。
- 服务日志位于 Homebrew prefix 下的 `var/log/omlx.log`。
- 结构化服务器日志位于 `~/.omlx/logs/server.log`。

### 2.14 实验性多 Mac 推理

仅源代码构建支持，能力包括：

- 将一个语言模型按字节大小拆分到内存容量不同的多台 Mac。
- 使用 MLX Pipeline Rank。
- 支持 Ring 和 Thunderbolt RDMA/JACCL 通信。
- 集群后台提供：
  - 只读节点发现。
  - 严格的 SSH 与运行时环境验证。
  - 感知字节大小的非等量分片规划。
  - 基于实测算力和链路状态的再平衡。
  - 预留内存空间的执行调优。
  - 节点激活。
  - 两台 Mac 上的实时分片和性能地图。
- 提供交互式、均衡型和吞吐型配置档。
- 支持合并批处理、提示缓存亲和性、轮换 KV 限制、Ring 连接调优。
- 提供受能力检测保护、仍属实验性的 Token-only 输出路径。

配套的 **Prefill Accelerator** 可在另一台 Mac 上执行长提示词的前几层计算，而主 Mac 保留模型、缓存和解码过程。README 列出的支持模型包括 DeepSeek V4.1、GLM-5.3、Qwen3.8 Flash-Next、Qwen3.8 27B、MiniMax M3 和 Inkling 2。辅助节点也可以是运行 `omlx-cuda-helper` 的 Linux/NVIDIA 机器。

---

## 3. 技术栈

| 层级 | 技术与约束 | 用途 |
|---|---|---|
| 操作系统 | macOS 15.0 Sequoia 及以上 | 桌面端运行环境 |
| 硬件 | Apple Silicon：M1、M2、M3、M4、M5 | 本地推理与统一内存优化 |
| 服务端语言 | Python 3.11–3.13 | 推理服务、CLI、管理 API、模型生命周期管理 |
| 核心推理框架 | Apple MLX、`mlx-lm`、`mlx-vlm` | LLM、BatchGenerator、VLM 推理 |
| GPU/计算后端 | Metal、Metal TensorOps | Attention、KV Cache 和模型计算加速 |
| 原生自定义内核 | 使用 Xcode Metal Toolchain 编译的原生 Kernel | 为特定模型提供融合和专用计算路径 |
| 外部推理引擎 | Splash 的独立 Metal 引擎进程 | 运行 Splash 支持的模型以及 GGUF 文件 |
| 模型格式 | MLX checkpoint、GGUF、safetensors | 模型加载、量化模型与磁盘 KV Cache |
| KV Cache | RAM 热层、SSD 冷层、块式存储、前缀共享、Copy-on-Write、Affine4/Affine8 | 持久化前缀缓存和内存节省 |
| 原生桌面客户端 | Swift、SwiftUI | macOS 菜单栏应用、欢迎页、状态与统计界面 |
| Web 管理界面 | 内置 Web Admin Dashboard 与 Chat UI | 管理、监控、聊天、下载、基准测试；框架未在 README 中明确 |
| 前端离线能力 | 所有 CDN 依赖本地化/vendor | 管理后台可完全离线运行 |
| API 协议 | HTTP、SSE、OpenAI 兼容 API、Anthropic Messages API、vLLM Tokenizer API | 客户端兼容与流式输出 |
| 工具协议 | MCP | 外部工具注册与调用 |
| 模型来源 | Hugging Face | 模型搜索、模型卡浏览和文件下载 |
| 分布式推理 | MLX Pipeline Rank、Ring、Thunderbolt RDMA/JACCL、SSH | 多 Mac 模型分片、节点验证和性能协调 |
| GPU 辅助节点 | `omlx-cuda-helper`、Linux、NVIDIA CUDA | 辅助长提示词预填充 |
| 安装方式 | DMG、Homebrew、源码 Makefile、可编辑 Python 安装 | 官方预编译、自定义内核或无内核安装 |
| 开源许可 | Apache License 2.0 | 项目授权 |

自定义内核是性能重点之一。GLM-5.2、MiniMax M3 和 Qwen3.5 需要原生内核；缺少内核时会回退到明显更慢的通用路径，并可能占用更多内存。README 给出的 GLM-5.2 fused DSA prefill 示例在 M3 Ultra 上约为 **845 tok/s 对比约 29 tok/s**，差距接近 30 倍。官方 DMG 已预编译内核；源码安装可使用 `make install` 构建并验证内核，没有完整 Xcode 时可使用 `make install-no-kernels`。内核状态可通过 `omlx.custom_kernels.native_kernel_status()` 检查。

</details>

---

### 12. [LadybirdBrowser/ladybird](https://github.com/LadybirdBrowser/ladybird)
- 📅 **创建日期**：2024-05-30  
- 🔄 **最近更新**：2026-12-07  
- ⭐ **Stars**：11,194（日 +0｜周 +0｜月 +0）  
- 📝 **描述**：Truly independent web browser  

<details>
<summary><b>📈 Star 与 Commit 历史趋势</b></summary>

![ladybird Star and Commit Trend](charts/LadybirdBrowser_ladybird_trend.png)

> *橙色：累计 Stars｜蓝色：累计 Commits（次 Y 轴）*

</details>

<details>
<summary><b>📄 README 摘要</b></summary>

## 1. 项目做什么？

Ladybird 是一个真正独立的网页浏览器，其核心是采用 Web 标准构建的新型浏览器引擎。项目目标是提供一款完整、可用并支持现代 Web 的浏览器。

当前项目仍处于 **Alpha 阶段**，因此部分网站可能无法正常工作，浏览器也可能偶尔崩溃。用户可以在浏览器内报告网站故障，并在崩溃后查看崩溃报告，再根据隐私政策决定是否提交。项目采用独立实现，不依赖现有主流浏览器的核心引擎。

项目目前支持：

- Linux
- macOS
- Windows（通过 WSL2）
- 多种其他类 Unix 系统

项目代码采用 **2-clause BSD 许可证**。

## 2. 关键特性

- **基于 Web 标准的新引擎**：面向现代 Web 设计和实现，强调标准兼容性与独立发展。
- **多进程架构**：
  - 主 UI 进程负责浏览器界面。
  - `WebContent` 渲染进程负责渲染网页。
  - 辅助进程分别承担网络连接、图片解码、图形合成和媒体处理等任务。
- **站点隔离与沙箱化**：
  - 不同网站的文档运行在相互独立的渲染进程中。
  - 各进程与系统其他部分隔离。
  - 图片解码和网络连接在进程外执行，并按站点进一步分离。
- **针对恶意内容增强稳健性**：将网站内容、渲染、网络和图片处理分离，可降低恶意网页影响浏览器或宿主系统的风险。
- **现代 Web 能力**：项目目标是支持完整的现代 Web 体验，涵盖 JavaScript、WebAssembly、网络、图形、图片、音视频、Unicode 和国际化等能力。
- **故障反馈机制**：
  - 可直接从浏览器报告无法正常工作的网站。
  - 崩溃后可查看崩溃报告。
  - 用户可自行决定是否发送报告，相关处理受隐私政策约束。
- **跨平台运行**：既可下载 Linux 和 macOS 的 Alpha 版本，也可按照构建文档自行编译。

## 3. 技术栈

Ladybird 的许多核心基础组件继承自 **SerenityOS**，主要包括：

- **LibWeb**：Web 渲染引擎。
- **LibJS**：JavaScript 引擎。
- **LibWasm**：WebAssembly 实现。
- **LibCrypto / LibTLS**：加密算法基础组件与传输层安全实现。
- **LibHTTP**：HTTP/1.1 客户端。
- **LibGfx**：2D 图形库、图片解码与渲染。
- **LibUnicode**：Unicode 和本地化支持。
- **LibMedia**：音频与视频播放。
- **LibCore**：事件循环和操作系统抽象层。
- **LibIPC**：进程间通信。

从架构上看，项目采用：

- 多进程浏览器模型
- 渲染进程沙箱
- 按站点隔离网络与图片解码
- 辅助进程任务分离
- 进程间通信（IPC）
- 跨操作系统抽象层

源码仓库中的 `Documentation` 目录提供开发文档，包括源码结构说明、构建说明和新贡献者入门指南。

</details>

---

### 13. [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything)
- 📅 **创建日期**：2026-03-08  
- 🔄 **最近更新**：2026-12-07  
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

**CLI-Anything 是一个将现有软件转换为“Agent 原生命令行接口”的工具链与框架**，目标是让 AI 编码智能体能够通过稳定、结构化、可组合的 CLI 操作原本主要面向人类用户的桌面软件、后端服务、代码库和内部工具。

项目提供两条主要使用路径：

- **使用已有 CLI**  
  通过 CLI-Hub 搜索、查看、安装、更新、卸载和启动社区已经构建好的 CLI Harness。CLI-Hub 同时收录 CLI-Anything 自身的 CLI 和第三方公共 CLI。

- **为新软件生成 CLI**  
  将目标软件的本地目录、代码仓库或在线项目交给 CLI-Anything，利用完整的 **7 阶段 Harness 生成流程**，自动创建可调用的 CLI、配套技能文档和测试。  
  生成结果通常包含：
  - 可执行命令及参数；
  - `--help` 自描述能力；
  - 面向机器解析的 JSON 输出；
  - 面向人工阅读的可读输出；
  - 供智能体发现和使用的 `SKILL.md`；
  - 安装、配置和使用文档。

项目的核心定位不是替代某个具体应用，而是充当 **AI Agent 与整个软件生态之间的适配层**，让 Pi、OpenClaw、nanobot、Cursor、Claude Code、Codex、OpenCode 等智能体能够通过统一方式使用 GIMP、Blender、LibreOffice、Obsidian、QGIS、n8n、CAD、3D、字幕及自动化工作流等软件。

---

## 2. 关键功能

### 2.1 七阶段 CLI Harness 生成器

- 针对尚未被 CLI-Hub 收录的软件、代码库或内部工具生成完整 CLI。
- 生成流程覆盖从软件分析、命令设计、实现到测试和技能文档产出的完整链路。
- 自动生成 `SKILL.md`，使新 CLI 可以被 AI Agent 自动发现和调用。
- `HARNESS.md` 采用渐进式披露设计：核心说明保持集中，详细资料拆到 `guides/` 中按需加载。
- 项目持续强化生成结果的安全性、跨平台兼容性和真实软件端到端验证。

### 2.2 CLI-Hub 中央注册中心与包管理器

CLI-Hub 是项目的软件分发和发现入口，可通过以下方式安装：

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
- `cli-hub launch <name> [args...]`：启动已安装的 CLI。

其他特点：

- 支持 `pip`、`npm`、`brew`、内置工具及系统工具等多种安装来源。
- 使用 `public_registry.json` 等注册表数据维护公开 CLI 元信息。
- 提供 Web Hub，用于浏览 CLI-Anything CLI 与公共第三方 CLI。
- 支持真实安装、更新、卸载的端到端测试。
- 社区可以通过 Pull Request 提交新 CLI；注册表更新后可即时被 Hub 使用。

### 2.3 Agent 优先的交互设计

CLI 之所以适合作为通用 Agent 接口，主要体现在：

- **结构化、可组合**：文本命令便于 LLM 理解和串联复杂工作流。
- **轻量且通用**：相较 GUI 或专用 API，CLI 跨平台且依赖较少。
- **自描述**：通过 `--help` 自动提供命令、参数和能力说明。
- **结构化输出**：优先提供 JSON，降低 Agent 解析屏幕文本的难度，同时保留人类可读输出。
- **确定性和可预测性**：相同输入产生一致结果，便于自动化和回放。
- **可串联**：多个 CLI 命令可组合成端到端 Agent 工作流。

### 2.4 广泛的智能体平台支持

生成的 CLI 和技能可服务于：

- Claude Code；
- Cursor；
- Pi Coding Agent；
- OpenClaw；
- nanobot；
- Codex；
- OpenCode；
- Hermes；
- Reasonix；
- Qodercli；
- GitHub Copilot CLI；
- 其他兼容 SKILL 规范的智能体。

Claude Code 可通过 GitHub Marketplace 安装插件：

```bash
/plugin marketplace add HKUDS/CLI-Anything
/plugin install cli-anything
```

然后使用：

```text
/cli-anything <software-path-or-repo>
```

兼容 SKILL 的平台还可以统一安装 CLI-Hub 元技能：

```bash
npx skills add HKUDS/CLI-Anything --skill cli-hub-meta-skill -g -y
```

安装后，智能体可自主查找合适 CLI 并完成任务。

### 2.5 多类型软件适配能力

项目已覆盖或展示大量软件类别，包括：

- 图形与图像：GIMP、Krita、Inkscape、Shotcut、Openscreen；
- 3D 与 CAD：Blender、FreeCAD、3MF、UEAtelier；
- GIS 与地图：QGIS、ArcGIS Pro；
- 办公与知识管理：LibreOffice、Obsidian、Joplin、Zotero、Calibre；
- 自动化与开发：n8n、Dify Workflow、Godot、Kdenlive；
- 数据与基础设施：CloudAnalyzer、WireMock、ChromaDB；
- AI 与通信：MiniMax、Exa、Novita AI、Zoom；
- 其他：MuseScore、Rekordbox、RenderDoc、Safari 等。

README 的演示部分展示了 CAD、3D 场景、流程图、游戏内容、字幕等真实产物，并标注覆盖 18 个应用演示。部分 CLI 通过软件原生 CLI、Python SDK、REST API、REPL、MCP 或编辑器插件实现适配。

### 2.6 工程质量与安全强化

- README 标注测试总数为 **2,461 项通过**。
- 同时覆盖单元测试、端到端测试、Smoke Test 和真实软件集成测试。
- 提供覆盖率检查、跨平台测试和生成结果校验。
- 持续修复路径穿越、符号链接逃逸、命令注入等安全问题。
- 对不可信 XML/SVG/ODF 等输入使用 `defusedxml`。
- 数据库写入、备份要求、令牌文件和权限控制采用更严格的保护策略。
- 多个 Harness 已针对 Windows、macOS、Linux 的路径和平台差异进行适配。

### 2.7 社区与扩展机制

- 社区可提交新的 CLI Harness。
- 可提交软件支持愿望清单，指定尚未适配的软件或服务。
- `SKILL.md` 统一迁移到顶层 `skills/` 目录，便于通过单一来源安装。
- 提供贡献规范、PR 流程、模板及根级 Skill 校验 CI。
- 项目采用 Apache 2.0 许可证，并公开技术报告。

---

## 3. 技术栈

| 类别 | 技术与用途 |
|---|---|
| **核心语言** | Python 3.10+ |
| **CLI 框架** | Click 8.0+，用于构建命令行接口、参数解析和帮助系统 |
| **输出格式** | JSON 机器可读输出 + Human 人类可读输出 |
| **测试框架** | pytest |
| **测试与覆盖率** | 单元测试、E2E、Smoke Test、覆盖率检查；README 标注 2,461 项测试通过 |
| **包管理与分发** | Python Packaging、PyPI、`pip install cli-anything-hub` |
| **Agent 集成规范** | `SKILL.md`、Agent Skills、SKILL-compatible agents |
| **插件分发** | Claude Code GitHub Marketplace 插件 |
| **Node.js 生态集成** | `npx skills add ...`，并支持通过 npm 安装的公共 CLI |
| **注册表与元数据** | JSON 注册表，包括 `public_registry.json` 及 CLI 元数据 |
| **Agent 上下文设计** | `HARNESS.md` 渐进式披露、`guides/` 按需文档、生成式 `SKILL.md` |
| **适配方式** | 软件原生 CLI、Python API/SDK、REST API、REPL、MCP、桌面应用插件 |
| **典型适配技术** | GIMP Script-Fu、ArcPy、Obsidian Local REST API、Safari MCP、Unreal Editor MCP、SQLCipher、各类专业软件 API |
| **平台支持** | Linux、macOS、Windows；Windows 环境可通过 Git Bash、`cygpath` 或 WSL 运行 |
| **安全相关** | `defusedxml`、路径规范化、符号链接检查、权限控制、受限写入与备份策略 |
| **项目授权** | Apache License 2.0 |

</details>

---

### 14. [Nutlope/hallmark](https://github.com/Nutlope/hallmark)
- 📅 **创建日期**：2026-04-27  
- 🔄 **最近更新**：2026-12-07  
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

**Hallmark** 是由 Together AI 开发的一套前端设计 Skill，可安装到 Claude Code、Codex CLI、Cursor、OpenCode 等 AI 编程工具中，用于创建、重新设计或审查网页。

它的目标是避免常见“AI 生成感”，让页面具备明确的产品目标、合理的视觉层级、真实的业务内容以及完整的交互结构，同时保留必要的设计自由度。

主要工作方式包括：

- 根据网站目标生成完整页面，例如预订页、商店、订阅页、产品页等。
- 页面结构围绕访问者真正要完成的任务设计，而不是套用固定模板。
- 可根据提示词自动推荐三个视觉主题，并完成页面构建。
- 也可使用 **Custom** 模式，仅依据需求生成独特设计，不受主题目录限制。
- 可以读取现有项目的字体、配色、框架和锁定的 `design.md`。
- 可以指向真实 URL、开发服务器或应用，自动截取页面截图作为设计依据。
- 支持对现有页面进行完整重设计，在尽量保留内容和功能连接的前提下重做视觉系统与布局。
- 支持只审查、不修改页面。

每个最终页面都是自包含的 **HTML 和 CSS**，并在首个 CSS 注释中记录本次设计决策。

---

## 2. 核心功能

### 五十套视觉主题

- 提供 50 套主题。
- 主题不是固定页面模板，而是一种“材质”，定义：
  - 纸张或背景质感
  - 字体风格
  - 色彩体系
  - 表面与容器样式
  - 组件外观
  - 纹理和整体视觉语言
- 主题不规定页面内容及信息顺序，因此同一主题可以生成结构完全不同的页面。
- 每套主题都是一个不超过 8 KB 的独立文件，并配有完成页面示例图。
- 构建时只读取其中一套主题。

示例主题包括：

- **Dusk**：银行对账产品
- **Cobalt**：Webhook API
- **Studio**：品牌设计工作室
- **Atelier**：香氛工作室
- **Ribbon**：睡眠音效应用
- **Furrow**：农场记录工具
- **Dose**：家庭用药应用
- **Refract**：户外泳池
- **Vantage**：施工现场扫描工具
- **Hedgerow**：蒸馏酒厂

### 自定义设计模式

使用 `custom` 后，Hallmark 不再提供主题、组件方案或固定配色，只保留：

- 必须满足的基础质量门槛
- 审查规则
- 简短的设计方向
- 从客户自身需求中发展出独特视觉方案的自由

### 三级质量门槛

#### Floor：强制门槛

未通过则不能交付，主要检查：

- 文字与背景对比度
- 键盘焦点状态
- 减少动态效果支持
- 是否虚构事实、数据或内容
- 手机端布局是否损坏
- 核心功能是否可用

#### Reflex：默认行为门槛

这些通常是 AI 模型最容易产生的惯性模式。若有充分设计理由，可以在记录理由后推翻某项规则，例如：

- 每个标题上方都加眉题
- 使用字距过大的全大写标签
- 标题中只突出一个彩色单词
- 页面充满空框架或只有照片
- 首屏内容与屏幕尺寸不匹配
- 每页结尾都强制放邮件订阅
- 表单只显示“谢谢”，实际没有发送行为

#### Finish：工艺细节检查

关注排版、间距、对齐、细节一致性等视觉完成度，但不会阻止页面发布。

### 专门的构建流程

1. **预检**
   - 读取项目结构、字体、配色、框架及可能存在的 `design.md`。
   - 一次性向用户索取照片、截图、真实数字等素材。
   - 禁止编造业务事实。

2. **主题发牌**
   - `theme.mjs deal` 根据需求提供三套匹配主题。
   - `draw` 根据页面任务推导页面结构，而不是套用主题的固定布局。

3. **单独构建首屏**
   - Hero 完成后先独立渲染。
   - 在其余页面尚未生成时，以“冷启动”视角进行审查，避免局部完成后难以发现整体问题。

4. **渲染与审查**
   - `sloplint --render` 在八种视口宽度下检查页面。
   - 再由具有全新上下文的子代理进行最终审查。

### 真实产品与照片支持

- 可以从真实 URL、开发服务器或应用中自行截取截图。
- 内置照片目录包含 **755 张开放许可照片**。
- 照片来自 Wikimedia Commons，并在使用页面中提供署名。
- 不使用 Unsplash、Pexels、Pixabay 等禁止 AI 工具自动选图的图库。

### 重设计与审查

支持以下调用方式：

```bash
/hallmark redesign ./src/app
/hallmark audit ./index.html
```

其中：

- **Redesign**
  - 保留原有内容和功能连接。
  - 重建视觉系统、信息结构和布局。
  - 支持只保留布局、仅修正“AI 感”等细化模式。
  - `sloplint --before` 会预先记录链接、表单字段、事件处理器和标题。
  - `sloplint --kept` 验证重设计过程中没有遗漏这些元素。
  - 最终交付包含重设计前后的并排对比。

- **Audit**
  - 只报告问题，不修改页面。

### 安装与调用

全局安装：

```bash
npx skills add nutlope/hallmark -g
```

也可只安装到当前项目。需要 **Node.js 18 或更高版本**。

支持：

- Claude Code
- Codex CLI
- Cursor
- OpenCode
- GitHub Copilot
- Claude Code 插件形式
- 从 GitHub 克隆后通过本地脚本安装

安装脚本会先验证所有主题和参考文件，再执行复制。Claude Code 还支持安装编辑时自动触发 Floor 检查的 Hook。

---

## 3. 技术栈

### 运行环境

- **Node.js 18+**
- **ES Modules**
- 主要使用 `.mjs` 脚本：
  - `scripts/theme.mjs`：主题推荐与页面结构生成
  - `scripts/sloplint.mjs`：静态检查、浏览器渲染和多尺寸检查
  - `scripts/install.mjs`：验证并安装 Skill
  - `scripts/install-hook.mjs`：为 Claude Code 安装编辑时检查 Hook

### 前端输出

- **HTML**
- **CSS**
- 最终产物为自包含页面，不依赖特定前端框架。
- 可以读取并适配现有项目中的框架、字体、配色和设计规范，但核心输出并不锁定 React、Vue、Next.js 等特定框架。

### 浏览器自动化与视觉检查

- **Puppeteer Core**
- **Google Chrome**
- 用于：
  - 页面渲染
  - 自动截图
  - 多视口宽度检查
  - 重设计前后对比
- 浏览器相关检查需要额外全局安装 Puppeteer Core 和 Chrome；未安装时仍可运行静态检查。

### AI 开发工具集成

通过 Skill 目录和命令适配以下工具：

- Claude Code
- Codex CLI
- Cursor
- OpenCode
- GitHub Copilot
- Claude Code Marketplace 插件

### 主题与设计资料

- 主题以独立参考文件形式保存在 `references/themes/`。
- 每个主题文件大小不超过 8 KB。
- 配套完成页面示例图。
- 自定义方向保存在 `references/direction.md`。
- 构建过程和设计决定会被记录在输出页面的首个 CSS 注释中。

### 图片资源

- 图片索引位于 `scripts/photos.json`。
- 仓库本身不保存图片文件，只记录 Wikimedia Commons 图片信息。
- 支持 CC0、公共领域、CC BY、CC BY-SA 等许可。
- 图片会在页面中自动署名。

### 其他

- 安装方式基于 `npx skills` 和 GitHub 仓库 `nutlope/hallmark`。
- 项目采用 **MIT License**，允许使用、修改和发布。

</details>

---

### 15. [cursor/plugins](https://github.com/cursor/plugins)
- 📅 **创建日期**：2026-01-23  
- 🔄 **最近更新**：2026-12-07  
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

这是一个 **Cursor 官方插件仓库**，为 Cursor AI 编程助手提供可复用的开发工作流、代理能力、界面组件，以及面向主流 SaaS、办公软件、业务系统和外部服务的连接器。

主要目标包括：

- 扩展 Cursor 的代码开发、审查、测试、发布、文档编写和团队协作能力。
- 通过官方及社区插件，把 GitHub、Google Workspace、Microsoft 365、CRM、广告平台、金融系统等外部服务接入 Cursor。
- 允许用户以自然语言查询数据、创建或修改记录、生成文档、管理任务，并执行部分需要预览或确认的业务操作。
- 每个插件都是仓库根目录下的**独立目录**，各自包含 `.cursor-plugin/plugin.json` 清单文件，便于单独安装、分发和校验。
- 插件按 Marketplace 分类划分为：
  - Developer Tools
  - Utilities
  - Productivity
  - Integrations
  - Finance and Legal

仓库同时包含 Cursor 官方插件，以及 Eric Zakariasson、Lauren Tan、Dylan Gattey 等贡献者开发的插件。提供的内容在 Mixpanel 条目处被截断，因此以下目录总结以可见部分为准。

---

## 2. 关键功能

### 2.1 Cursor 原生开发工作流

| 能力 | 代表插件及功能 |
|---|---|
| 教学与学习 | **Teaching**：生成技能映射、练习计划和 learning retrospective。 |
| 持续学习与记忆 | **Continual Learning**：根据对话记录增量更新 `AGENTS.md`，只保留高信号信息。 |
| 团队工程流程 | **Cursor Team Kit**：覆盖 CI、代码审查、发布、本地自动化和结果验证。 |
| 深度代码审查 | **Thermos**：对安全性和正确性进行高强度审计，使用严格代码质量标准、并行子代理和可选的“可直接合并 PR”流程。 |
| 插件开发 | **Create Plugin**：创建并验证新的 Agent 插件。 |
| 迭代式 AI 循环 | **Ralph Loop**：使用 Ralph Wiggum 模式执行自引用、反复迭代的 AI 工作流。 |
| 仓库兼容性检查 | **Agent Compatibility**：扫描 CLI/仓库兼容性，并由代理核对启动方式、参数校验和文档与实际实现是否一致。 |
| CLI 设计规范 | **CLI for Agents**：提供参数、示例化帮助信息、管道、错误处理、幂等性和 dry-run 等面向编码代理的 CLI 设计模式。 |
| 可视化审查 | **PR Review Canvas**：把 PR diff 按重要性分组并渲染为审查画布；**Docs Canvas**：把文档渲染为可导航画布。 |
| 应用与自动化开发 | **Cursor SDK**：使用 TypeScript SDK 构建应用、脚本和自动化流程。 |
| API 应用开发 | **Origin Apps**：先获取实时 Origin API 规范，再按凭据、权限范围、Webhook、分页和错误处理规则开发；包含 GitHub App 迁移规划技能。 |
| 大型任务并行化 | **Orchestrate**：把大型任务分配给云端并行代理，并设置规划者、执行者、验证者和结构化交接机制。 |
| 严格代理工程风格 | **pstack**：强调少写代码但保持高质量，并使用可并行、可信的严谨流程；**dyl-stack**：进一步强调根因分析、先算法后设计、精简且经过验证的交付，以及带视觉评审的 Figma-to-UI。 |
| 决策辅助 | **Advisor**：在重大决策、遇到阻塞或宣布任务完成之前，咨询更强的模型。 |
| 语音能力 | **Grok Voice**：提供实时语音对话、语音转文字、文字转语音和基于日志的语音会话修复循环。 |

### 2.2 生产力与知识管理

- Google Workspace：
  - Gmail：搜索、读取、起草和管理邮件。
  - Google Drive：搜索、读取、创建和共享文件。
  - Google Calendar：查询日程和安排会议。
  - Google Docs：读取、创建和编辑文档。
  - Google Sheets：读取、写入和追加表格数据。
  - Google Slides：创建、编辑和渲染演示文稿。
- Microsoft 生态：
  - Teams：搜索、读取和发送聊天及频道消息。
  - SharePoint：搜索站点、文档库、文件和列表。
  - Power BI：浏览工作区并渲染报表页面。
- 文档与知识：
  - Coda：搜索文档、读取页面和更新表格。
  - Craft、Mem、Readwise：管理文档、笔记、收藏和高亮内容。
  - Guru：搜索企业知识并生成带依据的回答。
  - Lark、Lark Base、Feishu：管理协作文档、表格、消息和群组。
- 项目与个人管理：
  - Todoist、Calendly、Wrike、Smartsheet。
- 可视化内容生成：
  - Gamma：生成演示文稿、文档和网页。
  - Excalidraw：绘制并导出手绘风格图表。

### 2.3 开发、数据与企业系统

- GitHub：管理仓库、Issue、PR 和 Actions。
- Playwright：在真实浏览器中导航、点击、截图和执行测试。
- Google Cloud BigQuery：浏览数据集与表并执行 SQL 查询。
- Databricks Genie：使用自然语言查询工作区数据。
- Mixpanel：分析事件、漏斗、用户路径和留存。
- Statsig：管理功能开关、实验、动态配置和指标。
- Tailscale：让代理访问私有 Tailnet 中的 MCP 服务。
- ServiceNow：调用管理员在 ServiceNow 实例中发布的工具。
- Vanta：查询和修复合规测试、控制项、框架、风险及漏洞。
- Microsoft Dynamics 365 Business Central：管理客户、供应商、商品、销售采购文档和总账。
- SAP S/4HANA Cloud：处理业务伙伴、产品、订单、供应商发票和日记账项目。

### 2.4 销售、营销和客户运营

- CRM 与销售：
  - Salesforce、HubSpot、Attio、HighLevel。
  - Zoho CRM、Zoho Desk、Zoho Books。
  - Gong：获取客户概况、商机洞察和通话摘要。
- 营销与广告：
  - Google Ads、Google Analytics、Google Search Console。
  - X Ads、Meta Ads、TikTok for Business。
  - Semrush、Ahrefs：关键词、外链、排名、流量和竞品研究。
  - Similarweb、Meltwater：网站流量、媒体与社交提及分析。
  - Profound：跟踪 AI 可见度、情感和引用情况。
- 线索与邮件自动化：
  - Clay、Outreach、Amplemarket。
  - Klaviyo、Customer.io、MailerLite、Brevo。
- 表单与线索：
  - Typeform、Jotform、Hunter、GoDaddy。
- 客户支持：
  - Intercom：搜索会话、联系人和帮助中心文章。

### 2.5 招聘、人力与团队管理

- Ashby、Workable：搜索候选人、准备面试、推进招聘流程。
- Upwork：搜索人才、发布职位并管理合同。
- Workday：查询员工、组织、休假、薪资和招聘数据。
- Rippling：查询人员、休假和公司政策，提交休假申请并起草招聘流程。
- Gusto：管理薪资、员工、承包商、休假和报表。
- FitMetrics：管理 Trainerize 客户、检查记录、营养数据和训练计划。

### 2.6 会议、沟通与协作

- Zoom、Circleback、Fireflies、Otter、Fathom：
  - 搜索会议记录；
  - 获取转录、摘要和行动项；
  - 查询会议历史。
- WhatsApp Business：发送消息并管理模板、联系人和号码。
- RingCentral Phone：读取通话、AI 通话笔记、短信、语音信箱和传真。
- RingCentral Chat：管理团队聊天、帖子、消息、任务和备注。

### 2.7 财务、支付、投资与交易

- 财务及费用：
  - Navan、Brex、Xero、Intuit QuickBooks。
  - QuickBooks 覆盖损益、现金流、资产负债、应收应付、发票、报价、经常性发票、付款链接、薪资和业务比较分析。
- 企业支付与账务：
  - Square：管理支付、订单、商品目录、客户和发票。
- 投资与市场数据：
  - Webull、S&P Global、Interactive Brokers、Daloopa、PitchBook。
  - 可查询持仓、余额、损益、财务基本面、报价、交易和机构研究资料。
- 证券与加密交易：
  - Robinhood、Coinbase、eToro Trading。
  - 支持查看账户和市场数据、预览交易、生成交易指令，部分操作可在 Agentic 账户中执行。
- 其他金融账户：
  - Finance、Finary、OnePay、Questrade、X Money。
- 电商与配送：
  - Shopify：查询商品、订单、客户、库存和销售数据。
  - Gopuff：通过官方 MCP 服务搜索商品、管理购物车并下单。
  - Uber Courier：报价、预约、追踪和取消包裹配送。

### 2.8 整体特性

- 插件化：每个功能均可独立安装、配置和扩展。
- 覆盖“读、写、生成、分析、执行”多种操作模式。
- 对敏感业务操作提供预览、起草、用户确认或只生成建议等机制，例如广告变更、证券交易和 Tesla 命令。
- 同时支持通用开发工具、企业 SaaS、个人生产力、团队协作和垂直行业系统。

---

## 3. 技术栈

### 3.1 明确给出的技术

| 技术或机制 | 用途 |
|---|---|
| **Cursor Plugin System** | 项目的核心运行与分发平台。 |
| **`.cursor-plugin/plugin.json`** | 每个插件的清单文件，用于定义插件元数据和 Marketplace 信息。 |
| **JSON** | 插件清单的配置格式。 |
| **TypeScript** | `cursor-sdk` 插件明确使用 TypeScript SDK 构建应用、脚本和自动化。 |
| **Agent Skills / Agent Workflows** | 实现技能映射、持续记忆、审查、并行代理、验证、结构化交接等 AI 工作流。 |
| **外部服务 API** | 大量集成通过各 SaaS、CRM、云平台和业务系统的 API 查询或修改数据。 |
| **MCP（Model Context Protocol）** | 用于 Tailscale 私有 MCP、ServiceNow 工具、Gopuff 官方 MCP 等集成。 |
| **Playwright** | 实现真实浏览器导航、交互、截图和自动化测试。 |
| **SQL** | BigQuery 插件支持直接运行 SQL 查询。 |
| **实时 API 规范获取** | Origin Apps 插件要求先获取最新 API 规范，再按规范实现凭据、scope、Webhook、分页及错误处理。 |
| **Canvas 渲染** | PR Review Canvas 和 Docs Canvas 用于把 diff 或文档转换为可视化、可导航界面。 |

### 3.2 仓库组织方式

- 仓库根目录中的每个插件目录都是独立插件。
- 第三方服务插件集中放在 `third_party/` 目录。
- Marketplace 展示名称、作者、分类和描述来自插件清单。
- 仓库包含多个作者和大量不同领域插件，不是一个单一业务应用。

### 3.3 可见内容中未明确的技术信息

所给 README 没有说明：

- 统一的构建系统或包管理器；
- 除 TypeScript SDK 外的通用实现语言；
- 依赖版本与运行环境；
- 测试、发布和 CI 配置；
- Canvas 的具体前端框架；
- 所有插件是否统一采用同一种 API 或 MCP 接入方式。

因此可以确定这是一个以 **JSON 插件清单 + Cursor Agent 能力 + 外部 API/MCP 集成**为核心的技术体系，但不能仅凭该 README 推断其完整的前后端框架栈。

</details>

---

### 16. [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills)
- 📅 **创建日期**：2026-01-02  
- 🔄 **最近更新**：2026-12-07  
- ⭐ **Stars**：0（日 +0｜周 +0｜月 +0）  
- 📝 **描述**：Teach your agent to use Obsidian and open formats including Markdown, Bases, JSON Canvas.  

<details>
<summary><b>📄 README 摘要</b></summary>

## 1. 项目用途

这是一个面向 **Obsidian** 的官方 **Agent Skills（智能体技能）** 集合，用于让各类 AI 智能体直接创建、编辑和管理 Obsidian 知识库内容。

项目遵循 [Agent Skills 规范](https://agentskills.io/specification)，因此可与多种支持 Skills 的客户端和开发工具配合使用，包括 Claude、Claude Code、ChatGPT、Codex、Dots、Antigravity、Cursor、GitHub Copilot、Grok Bot、Hermes Agent、Kiro、Muse、OpenCode、Gemini CLI 等。

项目同时提供：

- 面向各智能体平台的插件市场安装方式。
- 通过 GitHub 仓库和 `npx skills` 的通用安装方式。
- Obsidian 专用插件清单及版本维护脚本。
- 面向 Gemini CLI 的发布包生成与 GitHub Release 集成。

## 2. 主要功能

### 七项核心技能

| 技能 | 功能 |
|---|---|
| `obsidian-markdown` | 创建和编辑 Obsidian Flavored Markdown（`.md`），支持双向链接、嵌入、Callout、属性及其他 Obsidian 专有语法。 |
| `obsidian-bases` | 创建和编辑 Obsidian Bases（`.base`），支持视图、过滤器、公式和汇总。 |
| `json-canvas` | 创建和编辑 JSON Canvas（`.canvas`）文件，管理节点、边、分组及连接关系。 |
| `obsidian-cli` | 通过 Obsidian CLI 操作知识库，包括插件和主题开发。 |
| `obsidian-headless` | 使用 Obsidian Headless 在命令行中同步和发布知识库，无需运行桌面应用。 |
| `defuddle` | 使用 Defuddle 从网页提取干净的 Markdown，移除无关内容以节省模型 Token。 |
| `knap` | 使用 Knap 根据 JSON 或 CSV 数据渲染 Markdown 模板，并支持批量生成文件。 |

### 多平台安装与兼容

- **Claude / Claude Code**：可从 Claude 官方插件目录安装，也支持通过 `claude plugin marketplace add` 和 `/plugin` 命令安装；后续可执行 `claude plugin update` 更新。
- **ChatGPT / Codex / Dots**：可从 ChatGPT 插件目录安装，也可通过 `codex plugin marketplace add obsidianmd/obsidian-skills` 添加仓库。
- **Antigravity**：通过 `agy plugin install` 直接安装 GitHub 仓库。
- **Grok Bot**：从官方插件页面添加。
- **Cursor**：从 Cursor Marketplace 安装。
- **Hermes Agent**：从 Hermes Marketplace 安装，或执行 `hermes plugins install obsidian`。
- **Kiro**：通过 `kiro-cli powers install obsidian` 安装。
- **GitHub Copilot、OpenCode 等其他智能体**：可执行：
  ```sh
  npx skills add https://github.com/obsidianmd/obsidian-skills
  ```
  也可将 `plugins/obsidian/skills/` 下的技能目录手动复制到智能体的 Skills 目录，例如 `~/.copilot/skills/`。
- **Muse**：可要求 Muse 从 GitHub 仓库安装；由于 Muse 运行在 Meta 云端，不能使用 `obsidian-cli`，但可通过 Obsidian Headless 在云端登录并同步知识库。

### 发布与版本维护

- 使用 `./scripts/bump.sh` 统一更新所有插件清单中的版本号：
  ```sh
  ./scripts/bump.sh patch
  ```
  同时支持 `major`、`minor` 或指定版本，如 `1.1.0`。
- Gemini CLI 从最新 GitHub Release 安装，因此每个版本都需要发布带对应版本号的 Release。
- `Gemini release archive` 工作流会生成并附加 `obsidian-gemini.tar.gz`，其中包含技能的实际副本。
- Release 必须只包含这一个附件，否则 Gemini CLI 会回退到源码压缩包，而源码包中不包含 Gemini 清单。
- 可在本地运行 `./scripts/package-gemini.sh` 构建该归档。

## 3. 技术栈

- **技能规范**：Agent Skills Specification。
- **主要内容格式**：
  - Obsidian Flavored Markdown：`.md`
  - Obsidian Bases：`.base`
  - JSON Canvas：`.canvas`
  - Knap 模板数据：JSON、CSV
- **Obsidian 工具链**：
  - Obsidian 官方插件机制
  - Obsidian CLI
  - Obsidian Headless
- **内容处理工具**：
  - Defuddle：网页 Markdown 提取
  - Knap：模板渲染与批量文件生成
- **安装与分发工具**：
  - 各平台的插件市场及 CLI
  - `npx skills`，基于 Node.js/npm 生态
  - GitHub 仓库与 GitHub Releases
- **构建和发布工具**：
  - Bash/Shell 脚本：`bump.sh`、`package-gemini.sh`
  - GitHub Actions 工作流
  - `tar.gz` 发布归档
  - 插件清单文件（manifest）

README 未说明项目主体采用的具体编程语言或框架；从现有内容看，核心以标准化技能目录、Markdown/JSON 等文本格式、Shell 脚本和各智能体插件机制为主。

</details>

---

