# Week 2: Scaling laws after Chinchilla

Lecture date: Sept 21, 2026. Core papers: Chinchilla (Hoffmann et al., 2022); Scaling Laws Meet Model Architecture (Bian et al., 2026).

**The notebook.** `SLLM_2026_W02_Scaling_Laws_Lab.ipynb`. Count parameters, FLOPs and KV cache by hand, work out Chinchilla's compute-optimal split between model size and data, then add inference cost and see how the answer moves. You also look at how architecture and numeric precision change the trade-off. Where a paper publishes a number, the notebook checks yours against it.

It is saved without outputs. Run it from the top to fill them in.

**Hardware.** CPU only. It needs NumPy and Matplotlib, plus SciPy, which Colab already has, and runs in under a few minutes.

**Open in Colab.** [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kaoutar55/sllm-course/blob/main/lectures/week-02-scaling-laws/SLLM_2026_W02_Scaling_Laws_Lab.ipynb)
