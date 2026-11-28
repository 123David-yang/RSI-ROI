# 实验入口 / Experiments

此目录目前仅说明未来实验的组织方式，**尚未运行真实实验**。研究蓝图见[ASR 设计](../ASR/design.zh.md)，任务定义使用[Goal 模板](../../RSI-Template/goal.zh.txt)。

## 单个研究实例

每个研究实例使用一个独立子目录，例如 `asr-pilot-001/`。在开始前确定语言、数据许可、训练/开发/最终评测分区、模型基线、指标、算力与标注预算，不用示例数值代替实测结果。

建议记录结构：

```text
asr-pilot-001/
├── PLAN.md          目标、冻结口径、预算、路线和实验计划
├── PROGRESS.md      当前状态、阻碍、决策与接续入口
├── EXPERIMENTS.md   唯一实验账本，包含成功、失败及未验证假设
├── configs/         可公开的配置及依赖版本
├── results/         小规模脱敏指标、对照和成本记录
└── lineage/         父子版本、Diff、晋级或回滚证据
```

一次实验至少记录假设及其来源、父代、代码与数据版本、随机种子、配置、结果、全部成本及当时的判断。代理探针与最终任务指标分别记录。对改进器本身的变更，另做同预算父代/候选对照，并按[多 Goal 方案](../../RSI-Research/design/multi-goal-rsi.zh.md)检查迁移和旧任务回归。

## 公开与本地工件

公开可复现代码、脱敏配置、经许可的小型指标和实验说明。大型数据、音频、权重和完整运行产物应放在仓库外或使用明确授权的存储；仓库内只保存可公开的引用、版本和校验信息。凭据、个人录音、未授权标注和本机私有说明不能随实验资料提交。

---

No experiments have been executed yet. Future studies should use separate directories and retain a frozen task definition, an experiment ledger, reproducible configurations, results, total costs, and version lineage. Publish only permitted, sanitized artifacts; keep credentials and large or private data outside Git.
