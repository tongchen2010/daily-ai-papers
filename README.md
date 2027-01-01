# Daily AI/ML arXiv Digest

An automated pipeline that, **every day**, pulls the newest papers from
[arXiv](https://arxiv.org/) across machine learning, computer vision, NLP, and
medical/neuro imaging, ranks them against a research-interest profile, and
publishes a dated digest. It runs entirely on GitHub Actions — no server, no
manual step.

**Latest digest: 2027-01-01** · browse the full archive below.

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

# arXiv AI/ML digest — 2027-01-01

_The 12 most relevant new papers across `cs.LG`, `cs.AI`, `cs.CV`, `cs.CL`, `eess.IV`, `q-bio.NC`, ranked against a neuro-AI interest profile. Auto-generated._

### 1. [Understanding State Tracking in Multimodal LLMs: A Study of Final-State Sufficiency in Graph Reasoning](https://arxiv.org/abs/2612.51117)
**Zixiang Xu, Yuyang Peng, Chenxiao Yu, et al.**  ·  `cs.CL`  ·  [abs](https://arxiv.org/abs/2612.51117) · [pdf](https://arxiv.org/pdf/2612.51117)  ·  relevance 24
<br>matched: `large language model`, `llm`, `interpretab`, `multimodal`

> State tracking asks a model to answer questions about the state that a sequence of updates produces. A multimodal large language model can answer such a question correctly under two orders of the same updates even when the relative likelihood of the correct answer differs between them, which accuracy does not reveal. We introduce final-state sufficiency as a requirement on state tracking: once the final state is reached, the answer distribution depends on that state alone.…

### 2. [General-purpose multimodal LLMs directly tackle diverse spatiotemporal transcriptomics tasks](https://arxiv.org/abs/2612.50643)
**Yinbo Liu, Handi Gao, Shun Chen, et al.**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.50643) · [pdf](https://arxiv.org/pdf/2612.50643)  ·  relevance 23
<br>matched: `large language model`, `llm`, `agent`, `multimodal`

> A thin band of cells can tell us where a tissue section belongs within a stack. Can a general-purpose multimodal language model read clues like this as readily as it reads text? Here, we posed this question to the model across 38 single-cell, spatial, and spatiotemporal analyses. Working offline from figures and tables alone, it recognized cells with their signature genes hidden, restored shuffled brain sections to anatomical order, and reconstructed missing tissue maps. In…

### 3. [GNNs: Interpolation at depth](https://arxiv.org/abs/2612.49365)
**Gabriel Ruge, Mikkel Romvig Gr{\o}ng{\aa}rd, Martin Christoffersen, et al.**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.49365) · [pdf](https://arxiv.org/pdf/2612.49365)  ·  relevance 21
<br>matched: `graph neural network`, `graph neural`, `gnn`

> A surprising discovery of deep learning is that models can generalize better when they are overparameterized beyond the interpolation threshold, where they perfectly fit their training data. Deep graph neural networks (GNNs), by contrast, often fail to interpolate, making it difficult to study this regime through depth. This failure is commonly attributed to oversmoothing or vanishing gradients, but their respective roles remain unclear. We use \emph{interpolation} as a…

### 4. [Sycophancy as Reweighting: An Interpretable Model of How LLMs Yield to Users](https://arxiv.org/abs/2612.50619)
**Daisuke Kikuta**  ·  `cs.CL`  ·  [abs](https://arxiv.org/abs/2612.50619) · [pdf](https://arxiv.org/pdf/2612.50619)  ·  relevance 21
<br>matched: `large language model`, `llm`, `interpretab`

> LLM sycophancy refers to the tendency of large language models (LLMs) to change their answers to agree with users. Due to the stochastic nature of LLM outputs, sycophancy itself is probabilistic. In particular, our preliminary analysis reveals that LLM sycophancy is anchored to the LLM's own initial answer distribution. Based on this finding, we introduce a two-stage probabilistic model that decomposes the influence of user suggestions through a reweighting factor on the…

### 5. [Artifact-Driven Metadata Schema Development: A Human-in-the-Loop Methodology with Multimodal LLMs](https://arxiv.org/abs/2612.49306)
**AJ Carl P. Dy, Aivin V. Solatorio Olivier Dupriez, Rafael Macalaba, et al.**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.49306) · [pdf](https://arxiv.org/pdf/2612.49306)  ·  relevance 21
<br>matched: `large language model`, `llm`, `multimodal`

> Institutional documents present data in tables, charts, maps, and dashboards. In the absence of a suitable metadata schema for these data artifacts, systematic metadata extraction faces a bootstrapping problem: the descriptive fields must first be established by discovering and reconciling concepts across heterogeneous artifacts without a predefined structure to guide the process. We present an artifact-driven, human-in-the-loop methodology that develops an operational…

### 6. [Cryomni: Cryo-EM Foundation Model Using Self-Supervised Learning](https://arxiv.org/abs/2612.49778)
**Yi Yang, Yuanyuan Zhang, Peng Sun, et al.**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.49778) · [pdf](https://arxiv.org/pdf/2612.49778)  ·  relevance 21
<br>matched: `self-supervised`, `foundation model`

> Cryo-electron microscopy (cryo-EM) density maps provide a common source of three-dimensional structural information for structure detection and automated model building, but most deep learning methods are developed for a specific downstream task or modeling workflow. How well representations learned from experimental density maps transfer across these tasks remains unclear. Here we present Cryomni, a cryo-EM foundation model that learns transferable representations of…

### 7. [SuperMem: Omni-Native Super-Hypergraph Memory for LLM Agents](https://arxiv.org/abs/2612.51000)
**Haoran Luo, Yifan Zhu, Mohan Zhu, et al.**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.51000) · [pdf](https://arxiv.org/pdf/2612.51000)  ·  relevance 21
<br>matched: `large language model`, `llm`, `agent`, `multimodal`

> Long-term memory lets a frozen large language model (LLM) agent answer from experience beyond its context window, which is increasingly omni-modal: text, images, audio and video. Agent memory has grown from flat stores to hypergraphs and from text to all modalities, yet hypergraph memories index only text, while all-modal ones stay flat or pairwise. This leaves three challenges: modality collapse in storage, the modality gap in recall, and repetition and revision in update.…

### 8. [Continuous Time Modeling for Video Moment Retrieval based on Multimodal Large Language Model](https://arxiv.org/abs/2612.49848)
**Takehiro Imamura (Nagoya University), Tatsuya Komatsu (LY Corporation), Hokuto Munakata (LY Corporation), et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.49848) · [pdf](https://arxiv.org/pdf/2612.49848)  ·  relevance 21
<br>matched: `large language model`, `llm`, `multimodal`

> We propose a continuous time modeling framework for video moment retrieval (VMR) with multimodal large language models (MLLMs), which localize temporal segments corresponding to a natural-language query. Unlike prior MLLM-based approaches that generate timestamps as discrete text tokens, we replace timestamp text with a special token and decode it through a dedicated Time Decoder to directly predict continuous time. We further introduce a Time Encoder that maps continuous…

### 9. [PAVE: Paired Asymmetric Views for Efficient and Unified Medical Image Representation Learning](https://arxiv.org/abs/2612.49350)
**Yiming Ma, Vicky Goh, Sebastien Ourselin, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.49350) · [pdf](https://arxiv.org/pdf/2612.49350)  ·  relevance 18
<br>matched: `representation learning`, `self-supervised`, `segmentation`

> DINOv3's multi-crop recipe makes its continued self-supervised learning (SSL) costly on high-resolution medical images. We introduce PAVE (Paired Asymmetric Views for Efficient continued SSL), which eliminates local crops and pairs a masked global view with an overlapping full-context view, reusing one grid of teacher patch targets for both. In the masked view, the student encodes only visible patches, and a lightweight predictor estimates prototype distributions for masked…

### 10. [TrustContrast: A Minimal-Contrast Benchmark for Over-Refusal and Trust Boundaries in Multi-Agent LLM Systems](https://arxiv.org/abs/2612.50113)
**Samed Saka**  ·  `cs.CR`  ·  [abs](https://arxiv.org/abs/2612.50113) · [pdf](https://arxiv.org/pdf/2612.50113)  ·  relevance 18
<br>matched: `large language model`, `llm`, `agent`

> Multi-agent Large Language Model (LLM) systems coordinate across peers, shared memories, Model Context Protocol (MCP) tools, and Agent-to-Agent (A2A) endpoints. While recent audits highlight severe internal-channel attacks, aggressive runtime filtering triggers an overlooked mirror failure: agentic over-refusal, where legitimate handoffs containing surface risk triggers are erroneously blocked. We introduce TrustContrast, a lightweight, zero-sandbox minimal-contrast…

### 11. [FUABench: Benchmarking LLM Agents for Direct Tokamak Plasma Control](https://arxiv.org/abs/2612.49909)
**Yuanpan Zhu, Yushuai Cui, Chao Bai, et al.**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.49909) · [pdf](https://arxiv.org/pdf/2612.49909)  ·  relevance 18
<br>matched: `large language model`, `llm`, `agent`

> Large language model (LLM)-driven agents have made rapid progress in interactive domains such as computer use and robotic control. In comparison, tokamak plasma control in nuclear fusion represents a far more challenging frontier, where AI methods have already achieved notable advances. However, existing approaches still rely on task-specific reinforcement learning (RL) methods, and whether LLM agents can directly perform closed-loop plasma control remains unexplored and…

### 12. [SCOPE: Answer-Space-Guided Information Acquisition for LLM Agents](https://arxiv.org/abs/2612.50002)
**Jinchen Guan, Kangcheng Deng**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.50002) · [pdf](https://arxiv.org/pdf/2612.50002)  ·  relevance 18
<br>matched: `large language model`, `llm`, `agent`

> An agent can guess the right answer before it has enough evidence or keep asking questions after the answer is clear. Final accuracy misses both errors. We present SCOPE, a training-free framework for deciding what to ask and when to stop. A large language model (LLM) translates the task rules into executable constraints. After each reply, a solver checks which answers remain consistent with the evidence. The agent asks questions to distinguish these answers and stops when…


<sub>Generated 2027-01-01 20:51 UTC via the arXiv API.</sub>

---

## Archive

- [2027-01-01](digests/2027-01-01.md) — 12 papers
- [2026-12-31](digests/2026-12-31.md) — 12 papers
- [2026-12-30](digests/2026-12-30.md) — 12 papers
- [2026-12-29](digests/2026-12-29.md) — 12 papers
- [2026-12-28](digests/2026-12-28.md) — 12 papers
- [2026-12-27](digests/2026-12-27.md) — 12 papers
- [2026-12-26](digests/2026-12-26.md) — 12 papers
- [2026-12-25](digests/2026-12-25.md) — 12 papers
- [2026-12-24](digests/2026-12-24.md) — 12 papers
- [2026-12-23](digests/2026-12-23.md) — 12 papers
- [2026-12-22](digests/2026-12-22.md) — 12 papers
- [2026-12-21](digests/2026-12-21.md) — 12 papers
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

_…and 122 earlier digests in [`digests/`](digests/)._

---

<sub>Built by [Tong Chen](https://tongchen2010.github.io). MIT licensed. Paper
metadata © their authors, via arXiv.</sub>
