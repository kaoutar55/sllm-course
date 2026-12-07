# Week 12: Multimodal and composite models

Lecture date: Dec 7, 2026. Core papers: Qwen3-VL Technical Report (Bai et al., Qwen Team, 2025); M*: A Modular, Extensible, Serving System for Multimodal Models (Jha et al., 2026).

**The notebook.** `SLLM_2026_W12_Multimodal_Composite_Models_Lab.ipynb`. Part A works out how many tokens an image or a video becomes in Qwen3-VL, what a 256K-token context costs, why MRoPE interleaves its frequencies, and what text timestamps and DeepStack add. Part B builds a small M* Walk Graph and looks at KV-cache layout inside loops, streaming edges, world-model rollouts, and the paper's headline numbers.

It already contains the outputs from a full run, so you can read it before running it; running it replaces them with yours.

**Hardware.** CPU only. It needs NumPy and Matplotlib, which Colab already has, and runs in under a few minutes.

**Open in Colab.** [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kaoutar55/sllm-course/blob/main/lectures/week-12-multimodal-composite-models/SLLM_2026_W12_Multimodal_Composite_Models_Lab.ipynb)
