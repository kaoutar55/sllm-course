# Week 9: RL post-training at scale

Lecture date: Nov 16, 2026. Core papers: DeepSeek-R1; RollPacker (Gao et al., NSDI 2026).

**The notebook.** `SLLM_2026_W09_RL_Post_Training_Lab.ipynb`. Part A builds GRPO piece by piece (group-relative advantages, the clipped objective, the KL estimator) and runs a small GRPO loop. Part B simulates long-tail rollouts and shows how tail batching and RollPacker's other components cut idle GPU time.

It already contains the outputs from a full run, so you can read it before running it; running it replaces them with yours.

**Hardware.** CPU only. It needs NumPy and Matplotlib, which Colab already has, and runs in under a few minutes.

**Open in Colab.** [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kaoutar55/sllm-course/blob/main/lectures/week-09-rl-post-training/SLLM_2026_W09_RL_Post_Training_Lab.ipynb)
