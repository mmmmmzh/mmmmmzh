# π0.5 on LIBERO · Does choosing demonstrations help?

[中文](#zh) · [Back to May’s profile](https://github.com/mmmmmzh)

A robot policy can improve after training on successful demonstrations even when the selection rule adds little. I built the V100 adaptation and evaluation pipeline to study that distinction. The comparison I care about is whether selecting demonstrations gives an advantage over drawing demonstrations at random. Counting how often one trained policy succeeds cannot answer that question on its own.

| Part of the study | What I examined |
| --- | --- |
| Training recipe | Compared adaptation recipes across three training seeds. |
| Demonstration selection | Evaluated policies across four LIBERO suites, totaling 16,000 evaluations. I could not verify an advantage from demonstration selection. |
| Recovery | Examined how policies behaved after a failure in 126 diagnostic rollouts. Recovery behavior varied across training seeds. |

The four-suite comparison and the recovery rollouts answer different questions. Overall task success tells us how often a policy finishes. For recovery, I want to see what happens *after the mistake*, and whether that behavior repeats across training seeds. I report the selection finding and the recovery finding separately. [My published study summary](https://github.com/mmmmmzh/mmmmmzh/blob/6b4cabbf1d7823e8dfe96142daba746b858a10fe/README.md#selected-research) · [Upstream openpi](https://github.com/Physical-Intelligence/openpi) · [LIBERO benchmark](https://github.com/Lifelong-Robot-Learning/LIBERO)

<a name="zh"></a>

## 中文

**用成功示范训练之后，策略完成了更多任务，这能说明选样规则有效吗？** 要回答这个问题，还得比较选择示范和随机抽取示范两种做法。我为 π0.5 搭建了 V100 上的适配与评测流程，用它研究训练配方、示范选择和失败后的恢复行为。

| 实验 | 观察到什么 |
| --- | --- |
| 训练配方 | 用三个训练种子比较适配配方。 |
| 示范选择 | 四套 LIBERO 任务共完成 16,000 次评测，尚未验证选样带来额外优势。 |
| 失败恢复 | 另有 126 个回合专门观察失误后的行为，恢复表现随训练种子变化。 |

这两类评测值得分开读。任务成功率回答“最后做成了多少次”；恢复诊断追问“已经失手后，策略下一步怎么做，这种行为能否在另一个训练种子上重现”。因此，四套件的评测规模本身无法解释一次失败是怎样恢复的。[已公开的研究摘要](https://github.com/mmmmmzh/mmmmmzh/blob/6b4cabbf1d7823e8dfe96142daba746b858a10fe/README.md#selected-research) · [openpi 上游](https://github.com/Physical-Intelligence/openpi) · [LIBERO 基准](https://github.com/Lifelong-Robot-Learning/LIBERO)
