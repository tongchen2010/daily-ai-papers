# Daily AI/ML arXiv Digest

An automated pipeline that, **every day**, pulls the newest papers from
[arXiv](https://arxiv.org/) across machine learning, computer vision, NLP, and
medical/neuro imaging, ranks them against a research-interest profile, and
publishes a dated digest. It runs entirely on GitHub Actions — no server, no
manual step.

**Latest digest: 2026-12-09** · browse the full archive below.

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

# arXiv AI/ML digest — 2026-12-09

_The 12 most relevant new papers across `cs.LG`, `cs.AI`, `cs.CV`, `cs.CL`, `eess.IV`, `q-bio.NC`, ranked against a neuro-AI interest profile. Auto-generated._

### 1. [Longitudinal Structural MRI in Alzheimer's Disease: Bridging Measurement, Progression Modeling, and Prediction](https://arxiv.org/abs/2612.09783)
**Md Kawsar Mahmud Khan Zunayed, Abdullah Al Shafi, Sumaiya Rahim Suma, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.09783) · [pdf](https://arxiv.org/pdf/2612.09783)  ·  relevance 37
<br>matched: `alzheimer`, `dementia`, `disease progression`, `longitudinal`

> Alzheimer's disease (AD) evolves over years before overt dementia, making longitudinal structural magnetic resonance imaging (MRI) valuable for measuring anatomical change and modeling patient trajectories. This review critically synthesizes three partly disconnected methodological traditions: morphometric quantification of atrophy, disease progression modeling, and prediction of clinical transition or future outcomes. We show how the field moved from pairwise change…

### 2. [PAIG-Net: A Physics-Audited Interpretable Graph Neural Network for Spatiotemporal Thermomechanical Field Prediction in LPBF-Related Laser Scanning](https://arxiv.org/abs/2612.08859)
**Chang Sun, Hou Yi Chia, Daijun Hu, et al.**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.08859) · [pdf](https://arxiv.org/pdf/2612.08859)  ·  relevance 36
<br>matched: `graph neural network`, `graph neural`, `interpretab`

> Artificial intelligence for smart manufacturing requires accurate and efficient process prediction, yet predictive accuracy alone does not establish which physical information is represented and used within neural surrogates. For laser scanning associated with laser powder bed fusion (LPBF), coordinated spatiotemporal thermomechanical field prediction and interpretation of learned physical representations remain challenging. In this work, a Physics-Audited Interpretable…

### 3. [LURIA: Cognition-Aware Anatomy-Guided JEPA for Neurodegenerative Representation Learning](https://arxiv.org/abs/2612.09329)
**Ayantika Das, Azad Singh, Ankit Kumar, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.09329) · [pdf](https://arxiv.org/pdf/2612.09329)  ·  relevance 36
<br>matched: `alzheimer`, `neurodegenerative`, `representation learning`, `foundation model`

> Alzheimer's disease (AD) is diagnosed through cognitive assessments of memory, orientation, executive function, language and visuospatial ability, yet structural brain changes begin years before these tests detect decline. MRI models can capture this early atrophy, but they typically learn general structural representations without identifying which changes matter for cognition. Cognitive domains depend on distinct brain regions, such as the medial temporal lobe for memory…

### 4. [Reusable self-supervised multimodal foundation model for clinical prediction across hospital decision points](https://arxiv.org/abs/2612.11579)
**Behrooz Mamandipoor, Martin Krause, Brian H. Park, et al.**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.11579) · [pdf](https://arxiv.org/pdf/2612.11579)  ·  relevance 35
<br>matched: `self-supervised`, `foundation model`, `longitudinal`, `transformer`, `multimodal`

> Clinical prediction models often rely on information from the current encounter and may not fully use the longitudinal patient record. We investigated whether self-supervised representations of patient history could provide reusable predictive information at three inpatient decision points: hospital admission, intensive care unit (ICU) admission, and hospital discharge. In this retrospective study, we analyzed 546,028 hospital admissions from 223,452 patients using MIMIC-IV…

### 5. [Multimodal Deep Feature Generation for the Categorization of Alzheimer's Disease Using MRI and PET Images](https://arxiv.org/abs/2612.09029)
**Metin Sagik, Abdurrahman Gumus, Mehmet Zubeyir Unlu, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.09029) · [pdf](https://arxiv.org/pdf/2612.09029)  ·  relevance 34
<br>matched: `alzheimer`, `dementia`, `transformer`, `multimodal`

> Alzheimer's disease (AD) is a degenerative brain disease, the most common cause of dementia worldwide, for which early and accurate diagnosis is critical to slow down the progression and improve the outcomes for patients. Most deep learning methods for AD categorization use a single imaging modality, which limits their diagnostic potential. This study aims to develop a multimodal deep learning framework to integrate structural MRI and PET brain images to improve three-class…

### 6. [Context-Enriched Graph Neural Networks for EV Charging Station Energy Demand Forecasting](https://arxiv.org/abs/2612.07986)
**Lydia Douaidi, Latifa Aya Zekri, Sidi-Mohammed Senouci, et al.**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.07986) · [pdf](https://arxiv.org/pdf/2612.07986)  ·  relevance 31
<br>matched: `graph neural network`, `graph neural`, `gnn`

> Efficient management of electric vehicle charging station (EVCS) networks is essential to ensure grid stability and sustainable urban mobility. Accurate load forecasting supports operators in balancing energy consumption, handling variable demand, and planning infrastructure expansion. However, existing forecasting methods often neglect spatial dependencies among stations, or insufficiently exploit heterogeneous urban data, limiting prediction accuracy. This paper proposes a…

### 7. [Tag Entropy: A Structure-Agnostic Curriculum Learning Framework for Graph Neural Networks](https://arxiv.org/abs/2612.09741)
**Dulara Madhusanka, Sanka Mohottala, Asiri Gawesha Lindamulage, et al.**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.09741) · [pdf](https://arxiv.org/pdf/2612.09741)  ·  relevance 31
<br>matched: `graph neural network`, `graph neural`, `gnn`

> Curriculum Learning (CL) orders training samples from easy to hard, but its application to graphs remains limited: existing methods rely on architecture-specific signals such as training loss, or on hand-crafted structural heuristics that do not transfer across datasets. Standard Graph Neural Network (GNN) training sidesteps this entirely, sampling at random and ignoring substantial informational variation across graphs. While pre-defined, generalizable difficulty scores are…

### 8. [Noisy isomorphism: Robust expressivity of graph neural networks](https://arxiv.org/abs/2612.10158)
**Ning Zhang, Mihai Cucuringu, Xiaowen Dong**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.10158) · [pdf](https://arxiv.org/pdf/2612.10158)  ·  relevance 31
<br>matched: `graph neural network`, `graph neural`, `gnn`

> The expressivity of graph neural networks (GNNs) is predominantly studied through the lens of graph isomorphism test, which characterizes their ability to distinguish non-isomorphic graphs. One main limitation of this classical view on graph isomorphism test is that it says little about whether these distinctions remain reliable under noise. In practice, real-world graphs are often corrupted by noise, and even small structural changes can substantially distort learned…

### 9. [LynnReal-Omni 2.0: Scaling Agentic Multimodal Video Models with a Director LLM for 1080p Film Production and World Interaction](https://arxiv.org/abs/2612.11071)
**Xiaofeng Mao, Peijia Lin, Shaohao Rui, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.11071) · [pdf](https://arxiv.org/pdf/2612.11071)  ·  relevance 29
<br>matched: `diffusion model`, `transformer`, `llm`, `agent`, `multimodal`

> Long-form audiovisual video production requires both narrative planning and fine-grained visual-acoustic synthesis, which neither standalone language models nor diffusion transformers achieve alone. We introduce LynnReal-Omni 2.0, an agentic multimodal video framework for native 1080p film production and world interaction. For planning, Omni-Agent adapts a community post-trained Qwen3.8-27B checkpoint via SFT and RLOO into our 27B Omni-Director, handling visual grounding,…

### 10. [Beyond Easy-to-Hard: Investigating Tag-Entropy-Based Training Order in Graph Neural Networks](https://arxiv.org/abs/2612.09803)
**Dulara Madhusanka, Sanka Mohottala, Asiri Gawesha Lindamulage, et al.**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.09803) · [pdf](https://arxiv.org/pdf/2612.09803)  ·  relevance 27
<br>matched: `graph neural network`, `graph neural`

> Graph neural networks are conventionally trained using randomly sampled data, despite substantial differences in the informational complexity of individual graphs. Curriculum learning provides a structured alternative by controlling the order in which training samples are introduced. However, existing graph curricula often depend on model-derived signals or dataset-specific structural measures, limiting their efficiency and transferability. We introduce Tag Entropy, an…

### 11. [NeuroSync-Bench: A Leakage-Aware Benchmark for Simultaneous EEG-fMRI Representation Learning](https://arxiv.org/abs/2612.10634)
**Dongwook Kim, Gyutaek Oh, Hyungjin Chung, et al.**  ·  `q-bio.NC`  ·  [abs](https://arxiv.org/abs/2612.10634) · [pdf](https://arxiv.org/pdf/2612.10634)  ·  relevance 27
<br>matched: `fmri`, `representation learning`, `foundation model`, `multimodal`

> EEG measures neural electrical activity at millisecond resolution but localizes it poorly, whereas fMRI localizes activity at millimeter scale across the whole brain but only through a hemodynamic response that unfolds over seconds. Simultaneous EEG-fMRI records both from the same brain at the same time, which makes it a natural testbed for multimodal brain representation learning. Public recordings exist, but they differ in file formats, artifact-correction state, timing…

### 12. [Tables as Graphs: A Unified GNN-Transformer Framework for In-Context Tabular Prediction](https://arxiv.org/abs/2612.11366)
**Sebastian Geimer, Fabian Jogl, Mojtaba Nayyeri**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.11366) · [pdf](https://arxiv.org/pdf/2612.11366)  ·  relevance 27
<br>matched: `graph neural network`, `graph neural`, `gnn`, `transformer`

> We propose a tabular prediction model that explicitly encodes rows, column names and cells as three node types in a heterogeneous graph. Previous approaches capture only part of this structure: classical methods process rows independently, Transformer-based methods encode schema implicitly through attention patterns, and graph neural network (GNN) methods cover only a subset of node types and are limited to local message passing. In contrast, we model tables as tripartite…


<sub>Generated 2026-12-09 00:05 UTC via the arXiv API.</sub>

---

## Archive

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
- [2026-10-09](digests/2026-10-09.md) — 12 papers
- [2026-10-08](digests/2026-10-08.md) — 12 papers

_…and 99 earlier digests in [`digests/`](digests/)._

---

<sub>Built by [Tong Chen](https://tongchen2010.github.io). MIT licensed. Paper
metadata © their authors, via arXiv.</sub>
