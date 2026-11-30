# Week 10: Test-time compute

Lecture date: Nov 23, 2026. Core papers: Snell et al. (ICLR 2025); Plan and Budget (Lin et al., ICLR 2026).

**The notebook.** `SLLM_2026_W10_Test_Time_Compute_Lab.ipynb`. Part A compares best-of-N, voting and revisions by question difficulty and trades pretraining FLOPs for test-time FLOPs. Part B works through Plan and Budget: the E³ metric, the budget allocation model, decay schedules, and the planner's overhead.

It already contains the outputs from a full run, so you can read it before running it; running it replaces them with yours.

**Hardware.** CPU only. It needs NumPy and Matplotlib, which Colab already has, and runs in under a few minutes.

**Open in Colab.** [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kaoutar55/sllm-course/blob/main/lectures/week-10-test-time-compute/SLLM_2026_W10_Test_Time_Compute_Lab.ipynb)
