# Daily AI/ML arXiv Digest

An automated pipeline that, **every day**, pulls the newest papers from
[arXiv](https://arxiv.org/) across machine learning, computer vision, NLP, and
medical/neuro imaging, ranks them against a research-interest profile, and
publishes a dated digest. It runs entirely on GitHub Actions — no server, no
manual step.

**Latest digest: 2026-12-04** · browse the full archive below.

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

# arXiv AI/ML digest — 2026-12-04

_The 12 most relevant new papers across `cs.LG`, `cs.AI`, `cs.CV`, `cs.CL`, `eess.IV`, `q-bio.NC`, ranked against a neuro-AI interest profile. Auto-generated._

### 1. [Can Graph Neural Networks Learn Colorful $k$-Path?](https://arxiv.org/abs/2612.05095)
**Xingzhi Dai, Yaqiao Li, Bingkai Lin, et al.**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.05095) · [pdf](https://arxiv.org/pdf/2612.05095)  ·  relevance 31
<br>matched: `graph neural network`, `graph neural`, `gnn`

> Many graph dynamic-programming algorithms update the state of each vertex from the states of its neighbors, in the same local form as message passing in graph neural networks. We ask whether this shared local update structure is sufficient for a GNN to learn a dynamic-programming task from final labels alone, without supervision of intermediate DP states. We study this question for the colorful k-path problem. Given a k-colored graph and a vertex v, the goal is to decide…

### 2. [HGAT: Addressing Node Integration Skewness in Graph Neural Networks Using Hop-Wise Attention](https://arxiv.org/abs/2612.05389)
**Abdullah Al Thaki, Syed Mumtahin Mahmud, Md Mahmudur Rahman, et al.**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.05389) · [pdf](https://arxiv.org/pdf/2612.05389)  ·  relevance 31
<br>matched: `graph neural network`, `graph neural`, `gnn`

> Graph neural networks (GNNs) often suffer performance degradation as their layer count grows, typically due to the well-known problems of over-smoothing and over-squashing. In this work, we identify an additional factor contributing to this degradation, termed the K-skewed-traversal problem: certain hop distances are disproportionately emphasized during aggregation, with this emphasis intensifying as the number of layers grows. To address this, we introduce an algorithm…

### 3. [ContrAst: Factorized Representation Learning for Multimodal Astronomical Data](https://arxiv.org/abs/2612.04532)
**Radha Mastandrea, Tom Hehir, Carolina Cuesta-Lazaro, et al.**  ·  `astro-ph.IM`  ·  [abs](https://arxiv.org/abs/2612.04532) · [pdf](https://arxiv.org/pdf/2612.04532)  ·  relevance 28
<br>matched: `representation learning`, `self-supervised`, `foundation model`, `multimodal`

> ContrAst is a self-supervised framework for multimodal astronomical survey data that uses information-theoretic principles and astronomy-aware augmentations to factorize the latent space into shared and non-shared components with respect to the input modalities. We demonstrate the potential advantages of the factorized ContrAst embeddings compared to those from the multimodal astrophysics foundation model AION-1 on several downstream tasks using galaxy images & spectra. For…

### 4. [PharmkGPT A KG Enhanced RAG Framework for Reliable Biomedical Question Answering in Alzheimer's and Delirium](https://arxiv.org/abs/2612.05509)
**Zhangming Niu, Li Fu, Xianglu Xiao, et al.**  ·  `cs.CL`  ·  [abs](https://arxiv.org/abs/2612.05509) · [pdf](https://arxiv.org/pdf/2612.05509)  ·  relevance 27
<br>matched: `alzheimer`, `large language model`, `llm`, `retrieval-augmented`

> Large language models (LLMs) show promise for biomedical discovery but can generate plausible yet factually incorrect outputs, limiting their use in evidence-intensive biomedical research. Here, we develop PharmkGPT, a knowledge graph (KG)-enhanced retrieval-augmented generation (RAG) framework for complex disease research. We validate PharmkGPT using Alzheimer's disease and delirium, conditions with overlapping clinical presentations but distinct pathological mechanisms…

### 5. [Weights2Fix: Training-free maintenance of infrastructure segmentation networks by an LLM agent that edits their weights](https://arxiv.org/abs/2612.05434)
**Aisha Ajmal, Elyas Asadi Shamsabadi, Luming Shen, et al.**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.05434) · [pdf](https://arxiv.org/pdf/2612.05434)  ·  relevance 24
<br>matched: `large language model`, `llm`, `agent`, `segmentation`

> Segmentation networks deployed to inspect civil infrastructure lose accuracy when their weights are corrupted, compressed for edge devices or exposed to new imaging conditions, and retraining is often impractical on site. This paper proposes Weights2Fix, a unified and auditable framework for maintaining such networks, in which a large language model (LLM) agent edits their weights without gradients, in a sandbox that logs and replays every edit. Weights2Fix was assessed on…

### 6. [When Text Lies, Patches Don't: Jacobian Lenses for Object Hallucination Detection in Multimodal LLMs](https://arxiv.org/abs/2612.04517)
**Davide Bucciarelli, Chongzhe Zhang, Driton Salihu, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.04517) · [pdf](https://arxiv.org/pdf/2612.04517)  ·  relevance 23
<br>matched: `large language model`, `llm`, `segmentation`, `multimodal`

> While Multimodal Large Language Models (MLLMs) exhibit remarkable capabilities, they remain prone to hallucinating nonexistent objects when describing visual scenes. A natural approach to detect such hallucinations is to inspect intermediate hidden states via representation lenses to verify whether a generated object is genuinely supported by visual evidence. However, existing approaches fail when applied to visual tokens, which are typically masked from the…

### 7. [MARPA: A Multi-Agent Large Language Model Framework Grounding Personalised Physical Activity Recommendations in Temporal Wearable Data](https://arxiv.org/abs/2612.04820)
**Xiaotong Yu, Joshua Y. Kim, HaeJin Lee, et al.**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.04820) · [pdf](https://arxiv.org/pdf/2612.04820)  ·  relevance 21
<br>matched: `large language model`, `llm`, `agent`, `explainab`

> Wearable devices provide rich temporal data on Physical Activity (PA), yet translating this into actionable recommendations of healthier behaviours remains a challenging problem. Most existing approaches rely on aggregated metrics (e.g. daily step counts) that fail to identify opportunity windows within a user's daily routine. Furthermore, current approaches rarely integrate dietary intake, user context and practical constraints into the analysis. We present MARPA, a…

### 8. [GameStation: Benchmarking Multimodal Agents on Long-Horizon Modern Games](https://arxiv.org/abs/2612.05164)
**Xiaoran Shang, Zhenyu Wu, Zonglin Li, et al.**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.05164) · [pdf](https://arxiv.org/pdf/2612.05164)  ·  relevance 21
<br>matched: `large language model`, `llm`, `agent`, `multimodal`

> Advancements in multimodal large language models (MLLMs) have sparked growing interest in their ability to perform long-horizon agentic tasks, with an increasing demand for rigorous evaluation of frontier agents over extended interactions. In this context, video games continue to serve as evaluation platforms due to their inherently diverse challenges, dynamic environments, and measurable outcomes. However, existing game benchmarks often rely on symbolic observations,…

### 9. [Act like Humans: Building Proactive Response Ability of Video Multimodal Large Language Models via Training-free Information Estimation](https://arxiv.org/abs/2612.05289)
**Bokai Lai, Yuqi Liu, Jiahao Zeng, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.05289) · [pdf](https://arxiv.org/pdf/2612.05289)  ·  relevance 21
<br>matched: `large language model`, `llm`, `multimodal`

> How to make multimodal large language models (MLLMs) act like humans in online video interaction remains a daunting challenge, primarily due to their lack of proactive response capability. In this paper, we propose a novel and plug-and-play approach for MLLMs, termed Cumulative Information based Active response (CIAct). Motivated by human behaviors, CIAct formulates it as a problem of cumulative information estimation, i.e., allowing the MLLM to respond to questions when it…

### 10. [StreamViT-Prune: Causal Token Reduction Inside Vision Transformers for Efficient Streaming Video-LLMs](https://arxiv.org/abs/2612.05508)
**Jialong Xue, Junhao Du, Xuan Huang, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.05508) · [pdf](https://arxiv.org/pdf/2612.05508)  ·  relevance 21
<br>matched: `transformer`, `large language model`, `llm`, `multimodal`

> Streaming video large language models (Video-LLMs) encode every arriving frame through all ViT layers, making visual encoding a bottleneck in online inference. Recent methods reduce this cost inside the ViT by reusing features from earlier frames, but a reused feature may no longer match the current frame. We introduce StreamViT-Prune (SVP), a training-free framework that performs causal token pruning inside the ViT. Since visual information from previous frames is already…

### 11. [RADIANT: Unpaired 3D MRI Supervision for X-Ray Representation Learning](https://arxiv.org/abs/2612.05990)
**Anna Curto-Vilalta, Amna Gillani, R\"udiger von Eisenhart-Rothe, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.05990) · [pdf](https://arxiv.org/pdf/2612.05990)  ·  relevance 21
<br>matched: `representation learning`, `self-supervised`, `foundation model`, `segmentation`

> X-rays compress three-dimensional anatomy into two-dimensional projections, limiting available structural information. We investigate whether unpaired 3D MRI can supervise a 2D X-ray encoder despite appearance and dimensionality differences. We introduce RADIANT, a cross-modal pretraining framework with a projection bridge that learns multiple depth-attended 2D feature projections from MRI volumes and aligns them with X-rays using anatomy-conditioned prototype banks,…

### 12. [Multilingual classification across the Alzheimer's disease continuum comparing linguistic features with fine-tuned language models](https://arxiv.org/abs/2612.06063)
**Yonghua Huang, Ercong Nie, Hong Jiang, et al.**  ·  `cs.CL`  ·  [abs](https://arxiv.org/abs/2612.06063) · [pdf](https://arxiv.org/pdf/2612.06063)  ·  relevance 21
<br>matched: `alzheimer`, `llm`

> Speech and language provide scalable, non-invasive signals of cognitive change across the Alzheimer's disease (AD) continuum, but how such information is best represented computationally in multilingual settings remains unclear. We pooled 1,019 picture-description transcripts in English, Chinese, and Greek and compared three approaches for three-group classification of healthy controls (HC), mild cognitive impairment (MCI), and probable AD (pAD): a feature-based…


<sub>Generated 2026-12-04 21:28 UTC via the arXiv API.</sub>

---

## Archive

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

_…and 95 earlier digests in [`digests/`](digests/)._

---

<sub>Built by [Tong Chen](https://tongchen2010.github.io). MIT licensed. Paper
metadata © their authors, via arXiv.</sub>
