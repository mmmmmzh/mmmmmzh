# May · World models & policy learning

I study **autonomous driving** and **robot manipulation**. When a policy scores higher, I want to see which decisions actually changed.

[简体中文](https://github.com/mmmmmzh/mmmmmzh/blob/main/README.zh-CN.md) · [Email](mailto:meizhehaoo@outlook.com) · [Driving replay](https://mmmmmzh.github.io/driving-language-atlas/crosswalk.html) · [Robot learning](https://github.com/mmmmmzh/mmmmmzh/blob/main/research/libero.md)

<table>
<tr>
<td width="50%" valign="top">
<a href="https://mmmmmzh.github.io/driving-language-atlas/crosswalk.html"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/driving-trace.svg"><img width="100%" src="assets/driving-trace.gif" alt="The vehicle reaches the crosswalk at 2.6 s. Open the camera and speed replay."></picture></a>
<p><strong>Driving Language Atlas</strong></p>
<p>I built a replay to check a missed stop. The car reached the crossing at <b>2.6 s</b>. Its lowest speed before entry was <b>4.60 m/s</b>.</p>
<a href="https://mmmmmzh.github.io/driving-language-atlas/crosswalk.html">Replay the case</a> · <a href="https://github.com/mmmmmzh/driving-language-atlas#readme">Code &amp; data</a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/mmmmmzh/mmmmmzh/blob/main/research/libero.md"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/manipulation-sketch.svg"><img width="100%" src="assets/manipulation-sketch.gif" alt="Illustration of a missed grasp and a possible retry. Read about the recovery study."></picture></a>
<p><strong>π0.5 on LIBERO</strong></p>
<p>I built the V100 training and evaluation pipeline. In <b>126 recovery rollouts</b>, behavior varied by training seed. The arm is an illustration.</p>
<a href="https://github.com/mmmmmzh/mmmmmzh/blob/main/research/libero.md">Recovery notes</a> · <a href="https://github.com/mmmmmzh/mmmmmzh/blob/main/research/libero.md#selection">Selection study</a>
</td>
</tr>
</table>

## Current research

**How can a planner improve without losing useful behavior?** I implemented post-training for DrivoR’s trajectory generator. At the same budget, reinforcement learning scored about **0.13 percentage points** above supervised training on the planning metric (PDMS) across **12,146 scenes**. This was a single-seed comparison. The time-to-collision score remained below the original model’s. [Why the two baselines matter](https://github.com/mmmmmzh/mmmmmzh/blob/main/research/drivor.md)

**Do two policies with the same score succeed in the same situations?** I independently implemented the dynamics-conditioned world model in DynaDreamer and built a paired evaluation. In the short runs, both policies reached the goal **16 times out of 60**. [How to read the tie](https://github.com/mmmmmzh/mmmmmzh/blob/main/research/dynadreamer.md)

**Which demonstrations help a robot adapt?** I compared selected demonstrations with random draws across four LIBERO suites. **16,000 evaluations** did not establish an advantage for selection. [How I separated selection from recovery](https://github.com/mmmmmzh/mmmmmzh/blob/main/research/libero.md#selection)

## Engineering

[**Fund Rebalance Agent**](https://github.com/mmmmmzh/fund-rebalance-agent#readme) · I built an offline LangGraph workflow that records what an agent proposed, what passed the checks and what a person approved. [Walk through a synthetic example (中文)](https://github.com/mmmmmzh/fund-rebalance-agent/blob/5ab85858ca2224780d3ea503753e04f6a2107f9f/README.md#一次周五候选复核)
