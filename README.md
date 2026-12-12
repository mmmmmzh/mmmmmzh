# Hi, I'm May

I study world models and policy learning for autonomous driving and robot manipulation. In driving, I want to know what changes in the chosen trajectory when a planner scores better. In manipulation, I study what a policy can learn from a small set of demonstrations.

[简体中文](https://github.com/mmmmmzh/mmmmmzh/blob/main/README.zh-CN.md) · [Email](mailto:meizhehaoo@outlook.com)

## Driving Language Atlas

**Does the planner stop when asked to yield?** I built an open-loop replay that puts the camera views, trajectory and scoring rule side by side. The car reached the crosswalk at **2.6 s**. The lowest recorded speed before entry was **4.60 m/s**, while the rule requires 0.5 s at or below 0.2 m/s.

[![The vehicle reaches the crosswalk at 2.6 s. The minimum speed before entry is 4.60 m/s. Select the replay to inspect the stopping rule.](assets/crosswalk-preview.gif)](https://mmmmmzh.github.io/driving-language-atlas/#crosswalk-response/case/before)

[Explore the crosswalk replay (中文)](https://mmmmmzh.github.io/driving-language-atlas/#crosswalk-response/case/before) · [Browse the atlas](https://mmmmmzh.github.io/driving-language-atlas/) · [Download the open-loop results (JSON)](https://mmmmmzh.github.io/driving-language-atlas/evidence/result-atlas.json) · [Still frame](assets/crosswalk-preview.svg)

## Selected research

### DrivoR · What does reinforcement learning add to trajectory planning?

I implemented post-training for DrivoR’s trajectory generator, compared reinforcement learning with supervised training at the same budget, and studied experience replay in a separate experiment. Across **12,146** evaluation scenes, RL gained **0.13481 percentage points** on the planning score (PDMS) over supervised training. This was a single-seed result. The time-to-collision safety metric remained below the original model’s. [How I chose the two baselines](https://github.com/mmmmmzh/mmmmmzh/blob/main/research/drivor.md) · [Original DrivoR project](https://github.com/valeoai/DrivoR)

### DynaDreamer · Does modeling vehicle dynamics help the policy reach its goal?

I independently implemented a dynamics-conditioned world model and built a paired evaluation with frozen policies. Across three training seeds and 120 evaluation episodes, **both methods reached the goal in 16 of 60 episodes each**. Longer training was interrupted, so the arrival-rate comparison covers the short runs. [What the 16/60 tie tells us](https://github.com/mmmmmzh/mmmmmzh/blob/main/research/dynadreamer.md)

### π0.5 on LIBERO · Which demonstrations help a robot policy adapt?

I built the V100 training and evaluation pipeline to test demonstration selection, data coverage, and recovery. The study included **16,000 evaluations across four LIBERO suites** and 126 rollouts focused on recovery. I found no verified advantage from demonstration selection, and recovery varied across training seeds. [How I evaluated demonstration selection and recovery](https://github.com/mmmmmzh/mmmmmzh/blob/main/research/libero.md)

## Engineering

**Fund Rebalance Agent** is an offline LangGraph application I built to make agent decisions auditable. You can follow a research proposal through deterministic risk checks, human review, and an audit log in Streamlit using synthetic data. [See one review without installing (中文)](https://github.com/mmmmmzh/fund-rebalance-agent/blob/5ab85858ca2224780d3ea503753e04f6a2107f9f/README.md#一次周五候选复核) · [Code and local demo](https://github.com/mmmmmzh/fund-rebalance-agent#readme)
