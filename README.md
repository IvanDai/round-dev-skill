<div align="center">

<img src="assets/banner.png" alt="Ratchet — 面向 AI 编程智能体的 6 阶段工程工作流" width="100%" />

<p>
  <strong>简体中文</strong> · <a href="docs/README.en.md">English</a>
</p>
<p>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-E05A2B?style=flat-square" alt="License: MIT" /></a> <img src="https://img.shields.io/badge/Agent%20Skills-SKILL.md-18181B?style=flat-square" alt="Agent Skills" />
</p>

</div>

> **round-dev-skill（Ratchet 棘轮）** 是一个面向 AI 编程智能体的有状态、轮次驱动开发工作流 Skill（主唤醒词 `round-dev`，同时支持 `ratchet` 等效唤醒）。
>
> - 把平时零散易乱的 AI 编程过程，梳理成一轮一轮清晰的闭环，像棘轮扳手一样一格一格持续正向推进。
> - 只需用大白话告诉它这轮想做什么，它就会带你走完 6 阶段工程闭环（`DISCUSS -> CHARTER -> EXECUTE -> REPORT -> REVIEW -> CLOSE`）。
> - 全程无需手写文档：需求范围、本轮进度与迭代记录自动保存在本地 `.ratchet/` 目录，每轮结项时还会把踩坑教训与个人偏好自动沉淀为不超过 120 行的长期规则。



## 🛠️ 安装方式

### 1. Agent 自动安装

直接将下面这句话发给 **Codex**、**Antigravity** 或 **Claude Code**，Agent 会自动拉取本仓库的 `docs/INSTALL.md` 并完成安装：

```text
请读取 GitHub 仓库 IvanDai/round-dev-skill 中的 docs/INSTALL.md 并按步骤帮我安装 round-dev skill
```

#### Codex 内置安装器

```text
$skill-installer IvanDai/round-dev-skill (skills/round-dev)
```

### 2. 命令行安装（`npx skills`）

```bash
# 全局安装（所有仓库通用）
npx skills add IvanDai/round-dev-skill -g

# 仅安装到当前项目
npx skills add IvanDai/round-dev-skill
```

#### 指定目标 Agent

```bash
npx skills add IvanDai/round-dev-skill -g -a codex
npx skills add IvanDai/round-dev-skill -g -a antigravity
npx skills add IvanDai/round-dev-skill -g -a claude-code
```

### 3. 手动复制

克隆 `IvanDai/round-dev-skill` 后，将 `skills/round-dev/` 复制到对应目录（首次执行 `init` 时会自动在同级目录新建 `ratchet` 等效别名）：

| 智能体 | 项目级目录 | 全局目录 | 触发方式 |
| :--- | :--- | :--- | :--- |
| **Google Antigravity** | `.agents/skills/round-dev/` | `~/.gemini/config/skills/round-dev/` | `/round-dev`、`/ratchet` 或自然语言 |
| **OpenAI Codex** | `.agents/skills/round-dev/` | `~/.agents/skills/round-dev/` | `$round-dev`、`$ratchet` 或 `/skills` |
| **Claude Code** | `.claude/skills/round-dev/` | `~/.claude/skills/round-dev/` | `/round-dev`、`/ratchet` 或自然语言 |
| **Cursor / 其他** | `.agents/skills/round-dev/` | `~/.agents/skills/round-dev/` | `/round-dev`、`/ratchet` 或自然语言 |

## 🚩 核心工作流

平时直接用 AI 写代码，最常遇到三个问题：

1. **话还没说完就开始乱改代码**：需求边界没对齐，AI 顺手重构了你根本不想动的文件。
2. **聊久了上下文发散**：大段源码和报错日志把主对话撑爆，越到后面越容易改坏老功能。
3. **同一个坑反复踩**：每次开新对话，你的代码习惯、审美偏好和踩过的雷都要重新讲一遍。

`round-dev`（`ratchet`）做的事情很简单：把开发拆成**多个轮次**（Round），每轮 6 阶段闭环。你不用手写任何 PRD，只要像平时一样聊天，AI 就会先对齐范围、再隔离改代码并跑校验、最后把这轮踩过的坑和你的偏好自动沉淀下来——装好之后只需初始化一次，马上就能按这个节奏稳步干活。

```mermaid
flowchart LR
    INIT["INIT（每仓库一次）<br/>仓库测绘 · .gitignore · AGENTS.md · Subagent"] --> DISCUSS

    subgraph ROUND ["单轮开发闭环"]
        direction LR
        DISCUSS["1/6 DISCUSS<br/>禁止改代码<br/>确认人话总结"]
        CHARTER["2/6 CHARTER<br/>锁定范围与<br/>文件白名单"]
        EXECUTE["3/6 EXECUTE<br/>领域 Subagent<br/>+ 构建校验"]
        REPORT["4/6 REPORT<br/>变更日志 +<br/>验收清单"]
        REVIEW["5/6 REVIEW<br/>反馈迭代<br/>Iter 1 -> K"]
        CLOSE["6/6 CLOSE<br/>提炼规则<br/>（<= 120 行）"]

        DISCUSS -->|确认| CHARTER --> EXECUTE --> REPORT --> REVIEW
        REVIEW -->|继续修改| EXECUTE
        REVIEW -->|满意结项| CLOSE
    end

    CLOSE -.->|"写入 .ratchet/rules/"| DISCUSS
```

### 核心优势

- 每次回复的第一行都会输出单行阶段状态提示，即使新开会话也能立刻确认当前进度：

```markdown
> **[ratchet] Round 03 | Stage 5/6: REVIEW (Iter 2)** — _Reply with feedback to iterate, or confirm done -> CLOSE_
```

- **`DISCUSS` 阶段禁止改代码**：先用自然语言明确“改什么、不动什么、怎么验”，等你确认后再立项执行。
- **领域 Subagent 隔离**：`init` 根据仓库目录划分 2~4 个领域角色（如 `worker-ui`、`worker-core`），约束文件修改白名单与禁改路径；不支持原生 Subagent 的环境自动平滑降级。
- **汇报前强制校验**：每次 `REPORT` 前必须执行 `.ratchet/project-profile.md` 中配置的构建、测试或类型检查命令。
- **有上限的长期记忆**：结项时自动将打回根因写入 `.ratchet/rules/lessons.md`，将个人偏好写入 `preferences.md`，两个文件均严格控制在 120 行以内，超出自动合并精简。
- **不污染 Git**：`init` 默认将 `.ratchet/` 加入 `.gitignore`。

## 💡 快速上手

### 1. 仓库初始化

进入项目目录，执行 `/round-dev init`（或 `/ratchet init`，Codex 用 `$round-dev init` / `$ratchet init`）。AI 会先只读扫描你的仓库，列出检测到的构建/测试命令、禁改目录、高风险大文件以及建议划分的领域 Subagent，你确认后就会自动生成 `.ratchet/`、配置 `.gitignore` 并注入 `AGENTS.md` 受管块。

**重新初始化（`re-init`）**

当项目目录结构大改、换了构建命令，或者你想重新调整 Subagent 分工时，直接运行 `/round-dev re-init`（或 `/ratchet re-init`）。它会重新测绘仓库并刷新配置，但会**完整保留**你之前在 `lessons.md` 和 `preferences.md` 里攒下来的规则，不用担心记忆丢失。

### 2. 进入工作流

推荐的节奏非常轻松：**一个独立需求 = 一个干净对话 = 一个 Round**。这一轮聊完结项，下个需求直接新开一个对话就行——因为项目画像、当前轮次和历史规则都存在 `.ratchet/` 里，新对话一上来就能无缝接续，上下文永远保持清爽。

1. **聊需求（DISCUSS）**：直接用大白话告诉 AI 这轮想做什么（比如“给列表加个按时间筛选”）。**这一步 AI 绝对不会动代码**——它会先悄悄读一遍你的项目画像、偏好和错题本，只在有歧义的地方追问 2~3 个关键问题，然后给你一份简洁的「人话总结」（这轮改什么、绝不动什么、待会儿怎么验）。
2. **确认开干（CHARTER -> EXECUTE -> REPORT）**：你回复一句“可以，开始”，AI 就会自动把方案落盘到 `01-charter.md`，拆出原子任务派给对应的领域 Subagent 去写代码，改完后自动跑通构建/测试校验，最后把改动记录写进 `02-changelog.md`，给你一份简明的改动摘要和人工验收清单。
3. **实测挑毛病（REVIEW）**：你照着验收清单点一点、跑一跑，哪里不好用或样式不对，直接在对话里吐槽就行。AI 会先记下问题根因，只针对受影响的模块做 `Iter 2`、`Iter 3` 修改并重新校验汇报，直到你觉得满意。
4. **满意结项（CLOSE）**：回复一句“满意了，结束这轮”，AI 会把这轮踩过的坑提炼进 `lessons.md`、把你的习惯记进 `preferences.md`（自动控在 120 行以内），并在结项报告里把新增/修改的规则全列出来给你看，有不满意的当场就能删改。完事后直接新开对话，准备下一轮！

完整对话示例见 [docs/walkthrough.md](docs/walkthrough.md)。

## 📚 常用指令

> `round-dev` 与 `ratchet` 完全等效，以下指令均可互换使用（Codex 请将 `/` 换为 `$`）。

| 指令 | 说明 |
| :--- | :--- |
| `/round-dev init` · `/ratchet init` | 测绘仓库、更新 `.gitignore`、注入 `AGENTS.md` 受管块、初始化 `.ratchet/` |
| `/round-dev re-init` · `/ratchet re-init` | 重新测绘仓库并刷新 Subagent 定义（完整保留已有规则与偏好） |
| `/round-dev status` · `/ratchet status` | 查看 `.ratchet/state.md` 中的当前轮次、阶段与任务进度 |
| `/round-dev rules` · `/ratchet rules` | 查看或调整 `lessons.md` 与 `preferences.md` 中的规则 |

## 🔗 开源协议

[MIT](LICENSE) — IvanDai
