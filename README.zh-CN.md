# 你好，我是 May

我研究自动驾驶和机器人操作中的世界模型与策略学习。在自动驾驶里，我关心评分提高以后，车辆实际选择的轨迹变了什么。在机器人操作里，我关心少量示范能教会策略哪些行为。

[English](https://github.com/mmmmmzh) · [邮件联系](mailto:meizhehaoo@outlook.com)

## Driving Language Atlas · 驾驶指令评测图谱

**听到“横道有人时停车让行”，模型规划的车会停下吗？** 我把相机画面、规划轨迹和判分规则放在同一段开环回放里。车身在 **2.6 秒**时首次触及横道，进入前最低速度仍有 **4.60 米/秒**。本例要求进入前连续半秒保持在 0.2 米/秒或以下。

[![车身在 2.6 秒时首次触及横道，进入前最低速度为 4.60 米每秒，未满足停车条件。点击图像查看交互回放。](assets/crosswalk-preview.gif)](https://mmmmmzh.github.io/driving-language-atlas/#crosswalk-response/case/before)

[看人行横道回放](https://mmmmmzh.github.io/driving-language-atlas/#crosswalk-response/case/before) · [浏览完整图谱](https://mmmmmzh.github.io/driving-language-atlas/) · [下载开环评测结果（JSON）](https://mmmmmzh.github.io/driving-language-atlas/evidence/result-atlas.json) · [静态图](assets/crosswalk-preview.svg)

## 代表研究

### DrivoR · 强化学习给轨迹规划带来了什么？

我实现了 DrivoR 轨迹生成器的后训练，在相同预算下比较强化学习与监督训练，并单独研究了训练时的经验回放。在 **12,146 个评测场景**上，强化学习组的规划综合评分（PDMS）比监督组高 **0.13481 个百分点**。这组结果来自一个训练种子。与原始模型相比，碰撞时间安全指标（TTC）仍然较低。[这组增量和谁比？](https://github.com/mmmmmzh/mmmmmzh/blob/main/research/drivor.md#zh) · [DrivoR 原项目](https://github.com/valeoai/DrivoR)

### DynaDreamer · 把车辆动力学纳入世界模型，能让策略更常到达目标吗？

我独立实现了以车辆动力学为条件的世界模型，并搭建了冻结策略的配对评测。评测覆盖三个训练种子、合计 120 个回合，**两种方法各自都在 60 个回合中成功到达 16 次**。后续长程训练中断，到达率结论限于这批短程训练。[两组同为 16/60，还能看出什么？](https://github.com/mmmmmzh/mmmmmzh/blob/main/research/dynadreamer.md#zh)

### π0.5 / LIBERO · 哪些示范有助于机器人策略适应任务？

我搭建了 V100 上的训练与评测流程，比较示范选择、数据覆盖与策略恢复表现。四套 LIBERO 任务合计完成 **16,000 次评测**，另有 126 个专门观察恢复行为的回合。实验尚未验证示范选择有收益，恢复表现也随训练种子变化。[示范选样和失败恢复分别怎样评测？](https://github.com/mmmmmzh/mmmmmzh/blob/main/research/libero.md#zh)

## 工程作品

**Fund Rebalance Agent** 是我用 LangGraph 搭建的离线应用。可以用合成数据在 Streamlit 里跟随一条研究建议，查看风险规则、人工复核和审计记录。[免安装查看一次人工复核](https://github.com/mmmmmzh/fund-rebalance-agent/blob/5ab85858ca2224780d3ea503753e04f6a2107f9f/README.md#一次周五候选复核) · [代码与本地演示](https://github.com/mmmmmzh/fund-rebalance-agent#readme)
