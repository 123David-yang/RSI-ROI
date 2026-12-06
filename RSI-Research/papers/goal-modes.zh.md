# AI Agent Goal 模式调研与多 Goal RSI 优化设计

> 调研日期：2026-11-13｜性质：基于公开一手资料的设计分析，未对各产品运行实测。  
> 关联：[多 Goal 驱动的 RSI 进化与验证方案](../design/multi-goal-rsi.zh.md)｜[RSI-ASR 迭代进化链路设计](../../ROI/tasks/ASR-design.zh.md)

## 1. 结论与范围

当前 Goal 模式的共同核心是：**将用户目标持久化，并在任务未完成时驱动 Agent 继续执行，同时设置某种完成条件或资源边界。** 不同产品对状态持久化、自动续跑、验收、等待和用户控制的切分并不一样。

对我们希望构建的系统而言，Gap 不在于「现有系统从未考虑验证或学习」：例如 Hermes 已有模型评判、确定性质量门禁和等待机制；OpenAI 也公开了从轨迹、反馈、评测到改进 Agent 的独立工作流。真正需要研究的是如何把**多个 Goal 的执行历史、改进器版本、跨任务对照与独立验证**组合成一个可信闭环。

**范围与可复现性：** 本报告以检索到的公开官方文档、项目仓库和研究为准，收录明确提供持续 Goal/目标循环的产品与插件，以及有直接借鉴价值的相关框架。检索词包括 `/goal`、`persistent goal`、`goal mode`、`agent continuation`、`completion verifier`、项目名与 GitHub；以中英文公开页面为主。不存在可列出全球所有闭源产品、私有插件及新项目的完整目录，因此下面是**截至调研日已核查清单，不宣称穷尽**。链接多指向动态文档或仓库默认分支，具体部署可能因版本、配置、权限和入口不同而变化。文档描述与论文主张不是本文自行复现实验。

## 2. 先分清四类机制

| 类别 | 解决什么问题 | 不应直接等同 |
| --- | --- | --- |
| 持久 Goal | 记住一个完成条件，支持继续、停止或恢复 | 多目标学习、模型训练 |
| 任务计划 / 待办 | 把目标分解为步骤并管理进度 | 独立完成证明或跨代进化 |
| 调度 / 定时执行 | 在时间或外部事件触发下一次运行 | 持久 Goal 的完成语义 |
| 改进闭环 / RSI | 从轨迹和评价中修改系统，并验证是否变好 | 仅仅让同一个 Agent 多跑几轮 |

## 3. 已核查的 Goal 产品与项目

### 3.1 主要产品与框架

| 项目 | 明确的 Goal 机制 | 完成判断与续跑 | 用户控制 / 值得借鉴的设计 | 证据与边界 |
| --- | --- | --- | --- | --- |
| **OpenAI Codex** | 持久 objective 附属于当前聊天，包含生命周期和预算核算 | 根据目标与证据继续工作；完成需有可核查条件 | 用户可暂停、恢复、清除；将目标视作有边界的完成契约 | [OpenAI Goals 文档](https://developers.openai.com/cookbook/examples/codex/using_goals_in_codex)。不应把某种运行时配置推广到所有入口 |
| **DeepSeek Harness（DSH）** | 每 session 一个持久目标；Goal service、模型工具、用户命令与续跑 driver 分开 | 可选 driver 在条件满足时启动顺序轮次；续跑不是目标状态本身 | goal revision 防止旧状态覆盖；重启/分支后续跑需重新 armed；用户有直接命令 | [目标子系统](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/goal/README.md)、[续跑驱动](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/goal/goal-round-driver/README.md)。这是 Harness 功能，不等于 DeepSeek 基础模型本身具有 Goal |
| **Claude Code** | `/goal` 在 session 内设置一个完成条件 | 每轮后由独立的模型调用检查会话中呈现的证据；未满足则续跑 | Goal 不改变权限模式；用户可查看状态和清除；与 `/loop` 定时及 Stop hook 区分 | [Claude 官方文档](https://code.claude.com/docs/en/goal)。评价模型并不独立运行命令或读取文件；独立调用也不保证判断正确 |
| **Kimi Code CLI** | `/goal` 管理持续目标，还可用 `/goal next` 排队后续目标 | 当前目标跨自动续跑回合推进；队列中的目标在前一个完成前不展示给 Agent | 显式状态、暂停、恢复、取消、替换与排队；部分动作受空闲状态限制 | [Kimi 官方命令文档](https://github.com/MoonshotAI/kimi-code/blob/main/docs/en/reference/slash-commands.md)。有 Goal 队列不代表跨 Goal 的经验已被自动验证 |
| **OpenCode 原生 Goal** | v2.2.1 发布说明记录了 TUI 与 Desktop 的 `/goal` | 自动进度检查，直到 reviewer 确认目标完成 | 支持暂停、恢复、清除和界面状态；另有第三方插件，不能混同 | [官方 v2.2.1 发布说明](https://github.com/anomalyco/opencode/releases/tag/v2.2.1)。此处依据发布说明，未验证 reviewer 的完整输入与实现 |
| **Hermes Agent** | `/goal` 持久化目标与可选完成契约 | 辅助模型基于目标与最近回复判断；可配置确定性命令门禁；支持阻塞、等待与继续 | 用户消息优先；后台任务可 park 而不是反复轮询；可追加子目标 | [Hermes 官方文档](https://hermes-agent.nousresearch.com/docs/user-guide/features/goals)。模型裁判和命令门禁各有覆盖边界 |
| **QwenPaw** | `/goal` 提供单 Agent 持续循环；`/mission` 提供多 Agent 流程 | Goal 自审并调用状态工具；Mission 使用 master、worker、verifier 分工 | 迭代/token 限制与可插拔 Gate；Goal 与 Mission 是不同机制 | [项目 Goal/Mission 文档](https://github.com/agentscope-ai/QwenPaw/blob/main/website/public/docs/loop-engineering.en.md)。所引用文档特别说明 Mission 的后台 worker/verifier 有权限绕过安排，使用前应核对当前版本与环境 |
| **Spettro** | `/goal` 或 headless `--goal` 持续迭代 | Agent 标记完成；检查工作区状态变化辅助判断停滞；轮次有 step cap | 连续无变化可停止；支持停止与恢复 | [项目 Goal 文档](https://github.com/Aploide/spettro/blob/main/docs/goal.md)。git 状态变化是粗粒度进展代理：有变化不一定有进展，无变化也可能正在研究或等待 |
| **Orca Agent** | TUI `/goal` 持久目标与恢复 | 会话历史提供稳定身份和持续状态 | 明确记录不同入口的能力边界 | [项目 Goal 文档](https://github.com/echoVic/orca-agent/blob/main/docs/goal-mode.md)。文档注明 `orca exec` 不是 headless Goal 契约 |
| **Autohand Code CLI** | 文档描述持久 Goal 与恢复选项 | 按其运行时自动模式推进，直至结束或受限 | 恢复前检查状态；Goal 启动会切换自动执行模式 | [配置文档](https://github.com/autohandai/code-cli/blob/main/docs/config-reference.md)。这与 Claude「Goal 不改变权限模式」不同，具体权限须看版本和配置 |
| **phi-code** | 项目描述 `/goal` 持续目标 | 每轮未完成时注入继续指令，支持可选 token 预算 | 项目另有待办依赖跟踪 | [项目 README](https://github.com/SaiTeja-AI/phi-code)。依据作者文档，未实测 |
| **openJiuwen** | 研究论文描述 Goal Mode 作为任务级完成机制 | 将其放在执行控制与运行时反馈的框架内 | 强调可组合 Harness 与运行时适应 | [项目论文](https://arxiv.org/abs/2608.27969)。论文是作者报告，具体版本及部署细节应另行核验 |

### 3.2 插件、扩展与专门实现

| 项目 | 类别 | 公开描述的差异 | 一手资料 |
| --- | --- | --- | --- |
| **pi-goal（code-yeongyu）** | Pi 扩展 | 会话 Goal 存储、隐藏续跑提示、token/时间统计 | [项目 README](https://github.com/code-yeongyu/pi-goal/blob/main/README.md) |
| **pi-goal-moonland** | Pi 扩展 | 单目标续跑、分支感知与压缩后恢复；会话恢复时暂停并显式继续 | [项目 README](https://github.com/huahuadeliaoliao/pi-goal-moonland) |
| **Pi Agent Goal** | Pi 扩展 | 草拟、审阅 objective 和验收条件后保存；支持来源文档与分支状态 | [项目 README](https://github.com/KristjanPikhof/Pi-Agent-Goal) |
| **pi-north-star** | Pi 扩展 | 会话分支中的持久 Goal、继续执行与可查看的验证策略 | [项目 README](https://github.com/artur-shlyapnikov/pi-north-star) |
| **pi-x Goal Mode** | Pi 派生项目 | 会话中保存目标，完成/阻塞调用要求目标 ID 和证据 | [项目 Goal 文档](https://github.com/MisterBrookT/pi-x/blob/main/docs/goal-mode.md) |
| **OpenCode Goal Plugin** | 第三方插件 | 将持久 objective 与 `/goal` 模式提供给 OpenCode | [插件仓库](https://github.com/prevalentWare/opencode-goal-plugin)。不等于 OpenCode 原生功能 |
| **cursor-goal** | 跨宿主第三方插件 | 描述面向 Cursor、Copilot、OpenCode 等宿主的外置目标循环 | [插件仓库](https://github.com/SyntaxArchmage/cursor-goal)。不等于各宿主的原生功能 |
| **capyup/pi-goal** | Pi 扩展 | 草拟与用户确认目标、持久化和自动继续 | [项目仓库](https://github.com/capyup/pi-goal)。项目文档声明，未经实测 |
| **secemp9/goal** | 跨 Agent 的第三方工具 | Goal 状态和工具可移植；项目区分不同宿主的自动续跑能力 | [项目 README](https://github.com/secemp9/goal)。不能据此认为所有兼容宿主都有同等续跑能力 |
| **Glue Goal Loop** | 库设计记录 | `PursueGoal` 形式的外层目标执行原语 | [项目 ADR](https://github.com/erain/glue/blob/main/docs/adr/0016-goal-loop.md)。ADR 证明设计意图；当前实现范围需要单独核验 |

这些开源扩展数量较多、可能有分叉或更名；表格不代表已审计安全、成熟度或部署效果。

### 3.3 相关但不等同的设计

- **Anthropic 长任务 Harness：** 初始化阶段建立功能列表和进度文件，后续 Agent 按增量修改与测试，并通过 Git 和进度记录跨会话交接；这是长时任务设计范式，不等于另一个独立 `/goal` 产品。[Anthropic 工程研究](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents)
- **LangChain Deep Agents / LangGraph：** 前者提供待办、文件、委派等机制；后者提供 checkpoint、跨运行存储与恢复等基础设施。它们可用于实现 Goal，但不能因为支持计划和持久化就一概认定具有与 `/goal` 相同的原生产品语义。[Deep Agents](https://docs.langchain.com/oss/javascript/deepagents/overview)、[LangGraph Persistence](https://docs.langchain.com/oss/python/langgraph/persistence)
- **OpenAI Agent Improvement Loop：** 将轨迹、人工/模型反馈、评测和改进建议连接起来；开发者可设置审核点。这是已有的 Agent 改进工作流，不能把整个生态描述成只有单 Goal 续跑。[OpenAI Cookbook](https://developers.openai.com/cookbook/examples/agents_sdk/agent_improvement_loop)

## 4. 设计理念的主要差异

### 4.1 Goal 是状态，还是一个不断启动的循环？

Codex 将 Goal 描述为绑定聊天的持久完成契约。DSH 更明确地将**持久状态服务**和**续跑 driver**拆开：只加载状态并不会开始自动工作。这使重新启动、恢复和权限边界更易区分。

对我们的启发：不要把「目标存在」「用户授权继续」「执行器当前运行」「下次何时唤醒」压进一个 `active` 布尔值。

### 4.2 谁说了算：执行者、自我审计、独立裁判还是确定性检查？

Codex 的公开指南强调证据与完成条件；QwenPaw Goal 文档描述执行 Agent 的自审与工具状态；Claude Code 使用额外模型调用，但裁判看到的是会话中呈现的内容；Hermes 用辅助模型并支持确定性命令门禁；QwenPaw Mission 则采用 worker/verifier 分工。

**独立模型调用并不等于独立证据。** 如果裁判只能读执行者的报告，执行者漏报失败或报告错误仍可能误导它。确定性测试也只能覆盖已编码的要求，不能证明测试集足够好。

### 4.3 目标队列、子目标和多 Goal 学习不同

Kimi 的 `/goal next` 是下一个目标排队；Hermes 的 `/subgoal` 在文档中用于给当前目标追加条件；QwenPaw Mission 分解用户故事。它们有助于组织任务，但这些接口本身不能证明：经验已被迁移、迁移的收益已与旧版本公平比较。

### 4.4 暂停、等待、阻塞和预算不足应区分

Hermes 支持等后台进程或时间，避免无意义续跑；DSH 将目标的持久状态和当前是否允许续跑分离，并在恢复时避免自动重新激活。Spettro 利用工作区状态近似检测停滞，但这种信号不能证明语义上没有进展。

对我们的启发：等待外部 GPU 训练、真正无路可走、用户暂停和预算耗尽，需要不同状态和恢复条件；尤其不可把「暂时等待」误判为完成或在短时间耗尽全部续跑预算。

## 5. 当前 Goal 设计的共性问题与边界

以下是跨系统的**设计风险分析**，并非断言每个产品都存在每个缺陷：

| 问题 | 会造成什么 | 可观察迹象 | 方向 |
| --- | --- | --- | --- |
| 完成条件模糊 | 看似完成但缺少可验证交付 | 只有自然语言自评，没有工件或评测 | 结构化目标和可执行验收契约 |
| 检查器只看到执行者报告 | 错误陈述会传染给裁判 | 裁判通过但命令、文件或实验不可复核 | 分离只读证据、哈希、独立测试 |
| 停滞与等待混淆 | 无意义重复或过早放弃 | 相同工具调用重复；外部任务尚在运行 | 明确等待事件、去重/backoff、可恢复状态 |
| Goal 持久不等于实验状态持久 | 压缩后重复工作或丢失关键约束 | 目标还在，但候选版本和数据血缘不明 | 工件、实验、预算与证据作为一等对象 |
| Goal 完成不等于能力积累 | 每个任务从头开始 | 只有总结，没有可执行/可检验的策略 | 可追溯的策略版本与适用范围 |
| 多 Goal 迁移未经验证 | 把偶然经验当通用规律 | 换任务后收益消失或旧任务退化 | 旧/新 Goal 评测、迁移对照、负迁移回滚 |
| 多次优化同一验证集 | 逐渐对评测过拟合 | 选择集变好而新数据不改善 | 隐藏目标、访问计数、轮换评测 |
| 总分掩盖风险 | 平均指标好但关键切片明显退化 | 单一排行榜没有逐项指标 | 硬门禁 + 向量报告 + 不确定性 |
| 权限与目标混同 | 继续执行被误读为扩大授权 | 持久 Goal 被当成所有工具调用的许可 | 人类目标、权限策略与运行控制分离 |
| 多分支与并发冲突 | 旧版本覆盖新指令或污染对照 | 状态版本不一致、重复执行副作用 | revision、幂等键、隔离工作区和资源账本 |
| 可移植性差 | 与具体 Agent 的线程和私有状态绑死 | Goal 结束后经验无法用于另一个运行时 | 标准化 Goal/Run/Evidence/Policy 快照与 adapter |

## 6. 我们的优化方向：Goal × RSI 双层架构

```mermaid
flowchart TD
    U[用户目标与权限] --> G[Goal Registry：目标、约束、状态]
    G --> S[调度器：切换、等待、预算]
    S --> E[当前改进器 Eₙ]
    E --> R[任务执行：ASR / 说话人日志化]
    R --> T[轨迹、工件、成本和反馈]
    T --> V[独立评测与回归门禁]
    V --> L[经验库：来源、适用条件、可信度]
    L --> P[提出改进器候选 Eₙ₊₁]
    E --> C[冻结基线]
    P --> C
    C --> X[跨 Goal 同预算对照与 Diff]
    X --> Q{达到预注册晋级条件?}
    Q -->|是| E
    Q -->|否或证据不足| L
    U -. 可以暂停、修改或结束 .-> S
```

### 6.1 分离六个组件

1. **Goal Registry：** 持久保存多目标、依赖关系、优先级、权限、预算与验收条件。单个 worker 可以一次处理一个 Goal，但项目层可以保留多个目标。
2. **Scheduler：** 控制切换、暂停、等待和恢复；目标状态存在不自动赋予执行权限。记录为什么选择下一个 Goal。
3. **Executor / Improver：** ASR 实验及候选策略执行器；模型、工具、代码和可迁移记忆按版本冻结。
4. **Evidence Store：** 收集实验轨迹、数据血缘、指标、预算、失败和用户反馈；原始证据不可被候选任意修改。
5. **Verifier：** 用只读工件、任务专用指标和固定数据评估，输出 `PASS / FAIL / INCONCLUSIVE`；严禁把模型流畅的自评当成事实本身。
6. **Evolution Registry：** 管理父子关系、策略 Diff、跨 Goal 对照、晋级、分支与回滚。候选提出不等于已晋级。

### 6.2 改进目标的状态机

```text
DRAFT → READY → RUNNING → VERIFYING → COMPLETED
                     │          ├──→ INCONCLUSIVE → RUNNING / PAUSED
                     ├──→ WAITING_EXTERNAL → RUNNING
                     ├──→ BLOCKED → RUNNING
                     ├──→ PAUSED → RUNNING
                     └──→ BUDGET_EXHAUSTED → 等待预算变更
任意状态可接收用户停止或目标修订；修订创建新 revision。
```

等待和恢复需要事件 ID、超时与重新校验，不应忙轮询。状态更新使用版本号和幂等键，确保较旧的验证结论不能在用户修改目标后错误地标记完成。

### 6.3 状态和证据契约（草案）

```yaml
goal:
  id: G_ASR
  revision: 1
  objective: 降低指定语音分布上的 WER
  metrics: [{name: WER, direction: lower}]
  acceptance: {test_protocol: frozen_and_versioned, threshold: TBD}
  constraints: {max_model_parameters: 1550000000}
  budget: {gpu_hours: TBD, annotation_hours: TBD, tokens: TBD}
  permission_scope: explicit_user_policy
  state: draft
  evidence_refs: []

improver:
  id: E2
  parent: E1
  change: candidate_selection_policy
  source_goals: [G_ASR]
  policy_and_memory_hash: TBD
  expected_transfer: [G_DIARIZATION]
  status: candidate
```

这是拟议数据契约，不是 Codex、DSH 或其他产品现有 API。写入权限、私有数据脱敏和跨目标共享范围需要单独明确；不得默认在不同用户或组织之间共享记忆。

## 7. 如何让多 Goal 真正驱动 RSI

```text
E₁ 处理 ASR → 提出候选 E₂
E₁ 与 E₂ 在说话人日志化上同预算竞争
    ↓
记录效果 / 成本 / 行为 / 策略 Diff
    ↓
回到 ASR 测试旧能力 + 在新数据上测试迁移
    ↓
保留经过验证的版本与经验 → 提出 E₃
```

每一代必须区分：**目标改进**（模型 WER/DER 是否更好）和**改进器改进**（相同预算下是否更会找到有效改进）。相同模型、数据和资源起点下做配对重复运行；还需报告构建 E₂ 的前期成本，避免把额外训练、历史数据或模型差异误归因于策略进化。

如果 E₂ 在新 Goal 上胜出但旧 Goal 明显退化，可以保留特化分支，不应称其全面胜出。若结果不确定，优先保留可复现的当前基线。Goal 不断被用于候选筛选后，应轮换真正未见过的新任务或新来源数据。

## 8. 可以先做的 MVP

**P0：记录与验收。** 把 Goal、Run、Artifact、Evidence、Budget、版本 revision 和状态做成可持久化对象；用固定脚本验证任务结果，支持手动暂停和恢复。

**P1：跨 Goal 对照。** 固定 E₁；让它在 ASR 选样任务提出 E₂；在小规模说话人日志化任务中以相同预算比较 E₁/E₂，并跑旧任务回归。优先使用小模型与可复现数据，不需立刻运行 Whisper large。

**P2：Diff 与经验继承。** 为候选保存策略变更、适用条件、实验记录和消融；胜出或失败都记录。优先人工配置 Goal 切换，减少混杂。

**P3：受控自动切换与元优化。** 与固定顺序、简单经验检索、无自修改策略比较；仅在独立 Goal 上得到收益后，扩大可自动修改范围。

**验收研究假设：** 在一组未用于策略设计的新 Goal、固定总预算和多次运行下，跨 Goal 经验 + 改进器变更带来的收益与成本优于固定策略及简单经验检索，并满足旧目标回归门槛。此处没有宣称现有结果；统计功效与任务清单需在数据可用后预注册。

## 9. 待定问题

- 第一批 Goal 的语言、数据集及授权是否足以支持 ASR 与说话人日志化的公平实验？
- 优先优化的数据选样、实验策略还是预算调度，哪一个最容易提供可复现的跨 Goal 信号？
- 用户与系统分别能改变哪些目标、预算与权限？如何呈现版本差异？
- 何时新增或轮换隐藏 Goal，才能控制跨代评测泄漏与成本？
- 哪些数据和经验能在不同 Goal 间合法、受控地共享？

## 10. 主要一手资料索引

1. OpenAI, [Using Goals in Codex](https://developers.openai.com/cookbook/examples/codex/using_goals_in_codex)。
2. DeepSeek, [Goal package group](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/goal/README.md)、[Goal service](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/goal/goal/README.md)、[Goal round driver](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/goal/goal-round-driver/README.md)、[Goal tools design](https://github.com/deepseek-ai/deepseek-harness/blob/master/.agents/notes/implemented/feature/2026-07-19-model-facing-goal-tools.md)。
3. Anthropic, [Keep Claude working toward a goal](https://code.claude.com/docs/en/goal)、[Effective harnesses for long-running agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents)。
4. Moonshot AI, [Kimi Code slash commands](https://github.com/MoonshotAI/kimi-code/blob/main/docs/en/reference/slash-commands.md)。
5. Nous Research, [Hermes Persistent Goals](https://hermes-agent.nousresearch.com/docs/user-guide/features/goals)。
6. AgentScope, [QwenPaw Loop Engineering](https://github.com/agentscope-ai/QwenPaw/blob/main/website/public/docs/loop-engineering.en.md)。
7. OpenAI, [Build an Agent Improvement Loop with Traces, Evals, and Codex](https://developers.openai.com/cookbook/examples/agents_sdk/agent_improvement_loop)。
8. LangChain, [Deep Agents overview](https://docs.langchain.com/oss/javascript/deepagents/overview)、[LangGraph Persistence](https://docs.langchain.com/oss/python/langgraph/persistence)。
9. 其余独立项目与扩展的一手文档链接，见第 3 节对应条目。
