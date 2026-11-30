# Week 11: Agentic systems at scale

Lecture date: Nov 30, 2026. Core papers: AgencyBench (Li et al., ACL 2026); Murakkab (Chaudhry et al., OSDI 2026).

**The notebook.** `SLLM_2026_W11_Agentic_Systems_Lab.ipynb`. Part A recomputes AgencyBench's metrics from its tables, shows why a long agent run reaches a million tokens, and checks how much of a leaderboard gap survives noise. Part B builds a small version of Murakkab's optimizer (SLO tiers, latency and capacity checks, a mixed-integer program) and looks at how often to re-plan.

It already contains the outputs from a full run, so you can read it before running it; running it replaces them with yours.

**Hardware.** CPU only. It needs NumPy and Matplotlib, plus SciPy, which Colab already has, and runs in under a few minutes.

**Open in Colab.** [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kaoutar55/sllm-course/blob/main/lectures/week-11-agentic-systems/SLLM_2026_W11_Agentic_Systems_Lab.ipynb)
