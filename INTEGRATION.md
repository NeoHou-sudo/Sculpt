# INTEGRATION - Sculpt -> WorkBuddy 技能库（最高优先）

来源: linuslin-cto/Sculpt (Go, Apache-2.0) · Harness² 递归 agent harnessing · arXiv:2610.14224

## 是什么
模型权重不动，让 agent 对 harness（prompt / 工具 / 记忆 / 技能 / 脚本 / 编排，即 c1-c8 八类可编辑组件）做
Propose -> Probe -> Compose，再把有效经验沉淀进 domain library 供下一个任务复用。离线可跑：`make self-evolution`、`make check`，
零 API key 下 base 0% -> refined 100%。

## 和 Neo 现有工作的结合点
1. `workbuddy-skills` 仓库里的 23 个自建技能就是 harness 的 c1-c8 组件。Sculpt 的 PPC 循环可用于自动改写 / 评测
   SKILL.md 正文、配词规则、模板，把「凭手感改 skill」变成「有对照、可回滚的迭代」。
2. `benchmarks/workbuddy/` 就是一个 WorkBuddy BenchmarkAdapter（当前是 stub）。可据此把 `ontoz-ops` 的实际任务
   （配词 / 标注 / 诊断报告）做成任务集与 grader，用它的 ledger / selection / judge 做离线评测。
3. `core/library` 的 domain library 思路对应 `workbuddy-skills/CHANGELOG.md` 的版本演进：每次 skill 升级留证据、可追。

## 注意
- 仓库 stars=0（新项目，2026-05 创建），代码自证靠 `make check`；先本地跑一遍再说。
- Go 1.22+，本机需装 Go。
- 只读 fork，不自动改动上游。改动都发生在 `ne0-integration` 分支。
