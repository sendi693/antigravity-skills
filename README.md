# antigravity-skills

面向 Antigravity 深度适配的 `pstack` 工作流与工程原则技能集合，帮助你通过结构化的流程、多路并行探索与严格验证，写出更精简、更高质量的代码。

> **来源说明**：本仓库技能源自 [cursor/plugins/pstack](https://github.com/cursor/plugins/tree/main/pstack)，在此基础上针对 Antigravity 的目录结构、原生工具（`invoke_subagent`、`update_steps`、`ask_question`、`create_trigger`、`generative_ui`、`browser`）与模型层级（`inherit` / `pro` / `flash` / `flash_lite`）进行了全面适配与精简。

## 快速开始

1. **安装或引入**：将 `skills/` 目录放入项目的 `.agents/skills/` 或全局 `~/.gemini/config/skills/` 下（也可作为插件安装）。
2. **启动复杂任务**：在对话中提及 `poteto-mode` 并描述你的目标与验收标准，系统会自动匹配对应的 Playbook 并编排所需技能。
3. **随时查看帮助**：提及 `poteto-help` 获取技能选择与使用建议。

---

## 技能分类说明（共 30 个技能）

### 1. 核心模式与导航
- **`poteto-mode`**：核心任务编排模式，按场景自动匹配 Playbook（功能开发、Bug 修复、性能优化、重构、发版、PR 跟进等）。
- **`poteto-help`**：交互式指南，解答如何使用及如何为当前场景挑选技能。
- **`figure-it-out`**：当任务跨度大或没有现成 Playbook 时，自主拆解并推进问题。

### 2. 多路并行与对抗评审
- **`arena`**：并行拉起多个候选方案，按评分标准交叉评审后择优嫁接，避免单一思路锁定。
- **`interrogate`**：对抗式代码/设计审查，要求只保留被真实运行结果证伪的缺陷。

### 3. 架构设计、代码理解与重构
- **`architect`**：在修改跨模块边界前先梳理数据流与接口形态。
- **`blast-radius`**：评估改动的影响范围与波及面。
- **`how` / `why`**：分别用于快速理清“代码目前是怎么工作的”和“当初为什么这么设计”。
- **`reframe` / `sharpen`**：重新界定问题本质，打磨并收敛模糊的需求或方案。
- **`tdd`**：测试驱动开发流程。
- **`typescript-best-practices`**：TypeScript 工程实践与类型约束规范。

### 4. 质量清理与输出规范
- **`no-comments`**：审计并清理冗余注释与过度解释，只保留有实证的外部约束说明。
- **`no-prose` / `unslop`**：精简文档与回复中的废话和套话，保持高信息密度。
- **`technical-writing`**：规范技术文档、PR 描述与 Commit 信息的写作风格。
- **`benchmark-checklist`**：基准测试与性能数据汇报检查清单。
- **`correct` / `bro`**：用于代码审查纠偏与大白话复述。

### 5. 验证技能生成与维护
- **`create-verification-skill` / `maintain-verification-skill`**：为当前项目生成与维护端到端验证技能（`.agents/skills/verify-<app>/`），让 Agent 能像真实用户一样驱动应用并留存证据。

### 6. 记忆、复盘与协作
- **`recall`**：从可用记录与代码/PR 状态中重建近期工作上下文。
- **`reflect`**：复盘当前任务中的经验与问题，沉淀为技能改进。
- **`automate-me`**：从交互与历史中提炼你的工作习惯，生成专属 `-mode` 技能。
- **`show-me-your-work`**：为长耗时或无人值守任务记录可审计的决策日志。
- **`ketchup` / `teach` / `in-your-own-words`**：进度同步、知识讲解与用自己的话复述意图。

### 7. 工程原则集（`engineering-principles`）
将 24 条底层工程原则统一收纳于 [`skills/engineering-principles/`](skills/engineering-principles/SKILL.md)（按需读取 `references/<name>.md`，避免常驻占用上下文）：
- **问题思考与边界**：`attack-the-premise`、`foundational-thinking`、`redesign-from-first-principles`、`model-the-domain`、`boundary-discipline`、`exhaust-the-design-space`
- **最小化与结构化**：`laziness-protocol`、`subtract-before-you-add`、`minimize-reader-load`、`encode-lessons-in-structure`、`type-system-discipline`
- **执行与并发安全**：`fix-root-causes`、`build-the-lever`、`make-operations-idempotent`、`migrate-callers-then-delete-legacy-apis`、`separate-before-serializing-shared-state`、`sequence-verifiable-units`、`never-block-on-the-human`、`guard-the-context-window`
- **验证与结果导向**：`prove-it-works`、`test-behavior-not-implementation`、`explain-the-number`、`experience-first`、`outcome-oriented-execution`
