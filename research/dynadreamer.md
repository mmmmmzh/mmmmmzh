# DynaDreamer · What does a 16–16 tie tell us?

[中文](#zh) · [Back to May’s profile](https://github.com/mmmmmzh)

Does giving a world model vehicle-dynamics information help a driving policy reach its goal? I independently implemented the dynamics-conditioned model and built a paired evaluation. I froze the baseline and dynamics-conditioned policies before evaluation so neither could keep learning during the comparison. I also built checkpoint recovery and environment diagnostics for the reproduction.

| Frozen policy | Episodes that reached the goal | Arrival rate |
| --- | ---: | ---: |
| Baseline | 16 of 60 | 26.7% |
| Dynamics-conditioned | 16 of 60 | 26.7% |

Across three training seeds and 120 evaluation episodes, the observed difference in arrival rate was **zero percentage points**. That still leaves an interesting question. Did the two policies reach the goal in the same situations? Even with identical totals, the dynamics-conditioned policy could have rescued some baseline failures and lost some baseline successes. Answering that requires the outcome of each matched pair. The aggregate counts do not resolve it.

A route fault shared by the two methods interrupted longer training. The table describes the short runs. [My published evaluation summary](https://github.com/mmmmmzh/mmmmmzh/blob/6b4cabbf1d7823e8dfe96142daba746b858a10fe/README.md#selected-research) · [Earlier project status](https://github.com/mmmmmzh/mmmmmzh/blob/0d972a8034858ddc23838483ea21e139ea905b06/README.md#selected-work) · [Original DynaDreamer paper](https://arxiv.org/abs/2607.13410v1)

<a name="zh"></a>

## 中文

**两种方法都到达 16 次，还能从中看出什么？** 我独立实现了以车辆动力学为条件的世界模型，搭建了配对评测、断点恢复和环境诊断流程。为了比较已经学到的策略，我在评测前冻结基线策略和动力学条件策略，评测期间两组权重都保持固定。

三个训练种子合计评测 120 回合。基线在 60 回合中到达目标 16 次，动力学条件策略也是 16/60，两组到达率均约 26.7%，观察到的差值为 0 个百分点。单看这两个总数，仍不知道两组成功的是不是同一批情形。要弄清动力学条件帮到了哪些场景，还需要逐对统计“基线失败而动力学组成功”和“基线成功而动力学组失败”。

两种方法后来都受到同一环境路线问题的影响，长程训练中断。这组到达率结论限于已完成的短程训练。[已公开的评测摘要](https://github.com/mmmmmzh/mmmmmzh/blob/6b4cabbf1d7823e8dfe96142daba746b858a10fe/README.md#selected-research) · [早期项目记录](https://github.com/mmmmmzh/mmmmmzh/blob/0d972a8034858ddc23838483ea21e139ea905b06/README.md#selected-work)
