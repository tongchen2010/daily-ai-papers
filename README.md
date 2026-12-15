# Daily AI/ML arXiv Digest

An automated pipeline that, **every day**, pulls the newest papers from
[arXiv](https://arxiv.org/) across machine learning, computer vision, NLP, and
medical/neuro imaging, ranks them against a research-interest profile, and
publishes a dated digest. It runs entirely on GitHub Actions — no server, no
manual step.

**Latest digest: 2026-12-15** · browse the full archive below.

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

# arXiv AI/ML digest — 2026-12-15

_The 12 most relevant new papers across `cs.LG`, `cs.AI`, `cs.CV`, `cs.CL`, `eess.IV`, `q-bio.NC`, ranked against a neuro-AI interest profile. Auto-generated._

### 1. [dMRI-Agent: An LLM-Driven Intelligent Agent for Automating Computational Diffusion MRI Workflows](https://arxiv.org/abs/2612.22002)
**Wei Zhang, Chengjin Li, Guanlin Huang, et al.**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.22002) · [pdf](https://arxiv.org/pdf/2612.22002)  ·  relevance 32
<br>matched: `neuroimaging`, `diffusion mri`, `large language model`, `llm`, `agent`

> Diffusion MRI (dMRI) is essential for characterizing white-matter connectivity and brain tissue microstructure, supporting a wide range of neuroscientific and clinical investigations. However, dMRI analysis involves complex computational workflows spanning data preprocessing, tissue modeling, connectivity analysis, and result interpretation, whose execution requires substantial domain expertise and coordination across heterogeneous software tools. Here, we introduce…

### 2. [Higher-order Graph Neural Networks for Maximum Constraint Satisfaction](https://arxiv.org/abs/2612.20570)
**Yingzhi Tao**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.20570) · [pdf](https://arxiv.org/pdf/2612.20570)  ·  relevance 31
<br>matched: `graph neural network`, `graph neural`, `gnn`

> Constraint satisfaction problems (CSPs) provide a general framework for problems in which assignments must satisfy a set of constraints, while MAX-CSP seeks to satisfy as many constraints as possible. Graph neural networks such as RUN-CSP offer a learning-based approach to these problems, but standard message-passing GNNs have expressive limitations associated with the one-dimensional Weisfeiler-Leman test and store information mainly at individual variables. Inspired by…

### 3. [Kirchhoff-inspired Graph Neural Network for Building Energy Modeling](https://arxiv.org/abs/2612.22185)
**Leandro Von Krannichfeldt, Vinay Sharma, J\'an Drgo\v{n}a, et al.**  ·  `eess.SY`  ·  [abs](https://arxiv.org/abs/2612.22185) · [pdf](https://arxiv.org/pdf/2612.22185)  ·  relevance 31
<br>matched: `graph neural network`, `graph neural`, `gnn`

> Accurate multi-zone indoor temperature prediction supports energy-efficient building operation, but requires capturing thermal interactions whose effective behavior is difficult to specify in real buildings. Building topology identifies which zones exchange heat, while outdoor conditions, solar radiation, HVAC systems, and occupancy contribute through distinct physical mechanisms. Representing a building as a graph captures its connectivity, but does not by itself describe…

### 4. [Self-Supervised Hierarchical Representation Learning for Neurological Outcome Prediction from Single-Timepoint EEG After Cardiac Arrest](https://arxiv.org/abs/2612.22095)
**Nabil Hezil, Ahmed Bouridane, Ahcene Bounceur, et al.**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.22095) · [pdf](https://arxiv.org/pdf/2612.22095)  ·  relevance 29
<br>matched: `representation learning`, `self-supervised`, `transformer`, `multimodal`

> Electroencephalography (EEG) is central to multimodal neuroprognostication after cardiac arrest, yet clinical deep learning deployment is constrained by heterogeneous montages, variable recording durations, missing clinical metadata, and the absence of continuous multi-day recordings. We present a three-level hierarchical self-supervised framework to predict poor neurological outcome from single-timepoint post-ROSC EEG recordings combined with routine clinical variables. At…

### 5. [Graph Neural Network-based Quantification of the Reserve Capacity of Steel Beams](https://arxiv.org/abs/2612.22307)
**Sergei Garmaev, Yasser El Kouhen, Tianyu Gu, et al.**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.22307) · [pdf](https://arxiv.org/pdf/2612.22307)  ·  relevance 27
<br>matched: `graph neural network`, `graph neural`

> Steel structures are prone to inelastic local instabilities that cause deterioration in their strength and stiffness. To inform decisions on whether deformed steel members can remain in service in the aftermath of extreme events, this work develops a deep learning-based framework that quantifies the reserve capacity of hot-rolled wide-flange steel beams directly from point cloud data capturing their deformed shapes due to local buckling. A dataset of wide-flange steel beams…

### 6. [Self-supervised deep learning methods for medical image analysis](https://arxiv.org/abs/2612.20710)
**Aiham Taleb**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.20710) · [pdf](https://arxiv.org/pdf/2612.20710)  ·  relevance 26
<br>matched: `representation learning`, `self-supervised`, `medical imaging`, `interpretab`, `multimodal`

> Deep learning has been widely applied across many domains, mainly for its ability to learn representations from raw data. However, its success has largely depended on the availability of large annotated datasets, a requirement that is difficult to fulfil in domains such as medical imaging. Expert annotation of multimodal patient data at scale is expensive, time-consuming, and non-trivial, which limits the extension of deep learning to clinically relevant use cases.…

### 7. [Contrastive Representation Learning and Semantic State Substitution for Improved Out-of-Sample Performance and Explainability in Portfolio Reinforcement Learning](https://arxiv.org/abs/2612.21306)
**Jun-Hyeok Ha, Dongil Kim, Bogeon Kim, et al.**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.21306) · [pdf](https://arxiv.org/pdf/2612.21306)  ·  relevance 24
<br>matched: `representation learning`, `interpretab`, `explainab`

> Reinforcement learning policies are optimized from finite experience, making reliable and consistent inference difficult in poorly covered states. We propose a novel inference framework combining contrastive representation learning with semantic state substitution and evaluate it on portfolio allocation. We introduce an inference-oriented representation learning framework that jointly aligns semantic similarity, latent-space geometry, and the reuse of training experience. We…

### 8. [Can Multimodal Large Language Models Empathize with You? A Physiology-Oriented, Privacy-Preserving Benchmark for Empathy Accuracy](https://arxiv.org/abs/2612.19234)
**Jinhao Song, Shan Liang, Yiqun Yue, et al.**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.19234) · [pdf](https://arxiv.org/pdf/2612.19234)  ·  relevance 23
<br>matched: `large language model`, `llm`, `agent`, `multimodal`

> Multimodal large language models (MLLMs) are increasingly deployed as empathetic agents in companionship and psychological support. However, generating warm and supportive responses does not necessarily imply an accurate understanding of how a person actually feels. Existing empathy evaluations largely rely on explicit facial expressions and behavioral cues, while treating predefined answers as ground truth. This raises a fundamental yet underexplored question: when a…

### 9. [SIGMA: Self-supervised Isotropic-Gaussian-regularized Mamba Architecture for Spectral-Spatial Hyperspectral Image Classification with Adaptive Gated Fusion](https://arxiv.org/abs/2612.19797)
**Parthiv Sen, Sadia Hussain, Biplab Banerjee**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.19797) · [pdf](https://arxiv.org/pdf/2612.19797)  ·  relevance 23
<br>matched: `self-supervised`, `transformer`, `interpretab`, `mamba`

> Hyperspectral image classification (HSIC) is limited by the scarcity and cost of pixel-level labels, despite the high dimensionality and spectral redundancy of the data. Yet recent CNN-based, transformer-based, and Mamba-based advances remain predominantly supervised. We introduce SIGMA, a self-supervised dual-branch spectral-spatial Mamba encoder that decouples spatial and spectral tokenization and hierarchically fuses both streams using learnable gates within each encoder…

### 10. [Lifted Geometry-Aligned GNNs for Max-k-Cut](https://arxiv.org/abs/2612.22340)
**Yeqing Qiu, Ye Xue, Akang Wang, et al.**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.22340) · [pdf](https://arxiv.org/pdf/2612.22340)  ·  relevance 21
<br>matched: `graph neural network`, `graph neural`, `gnn`

> Max-$k$-Cut is a fundamental NP-hard combinatorial optimization problem. Although learning methods have shown promise, generic architectures often overlook the underlying problem geometry, potentially limiting generalization, while some approaches require costly instance-specific adaptation at inference. In this paper, we introduce a family of KL divergences with node-specific weights for probability simplex relaxation, capturing node heterogeneity in the objective while…

### 11. [Neural Parametric Connectome: An Anatomically Grounded Auto-Decoder for Diffusion MRI Signal](https://arxiv.org/abs/2612.06669)
**James Yu, Alexander Asturias, Bhavya R. Shah**  ·  `eess.IV`  ·  [abs](https://arxiv.org/abs/2612.06669) · [pdf](https://arxiv.org/pdf/2612.06669)  ·  relevance 21
<br>matched: `connectome`, `diffusion mri`

> Multi-shell diffusion magnetic resonance imaging (MRI) provides information about tissue microstructure and white-matter connections, however, dense angular sampling requires multiple acquisitions and sampling methods and parameters may differ between institutions. Conventional spherical harmonic interpolation estimates the signal between measured gradient directions with fixed, predefined basis functions: it constrains what can be represented, degrades when sampling is…

### 12. [When Do Tools Help? Post-Training a 4B Vision-Language Agent for Brain MRI Lesion Localisation](https://arxiv.org/abs/2612.19153)
**Liam Chalcroft**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.19153) · [pdf](https://arxiv.org/pdf/2612.19153)  ·  relevance 21
<br>matched: `brain mri`, `agent`

> Reinforcement learning (RL) can improve vision-language models (VLMs) that use visual tools, but a gain measured with tools available need not come from the tools. We study brain MRI lesion localisation: a 4B VLM reads one 2D slice, may run Python on its pixels for up to seven turns, and then answers with boxes and confidences. On the external NOVA benchmark, the tool benefit (AP@0.3 with minus without tools) rises from 2.5 points after supervised fine-tuning to 11.0 after…


<sub>Generated 2026-12-15 10:48 UTC via the arXiv API.</sub>

---

## Archive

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
- [2026-10-18](digests/2026-10-18.md) — 12 papers
- [2026-10-17](digests/2026-10-17.md) — 12 papers
- [2026-10-16](digests/2026-10-16.md) — 12 papers
- [2026-10-15](digests/2026-10-15.md) — 12 papers
- [2026-10-14](digests/2026-10-14.md) — 12 papers

_…and 105 earlier digests in [`digests/`](digests/)._

---

<sub>Built by [Tong Chen](https://tongchen2010.github.io). MIT licensed. Paper
metadata © their authors, via arXiv.</sub>
