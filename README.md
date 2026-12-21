# Daily AI/ML arXiv Digest

An automated pipeline that, **every day**, pulls the newest papers from
[arXiv](https://arxiv.org/) across machine learning, computer vision, NLP, and
medical/neuro imaging, ranks them against a research-interest profile, and
publishes a dated digest. It runs entirely on GitHub Actions — no server, no
manual step.

**Latest digest: 2026-12-21** · browse the full archive below.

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

# arXiv AI/ML digest — 2026-12-21

_The 12 most relevant new papers across `cs.LG`, `cs.AI`, `cs.CV`, `cs.CL`, `eess.IV`, `q-bio.NC`, ranked against a neuro-AI interest profile. Auto-generated._

### 1. [pvDiT: A Plasma-Guided Vertex-Level Diffusion Transformer for Longitudinal Tau PET Synthesis](https://arxiv.org/abs/2612.30026)
**Teng Zhang, Boxiao Yu, Wei Shao, et al.**  ·  `eess.IV`  ·  [abs](https://arxiv.org/abs/2612.30026) · [pdf](https://arxiv.org/pdf/2612.30026)  ·  relevance 30
<br>matched: `alzheimer`, `neuroimaging`, `cortical`, `longitudinal`, `transformer`

> Longitudinal tau positron emission tomography (PET) enables the assessment of regional changes in tau burden in Alzheimer's disease. However, repeated PET scans are costly and expose participants to additional ionizing radiation. In this work, we investigated whether baseline tau PET images and longitudinal measures of plasma phosphorylated tau at threonine 217 (p-tau217) could be used to synthesize follow-up cortical tau PET maps. We developed a plasma-guided vertex-level…

### 2. [Solving 3D Brain MRI Tasks Out of the Box with a Frozen Multimodal Language Model](https://arxiv.org/abs/2612.30321)
**Shuting Xu, Weidong Guo, Yangyang Li, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.30321) · [pdf](https://arxiv.org/pdf/2612.30321)  ·  relevance 29
<br>matched: `brain mri`, `foundation model`, `segmentation`, `multimodal`

> We show that a frozen generalist multimodal language model (e.g., GPT) can solve 3D brain MRI segmentation and classification out of the box, without task-specific training, labeled examples, or external medical predictors. Rather than predicting voxel maps or diagnoses directly from raw images, we give the model a 3D volume and a Python interpreter inside a simple offline sandbox, where it inspects 2D slices, writes and executes classical 3D image-processing code, and…

### 3. [From Passive Observation to Natural Conversation with a Multimodal fMRI Foundation Model](https://arxiv.org/abs/2612.29697)
**Ricardo Santana, Ekaterina Torubarova, Julia Udden, et al.**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.29697) · [pdf](https://arxiv.org/pdf/2612.29697)  ·  relevance 27
<br>matched: `fmri`, `foundation model`, `multimodal`

> In live conversation, people alternate between listening and speaking, and what they say influences what they hear next. Whole-brain fMRI foundation models, however, are pretrained and evaluated almost exclusively on passive perception. We test whether such a model transfers to live dialogue by adapting TRIBE v2 to a dataset of unscripted participant-confederate conversations, with separate audio streams for the two speakers. Given the same text, audio, and video features,…

### 4. [Self-supervised Diffractive Representation Learning for Universal Pre-sensor Computing](https://arxiv.org/abs/2612.29804)
**Jikai Gao, Nanxing Chen, Yuxiang Sun, et al.**  ·  `physics.optics`  ·  [abs](https://arxiv.org/abs/2612.29804) · [pdf](https://arxiv.org/pdf/2612.29804)  ·  relevance 26
<br>matched: `representation learning`, `self-supervised`, `segmentation`

> Diffractive networks offered a promising route towards edge intelligence by enabling fast pre-sensor optical information processing. However, these free-space optics are typically designed for a specific functionality and fixed upon fabrication while completely failing on other tasks. This paper reports a masked-autoencoder-based representation learning framework that allows diffractive networks to obtain versatile visual representations that broadly apply to general vision…

### 5. [SOLO: Self-Supervised On-Policy RL from Offline Agent Interactions](https://arxiv.org/abs/2612.31328)
**Ethan Mendes, Syrine Belakaria, Alan Ritter, et al.**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.31328) · [pdf](https://arxiv.org/pdf/2612.31328)  ·  relevance 24
<br>matched: `self-supervised`, `large language model`, `llm`, `agent`

> Online reinforcement learning (RL) has driven progress in large language model (LLM) agents, but building and running RL environments that faithfully simulate real-world workflows has become a bottleneck. We propose SOLO, a framework for on-policy RL from recorded interactions (i.e., offline trajectories) without building or simulating such environments. Our key idea is to turn offline trajectories into self-supervised tasks that train agents to reason about how actions play…

### 6. [AffectLedger: Preserving Affective Evidence and Reconstructing Longitudinal Context for LLM Agents](https://arxiv.org/abs/2612.30089)
**Rui Zhang**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.30089) · [pdf](https://arxiv.org/pdf/2612.30089)  ·  relevance 24
<br>matched: `longitudinal`, `llm`, `agent`

> For memory-augmented LLM agents, retaining a longitudinal history does not guarantee that downstream reasoning receives the relevant evidence or its cross-time relationships. This gap is especially salient in affective histories, where interpreting local expressions often requires relating observations across interactions. We investigate longitudinal context construction through two complementary dimensions: historical evidence availability and cross-time representation. We…

### 7. [PathDense: Dense Morphological Representation Learning for Histopathology Foundation Models](https://arxiv.org/abs/2612.30310)
**Yiyan Luo, Minxi Ouyang, Taojie Zhu, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.30310) · [pdf](https://arxiv.org/pdf/2612.30310)  ·  relevance 23
<br>matched: `representation learning`, `foundation model`, `segmentation`

> Pathology foundation models have achieved strong trans ferability in computational pathology, especially for ROI and WSI-level semantic tasks. However, dense histopathol ogy tasks require more than global semantic abstraction: they depend on fine-grained morphological features that pre serve local structures, tissue boundaries, and spatial orga nization. We identify this mismatch as the dense morphol ogy gap, where strong global representations do not neces sarily lead to…

### 8. [SPA: A Structured Preference Attribution Framework for LLM-Based Explainable Recommendation](https://arxiv.org/abs/2612.30909)
**Yuxiang Li, Yixin Song, Dazhong Shen, et al.**  ·  `cs.IR`  ·  [abs](https://arxiv.org/abs/2612.30909) · [pdf](https://arxiv.org/pdf/2612.30909)  ·  relevance 21
<br>matched: `large language model`, `llm`, `explainab`

> Large language models (LLMs) provide a promising foundation for jointly performing recommendation and generating personalized explanations. However, fluent explanations do not necessarily reflect the preference evidence most relevant to a specific user--item interaction. Existing methods often aggregate multiple preference cues or select them based primarily on semantic relevance, without explicitly assessing how individual cues support the corresponding recommendation. To…

### 9. [Syxplain: A language-model agent system for interpretable equation discovery with symbolic regression](https://arxiv.org/abs/2612.31030)
**Patrik P. S\"uli, Gerg\H{o} Szab\'o, Gy\"orgy Eigner, et al.**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.31030) · [pdf](https://arxiv.org/pdf/2612.31030)  ·  relevance 21
<br>matched: `large language model`, `llm`, `agent`, `interpretab`

> Usually, finding a numerical relationship in tabular data means discovering the structure and the parameters of an equation at the same time, while minimising the misfit between the model and the data. Symbolic regression performs this search, but it needs expert configuration, a low error alone can favour an equation that fits for the wrong reason, and a formula is not interpretable on its own. Syxplain is an open-source web application that finds candidate equations and…

### 10. [Linear Token Unlearning: A Zero-Dependency Framework for Multimodal LLM Unlearning](https://arxiv.org/abs/2612.30720)
**Hong kyu Lee, Ruixuan Liu, Li Xiong**  ·  `cs.CL`  ·  [abs](https://arxiv.org/abs/2612.30720) · [pdf](https://arxiv.org/pdf/2612.30720)  ·  relevance 21
<br>matched: `large language model`, `llm`, `multimodal`

> Machine unlearning aims to eliminate the influence of designated training data from a model to preserve user privacy or remove unsafe content. For multi-modal large language models (MLLMs), this requires removing cross-modal and uni-modal knowledge; however, most existing MLLM unlearning frameworks only address the cross-modal case. Furthermore, these methods rely on external resources such as retain sets, auxiliary models, or human annotations to guide the unlearning…

### 11. [VQ-LLMTS: Vector Quantization-based Large Language Models for Time Series Forecasting and Understanding](https://arxiv.org/abs/2612.30433)
**Zha Zhongyi, Jiawen Wei, Guangrui Ma, et al.**  ·  `cs.CL`  ·  [abs](https://arxiv.org/abs/2612.30433) · [pdf](https://arxiv.org/pdf/2612.30433)  ·  relevance 20
<br>matched: `generative model`, `large language model`, `llm`

> Integrating continuous time series with a discrete language-model vocabulary requires a representation that supports both numerical patterns and textual context. We propose VQ-LLMTS, which learns hierarchical temporal codes through residual vector quantization and adds them to an LLM's input and output vocabulary. A hybrid synthetic generator trains the temporal codebooks, followed by joint next-token alignment on synthetic tasks and real-world univariate series. The…

### 12. [DuetHarness: Bidirectional Policy-Harness Co-Optimization for LLM Agents](https://arxiv.org/abs/2612.30014)
**Wenxin Xu, Chen Jason Zhang, Xiao-Yong Wei, et al.**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.30014) · [pdf](https://arxiv.org/pdf/2612.30014)  ·  relevance 18
<br>matched: `large language model`, `llm`, `agent`

> The capability of a large language model (LLM) agent depends jointly on its policy and its harness, the executable runtime that mediates interaction with the environment. Existing work either optimizes one side or updates both, but learning still remains essentially one-sided. Co-optimization is difficult because the policy and harness control separate strategies, yet each update changes the problem faced by the other. In this paper, we cast their interaction as a…


<sub>Generated 2026-12-21 21:40 UTC via the arXiv API.</sub>

---

## Archive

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

_…and 111 earlier digests in [`digests/`](digests/)._

---

<sub>Built by [Tong Chen](https://tongchen2010.github.io). MIT licensed. Paper
metadata © their authors, via arXiv.</sub>
