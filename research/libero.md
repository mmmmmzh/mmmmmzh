# π0.5 on LIBERO · What happens after a mistake?

[中文](#zh) · [May’s profile](https://github.com/mmmmmzh) · [openpi](https://github.com/Physical-Intelligence/openpi) · [LIBERO](https://github.com/Lifelong-Robot-Learning/LIBERO)

I built a V100 training and evaluation pipeline to study how π0.5 adapts from demonstrations. I compared training recipes across three training seeds and kept two evaluation questions separate.

<img src="../assets/manipulation-sketch.svg" width="440" alt="A schematic gripper misses an object. A dashed line marks a possible retry.">

*Illustration of the recovery question. The gripper and object are schematic.*

### Recovery after a mistake

In **126 diagnostic rollouts**, I examined the policy’s behavior after a failure. Its recovery behavior varied with the training seed. A useful next question is whether a policy can repeat a recovery when the initial failure stays the same.

<a name="selection"></a>

### Does selecting demonstrations help?

I compared learning from selected demonstrations with learning from randomly sampled successful demonstrations. Across **16,000 evaluations in four LIBERO suites**, I could not verify an additional benefit from selection. An improvement over the starting policy alone would still leave open how much the selection rule contributed.

| Question | Comparison | What to inspect |
| --- | --- | --- |
| Did the selection rule help? | Selected vs. randomly sampled demonstrations | Task completion under each strategy |
| Did the robot recover? | Behavior after a failure across training seeds | Which actions the policy took after the mistake |

The 126 diagnostic rollouts address a separate question. I report them separately from the four-suite evaluation.

<a name="zh"></a>

## 中文

**机器人失误后，还能把任务做完吗？** 我为 π0.5 搭建了 V100 训练和评测流程，在三个训练种子上比较训练配方。上图用机械臂抓空来说明恢复问题，属于示意图。

**失误后的恢复。** 我在 **126 个诊断回合**中观察策略失误之后的动作，发现恢复表现会随训练种子变化。值得继续问的是，如果保持最初的失误状态一致，策略能否重复做出有效的纠正动作？

<a name="zh-selection"></a>

**筛选示范的收益。** 我比较了筛选成功示范和随机抽取成功示范两种训练方式。四套 LIBERO 任务共 **16,000 次评测**，尚未证实筛选能带来额外收益。只比较学习前后的成功率，仍然无法分辨选样规则贡献了多少。

选样实验关注两种学习策略的任务完成率。恢复诊断关注机器人已经失误后采取了什么动作，以及这些动作能否在其他训练种子上重现。两项评测分别报告。
