# Scaling LLMs (SLLM)

Lab notebooks for **Scaling LLMs: Systems, Optimization, and Emerging Paradigms**, a graduate seminar at Columbia University taught by Dr. Kaoutar El Maghraoui in Fall 2026. Each week the class reads two recent systems papers on training, serving or reasoning with large language models, and the lab turns those papers into numbers you can compute and check yourself.

The labs are written to go with the lectures and the paper presentations. None of them runs a real large model. They use NumPy, Matplotlib and SciPy to rebuild the papers' formulas, tables and small simulations, so every one runs on a laptop or on Colab without a GPU.

## Start here

1. Pick a lab from the table below and open it with its "Open in Colab" badge.
2. Run the cells in order, from the top. Later cells use variables that earlier cells create.
3. Keep the week's papers open next to the notebook. Each section says which paper and which table or section it follows.

If a badge shows an error, download the notebook from GitHub and upload it to Colab instead (File, Upload notebook). See [docs/getting-started.md](docs/getting-started.md) for running locally.

## Open the labs in Colab

| Week | Lab | What you do | Needs | Open |
|---|---|---|---|---|
| 2: Scaling laws after Chinchilla | [Week 2 lab](lectures/week-02-scaling-laws/SLLM_2026_W02_Scaling_Laws_Lab.ipynb) | Count parameters, FLOPs and KV cache by hand, work out Chinchilla's compute-optimal split between model size and data, then add inference cost and see how the answer moves. You also look at how architecture and numeric precision change the trade-off. Where a paper publishes a number, the notebook checks yours against it. | CPU only (Colab works) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kaoutar55/sllm-course/blob/main/lectures/week-02-scaling-laws/SLLM_2026_W02_Scaling_Laws_Lab.ipynb) |
| 4: Beyond the dense Transformer: MoE and hybrid models | [Week 4 lab](lectures/week-04-moe-and-hybrid-models/SLLM_2026_W04_MoE_and_Hybrid_Models_Lab.ipynb) | Rebuild DeepSeek-V3's parameter count and KV cache, simulate expert routing with bias-based load balancing, estimate all-to-all traffic, and compare a selective state space model with attention. It ends by checking the reported training cost. | CPU only (Colab works) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kaoutar55/sllm-course/blob/main/lectures/week-04-moe-and-hybrid-models/SLLM_2026_W04_MoE_and_Hybrid_Models_Lab.ipynb) |
| 5: Production serving | [Week 5 lab](lectures/week-05-production-serving/SLLM_2026_W05_Production_Serving_Lab.ipynb) | Work through serving with arithmetic and small simulations: KV cache size, the roofline for prefill and decode, paged memory, continuous batching, prefill-decode disaggregation, prefix caching and SLO-aware scheduling. | CPU only (Colab works) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kaoutar55/sllm-course/blob/main/lectures/week-05-production-serving/SLLM_2026_W05_Production_Serving_Lab.ipynb) |
| 9: RL post-training at scale | [Week 9 lab](lectures/week-09-rl-post-training/SLLM_2026_W09_RL_Post_Training_Lab.ipynb) | Part A builds GRPO piece by piece (group-relative advantages, the clipped objective, the KL estimator) and runs a small GRPO loop. Part B simulates long-tail rollouts and shows how tail batching and RollPacker's other components cut idle GPU time. | CPU only (Colab works) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kaoutar55/sllm-course/blob/main/lectures/week-09-rl-post-training/SLLM_2026_W09_RL_Post_Training_Lab.ipynb) |
| 10: Test-time compute | [Week 10 lab](lectures/week-10-test-time-compute/SLLM_2026_W10_Test_Time_Compute_Lab.ipynb) | Part A compares best-of-N, voting and revisions by question difficulty and trades pretraining FLOPs for test-time FLOPs. Part B works through Plan and Budget: the E³ metric, the budget allocation model, decay schedules, and the planner's overhead. | CPU only (Colab works) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kaoutar55/sllm-course/blob/main/lectures/week-10-test-time-compute/SLLM_2026_W10_Test_Time_Compute_Lab.ipynb) |
| 11: Agentic systems at scale | [Week 11 lab](lectures/week-11-agentic-systems/SLLM_2026_W11_Agentic_Systems_Lab.ipynb) | Part A recomputes AgencyBench's metrics from its tables, shows why a long agent run reaches a million tokens, and checks how much of a leaderboard gap survives noise. Part B builds a small version of Murakkab's optimizer (SLO tiers, latency and capacity checks, a mixed-integer program) and looks at how often to re-plan. | CPU only (Colab works) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kaoutar55/sllm-course/blob/main/lectures/week-11-agentic-systems/SLLM_2026_W11_Agentic_Systems_Lab.ipynb) |
| 12: Multimodal and composite models | [Week 12 lab](lectures/week-12-multimodal-composite-models/SLLM_2026_W12_Multimodal_Composite_Models_Lab.ipynb) | Part A counts the tokens an image or a video becomes in Qwen3-VL, prices a 256K-token context, and looks at interleaved MRoPE, text timestamps and DeepStack. Part B builds a small M* Walk Graph and studies KV-cache layout in loops, streaming edges and world-model rollouts. | CPU only (Colab works) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kaoutar55/sllm-course/blob/main/lectures/week-12-multimodal-composite-models/SLLM_2026_W12_Multimodal_Composite_Models_Lab.ipynb) |
| 13: Hardware-software co-design | [Week 13 lab](lectures/week-13-hardware-software-codesign/SLLM_2026_W13_Hardware_Software_CoDesign_Lab.ipynb) | Part A rebuilds WaferLLM's ideas on a mesh: the decode bandwidth bound, Cannon's GEMM with the two-hop INTERLEAVE ring, the K-tree allreduce and the shift-based KV cache. Part B works through SHIP on Groq LPUs: attention's operational intensity, chips per model, small-tensor collectives, pipeline balance, decode-first scheduling and power. | CPU only (Colab works) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kaoutar55/sllm-course/blob/main/lectures/week-13-hardware-software-codesign/SLLM_2026_W13_Hardware_Software_CoDesign_Lab.ipynb) |

Labs for the other weeks will be added here as they are released.

## What the labs assume you know

- You can read Python and NumPy.
- You have read, or at least skimmed, the week's two core papers. The labs explain the ideas, but they follow the papers' notation and tables.
- Each lab starts with a glossary of the symbols and acronyms it uses.

## What is here

| Folder | What it holds |
|---|---|
| [lectures/](lectures/) | One folder per week with the lab notebook and a short README |
| [docs/](docs/) | The [setup guide](docs/getting-started.md) and the [reading list](docs/resources.md) |

## Get help or report a mistake

If a notebook does not run, or you find a mistake, open an issue on this repository's Issues page. There are two templates, one for each case. Include the notebook name, the cell and the full error text.

## License

- Code (notebook code cells): MIT, see [LICENSE](LICENSE).
- Teaching content (notebook text, documentation, figures): CC BY 4.0, see [LICENSE-CONTENT.md](LICENSE-CONTENT.md).
- Third-party notices: [NOTICE.md](NOTICE.md).

Please credit the course when you reuse it. [CITATION.cff](CITATION.cff) gives the citation.
