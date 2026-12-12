# DrivoR · Which baseline am I beating?

[中文](#zh) · [Back to my profile](https://github.com/mmmmmzh)

I wanted to know what reinforcement learning added to a trajectory generator that could already be fine-tuned with supervision. I implemented the post-training comparison and held the training budget fixed. I also studied experience replay in a separate experiment.

### Two comparisons answer two questions

| Question | Comparison | What I observed |
| --- | --- | --- |
| What did RL add at the same budget? | RL vs. supervised post-training | PDMS increased by **0.13481 percentage points** across **12,146 evaluation scenes**. |
| Did the updated planner retain the original time-to-collision score? | RL vs. the original model | The TTC metric remained **below the original model**. |

A higher aggregate score against supervised training can coexist with a lower component score against the starting model. The metric and the baseline both change between the two rows.

This run used **one training seed**. A large evaluation set helps describe that run. It cannot tell me whether the gain survives a different training seed. To check that, I would repeat the matched comparison across seeds and inspect the scenes that gained planning score but lost TTC.

[Published result summary](https://github.com/mmmmmzh/mmmmmzh/blob/35693b40818c69679fc4d58c815daf702c06f6fc/README.md#selected-research) · [Original DrivoR project](https://github.com/valeoai/DrivoR)

<a name="zh"></a>

## 中文

**强化学习的增量，是和谁比出来的？** 我为 DrivoR 的轨迹生成器实现了后训练。在预算相同的条件下，我比较了强化学习和监督训练。经验回放放在另一组实验中单独研究。

| 想回答的问题 | 比较对象 | 观察到的结果 |
| --- | --- | --- |
| 相同预算下加入强化学习，综合评分怎样变化？ | 强化学习与监督后训练 | 在 **12,146 个评测场景**上，规划综合评分 PDMS 提高 **0.13481 个百分点**。 |
| 新策略是否保住了原模型的碰撞时间指标？ | 强化学习与原始模型 | 碰撞时间指标 TTC 仍然**低于原始模型**。 |

两行的比较对象和指标都不同。相对监督训练，综合评分有所提高。回到原模型这条基线，TTC 的差距仍在。

这次只用了**一个训练种子**。评测场景多，能帮助描述这次运行的表现。要判断换个训练种子后增量是否还在，我会重复同预算对照，再检查哪些场景的综合评分上升、TTC 却下降。

[已公开的结果摘要](https://github.com/mmmmmzh/mmmmmzh/blob/35693b40818c69679fc4d58c815daf702c06f6fc/README.md#selected-research) · [DrivoR 原项目](https://github.com/valeoai/DrivoR)
