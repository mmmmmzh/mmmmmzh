# DynaDreamer · What does a 16–16 tie tell us?

[中文](#zh) · [May’s profile](https://github.com/mmmmmzh) · [Original DynaDreamer paper](https://arxiv.org/abs/2607.13410v1)

I independently implemented a world model conditioned on vehicle dynamics and built a paired evaluation. I also added checkpoint recovery and environment diagnostics. I froze both policies before evaluation so neither could continue learning during the comparison.

![Both policies reached their goal 16 times in 60 episodes. The bars show totals only.](../assets/dynadreamer-arrivals.svg)

Across three training seeds and 120 evaluation episodes, each policy reached its goal in **16 of 60 episodes** (26.7%). A shared route fault interrupted longer training, so these numbers describe the short runs.

### What an aggregate score leaves out

Imagine putting the outcomes side by side for every matched pair. Let **k** be the number of pairs where both policies arrived. The published totals give us the following accounting.

| Baseline outcome | Dynamics policy arrived | Dynamics policy missed |
| --- | ---: | ---: |
| Arrived | k | 16 − k |
| Missed | 16 − k | 28 + k |

Both off-diagonal counts must be equal. To see which situations changed, I would inspect the episodes in those two cells. The table is an identity derived from the public totals. It does not report the observed value of k.

<a name="zh"></a>

## 中文

**到达次数相同，成功的场景也相同吗？** 我独立实现了以车辆动力学为条件的世界模型，并搭建了配对评测、断点恢复和环境诊断流程。评测前我冻结两组策略，确保它们在比较过程中保持不变。

三个训练种子合计 120 回合。两组各到达 **16/60 次**，到达率均约 26.7%。共同的路线故障导致后续长程训练中断，以上结果限于短程训练。

把同场景的两次结果放到一起。假设有 **k** 对两边都成功，那么仅基线到达和仅动力学组到达的数量都等于 **16 − k**，两边都失败的数量是 **28 + k**。这里的 k 只是符号，表格根据公开总数推导。要解释动力学信息改变了哪些行为，最值得看的是两个方向上各自成功的场景。
