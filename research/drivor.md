# DrivoR · What did reinforcement learning add?

[中文](#zh) · [May’s profile](https://github.com/mmmmmzh) · [Original DrivoR project](https://github.com/valeoai/DrivoR)

I implemented post-training for the DrivoR trajectory generator. To isolate the effect of reinforcement learning, I kept the training budget fixed and compared against supervised post-training. I studied experience replay in a separate experiment.

![The planning score and time-to-collision metric use different reference models.](../assets/drivor-comparisons.svg)

| What I checked | Reference for the RL policy | Result |
| --- | --- | --- |
| Planning score (PDMS) at the same budget | Supervised post-training | **+0.13481 percentage points** across 12,146 evaluation scenes |
| Time-to-collision metric (TTC) | Original DrivoR model | **Lower than the original model** |

A gain against supervised post-training tells me what RL added under that budget. The TTC comparison asks whether the updated planner retained a property of the starting model. The two rows use different metrics and different references.

**What I would check next.** This comparison used one training seed. I would repeat it across seeds, then inspect the trajectories in scenes where planning score rose but TTC fell. The number of evaluation scenes cannot establish consistency across training runs.

<a name="zh"></a>

## 中文

**强化学习给轨迹生成器多带来了什么？** 我实现了 DrivoR 的轨迹生成器后训练，在相同训练预算下比较强化学习和监督训练。经验回放另做了一组实验。

| 研究问题 | 强化学习组和谁比 | 结果 |
| --- | --- | --- |
| 相同预算下，规划综合评分 PDMS 怎样变化？ | 监督后训练组 | 12,146 个评测场景上高 **0.13481 个百分点** |
| 碰撞时间指标 TTC 是否保住了原模型的水平？ | 原始 DrivoR | **仍然低于原模型** |

两行的指标和参照组都不同。第一行回答引入强化学习后，规划综合评分比监督后训练高多少。第二行回到原始模型，检查碰撞时间指标是否退步。

**接下来值得检查的事。** 当前结果只来自一个训练种子。要判断增量是否稳定，我会重复不同训练种子的配对对照，并单独查看综合评分上升、TTC 下降的场景。
