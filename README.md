# Daily AI/ML arXiv Digest

An automated pipeline that, **every day**, pulls the newest papers from
[arXiv](https://arxiv.org/) across machine learning, computer vision, NLP, and
medical/neuro imaging, ranks them against a research-interest profile, and
publishes a dated digest. It runs entirely on GitHub Actions — no server, no
manual step.

**Latest digest: 2026-12-11** · browse the full archive below.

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

# arXiv AI/ML digest — 2026-12-11

_The 12 most relevant new papers across `cs.LG`, `cs.AI`, `cs.CV`, `cs.CL`, `eess.IV`, `q-bio.NC`, ranked against a neuro-AI interest profile. Auto-generated._

### 1. [ChemWind-GNN: A Physics-Informed Graph Neural Network for Joint PM2.5 and O3 Forecasting](https://arxiv.org/abs/2612.15849)
**Douaa Elagrari, Zineb Bouaziz, Seif Eddine Bouziane**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.15849) · [pdf](https://arxiv.org/pdf/2612.15849)  ·  relevance 39
<br>matched: `graph neural network`, `graph neural`, `gnn`

> Accurate short-term forecasting of particulate matter (PM2.5) and ground-level ozone (O3) is essential for effective air-quality management, yet PM2.5-O3 dynamics are governed by tightly coupled transport and photochemical processes that most forecasting models leave implicit and unverified. We propose ChemWind-GNN, a physics-guided, chemistry-aware graph neural network (GNN) for joint PM2.5 and O3 forecasting that makes these mechanisms explicit and testable. The framework…

### 2. [DSTFT: A Dual-Stream Time-Frequency Transformer for EEG-Based Alzheimer's and Frontotemporal Dementia Detection](https://arxiv.org/abs/2612.15572)
**Narendra Natha Mishra, Yashwant Gutulla, Gourav Siddhad**  ·  `eess.SP`  ·  [abs](https://arxiv.org/abs/2612.15572) · [pdf](https://arxiv.org/pdf/2612.15572)  ·  relevance 39
<br>matched: `alzheimer`, `dementia`, `transformer`

> Differentiating Alzheimer's disease (AD) from frontotemporal dementia (FTD) is a clinical priority because their long-term prognoses and pharmacological interventions differ, yet their early cognitive and electrophysiological signatures overlap. Electroencephalography (EEG) is a non-invasive, low-cost modality well suited to support differential screening, but most deep architectures for EEG either operate in the temporal or the spectral domain, not both. We propose the…

### 3. [Latent Attention Models: Self-Supervised Representation Learning for Geometry Foundation Models](https://arxiv.org/abs/2612.15965)
**Zhengqing Wang, Samuel Li, Pujith Kachana, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.15965) · [pdf](https://arxiv.org/pdf/2612.15965)  ·  relevance 33
<br>matched: `representation learning`, `self-supervised`, `foundation model`

> We propose Latent Attention Models, a novel self-supervised learning method for geometry- and motion-focused representations disentangled from appearance in videos. Going beyond latent action models (LAMs), we represent dense scene dynamics using a spatiotemporal array of latent tokens that directly encode the cross-frame attention maps computed in standard LAMs, thereby capturing dense correspondences. To prevent appearance leakage, we introduce two key techniques:…

### 4. [Module Map-Assisted Double Metric Learning for Graph Construction in Graph Neural Network-Based Particle Tracking](https://arxiv.org/abs/2612.15804)
**Chikara Oe, Jay Chan, Xiangyang Ju, et al.**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.15804) · [pdf](https://arxiv.org/pdf/2612.15804)  ·  relevance 29
<br>matched: `graph neural network`, `graph neural`, `segmentation`

> Graph neural network-based pipelines have emerged as a prominent approach for particle tracking at the High-Luminosity Large Hadron Collider. They typically consist of three stages: graph construction, edge classification, and graph segmentation. Two complementary approaches are used for graph construction. The Module Map approach constructs candidate edges using a lookup table of allowed module-to-module connections, followed by geometric cuts derived from simulation. It is…

### 5. [The Role of Edge Geometry in Graph Neural Networks](https://arxiv.org/abs/2612.16705)
**Thien Le, Melanie Weber**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.16705) · [pdf](https://arxiv.org/pdf/2612.16705)  ·  relevance 27
<br>matched: `graph neural network`, `graph neural`

> Graph neural networks can exploit edge geometry both to enrich their input features through encodings and to guide message propagation. The former is a model-agnostic data augmentation step; the latter incorporates this structure into the network architecture. We investigate how these mechanisms compare and complement one another. Drawing on the higher-order structures characterized by augmented Forman curvature, we construct edge curvature profiles combining per-edge cycle…

### 6. [CellDev-LLM: A Multimodal Large Language Model Framework for Predicting Cellular Dynamics during Caenorhabditis elegans Embryogenesis](https://arxiv.org/abs/2612.15808)
**Jingfeng Pan, Manuel Sch\"urch, Guoye Guan**  ·  `q-bio.QM`  ·  [abs](https://arxiv.org/abs/2612.15808) · [pdf](https://arxiv.org/pdf/2612.15808)  ·  relevance 27
<br>matched: `large language model`, `llm`, `multimodal`

> Here we ask whether representations from a pretrained multimodal large language model can predict the behavior of individual cells during Caenorhabditis elegans embryogenesis. Our framework, CellDev-LLM, serializes a short window of a cell's history (cell size, age and reporter-based gene expression assigned by cell identity) as text, optionally adds an image of the cell, extracts frozen embeddings from Gemma 3 4B and trains lightweight predictors on them. Using…

### 7. [Cognitive Zeitgeist: Interactive Framework to map how Tools impact Humans](https://arxiv.org/abs/2612.17326)
**Nataliya Kosmyna, Eugene Hauptmann, Diane Balallo, et al.**  ·  `cs.HC`  ·  [abs](https://arxiv.org/abs/2612.17326) · [pdf](https://arxiv.org/pdf/2612.17326)  ·  relevance 22
<br>matched: `alzheimer`, `dementia`, `neurodegenerative`, `large language model`, `llm`

> Humans are fragile species, we evolved to survive in societies, working together, relying closely on how we model other humans' performance and behaviors, ultimately making information our survival currency. Cognitively, there is a tax on all information we input, output, process, keep, remember, and even when we forget. We built tools to help ourselves with all types of cognitive tasks, from students who are learning to older adults living with neurodegenerative diseases…

### 8. [Quantitative neuropathologic lesion measures enable identification of subgroups with frontal- or occipital-biased neurofibrillary tangle distributions and candidate genetic modifiers in Alzheimer's disease](https://arxiv.org/abs/2612.15587)
**Lakmali Nadeesha Kumari Rathukohe Mudiyanselage, Jiangyue Zhu, Yuriko Katsumata, et al.**  ·  `q-bio.PE`  ·  [abs](https://arxiv.org/abs/2612.15587) · [pdf](https://arxiv.org/pdf/2612.15587)  ·  relevance 22
<br>matched: `alzheimer`, `cortical`

> The anatomical pattern of Alzheimer's disease neuropathologic change (ADNC) varies from person to person, yet the genetic factors influencing the distribution of neocortical ADNC remain poorly understood. We analyzed A$\beta$ amyloid plaque and neurofibrillary tangle (NFT) densities in eight brain regions from the University of Kentucky Alzheimer's Disease Research Center, and correlated the results with ADNC-associated gene variants. In a discovery cohort (n = 259) with…

### 9. [Opening the Black-Box Operator: Mechanistic Interpretability for LLM-Driven Algorithm Design](https://arxiv.org/abs/2612.16837)
**Niki van Stein**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.16837) · [pdf](https://arxiv.org/pdf/2612.16837)  ·  relevance 21
<br>matched: `large language model`, `llm`, `interpretab`

> Large language models made it possible to design metaheuristics automatically. These automated algorithm design methods use these language models as a black-box variation operator. Unlike classical evolutionary operators, we do not know what information it uses or how to control it. In this work, we open this operator with mechanistic interpretability, reading and editing the model's activations while it generates optimization heuristics. We investigate what it knows, what…

### 10. [MI-MMSearch: Multi-Image Vision Centric Benchmark for Multimodal Agentic Search](https://arxiv.org/abs/2612.17347)
**Kartik Narayan, Tian Cao, Zhen Yang, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.17347) · [pdf](https://arxiv.org/pdf/2612.17347)  ·  relevance 21
<br>matched: `large language model`, `llm`, `agent`, `multimodal`

> Multimodal large language models (MLLMs) are now capable of leveraging external search tools for visual question answering. However, existing multimodal deep research systems still exhibit shallow multimodal reasoning. Current benchmarks typically rely on a single image, after which retrieval and reasoning proceed largely in the textual domain. Likewise, most data generation pipelines remain text-centric, using images primarily as retrieval cues rather than integral…

### 11. [JoyAI-Retail-VL: E-Commerce Native Multimodal Foundation Models](https://arxiv.org/abs/2612.16321)
**Sule Bai, Ximan Liu, Shi-Yu Tian, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.16321) · [pdf](https://arxiv.org/pdf/2612.16321)  ·  relevance 21
<br>matched: `foundation model`, `large language model`, `multimodal`

> Multimodal large language models are core infrastructure for online retail, powering visual search, shopping assistance, content moderation, and quality inspection. Real-world e-commerce requires both strong general capabilities for noisy open-world scenes and deep domain expertise for shoppers, merchants, and platforms, yet strict latency and cost constraints make hundred-billion-parameter models impractical at scale. We introduce JoyAI-Retail-VL, a retail multimodal model…

### 12. [SportsMM: A Sports Multimodal Understanding Benchmark with Controller-Augmented Reasoning Agent](https://arxiv.org/abs/2612.16825)
**Shijie Zhang, Zongjian Wu, Tong Zhang, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.16825) · [pdf](https://arxiv.org/pdf/2612.16825)  ·  relevance 21
<br>matched: `large language model`, `llm`, `agent`, `multimodal`

> Vision-Language Models (VLMs) have achieved remarkable progress across a wide range of general-purpose tasks. However, their performance degrades significantly when applied to specialized domains such as sports, where professional domain knowledge is essential. Although a few datasets have been recently introduced for sports scenarios, they are limited by narrow task coverage and insufficient diversity in sports categories. To address these limitations, we introduce…


<sub>Generated 2026-12-11 06:35 UTC via the arXiv API.</sub>

---

## Archive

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
- [2026-10-13](digests/2026-10-13.md) — 12 papers
- [2026-10-12](digests/2026-10-12.md) — 12 papers
- [2026-10-11](digests/2026-10-11.md) — 12 papers
- [2026-10-10](digests/2026-10-10.md) — 12 papers

_…and 101 earlier digests in [`digests/`](digests/)._

---

<sub>Built by [Tong Chen](https://tongchen2010.github.io). MIT licensed. Paper
metadata © their authors, via arXiv.</sub>
