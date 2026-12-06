<div align="center">

# RSI-ROI

[简体中文](README.md) | [English](README.en.md)

### 用大模型改进小模型，让改进的方法也能进化

**Recursive Self-Improvement & Recursive Other-Improvement**

[研究定位](RSI-Research/design/research-direction.zh.md) · [实验模板](ROI/RSI-Template/goal.zh.txt) · [ROI Goal 模板](ROI/roi-goal.zh.txt) · [多任务进化](RSI-Research/design/multi-goal-rsi.zh.md) · [首个场景：ASR 设计](ROI/tasks/ASR-design.zh.md)

**研究设计阶段 · 中文笔记 · 维护者 David**

</div>

---

## 我们在研究什么？

David 的个人研究笔记与实验设计：探索将递归改进的思想用于大模型驱动的小模型研发，并研究改进器自身如何从实验反馈中进化。

- **RSI — Recursive Self-Improvement：** 改进器提出、验证并继承对自身策略、工具或流程的改进。
- **ROI — Recursive Other-Improvement：** 用大模型驱动实验循环，改进其他任务模型；ASR 只是第一个验证场景。**Other** 指被改进的其他模型；ROI 是本项目的工作术语，此处不指通常的投资回报率，也不宣称是领域统一名称。

**Goal 模式是启动和执行实验的入口之一。** 项目核心是闭环改进机制，可以由 Goal 模式、脚本、工作流或其他 Agent 运行时承载。

目前以中文文档为主，包含文献梳理、Goal 执行模板、系统设计与首个验证场景的实验蓝图。项目处于研究设计阶段，尚未实现或验证完整的 RSI 系统。

## 一个切入点：ASR 能否从 10% / 5% WER 接近 1%？

ASR 只是第一个验证场景，不是项目主线；项目研究的是改进机制本身，ASR 用来检验闭环能否成立。

让大模型分析错误、设计低成本探针、选择数据与训练配置，再通过固定评测判断候选是否值得继承。10% 和 5% 是待实测的示例起点，接近 1% 是研究方向；正式实验将预先冻结具体阈值和验收协议。

| 维度 | 当前约定 |
| --- | --- |
| 首个验证场景 | 通用语音识别（切入点，不是项目定义）；具体语言与数据分布待落实 |
| 模型规模 | 单识别模型不超过 Whisper large |
| 优化路径 | 数据质量、选样、训练、自训练与解码 |
| 核心证据 | WER/CER、分场景回归、重复实验与全部成本 |
| 当前结果 | 尚未运行验证，不报告已达成的性能 |

在任务模型得到改进后，进一步检验改进器的方法能否迁移到说话人日志化等新任务。两条路径分别验收：**模型变好了多少，以及改进器是否更会找到有效改进。**

## 项目结构

```text
RSI-ROI/
├── README.md                 中文首页
├── README.en.md              English overview
├── RSI-Research/             RSI 研究资料
│   ├── papers/               论文与相关机制调研
│   └── design/               研究定位、八模块与多 Goal 方案
└── ROI/                      大模型改进其他小模型
    ├── README.md             方向清单与任务入口
    ├── roi-goal.zh.txt       ROI 实验 Goal 模板
    ├── RSI-Template/         RSI 自主实验模板
    │   ├── goal.zh.txt
    │   └── INDEX.txt
    └── tasks/                任务定义与 ASR / 说话人日志设计
        ├── nvasr.txt         NV-ASR 可复制指令
        ├── ASR-design.zh.md  首个验证场景：语音识别设计（切入点）
        └── diarization.txt   说话人日志化任务（DER ≤ 1%）

```

## 核心问题

- 如何利用大模型设计、执行和评估实验，让受资源约束的小模型持续改善？
- 如何将递归自我改进的机制迁移到对其他模型的改进？
- 改进器如何修改自己的选样、实验设计与预算分配方法？
- 在 Goal A 中形成的方法，能否帮助系统更有效地解决 Goal B？
- 如何通过版本竞争、独立评价和回归测试，区分真实提升与过拟合？

```text
大模型改进器 E₁ 诊断任务模型 M₁，例如 ASR
    ↓
提出并验证数据、训练或解码修改，产生候选 M₂
    ↓
保留有效任务模型与实验经验，继续改进 M₃：ROI 路径
    ↓
从反馈中提出改进器自身的候选 E₂：RSI 路径
    ↓
E₁ 与 E₂ 在相同资源下比较，并检查跨任务迁移与回归
    ↓
继承有效修改，归档失败与不确定性，继续下一轮
```

`E` 表示改进器：它可以由模型、代码、提示词、策略、技能及经验组成。候选版本不会仅因自评更好而晋级。

## 阅读顺序

| 文档 | 内容 |
| --- | --- |
| [ROI 模型类型与方向清单](ROI/README.md) | 各领域可以改进的小模型和场景模型 |
| [RSI-ROI 研究定位](RSI-Research/design/research-direction.zh.md) | 两条改进路径、Goal 的角色与首个 ASR 验证方向 |
| [实验 Goal 模板](ROI/RSI-Template/goal.zh.txt) | 可复用的目标、预算、搜索空间、止损和实验记录规范 |
| [ROI 实验 Goal 模板](ROI/roi-goal.zh.txt) | Goal 框架下的 ROI 模板：做 / 评 / 改 / 留；RSI 说明置于文末 |
| [RSI 系统八模块与模板分析](RSI-Research/design/system-modules.zh.md) | 系统职责、递归闭环及现有模板的扩展方向 |
| [多 Goal RSI 方案](RSI-Research/design/multi-goal-rsi.zh.md) | 任务切换、改进器竞争、Diff、迁移验证和继承 |
| [首个场景：ASR 设计](ROI/tasks/ASR-design.zh.md) | 面向语音识别的数据、训练、评测和迭代链路 |
| [Goal 模式调研](RSI-Research/papers/goal-modes.zh.md) | 公开 Agent Goal 机制的比较及优化设计 |
| [大模型 RSI 研究报告](RSI-Research/papers/rsi-survey.zh.md) | 代表性文献、技术路线与统一分析框架 |

## 系统的八个模块

1. 目标与约束。
2. 任务执行器。
3. 反馈与评价器。
4. 改进提议器。
5. 可修改的系统表示。
6. 版本选择与继承。
7. 经验与实验档案。
8. 运行控制。

它们是本项目的职责划分，不要求实现为八个独立 Agent，也不是整个领域的统一标准。

## 当前研究方向

项目主线是研究大模型驱动的递归改进机制：任务模型是否变好、改进器是否更会改进、经验能否跨任务迁移。ASR 只是第一个验证场景，不是项目的全部；用它检验「数据—训练—评测—继承」的闭环是否成立。

在 ASR 场景中，先研究大模型能否通过迭代实验，将指定分布上 WER 为 10% 或 5% 的基线推进到接近 1%。保留此前讨论的 0.x% 作为进一步探索目标；实际起点与验收阈值需在实验前冻结，目前没有达成结果。单识别模型规模不超过 Whisper large，不以推理延迟为首要约束。

随后验证改进器自身的升级与跨任务迁移，例如把 ASR 实验中形成的方法带到说话人日志化，在相同预算下与父代比较。目标模型改善与改进器改善分别评估，不能把两者混为同一种收益。

后续实验应保存固定的目标口径、数据血缘、父子版本、配置、随机种子、全部资源成本与失败记录。正式实验实例按 Goal 模板建立 PLAN.md、PROGRESS.md 与 EXPERIMENTS.md；当前仓库不含真实实验账本或模型权重。

## 路线图

- [x] 整理 RSI 文献与 Agent Goal 模式。
- [x] 建立自主实验 Goal 模板与八模块分析。
- [x] 设计多 Goal 版本竞争、Diff 与迁移验证机制。
- [x] 完成首个验证场景（ASR）的实验蓝图。
- [ ] 确定首批数据、许可、基线模型和预算。
- [ ] 实现小规模 ROI 实验，发布可复现结果与失败记录。
- [ ] 对比改进器父代与候选，检验跨任务迁移与旧任务回归。

## 如何开始阅读或交流

先读[研究定位](RSI-Research/design/research-direction.zh.md)，再根据[Goal 模板](ROI/RSI-Template/goal.zh.txt)定义一个可验证的任务。讨论某个改进方法时，尽量说明假设、适用条件、对照、成本和反例；欢迎通过 [Issues](https://github.com/123David-yang/RSI-ROI/issues)讨论或指出文献与设计中的问题。


维护者：**David**。
