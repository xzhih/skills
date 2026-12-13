# xzhih skills

[English](README.md) | 简体中文

六个 skill 都能独立安装和使用。按想拿到的结果选择入口。示例用 `$名称`，其他工具可以用自己的调用方式，或让模型直接读 `skills/<名称>/SKILL.md`，保留同目录下的配套文件。

## 安装

运行以下命令，按提示选择要安装的 skill 和目标 agent：

```sh
npx skills add xzhih/skills
```

只查看可用 skill，不安装：

```sh
npx skills add xzhih/skills --list
```

## 选择入口

| 入口 | 什么时候用 | 做到哪里停 |
|---|---|---|
| `$steady-coding` | 处理日常请求，例如改提示词、写实用指南、改一处配置或查一个故障 | 提示词可以直接复制，指南让读者离开对话也能照做。只查原因时，交付证据、能确定的原因和仍需区分的解释。 |
| `$dev-flow` | 改代码前要先定设计、迁移时要协调多个调用方，或需要持续优化到目标值。也可以点名选流程或继续交接。 | 按需讲解、排查、修复、重构、优化或交付。小修直接改并验证，只要求维护文档就交付相应页面。 |
| `$explain` | 想看懂已有功能、改动、设计选择或 UI 结构 | 沿同一次操作，从控件和状态归属讲到事件处理和界面结果。区分有记录的设计理由与推断。默认在对话里讲，要求留档时再写。 |
| `$team-orchestration` | 想讨论分工、并行交付、比较同题多解，或让多人分头审查 | 讨论止于分工、依赖和验收。Worker 开工前读指定 skill。负责人验证集成结果，用同一组标准比较候选方案，或汇总所有有证据的审查发现。 |
| `$agent-plan` | 点名梳理需求、写行为规格、选架构、排实施步骤或设计验收 | 可以只要其中一项。重要架构选择用同一调用方和故障比较两种结构。复杂需求用 Mermaid 树标出保留、暂定和舍弃的分支及理由。旧计划按现状修订，已确认但缺条件的验收保持待验证。 |
| `$agent-review` | 审查指定计划、PR 或结果，或在仓库、分支、指定范围内寻找改进机会 | 通常一人查明问题、严重程度和覆盖缺口。要求多人审查时，针对同一版本按风险出题。复审核对修复证据，改进审计按收益和风险排序。只要求审查时交付报告。 |

在 Codex 中，`steady-coding`、`agent-review` 和 `dev-flow` 可以自动选用。直接使用 `explain`、`agent-plan` 或 `team-orchestration` 时点名即可。其他工具也可以用[这些请求示例](docs/skill-evals/routing-cases.md)检查该选哪个入口、做到哪里停。

## 常见选择

写代码和审查代码时，从第一性原理出发，遵循奥卡姆剃刀，选择满足调用方需求的最简单方案。

- **修复或规划**。能直接验证的小修交给 [steady-coding](skills/steady-coding/SKILL.md)。若发现要先定共享协议，[dev-flow](skills/dev-flow/SKILL.md) 沿用已有复现和验证结果。它默认由一个 agent 执行，自带四份可独立使用的流程手册。只要迁移计划时，交付计划就停。
- **重构或优化**。[纯重构](skills/dev-flow/playbooks/deliver.md#refactor-with-the-same-behavior)用相同输入对比输出、错误和副作用。[优化](skills/steady-coding/references/engineering-checks.md#compare-optimizations)用相同工作量做 A/B 对照，每次撤掉一项改动做消融实验。[持续优化](skills/dev-flow/playbooks/optimize.md#sustained-optimization)先定目标和停止条件。
- **排查或审查**。[排查](skills/steady-coding/references/engineering-checks.md#distinguish-the-cause)用证据区分可能的原因。[审查](skills/agent-review/SKILL.md#review-a-specified-artifact)从直接和间接调用方核对结论。遇到重复错误，用旧错和正确用例检验 lint、CI 检查或回归测试等[防复发措施](skills/steady-coding/references/engineering-checks.md#prevent-a-recurring-error)。
- **设计或执行**。[规划](skills/agent-plan/SKILL.md#architecture-decisions)给出区分方案的最小实验，要求[执行实验](skills/dev-flow/playbooks/deliver.md#settle-a-design-choice)时再交付实测结果。
- **分工或接手**。[团队协作](skills/team-orchestration/SKILL.md#assign-verification-once)时，每个组件保留一位修改人，每项[可复跑的检查](skills/dev-flow/playbooks/deliver.md#hand-off-a-repeatable-check)由一人负责。共享实现工作量大时先约定协议，用同一版本的 mock 并行联调，再接入真实实现验证。[交接](skills/dev-flow/SKILL.md#handoff-and-resume)保留运行中的任务、负责人和有效结果。优先复用已有记录，必要时新建 `docs/dev-flow/<slug>.md`。恢复时先查实时状态。

## 迁移旧调用

| 已合并的入口 | 现在怎么调用 |
|---|---|
| `agent-requirements-analysis` | 用 `$agent-plan` 并说明“只梳理需求和范围” |
| `agent-spec` | 用 `$agent-plan` 并说明“只写行为规格” |
| `agent-eval` | 用 `$agent-plan` 并说明“只设计验收” |
| `agent-improve` | 用 `$agent-review` 并说明要在什么范围查找、排序改进项 |
| `agent-grilling` | 需求和设计假设交给 `$agent-plan`，故障查因交给 `$steady-coding` |
| `doc-driven-workflows` | 讲解功能或保存教学说明用 `$explain`。编写、维护操作手册或接口文档用 `$dev-flow`。 |

把已保存提示中的旧入口名换成对应的新名称。已有项目记录可以原地复用。仓库更新后，旧安装目录可能仍在本机保留。[历史维护记录](docs/skill-evals/README.md)
