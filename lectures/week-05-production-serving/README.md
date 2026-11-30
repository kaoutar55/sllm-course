# Week 5: Production serving

Lecture date: Oct 12, 2026. Core papers: Mooncake (Qin et al., FAST 2025); JITServe (Zhang et al., NSDI 2026).

**The notebook.** `SLLM_2026_W05_Production_Serving_Lab.ipynb`. Work through serving with arithmetic and small simulations: KV cache size, the roofline for prefill and decode, paged memory, continuous batching, prefill-decode disaggregation, prefix caching and SLO-aware scheduling.

It is saved without outputs. Run it from the top to fill them in.

**Hardware.** CPU only. It needs NumPy and Matplotlib, which Colab already has, and runs in under a few minutes.

**Open in Colab.** [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kaoutar55/sllm-course/blob/main/lectures/week-05-production-serving/SLLM_2026_W05_Production_Serving_Lab.ipynb)
