# Daily AI/ML arXiv Digest

An automated pipeline that, **every day**, pulls the newest papers from
[arXiv](https://arxiv.org/) across machine learning, computer vision, NLP, and
medical/neuro imaging, ranks them against a research-interest profile, and
publishes a dated digest. It runs entirely on GitHub Actions — no server, no
manual step.

**Latest digest: 2026-12-03** · browse the full archive below.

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

# arXiv AI/ML digest — 2026-12-03

_The 12 most relevant new papers across `cs.LG`, `cs.AI`, `cs.CV`, `cs.CL`, `eess.IV`, `q-bio.NC`, ranked against a neuro-AI interest profile. Auto-generated._

### 1. [Interpretable generative graph attention for representation learning and reconstruction of multimodal neuroimaging data](https://arxiv.org/abs/2612.02691)
**Meenu Ajith, Ishaan Batta, Vince Calhoun**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.02691) · [pdf](https://arxiv.org/pdf/2612.02691)  ·  relevance 49
<br>matched: `neuroimaging`, `brain network`, `representation learning`, `interpretab`, `multimodal`

> Deep generative architectures offer a means of learning low-dimensional representations for reconstruction and prediction from multimodal neuroimaging data. Here, we study how condition-specific information from structural and functional brain features is represented across a reconstruction architecture and visualized biologically. We develop a multimodal GATv2 framework using structural gray matter volumes and static functional network connectivity graphs. The framework…

### 2. [TaskKernel-GNN: Adaptive Task-Kernel Graph Neural Networks for Scientific Dynamics](https://arxiv.org/abs/2612.03404)
**Yue Zhang, Xingyu Chen, Jun Guo, et al.**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.03404) · [pdf](https://arxiv.org/pdf/2612.03404)  ·  relevance 39
<br>matched: `graph neural network`, `graph neural`, `gnn`

> Scientific dynamical systems often contain mechanisms that are partly known, such as diffusion, local reactions, and particle interactions, while their relative contributions and unmodeled components must be learned from data. We propose TaskKernel-GNN, which represents known local mechanisms as parameterized candidate task kernels and adds neural kernels to compensate for dynamics outside the prior library. Independent mixture weights are learned for message generation and…

### 3. [Language as a First-Class Citizen in Multimodal Representation Learning](https://arxiv.org/abs/2612.02712)
**Yipeng Sun, Andreas Maier**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.02712) · [pdf](https://arxiv.org/pdf/2612.02712)  ·  relevance 34
<br>matched: `fmri`, `representation learning`, `transformer`, `large language model`, `llm`, `multimodal`

> Multimodal large language models (MLLMs) have become the default framework for connecting perception to language, yet perception remains tied to the language model it was trained with. Most systems, from adapter-based models to natively multimodal ones, still train their encoders jointly with one specific LLM, forcing retraining whenever a new language backbone arrives and breaking down for data-scarce modalities. Projecting frozen off-the-shelf encoders into unseen LLMs…

### 4. [Consensus-Based Distributed Learning of Graph Neural Networks](https://arxiv.org/abs/2612.03207)
**Jingyao Zhang, Hyo-Sung Ahn, Seung-Beom Won**  ·  `eess.SY`  ·  [abs](https://arxiv.org/abs/2612.03207) · [pdf](https://arxiv.org/pdf/2612.03207)  ·  relevance 31
<br>matched: `graph neural network`, `graph neural`, `gnn`

> It is generally challenging to learn graph neural networks (GNNs) in a distributed way, since the message passing makes the loss function not separable with respect to the nodes, so that each node cannot obtain the required gradient locally. This paper is thus motivated to address the distributed learning problem of GNNs. A distributed backpropagation method is first derived for the GNNs with a shared parameter matrix and the loss function on the outputs at every propagation…

### 5. [VoxLQ: Longitudinal Brain MRI Interpolation with Actual Follow-Up Intervals and Native 3D Quadratic Deformation](https://arxiv.org/abs/2612.02957)
**Xuyang Zheng, Yuchao Xia, Xiaoyong Zhang, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.02957) · [pdf](https://arxiv.org/pdf/2612.02957)  ·  relevance 30
<br>matched: `alzheimer`, `brain mri`, `longitudinal`

> Missing scans in longitudinal MRI follow-up studies of Alzheimer's disease disrupt the continuous observation of subject-specific brain structural evolution. Accurately reconstructing these scans poses two key mismatches. At the temporal level, conventional frame interpolation assumes uniformly spaced observations, whereas longitudinal MRI is acquired at irregular follow-up intervals, creating a mismatch between the assumed and actual temporal coordinates. At the spatial…

### 6. [DoG: Sniffing Out Overconfidence in LLM Agents via Post-hoc Trajectory Restructuring](https://arxiv.org/abs/2612.03206)
**Hyunjun Jeon, Dongha Lim, Kunwoong Kim, et al.**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.03206) · [pdf](https://arxiv.org/pdf/2612.03206)  ·  relevance 21
<br>matched: `large language model`, `llm`, `agent`, `interpretab`

> The overconfidence of Large Language Model (LLM) agents poses a critical challenge to their reliable deployment for complex, high-stakes tasks. Current confidence estimation methods predominantly treat agent execution as a flat, time-ordered sequence. This oversimplification fundamentally fails to capture the complex logical dependencies, branching paths, error propagation, and tool interactions inherent in agentic reasoning. To address this, we introduce DAG of Grounds…

### 7. [The Value of the CT in the Scores: A Text-Only Baseline and a Multimodal LLM CT Reader on CT-SpatialVQA](https://arxiv.org/abs/2612.03972)
**Burak Kilicarslan**  ·  `eess.IV`  ·  [abs](https://arxiv.org/abs/2612.03972) · [pdf](https://arxiv.org/pdf/2612.03972)  ·  relevance 21
<br>matched: `large language model`, `llm`, `multimodal`

> CT-SpatialVQA showed that eight 3D medical vision-language models (VLMs) answer at most 44% of 9,077 spatial questions about chest CT. We ask how much of such a score needs information from the CT itself, rather than general medical knowledge. We ran a general-purpose multimodal large language model (LLM), Claude Opus 5.5, in two ways: Opus blind, which sees only the question text, and the Opus reader, which opens each volume through a small viewer. On 2,270 questions from…

### 8. [SliceHeads: A Python Package for Benchmarking Classification Heads on Frozen 2D Vision Foundation Model Embeddings for Volumetric Medical Imaging](https://arxiv.org/abs/2612.03422)
**Moshe Amitay, Efrat Lifshitz, Talia Yeshua**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.03422) · [pdf](https://arxiv.org/pdf/2612.03422)  ·  relevance 21
<br>matched: `foundation model`, `medical imaging`

> Frozen two-dimensional (2D) vision foundation models such as DINO make it practical to represent a three-dimensional (3D) computed tomography (CT) or magnetic resonance imaging (MRI) scan as a variable-length sequence of slice embeddings rather than a voxel volume, avoiding end-to-end training of a fully 3D encoder. However, comparing diverse aggregation strategies under a unified, reproducible pipeline remains challenging. We present SliceHeads, an open-source Python…

### 9. [Cross-modal Image Recommendation for News Articles by Multimodal Foundation Models-based Retrieval-Reranking](https://arxiv.org/abs/2612.03476)
**Damianos Galanopoulos, Andreas Goulas, Vasileios Mezaris**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.03476) · [pdf](https://arxiv.org/pdf/2612.03476)  ·  relevance 21
<br>matched: `foundation model`, `llm`, `multimodal`

> Retrieving relevant images for a given news article is challenging and can be considered a special version of the cross-modal retrieval problem. This notebook paper presents our solution for the MediaEval NewsImages 2025 benchmarking task. We propose a retrieval-reranking solution based on multimodal foundation models such as VLMs and multimodal LLMs, and utilizing multiple levels of textual granularity. We report the official results of our submitted runs and additional…

### 10. [Words to Masks: Pixel Grounding by Reading Out Pretrained MLLM Representations](https://arxiv.org/abs/2612.02971)
**Yejie Guo, Haobo Yuan, Haotao Wang, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.02971) · [pdf](https://arxiv.org/pdf/2612.02971)  ·  relevance 19
<br>matched: `large language model`, `llm`, `agent`, `segmentation`, `multimodal`

> Pixel-level grounding enables multimodal large language models (MLLMs) to translate visual understanding into precise interactions for AI assistants and embodied agents. However, existing methods rely on costly specialist segmenters or segmentation-specific adaptations, increasing computation and risking degradation of general vision-language capabilities. Our key insight is that pretrained multimodal representations already contain substantial segmentation-relevant…

### 11. [WD-Mamba: A W-Mamba Diffusion Model for Enhancing Image Synthesis](https://arxiv.org/abs/2612.03254)
**Lakshmikar Reddy Polamreddy, Junhui Li, Jialu Li, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.03254) · [pdf](https://arxiv.org/pdf/2612.03254)  ·  relevance 19
<br>matched: `diffusion model`, `generative model`, `state space model`, `mamba`

> State Space Models (SSMs) have recently been integrated into diffusion models to enhance efficiency, yet challenges persist in balancing expressiveness with computational demands, particularly for high-resolution image synthesis. We introduce \textbf{WD-Mamba}, a novel W-shape Mamba diffusion model that incorporates three key innovations to advance the field. First, \textbf{WD-Mamba} leverages the structured efficiency of Mamba blocks within a W-shaped (W-Net) architecture,…

### 12. [CONMAN: Steering LLM Agent Actions via Contrastive World Model Manipulation](https://arxiv.org/abs/2612.03051)
**Haoyu He, Fengqing Jiang, Radha Poovendran, et al.**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.03051) · [pdf](https://arxiv.org/pdf/2612.03051)  ·  relevance 18
<br>matched: `large language model`, `llm`, `agent`

> Large language model (LLM) agents can enhance action planning by leveraging a world model (WM) to predict the resulting next state for each candidate action, which is then scored by an evaluator to guide action selection. However, this emerging paradigm introduces a new attack surface when WM training is outsourced to potentially adversarial third parties due to limited computational resources or domain expertise. In this paper, we investigate whether an attacker can poison…


<sub>Generated 2026-12-03 15:52 UTC via the arXiv API.</sub>

---

## Archive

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
- [2026-10-18](digests/2026-10-18.md) — 12 papers
- [2026-10-17](digests/2026-10-17.md) — 12 papers
- [2026-10-16](digests/2026-10-16.md) — 12 papers
- [2026-10-15](digests/2026-10-15.md) — 12 papers
- [2026-10-14](digests/2026-10-14.md) — 12 papers
- [2026-10-13](digests/2026-10-13.md) — 12 papers
- [2026-10-12](digests/2026-10-12.md) — 12 papers
- [2026-10-11](digests/2026-10-11.md) — 12 papers
- [2026-10-10](digests/2026-10-10.md) — 12 papers
- [2026-10-09](digests/2026-10-09.md) — 12 papers
- [2026-10-08](digests/2026-10-08.md) — 12 papers
- [2026-10-07](digests/2026-10-07.md) — 12 papers
- [2026-10-06](digests/2026-10-06.md) — 12 papers
- [2026-10-04](digests/2026-10-04.md) — 12 papers
- [2026-10-03](digests/2026-10-03.md) — 12 papers
- [2026-10-02](digests/2026-10-02.md) — 12 papers

_…and 94 earlier digests in [`digests/`](digests/)._

---

<sub>Built by [Tong Chen](https://tongchen2010.github.io). MIT licensed. Paper
metadata © their authors, via arXiv.</sub>
