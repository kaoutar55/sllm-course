# Week 4: Beyond the dense Transformer: MoE and hybrid models

Lecture date: Oct 5, 2026. Core papers: DeepSeek-V3; Falcon-H1 (Zuo et al., 2025).

**The notebook.** `SLLM_2026_W04_MoE_and_Hybrid_Models_Lab.ipynb`. Rebuild DeepSeek-V3's parameter count and KV cache, simulate expert routing with bias-based load balancing, estimate all-to-all traffic, and compare a selective state space model with attention. It ends by checking the reported training cost.

It is saved without outputs. Run it from the top to fill them in.

**Hardware.** CPU only. It needs NumPy and Matplotlib, which Colab already has, and runs in under a few minutes.

**Open in Colab.** [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kaoutar55/sllm-course/blob/main/lectures/week-04-moe-and-hybrid-models/SLLM_2026_W04_MoE_and_Hybrid_Models_Lab.ipynb)
