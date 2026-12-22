# Daily AI/ML arXiv Digest

An automated pipeline that, **every day**, pulls the newest papers from
[arXiv](https://arxiv.org/) across machine learning, computer vision, NLP, and
medical/neuro imaging, ranks them against a research-interest profile, and
publishes a dated digest. It runs entirely on GitHub Actions — no server, no
manual step.

**Latest digest: 2026-12-22** · browse the full archive below.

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

# arXiv AI/ML digest — 2026-12-22

_The 12 most relevant new papers across `cs.LG`, `cs.AI`, `cs.CV`, `cs.CL`, `eess.IV`, `q-bio.NC`, ranked against a neuro-AI interest profile. Auto-generated._

### 1. [Interpretable Multimodal Depression Screening on Cam-CAN via fMRI Connectivity Graph Neural Networks and Clinical Measures](https://arxiv.org/abs/2612.31555)
**Ruiheng Yu, Martin Katzman, Alexandria Greifenberger, et al.**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.31555) · [pdf](https://arxiv.org/pdf/2612.31555)  ·  relevance 63
<br>matched: `neuroimaging`, `fmri`, `graph neural network`, `graph neural`, `gnn`, `interpretab`

> Population-based screening for Major Depressive Disorder requires balancing sensitivity against specificity to avoid overwhelming clinical resources. Existing screening pipelines often rely on self-report questionnaires and do not integrate neuroimaging with clinical phenotypes. We evaluate multimodal decision-level fusion that combines resting-state fMRI connectivity graphs with clinical measures (sleep quality, anxiety, age) for depression screening. Using the Cam-CAN…

### 2. [Alzheimer's Disease Detection from Resting-State fMRI via Individualized Geometric Source Separation and Quantum Spatiotemporal Learning](https://arxiv.org/abs/2612.33872)
**Chia-Hsiang Lin, Shih-Min Hsu, Ya-Ning Chang, et al.**  ·  `eess.IV`  ·  [abs](https://arxiv.org/abs/2612.33872) · [pdf](https://arxiv.org/pdf/2612.33872)  ·  relevance 36
<br>matched: `alzheimer`, `neuroimaging`, `fmri`, `medical imaging`

> Timely detection of Alzheimer's disease (AD) can support earlier treatment evaluation. Resting-state functional magnetic resonance imaging (rs-fMRI) reveals how activity in distant brain regions fluctuates together, a pattern that can change in AD. To model these interactions for AD detection, we propose GeoQuanAD, which complements local convolutional feature extraction by coupling encoded spatiotemporal features through quantum entanglement. We term this approach…

### 3. [RADEO: A Unified Self-supervised Foundation Model Across Diverse Medical Imaging Modalities](https://arxiv.org/abs/2612.32389)
**Anant Mehta, Vicente Balmaseda, Xiyuan Wei, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.32389) · [pdf](https://arxiv.org/pdf/2612.32389)  ·  relevance 33
<br>matched: `self-supervised`, `foundation model`, `medical imaging`

> We introduce RADEO, a unified self-supervised foundation model designed to learn generalizable representations across diverse medical imaging modalities. RADEO is pretrained on a curated dataset of about 60 million 2D medical images spanning 14 imaging categories organized into 10 broad imaging families, without using any form of external supervision. To advance toward general-purpose medical imaging intelligence, we develop a unified architecture with two key components:…

### 4. [A generalisable foundation model of human electrophysiology with a shared cortical representation](https://arxiv.org/abs/2612.34320)
**Qinfan Xiao, Zheqi Yuan, Jimin Zhuang, et al.**  ·  `q-bio.NC`  ·  [abs](https://arxiv.org/abs/2612.34320) · [pdf](https://arxiv.org/pdf/2612.34320)  ·  relevance 29
<br>matched: `cortical`, `representation learning`, `self-supervised`, `foundation model`

> Electroencephalography (EEG), magnetoencephalography (MEG) and intracranial electroencephalography (iEEG) provide different projections of the same underlying cortical activity. Limited data and scarce annotations constrain modelling within any single recording system, while aligning recordings across systems traditionally requires biophysical source models built from costly individual anatomy. These obstacles hinder generalisable representation learning across diverse…

### 5. [MUUNE: Towards Fine-Grained Full-Song Music Retrieval with Multimodal Large Language Models](https://arxiv.org/abs/2612.33049)
**Zhancheng Guo (Central Conservatory of Music, Tsinghua University), Congren Dai (Central Conservatory of Music, et al.**  ·  `cs.SD`  ·  [abs](https://arxiv.org/abs/2612.33049) · [pdf](https://arxiv.org/pdf/2612.33049)  ·  relevance 25
<br>matched: `representation learning`, `large language model`, `llm`, `multimodal`

> Music retrieval requires correspondence between complete songs and diverse linguistic expressions, together with recognition of multiple levels of musical attributes, including style, instrumentation, vocals and music theory. Existing methods make substantial progress in short-clip alignment, but preserving full-song detail, understanding complex queries and constructing high-quality supervision remain key challenges. We present MUUNE (MUsic UNderstanding Embedding), which…

### 6. [Automating a Systematic Review of Large Language Models in Ophthalmology Using LLM Agents](https://arxiv.org/abs/2612.31549)
**Ethan F. Wei, Hyunjae Kim, Qingyu Chen**  ·  `cs.CL`  ·  [abs](https://arxiv.org/abs/2612.31549) · [pdf](https://arxiv.org/pdf/2612.31549)  ·  relevance 24
<br>matched: `large language model`, `llm`, `agent`

> Large language models (LLMs) present an approach to automate systematic reviews of literature by taking away the burden of manually screening papers and extracting data. Despite their potential, there are several key limitations regarding their accuracy in screening papers and extracting key pieces of data from the full texts of papers. We use two base models (Qwen3-8B and GPT-5) and two agentic systems (one utilizing multi-agent debate to screen papers for relevance, and…

### 7. [Interpretable Phenotype Discovery Using Temporal Risk-Aware Clustering](https://arxiv.org/abs/2612.31875)
**Asal Roudbari, Pascal Van Hentenryck, Reza Zandehshahvar**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.31875) · [pdf](https://arxiv.org/pdf/2612.31875)  ·  relevance 23
<br>matched: `alzheimer`, `neuroimaging`, `longitudinal`, `interpretab`

> Longitudinal clinical cohorts contain heterogeneous progression patterns that are obscured by coarse diagnostic labels. Discovering these latent progression phenotypes requires models that distinguish patients not only by their outcomes, but also by how their clinical trajectories evolve. This paper proposes TRACE, an interpretable temporal phenotyping method that enables the learning of outcome-informed progression phenotypes from longitudinal trajectories. TRACE combines a…

### 8. [MeasureTwin: Diagnosing the Knowing-Doing Gap of Multimodal LLMs in Scientific Figure Measurement](https://arxiv.org/abs/2612.32751)
**Wanhao Liu, Jue Wang, Weida Wang, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.32751) · [pdf](https://arxiv.org/pdf/2612.32751)  ·  relevance 23
<br>matched: `large language model`, `llm`, `agent`, `multimodal`

> Reading quantitative values from scientific figures is fundamental to experimental analysis in the natural sciences and a key capability when applying multimodal large language models (MLLMs) to research. While human researchers adapt how they read a figure to its experimental conditions, current models often falter on real figures, and existing benchmarks mostly judge only whether the final answer is right or wrong, obscuring where a measurement breaks down. To fill this…

### 9. [Agentic MLLM-Centric Video Generation Operating System (Agentic Video OS): Unified Cognitive Orchestration, Composite Hidden State Trajectories, and Decoupled Projection Rendering](https://arxiv.org/abs/2612.33823)
**Qianli Chen**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.33823) · [pdf](https://arxiv.org/pdf/2612.33823)  ·  relevance 23
<br>matched: `transformer`, `large language model`, `llm`, `agent`, `multimodal`

> Traditional text-to-video (T2V) pipelines use Multimodal Large Language Models (MLLMs) merely as external prompt expanders, distilling rich reasoning into flat 1D text strings that are re-encoded by text encoders before entering Video Diffusion Transformers (DiTs). This paper introduces the Agentic MLLM-Centric Video Generation Operating System (Agentic Video OS), a novel paradigm where the MLLM acts as the central cognitive core and agent controller, while the DiT serves…

### 10. [Discretize First, Propagate Later: Revisiting Text-Free Multi-Domain Graph Foundation Models](https://arxiv.org/abs/2612.34730)
**Xiang Chen, Zhiwen Tang, Jiahui Wang, et al.**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.34730) · [pdf](https://arxiv.org/pdf/2612.34730)  ·  relevance 22
<br>matched: `graph neural network`, `graph neural`, `gnn`, `foundation model`

> Multi-domain graph pre-training is essential for developing graph foundation models (GFMs) capable of cross-domain generalization. Previous works primarily focus on designing adaptation strategies to mitigate distribution shifts across graph domains, but overlook the sensitivity of feature transformation layers in the shared graph neural network (GNN) encoder to inconsistent coordinate semantics, as well as the generalization potential of graph propagation. To investigate…

### 11. [Graph2Rule: Learning Behavioral Rules from Transformer Computation Graphs](https://arxiv.org/abs/2612.35501)
**Homaira Huda Shomee, Dong Cao, Sourav Medya**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.35501) · [pdf](https://arxiv.org/pdf/2612.35501)  ·  relevance 22
<br>matched: `gnn`, `transformer`, `large language model`, `llm`, `interpretab`, `explainab`

> Large language models (LLMs) exhibit distinct internal computation patterns across different input types, yet these patterns remain difficult to characterize due to complex interactions among distributed attention heads and feed-forward neurons. Our goal is to understand whether these component interactions contain behavior-specific patterns and whether these patterns can be expressed in an interpretable form. To achieve this, we propose Graph2Rule, a framework to represent…

### 12. [Beyond Single-Agent Tricks: Harnessing Multi-Agent Synergy for Self-Supervised Collaborative 3D Object Detection](https://arxiv.org/abs/2612.33297)
**Junhao Xu, Yanan Zhang, Zhi Cai, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.33297) · [pdf](https://arxiv.org/pdf/2612.33297)  ·  relevance 22
<br>matched: `representation learning`, `self-supervised`, `agent`

> Multi-agent collaborative perception significantly enhances autonomous driving safety, yet its deployment is hindered by the exorbitant cost of annotating synchronized multi-agent 3D data in the real world. Existing label-efficient approaches typically directly adapt single-agent techniques, failing to fully exploit the inherent synergy across agents. To bridge this gap, we propose BSAT, a novel self-supervised collaborative 3D detection framework that sufficiently activates…


<sub>Generated 2026-12-22 19:54 UTC via the arXiv API.</sub>

---

## Archive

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

_…and 112 earlier digests in [`digests/`](digests/)._

---

<sub>Built by [Tong Chen](https://tongchen2010.github.io). MIT licensed. Paper
metadata © their authors, via arXiv.</sub>
