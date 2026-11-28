<div align="center">

# RSI-ROI

[简体中文](README.md) | [English](README.en.md)

### Improve small models with large models—and improve the way improvement happens

**Recursive Self-Improvement & Recursive Other-Improvement**

[Research direction](RSI-Research/design/research-direction.zh.md) · [Experiment template](RSI-Template/goal.zh.txt) · [Cross-task evolution](RSI-Research/design/multi-goal-rsi.zh.md) · [ASR design](ROI/ASR/design.zh.md) · [Privacy and publication](PUBLICATION.md)

**Research design stage · Maintained by David**

</div>

---

## What are we studying?

David's personal research notes and experiment designs explore how large models can drive the iterative development of smaller task models, and how the improvement system itself can evolve through experimental feedback.

- **RSI — Recursive Self-Improvement:** The improver proposes, validates, and retains changes to its own strategies, tools, or workflows.
- **ROI — Recursive Other-Improvement:** A large model drives an experimental loop to improve other models, such as ASR systems. **Other** refers to the models being improved. ROI is a working term used in this project, rather than return on investment or an established field-wide label.

**Goal mode is one way to start and run experiments.** The central idea is the improvement loop, which can be implemented through goal mode, scripts, workflows, or other agent runtimes.

The research documents are currently primarily in Chinese. They cover literature reviews, experiment instructions, system designs, and speech-task blueprints. A complete RSI system has not yet been implemented or validated.

## First research question: can ASR move from 10% / 5% WER toward 1%?

A large model analyzes errors, designs inexpensive probes, and selects data and training configurations. Fixed evaluations then determine which candidates are worth retaining. The 10% and 5% figures are illustrative starting points to be measured; approaching 1% is a research goal. Each experiment will freeze its specific threshold and acceptance protocol in advance.

| Dimension | Current scope |
| --- | --- |
| First application | General speech recognition; languages and data distributions remain to be specified |
| Model size | A single recognition model no larger than Whisper large |
| Improvement paths | Data quality, sampling, training, self-training, and decoding |
| Evidence | WER/CER, performance by data slice, repeated experiments, and total resource costs |
| Current results | No validated performance results yet |

After improving a task model, we will test whether the improver's methods transfer to tasks such as speaker diarization. We evaluate the two paths separately: **how much the model improves, and whether the improver becomes better at finding useful improvements.**

## Repository structure

```text
RSI-ROI/
├── README.md                 Chinese overview
├── README.en.md              English overview
├── RSI-Research/             RSI research materials
│   ├── papers/               Literature and related mechanisms
│   └── design/               Research direction, modules and multi-Goal designs
├── RSI-Template/             Plain-text templates (.txt)
├── ROI/                      Improving other models with large models
│   ├── ASR/                  First application: speech recognition
│   └── experiments/          Experiment organization
├── PUBLICATION.md            Privacy and publication scope
└── CHANGELOG.md              Change log
```

## Core questions

- How can large models design, execute, and evaluate experiments that improve smaller models under resource constraints?
- How can mechanisms from recursive self-improvement be applied to improving other models?
- How can an improver change its own sampling, experiment-design, and budget-allocation methods?
- Can a method developed on Goal A help the system tackle Goal B more effectively?
- How can version comparisons, independent evaluations, and regression checks distinguish real progress from overfitting?

```text
Large-model improver E₁ diagnoses task model M₁, such as ASR
    ↓
Propose and test data, training, or decoding changes to produce M₂
    ↓
Retain useful task models and experience, then improve M₃: the ROI path
    ↓
Use feedback to propose a new improver E₂: the RSI path
    ↓
Compare E₁ and E₂ under equal resources; test transfer and regressions
    ↓
Retain validated changes, archive failures and uncertainty, and repeat
```

`E` denotes the improver: a system composed of models, code, prompts, policies, skills, and experience. A candidate is not promoted merely because it judges itself better.

## Reading guide

The linked research documents below are currently in Chinese.

| Document | Contents |
| --- | --- |
| [Research direction](RSI-Research/design/research-direction.zh.md) | The two improvement paths, the role of Goal mode, and the first ASR study |
| [Experiment Goal template](RSI-Template/goal.zh.txt) | Objectives, budgets, search spaces, stopping rules, and experiment records |
| [Eight RSI modules and template analysis](RSI-Research/design/system-modules.zh.md) | System responsibilities, the recursive loop, and extensions to the template |
| [Multi-Goal RSI proposal](RSI-Research/design/multi-goal-rsi.zh.md) | Task switching, improver comparisons, diffs, transfer tests, and inheritance |
| [RSI-ASR design](ROI/ASR/design.zh.md) | Data, training, evaluation, and iteration for speech recognition |
| [Agent Goal mode review](RSI-Research/papers/goal-modes.zh.md) | Public Goal mechanisms and proposed design improvements |
| [RSI literature review](RSI-Research/papers/rsi-survey.zh.md) | Representative studies, technical approaches, and a common analytical framework |

## Eight system modules

1. Objectives and constraints.
2. Task execution.
3. Feedback and evaluation.
4. Improvement proposal generation.
5. An editable representation of the system.
6. Version selection and inheritance.
7. Experience and experiment archives.
8. Runtime control.

These are the responsibility boundaries used in this project. They do not require eight separate agents and are not a universal standard for RSI.

## Current research direction

Our first study asks whether iterative experiments can move an ASR baseline with 10% or 5% WER toward 1% on a specified distribution. Sub-1% WER remains a more ambitious follow-up direction. Actual baselines and acceptance thresholds must be frozen before experiments; no target has been achieved yet. The recognition model is limited to the size of Whisper large, and inference latency is not the primary constraint.

We then plan to test improvements to the improver itself, including transfer from ASR experiments to speaker diarization under equal budgets. Gains in the task model and gains in the improver are evaluated separately.

Experiments should preserve evaluation protocols, data lineage, parent–child versions, configurations, random seeds, total resource costs, and failure records. Individual studies will use PLAN.md, PROGRESS.md, and EXPERIMENTS.md as described in the Goal template. The repository currently contains neither executed experiment ledgers nor model weights.

## Roadmap

- [x] Review RSI literature and agent Goal mechanisms.
- [x] Define the experiment Goal template and eight-module framework.
- [x] Design multi-Goal version comparisons, diffs, and transfer evaluation.
- [x] Draft the RSI-ASR experiment blueprint.
- [ ] Specify initial data, licenses, baseline models, and budgets.
- [ ] Implement a small-scale ROI experiment and publish reproducible results and failures.
- [ ] Compare parent and candidate improvers, including transfer and old-task regressions.

## Getting started and discussion

Start with the [research direction](RSI-Research/design/research-direction.zh.md), then use the [Goal template](RSI-Template/goal.zh.txt) to define a verifiable task. When discussing a method, include its hypothesis, applicable conditions, controls, costs, and counterexamples. Questions, corrections, and design discussions are welcome in [Issues](https://github.com/123David-yang/RSI-ROI/issues).

See [Privacy and publication](PUBLICATION.md) for the scope of public material and the initial history review.

Maintained by **David**.
