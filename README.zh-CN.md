# Memory Landscape Review

[English](./README.md) | 简体中文

Use when the user wants to review auto-memory, promote durable instructions into CLAUDE.md or local memory, and clean up duplicates or conflicts.

## 这个技能是做什么的

Memory Landscape Review 把 Claude Code 中可复用的一类工作流提取成独立 skill 仓库，方便在不同智能体环境里直接安装、复用和持续维护。

## 核心特点

- 聚焦单一能力边界，适合公开分发
- 仓库根目录就是 skill 根目录
- 内置 `agents/openai.yaml` 元数据
- 保留来源说明，便于追踪提取依据
- 提供中英文双语 README

## 擅长场景

- Review and reorganize memory layers
- 执行 `SKILL.md` 中定义的标准工作流
- 为智能体或操作者提供稳定、可复用的输出

## 示例请求

- Review my auto-memory and tell me what belongs in durable memory.
- Find duplicate or conflicting instructions across memory layers.

## 工作流程

1. Gather repo memory files and current auto-memory context.
2. Classify each entry as repo-wide, personal, team-wide, or temporary.
3. Detect duplicates, conflicts, and outdated instructions.
4. Present a grouped report before making any changes.
5. Only apply promotions or cleanup after explicit approval.

## 输入

- Repo memory files
- Auto-memory state
- User preference for shared vs local memory

## 输出

- Promotion proposals
- Conflict cleanup report
- No-change recommendations

## 成功标准

- Durable memory candidates are identified clearly.
- Duplicates and stale entries are surfaced.
- No edits happen before approval.

## 不适用场景

- Silently editing memory files
- Guessing personal vs shared intent when ambiguous

## 安装方式

### 作为独立 skill 使用

克隆本仓库，并将仓库根目录放入兼容的 skill 目录即可。

### 从合集仓库使用

该 skill 也收录在总仓库中：

- [claude-code-skills-extract](https://github.com/wimi321/claude-code-skills-extract)

## 仓库结构

- `SKILL.md`：技能主定义
- `README.md`：英文说明
- `README.zh-CN.md`：中文说明
- `agents/openai.yaml`：面向智能体 UI 的元数据
- `references/`：来源与补充说明
- `LICENSE`：开源许可证

## 来源说明

Derived from `src/skills/bundled/remember.ts`.

## 相关项目

- 总仓库：[claude-code-skills-extract](https://github.com/wimi321/claude-code-skills-extract)
- 当前仓库：[memory-landscape-review-skill](https://github.com/wimi321/memory-landscape-review-skill)
