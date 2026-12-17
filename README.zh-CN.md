# May · 世界模型与策略学习

我研究**自动驾驶**和**机器人操作**。当策略得分提高时，我最想弄清楚的是，哪些具体决策变了？

[English](https://github.com/mmmmmzh) · [邮件联系](mailto:meizhehaoo@outlook.com) · [驾驶回放](https://mmmmmzh.github.io/driving-language-atlas/crosswalk.html?lang=zh) · [机器人学习](https://github.com/mmmmmzh/mmmmmzh/blob/main/research/libero.md#zh)

<table>
<tr>
<td width="50%" valign="top">
<a href="https://mmmmmzh.github.io/driving-language-atlas/crosswalk.html?lang=zh"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/driving-trace.svg"><img width="100%" src="assets/driving-trace.gif" alt="车辆在 2.6 秒时触及横道。点击查看相机画面与速度。"></picture></a>
<p><strong>Driving Language Atlas</strong></p>
<p>我把相机画面和规划轨迹放在一起回放。车身在 <b>2.6 秒</b>触及横道，进入前最低车速为 <b>4.60 米/秒</b>，没有停稳。</p>
<a href="https://mmmmmzh.github.io/driving-language-atlas/crosswalk.html?lang=zh">交互回放</a> · <a href="https://github.com/mmmmmzh/driving-language-atlas#readme">代码与数据</a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/mmmmmzh/mmmmmzh/blob/main/research/libero.md#zh"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/manipulation-sketch.svg"><img width="100%" src="assets/manipulation-sketch.gif" alt="抓空后再次尝试的示意图。点击阅读恢复诊断。"></picture></a>
<p><strong>π0.5 on LIBERO</strong></p>
<p>我搭建了 V100 训练与评测流程。<b>126 个恢复回合</b>中，策略失误后的表现随训练种子变化。上图为示意。</p>
<a href="https://github.com/mmmmmzh/mmmmmzh/blob/main/research/libero.md#zh">恢复诊断</a> · <a href="https://github.com/mmmmmzh/mmmmmzh/blob/main/research/libero.md#zh-selection">示范选择</a>
</td>
</tr>
</table>

## 当前研究

**怎样改善规划，同时保留已有的驾驶能力？** 我实现了 DrivoR 轨迹生成器的后训练，在同一预算下比较强化学习和监督训练。在 **12,146 个场景**中，强化学习组的规划综合评分高约 **0.13 个百分点**。与原始模型相比，碰撞时间指标仍然偏低。这组实验只用了一个训练种子。[为什么要看两条基线？](https://github.com/mmmmmzh/mmmmmzh/blob/main/research/drivor.md#zh)

**两种策略到达率相同，成功的是同一批场景吗？** 我独立实现了 DynaDreamer 中以车辆动力学为条件的世界模型，并搭建冻结策略的配对评测。短程训练后，两种策略各自都在 **60 个回合中到达 16 次**。[从平局看配对评测](https://github.com/mmmmmzh/mmmmmzh/blob/main/research/dynadreamer.md#zh)

**哪些示范有助于机器人适应任务？** 我用四套 LIBERO 任务比较筛选示范和随机抽取示范。**16,000 次评测**尚未证实筛选带来额外优势。[怎样区分选样收益与失败恢复？](https://github.com/mmmmmzh/mmmmmzh/blob/main/research/libero.md#zh-selection)

## 工程作品

[**Fund Rebalance Agent**](https://github.com/mmmmmzh/fund-rebalance-agent#readme) · 我用 LangGraph 搭建了一个离线应用，分别记录智能体提出的候选、规则检查结果和人工审批决定。[免安装查看一次合成案例](https://github.com/mmmmmzh/fund-rebalance-agent/blob/5ab85858ca2224780d3ea503753e04f6a2107f9f/README.md#一次周五候选复核)
