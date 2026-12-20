# Daily AI/ML arXiv Digest

An automated pipeline that, **every day**, pulls the newest papers from
[arXiv](https://arxiv.org/) across machine learning, computer vision, NLP, and
medical/neuro imaging, ranks them against a research-interest profile, and
publishes a dated digest. It runs entirely on GitHub Actions — no server, no
manual step.

**Latest digest: 2026-12-20** · browse the full archive below.

## How it works

1. A scheduled GitHub Action queries the public **arXiv API** for the most
   recent submissions in `cs.LG`, `cs.AI`, `cs.CV`, `cs.CL`, `eess.IV`, `q-bio.NC`.
2. Each paper is scored against a weighted keyword profile (neuroimaging,
   graph neural networks, representation learning, LLMs, diffusion models, …);
   title hits count more than abstract hits.
3. The top 12 are written to `digests/YYYY-MM-DD.md`, this README is
   refreshed, and `data/history.json` logs the day's counts for trend analysis.

Everything is standard-library Python — the workflow installs nothing.

## Configure

Edit the interest profile (`CATEGORIES`, `KEYWORDS`, `TOP_N`) at the top of
[`scripts/build_digest.py`](scripts/build_digest.py).

---

## Latest

# arXiv AI/ML digest — 2026-12-20

_The 12 most relevant new papers across `cs.LG`, `cs.AI`, `cs.CV`, `cs.CL`, `eess.IV`, `q-bio.NC`, ranked against a neuro-AI interest profile. Auto-generated._

### 1. [Comparing approaches to screening for cognitive impairment during sleep studies in the George B. Moody PhysioNet Challenge 2026](https://arxiv.org/abs/2612.29308v1)
**Xavier A Velez, Audrey Weigle, Qichen Li, et al.**  ·  `q-bio.QM`  ·  [abs](https://arxiv.org/abs/2612.29308v1) · [pdf](https://arxiv.org/pdf/2612.29308v1)  ·  relevance 28
<br>matched: `alzheimer`, `dementia`, `cortical`, `representation learning`, `foundation model`, `large language model`

> Sleep disturbances are associated with early neurodegeneration, and polysomnography (PSG) captures electrocortical, motor, autonomic, and respiratory physiology that may contain biomarkers of cognitive decline. The George B. Moody PhysioNet Challenge 2026 asked teams to predict mild cognitive impairment, Alzheimer's disease, or dementia one to six years after a clinical PSG. Submissions were evaluated using age-conditioned AUROC (AC-AUROC) on data from a held-out…

### 2. [CARDIO: An Echocardiography Foundation Model through Decoupled Self-supervised Learning of Cardiac Structure and Motion](https://arxiv.org/abs/2612.29373v1)
**Xiyuan Wei, Siqi Guo, Fahim Ahmed Zaman, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.29373v1) · [pdf](https://arxiv.org/pdf/2612.29373v1)  ·  relevance 25
<br>matched: `representation learning`, `self-supervised`, `foundation model`

> Echocardiography is central to assessing cardiac structure and function. Large collections of clinical echocardiograms enable the development of foundation models through self-supervised learning. However, learning representations that capture both clinically meaningful structural features and myocardial motion remains challenging because these complementary aspects require modeling distinct spatial and temporal patterns. We introduce CARDIO, an echocardiography foundation…

### 3. [When the target is still in the input: how added corruptions change what masked pretraining learns in medical imaging](https://arxiv.org/abs/2612.29120v1)
**Tirthajit Baruah, Punit Rathore**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.29120v1) · [pdf](https://arxiv.org/pdf/2612.29120v1)  ·  relevance 20
<br>matched: `self-supervised`, `transformer`, `medical imaging`, `segmentation`

> Self-supervised pretraining for medical images often restores patches damaged by multiple corruptions simultaneously, such as masking, noise, and rotation, on the assumption that each corruption teaches something useful. In our initial experiments, which varied corruption strengths, how corruptions are combined, and auxiliary objectives, no combination reliably improved on its best component. To understand why, we study the simplest composite case in a controlled setup…

### 4. [TriLoupe: A Self-Evolving Multimodal Reasoning Agent for Hierarchical Taxonomic Identification and Discovery](https://arxiv.org/abs/2612.29210v1)
**Jiawei Wang, Shenghao Wang, Zexin Huang, et al.**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.29210v1) · [pdf](https://arxiv.org/pdf/2612.29210v1)  ·  relevance 18
<br>matched: `large language model`, `agent`, `multimodal`

> Taxonomic identification and discovery are essential to insect biodiversity surveys, where specimens accumulate far faster than experts can examine them. Existing automated methods compare a specimen with known species and make a taxonomic decision from similarity, confidence, or hierarchical scores, or from a multimodal large language model's comparison of retrieved references. However, these methods decide from evidence that is fixed in advance. They cannot reason over…

### 5. [EarthDataBench: Benchmarking LLM Agents for Long-Horizon Scientific Data Production](https://arxiv.org/abs/2612.29183v1)
**Hao Chen, Zhe Jiang, Jun Zhu, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.29183v1) · [pdf](https://arxiv.org/pdf/2612.29183v1)  ·  relevance 18
<br>matched: `large language model`, `llm`, `agent`

> Transforming heterogeneous Earth data into reliable scientific products requires complex, labor-intensive processing, limiting the pace and scale of research. Although large language model (LLM) agents have demonstrated success in automating a range of scientific tasks, their ability to produce research-quality Earth-science data remains insufficiently assessed. We introduce EarthDataBench, a benchmark of 40 executable, paper-derived tasks spanning seven Earth-science topics…

### 6. [From Relevance to Decision Value: Low-Overhead Trajectory-Grounded Memory Valuation and Selection for LLM Agents](https://arxiv.org/abs/2612.29081v1)
**Hao Zhou, Yan Xin, Mandar Kulkarni, et al.**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.29081v1) · [pdf](https://arxiv.org/pdf/2612.29081v1)  ·  relevance 18
<br>matched: `large language model`, `llm`, `agent`

> Memory selection for large language model (LLM) agents hinges on a fundamental question: How should the value of a memory unit be defined? Existing methods often approximate memory value through relevance or novelty, while generative selectors and learned memory policies can require additional training and interaction. A practical observation is that many real-world agents operate repeatedly within bounded workflow domains, naturally accumulating execution histories over…

### 7. [Juno: a Volumetric Foundation Model for Breast MRI](https://arxiv.org/abs/2612.29117v1)
**Vivien van Veldhuizen, Tim Veenboer, Eric Marcus, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.29117v1) · [pdf](https://arxiv.org/pdf/2612.29117v1)  ·  relevance 17
<br>matched: `foundation model`, `transformer`, `medical imaging`, `segmentation`

> Breast MRI is a multi-sequence, volumetric modality for breast cancer screening, diagnosis and treatment monitoring, yet deep learning models in this domain remain limited by scarce expert annotations and single-task specialization. Existing medical imaging foundation models are trained on radiology broadly and include little or no breast MRI. No benchmark exists for evaluating such models on breast MRI tasks. We introduce Juno, a volumetric vision transformer pretrained…

### 8. [Iditarod: What Makes a Good Distributed Trace Representation?](https://arxiv.org/abs/2612.29133v1)
**Hugo Miccinilli, Ben Cohen, Ameet Talwalkar, et al.**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.29133v1) · [pdf](https://arxiv.org/pdf/2612.29133v1)  ·  relevance 16
<br>matched: `graph neural network`, `graph neural`, `representation learning`, `multimodal`

> Distributed traces (graph-based records of individual request executions) are critical for understanding and operating production software systems across industries, supporting security, performance optimization, and debugging. However, they have received comparatively little attention in machine learning, despite rapid progress in both AI-driven software engineering and graph representation learning. We address this gap with Iditarod, the first multitask benchmark for…

### 9. [Prefix-Cache Thrashing: Stability Limits and Admission Control in LLM Agent Serving](https://arxiv.org/abs/2612.29390v1)
**Akshat Valse, Mahdi Samani, Ali Jannesari**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.29390v1) · [pdf](https://arxiv.org/pdf/2612.29390v1)  ·  relevance 15
<br>matched: `llm`, `agent`

> Multi-turn LLM agents resend growing contexts each turn, relying on GPU prefix caches to bypass redundant prefill. Above an engine's cache-disabled (all-miss) throughput, steady-state service requires high KV-cache hit rates. On SGLang and vLLM under FCFS scheduling above this rate, a 1-minute surge of 200 sessions triggered persistent KV-cache thrashing almost devoid of hits to run end (30/30 initial 7B/8B runs; 8/8 on a 48 GB A40), multiplying median session latency by at…

### 10. [Self-Induced Livelock in LLM Agent Harnesses](https://arxiv.org/abs/2612.29384v1)
**Xin Xu, Yuxiang Liu, Yang Liu, et al.**  ·  `cs.SE`  ·  [abs](https://arxiv.org/abs/2612.29384v1) · [pdf](https://arxiv.org/pdf/2612.29384v1)  ·  relevance 15
<br>matched: `llm`, `agent`

> A coding agent can read the right files yet never see them together. Its harness calls the language model and runs its tools. To shorten the conversation, the harness replaces older messages with a summary. This compaction can discard a file the model needs. Reading it again can trigger another compaction that discards a different file. We replaced the model with a script that reads missing files and acts as soon as they are present. We call a cycle that traps even this…

### 11. [To Fool a Judge, Fool Yourself: CoT and White-Box Monitors Can Miss Biases Learned via RL with LLM Judges](https://arxiv.org/abs/2612.29341v1)
**Adam Karvonen, Johannes Treutlein, Jan Betley, et al.**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.29341v1) · [pdf](https://arxiv.org/pdf/2612.29341v1)  ·  relevance 12
<br>matched: `llm`, `interpretab`

> Language models are commonly trained with reinforcement learning (RL) using reward signals that can unintentionally incentivize undesirable behaviors. We investigate whether chain-of-thought (CoT) monitoring and white-box interpretability methods can detect hidden biases learned through RL. We study two setups: (1) rewarding the model for biased answers (e.g., for always favoring the user), and (2) adding an unbiased LLM quality judge to the reward that evaluates the model's…

### 12. [Expert-Reviewed Benchmark and Domain-Specialized LLM for Subsurface Well-Log Interpretation](https://arxiv.org/abs/2612.29327v1)
**Sambal Shikhar, Lee Ming Xiang, Zhaksylyk Kabashev, et al.**  ·  `cs.CL`  ·  [abs](https://arxiv.org/abs/2612.29327v1) · [pdf](https://arxiv.org/pdf/2612.29327v1)  ·  relevance 12
<br>matched: `large language model`, `llm`

> Well-log interpretation requires reasoning over long, multivariate, depth-indexed measurements. The oil and gas industry relies on it to identify hydrocarbon-bearing zones, estimate reserves, and plan well completions. Although large language models (LLMs) could accelerate this process, how well they handle it is largely unknown. We introduce WellLogBench, the first expert-reviewed benchmark for this task, built with over 1,000 hours of expert review: 1,075 validated QA…


<sub>Generated 2026-12-20 17:46 UTC via the arXiv API.</sub>

---

## Archive

- [2026-12-20](digests/2026-12-20.md) — 12 papers
- [2026-12-19](digests/2026-12-19.md) — 12 papers
- [2026-12-18](digests/2026-12-18.md) — 12 papers
- [2026-12-17](digests/2026-12-17.md) — 12 papers
- [2026-12-16](digests/2026-12-16.md) — 12 papers
- [2026-12-15](digests/2026-12-15.md) — 12 papers
- [2026-12-14](digests/2026-12-14.md) — 12 papers
- [2026-12-13](digests/2026-12-13.md) — 12 papers
- [2026-12-12](digests/2026-12-12.md) — 12 papers
- [2026-12-11](digests/2026-12-11.md) — 12 papers
- [2026-12-10](digests/2026-12-10.md) — 12 papers
- [2026-12-09](digests/2026-12-09.md) — 12 papers
- [2026-12-08](digests/2026-12-08.md) — 12 papers
- [2026-12-06](digests/2026-12-06.md) — 12 papers
- [2026-12-05](digests/2026-12-05.md) — 12 papers
- [2026-12-04](digests/2026-12-04.md) — 12 papers
- [2026-12-03](digests/2026-12-03.md) — 12 papers
- [2026-12-02](digests/2026-12-02.md) — 12 papers
- [2026-12-01](digests/2026-12-01.md) — 12 papers
- [2026-11-29](digests/2026-11-29.md) — 12 papers
- [2026-11-28](digests/2026-11-28.md) — 12 papers
- [2026-11-27](digests/2026-11-27.md) — 12 papers
- [2026-11-26](digests/2026-11-26.md) — 12 papers
- [2026-11-25](digests/2026-11-25.md) — 12 papers
- [2026-11-24](digests/2026-11-24.md) — 12 papers
- [2026-11-22](digests/2026-11-22.md) — 12 papers
- [2026-11-21](digests/2026-11-21.md) — 12 papers
- [2026-11-20](digests/2026-11-20.md) — 12 papers
- [2026-11-19](digests/2026-11-19.md) — 12 papers
- [2026-11-18](digests/2026-11-18.md) — 12 papers
- [2026-11-17](digests/2026-11-17.md) — 12 papers
- [2026-11-16](digests/2026-11-16.md) — 12 papers
- [2026-11-15](digests/2026-11-15.md) — 12 papers
- [2026-11-14](digests/2026-11-14.md) — 12 papers
- [2026-11-13](digests/2026-11-13.md) — 12 papers
- [2026-11-12](digests/2026-11-12.md) — 12 papers
- [2026-11-11](digests/2026-11-11.md) — 12 papers
- [2026-11-10](digests/2026-11-10.md) — 12 papers
- [2026-11-09](digests/2026-11-09.md) — 12 papers
- [2026-11-08](digests/2026-11-08.md) — 12 papers
- [2026-11-07](digests/2026-11-07.md) — 12 papers
- [2026-11-06](digests/2026-11-06.md) — 12 papers
- [2026-11-05](digests/2026-11-05.md) — 12 papers
- [2026-11-04](digests/2026-11-04.md) — 12 papers
- [2026-11-03](digests/2026-11-03.md) — 12 papers
- [2026-11-02](digests/2026-11-02.md) — 12 papers
- [2026-11-01](digests/2026-11-01.md) — 12 papers
- [2026-10-31](digests/2026-10-31.md) — 12 papers
- [2026-10-30](digests/2026-10-30.md) — 12 papers
- [2026-10-29](digests/2026-10-29.md) — 12 papers
- [2026-10-28](digests/2026-10-28.md) — 12 papers
- [2026-10-27](digests/2026-10-27.md) — 12 papers
- [2026-10-26](digests/2026-10-26.md) — 12 papers
- [2026-10-25](digests/2026-10-25.md) — 12 papers
- [2026-10-24](digests/2026-10-24.md) — 12 papers
- [2026-10-23](digests/2026-10-23.md) — 12 papers
- [2026-10-22](digests/2026-10-22.md) — 12 papers
- [2026-10-21](digests/2026-10-21.md) — 12 papers
- [2026-10-20](digests/2026-10-20.md) — 12 papers
- [2026-10-19](digests/2026-10-19.md) — 12 papers

_…and 110 earlier digests in [`digests/`](digests/)._

---

<sub>Built by [Tong Chen](https://tongchen2010.github.io). MIT licensed. Paper
metadata © their authors, via arXiv.</sub>
