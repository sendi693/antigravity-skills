# antigravity-skills

面向 Antigravity 适配的 `pstack` 工作流与工程原则技能集合，帮助你通过结构化的流程、多路并行探索与严格验证，写出更精简、更高质量的代码。

> **来源说明**：本仓库技能源自 [cursor/plugins/pstack](https://github.com/cursor/plugins/tree/main/pstack)，在此基础上针对 Antigravity 的目录结构、全局规则与子代理工具接口进行了适配。

## 快速开始

1. **配置模型与推理预算**：运行 `/setup-pstack`，根据当前可用模型生成 `~/.gemini/config/rules/pstack-models.md`。
2. **启动复杂任务**：使用 `/poteto-mode` 描述你的目标与验收标准，系统会自动匹配对应的 Playbook 并编排所需技能。
3. **随时查看帮助**：输入 `/poteto-help` 获取技能选择与使用建议。

---

## 技能分类说明

### 1. 核心模式与配置
- **`poteto-mode`**：核心任务编排模式，按场景自动匹配 Playbook（功能开发、Bug 修复、性能优化、重构、发版、PR 跟进等）。
- **`setup-pstack`**：检测当前可用子代理模型，配置各角色的模型与推理预算。
- **`poteto-help`**：交互式指南，解答如何使用及如何为当前场景挑选技能。
- **`figure-it-out`**：当任务跨度大或没有现成 Playbook 时，自主拆解并推进问题。

### 2. 多路并行与对抗评审
- **`arena`**：并行拉起多个候选方案，按评分标准交叉评审后择优嫁接，避免单一思路锁定。
- **`swarm`**：并行分片处理大规模任务，或对同一任务多路竞速并汇总结果。
- **`interrogate`**：对抗式代码/设计审查，尝试用真实运行结果证伪改动中的盲点。

### 3. 架构设计、代码理解与重构
- **`architect`**：在修改跨模块边界前先梳理数据流与接口形态。
- **`blast-radius`**：评估改动的影响范围与波及面。
- **`how` / `why`**：分别用于快速理清“代码目前是怎么工作的”和“当初为什么这么设计”。
- **`reframe` / `sharpen`**：重新界定问题本质，打磨并收敛模糊的需求或方案。
- **`statechart`**：用状态机建模与形式化视角梳理复杂状态流转。
- **`tdd`**：测试驱动开发流程。
- **`typescript-best-practices`**：TypeScript 工程实践与类型约束规范。

### 4. 质量清理与输出规范
- **`no-comments`**：清理冗余注释与过度解释，只保留必要的约束说明。
- **`no-prose` / `unslop`**：精简文档与回复中的废话和套话，保持高信息密度。
- **`technical-writing`**：规范技术文档、PR 描述与 Commit 信息的写作风格。
- **`benchmark-checklist`**：基准测试与性能数据汇报检查清单。
- **`correct` / `bro`**：用于代码审查纠偏与思路核对。

### 5. 验证技能生成与维护
- **`create-verification-skill` / `maintain-verification-skill`**：为当前项目生成与维护端到端验证技能（`.agents/skills/verify-<app>/`），让 Agent 能像真实用户一样驱动应用并留存证据。
- **`create-formal-verification-skill` / `maintain-formal-verification-skill`**：为关键不变量或并发逻辑生成与维护形式化验证技能。

### 6. 记忆、复盘与自动化
- **`recall`**：检索并回顾历史会话记录。
- **`reflect`**：复盘当前任务中的经验与问题，沉淀为技能改进。
- **`automate-me`**：从历史对话中提炼你的工作习惯，生成专属模式技能。
- **`show-me-your-work`**：对长耗时或无人值守任务，核对执行日志与实际产出是否一致。
- **`ketchup` / `ketchup-video` / `teach` / `in-your-own-words` / `make-bot-ui`**：进度同步、知识讲解、用自己的话复述意图以及自动化机器人页面搭建。

### 7. 工程原则集（`principle-*`）
包含 24 条可按需调用的底层工程原则，涵盖问题定位、设计与验证全流程：
- **问题思考与边界**：`principle-attack-the-premise`、`principle-foundational-thinking`、`principle-redesign-from-first-principles`、`principle-model-the-domain`、`principle-boundary-discipline`、`principle-exhaust-the-design-space`
- **最小化与结构化**：`principle-laziness-protocol`、`principle-subtract-before-you-add`、`principle-minimize-reader-load`、`principle-encode-lessons-in-structure`、`principle-type-system-discipline`
- **执行与并发安全**：`principle-fix-root-causes`、`principle-build-the-lever`、`principle-make-operations-idempotent`、`principle-migrate-callers-then-delete-legacy-apis`、`principle-separate-before-serializing-shared-state`、`principle-sequence-verifiable-units`、`principle-never-block-on-the-human`、`principle-guard-the-context-window`
- **验证与结果导向**：`principle-prove-it-works`、`principle-test-behavior-not-implementation`、`principle-explain-the-number`、`principle-experience-first`、`principle-outcome-oriented-execution`
