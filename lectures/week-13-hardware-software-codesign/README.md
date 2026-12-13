# Week 13: Hardware-software co-design

Lecture date: Dec 14, 2026. Core papers: WaferLLM: Large Language Model Inference at Wafer Scale (He et al., OSDI 2025); SHIP: SRAM-Based Huge Inference Pipelines for Fast LLM Serving (Bitar et al., MLSys 2026).

**The notebook.** `SLLM_2026_W13_Hardware_Software_CoDesign_Lab.ipynb`. Part A works through WaferLLM: the bandwidth bound on decode, hop distances on a 660 x 660 mesh, Cannon's GEMM and the INTERLEAVE mapping, the K-tree allreduce, the shift-based KV cache, and a check of the paper's energy ratios. Part B works through SHIP: the operational intensity of attention, how many LPUs a model needs, collectives at small tensor sizes, pipeline balance with fused context-batch, decode-first scheduling, speculative decoding and power. Part C compares the two designs.

It already contains the outputs from a full run, so you can read it before running it; running it replaces them with yours.

**Hardware.** CPU only. It needs NumPy and Matplotlib, which Colab already has, and runs in a few seconds.

**Open in Colab.** [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kaoutar55/sllm-course/blob/main/lectures/week-13-hardware-software-codesign/SLLM_2026_W13_Hardware_Software_CoDesign_Lab.ipynb)
