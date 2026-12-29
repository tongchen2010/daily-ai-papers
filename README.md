# Daily AI/ML arXiv Digest

An automated pipeline that, **every day**, pulls the newest papers from
[arXiv](https://arxiv.org/) across machine learning, computer vision, NLP, and
medical/neuro imaging, ranks them against a research-interest profile, and
publishes a dated digest. It runs entirely on GitHub Actions — no server, no
manual step.

**Latest digest: 2026-12-29** · browse the full archive below.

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

# arXiv AI/ML digest — 2026-12-29

_The 12 most relevant new papers across `cs.LG`, `cs.AI`, `cs.CV`, `cs.CL`, `eess.IV`, `q-bio.NC`, ranked against a neuro-AI interest profile. Auto-generated._

### 1. [Attention- and Graph-based Deep Learning for Multiparametric Neuroimaging Analysis of Autism Spectrum Disorder](https://arxiv.org/abs/2612.44934)
**Giuseppe Antonio Motisi, Gianmarco Tiddia, Francesca Lizzi, et al.**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.44934) · [pdf](https://arxiv.org/pdf/2612.44934)  ·  relevance 36
<br>matched: `neuroimaging`, `graph neural network`, `graph neural`, `gnn`, `transformer`, `interpretab`

> Autism Spectrum Disorder (ASD) is a complex neurodevelopmental condition characterized by atypical social interaction, restricted and repetitive behaviors, and differences in sensory and perceptual experience, that has been associated with alterations in both brain morphology, structure and functional connectivity. Magnetic Resonance Imaging (MRI) is well suited to identifying candidate biomarkers of ASD, because its multiparametric nature allows both aspects to be studied.…

### 2. [Toward a Foundation Model for NAION Risk Stratification in GLP-1 Receptor Agonist Users: Machine Learning, Graph Neural Networks and Synthetic Digital Twins Built from PubMed-Indexed Evidence](https://arxiv.org/abs/2612.43718)
**Kemar Earl Green**  ·  `q-bio.QM`  ·  [abs](https://arxiv.org/abs/2612.43718) · [pdf](https://arxiv.org/pdf/2612.43718)  ·  relevance 36
<br>matched: `graph neural network`, `graph neural`, `foundation model`

> Background: Observational studies and pharmacovigilance reports link glucagon-like peptide-1 receptor agonists (GLP-1RAs), particularly semaglutide, to nonarteritic anterior ischemic optic neuropathy (NAION), but no tool stratifies individual risk. Whether machine learning (ML) on published evidence, with or without synthetic digital twins, can do so is unknown. Methods: We extracted data from 73 of 169 PubMed publications and reconstructed count-weighted patient-level data…

### 3. [Atlas-Guided Anatomical Knowledge Integration for Representation Enhancement in Brain MRI Foundation Models](https://arxiv.org/abs/2612.43938)
**Qingxin Zhang, Yanteng Zhang, Yuxiang Wei, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.43938) · [pdf](https://arxiv.org/pdf/2612.43938)  ·  relevance 33
<br>matched: `neuroimaging`, `brain mri`, `representation learning`, `foundation model`

> Brain foundation models provide a powerful starting point for transferring knowledge across neuroimaging tasks, yet learning from visual information alone may limit their ability to capture the rich semantic information underlying brain structure. In particular, representing brain MRI (magnetic resonance imaging) through generic image tokens overlooks the potential of anatomical structure as an organizing principle for representation learning. We introduce AnatoQ, an…

### 4. [Efficient Histopathology Representation Learning for Spatial Gene Expression Prediction](https://arxiv.org/abs/2612.43776)
**Srihith Chennareddy, Alisa Yurovsky**  ·  `q-bio.QM`  ·  [abs](https://arxiv.org/abs/2612.43776) · [pdf](https://arxiv.org/pdf/2612.43776)  ·  relevance 28
<br>matched: `graph neural network`, `graph neural`, `gnn`, `representation learning`, `foundation model`

> Spatial Transcriptomics (ST) enables spatially resolved molecular characterization of tissue but remain resource intensive compared to Hematoxylin and Eosin (H&E)-stained histology. Predicting spatial gene expression directly from Whole Slide Images (WSIs) offers a scalable alternative to molecular assays. However, existing models are computationally expensive and lack spatial context within the tumor microenvironment (TME). We propose ePathST, a lightweight model for…

### 5. [CAVAL: Calibrated Runtime Action Verification for LLM Agents without a Trusted Runtime Reference](https://arxiv.org/abs/2612.41579)
**Nahom Birhan, Mahmoud Nazzal, Daniel Takabi**  ·  `cs.CR`  ·  [abs](https://arxiv.org/abs/2612.41579) · [pdf](https://arxiv.org/pdf/2612.41579)  ·  relevance 27
<br>matched: `graph neural network`, `graph neural`, `large language model`, `llm`, `agent`

> Large language models (LLMs) are increasingly used as agents that complete tasks by interacting with external tools, applications, and resources. These interactions can expose agents to malicious instructions that steer their actions toward an adversary's objective. Some existing defenses derive a reference for acceptable behavior from the user task. That reference can reflect the adversary's objective when the task itself is malicious. Others use an instruction-following…

### 6. [PV-JEPA: Multimodal Predictive Representation Learning for Probabilistic Ultra-Short-Term Photovoltaic Power Forecasting](https://arxiv.org/abs/2612.41937)
**Liang Pan, Xixi Sun, Yuyu Yin**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.41937) · [pdf](https://arxiv.org/pdf/2612.41937)  ·  relevance 25
<br>matched: `representation learning`, `self-supervised`, `multimodal`

> Rapid fluctuations in photovoltaic (PV) power complicate grid dispatch, making accurate ultra-short-term forecasts important for safe grid operation. Generative forecasting methods model cloud evolution by synthesizing future sky images, but pixel-level reconstruction adds computational cost. We propose PV-JEPA, a multimodal joint-embedding predictive architecture for PV power forecasting. During self-supervised pretraining, the Cross-modal Masking Mixture (CoMIX) creates…

### 7. [A Physiology-Aware Hierarchical Foundation Model for Long-Context Waveform Representation Learning](https://arxiv.org/abs/2612.43871)
**Minxiao Wang, Xiaoda Wang, Zhaoliang Chen, et al.**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.43871) · [pdf](https://arxiv.org/pdf/2612.43871)  ·  relevance 25
<br>matched: `representation learning`, `self-supervised`, `foundation model`

> Photoplethysmography (PPG) contains information at multiple timescales, from morphology within a cardiac cycle to changes across beats, minutes, and hours. Most existing PPG foundation models, however, divide signals into fixed-length patches and encode short windows of seconds to minutes independently. Consequently, their representation units may cut across meaningful cardiac structures, and their encoders cannot carry information from one window to the next. We introduce…

### 8. [Large language models as knowledge-guided optimizers for interpretable small-sample tabular learning](https://arxiv.org/abs/2612.42039)
**Xinzhe Peng, Jielin Li, Kun Feng, et al.**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.42039) · [pdf](https://arxiv.org/pdf/2612.42039)  ·  relevance 23
<br>matched: `large language model`, `llm`, `agent`, `interpretab`

> Learning reliable predictive models from limited tabular data remains challenging, particularly in biomedicine. Whereas conventional algorithms rely primarily on empirical observations, large language models (LLMs) possess extensive pretrained domain knowledge. Here we present MetaFit, an agentic learning framework that integrates pretrained knowledge with empirical evidence to construct and optimize decision trees. MetaFit elicits domain knowledge from task metadata and…

### 9. [Context-aware hierarchical GNN with temporal-decay graph diffusion for dynamic graph anomaly detection](https://arxiv.org/abs/2612.43697)
**Chunjing Xiao, Yunshu Zhang, Haoyuan Wang, et al.**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.43697) · [pdf](https://arxiv.org/pdf/2612.43697)  ·  relevance 21
<br>matched: `graph neural network`, `graph neural`, `gnn`

> Dynamic graph anomaly detection is crucial for identifying abnormal interactions in a wide range of real-world systems, such as social media, e-commerce, and cybersecurity. Existing methods commonly encode graph snapshots independently and subsequently aggregate their temporal representations, limiting their ability to preserve temporally relevant long-range evidence while explicitly capturing fine-grained structural evolution across snapshots. Moreover, directly extending…

### 10. [HyperPrune: Hyperbolic Visual Token Pruning for Efficient Multimodal LLMs](https://arxiv.org/abs/2612.42791)
**Arnau Barrera-Roy, \`Alex Pujol Vidal, Micha{\l} Choi\'nski, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.42791) · [pdf](https://arxiv.org/pdf/2612.42791)  ·  relevance 21
<br>matched: `large language model`, `llm`, `multimodal`

> In Multimodal Large Language Models (MLLMs), visual tokens multiply with image resolution and video length and can make up 95% of the input token sequence, dominating the prefill latency and the KV cache. While Visual Token Compression can cheaply reduce this overhead, current methods degrade sharply at extreme budgets, where only a small percentage of the token sequence is retained. We find that, at these extreme budgets, the tokens worth keeping are determined by two…

### 11. [Understanding and Improving LLM Reasoning Reliability in Multimodal Geometry Proofs](https://arxiv.org/abs/2612.42926)
**Junyi Liu, Stanley Kok**  ·  `cs.CL`  ·  [abs](https://arxiv.org/abs/2612.42926) · [pdf](https://arxiv.org/pdf/2612.42926)  ·  relevance 21
<br>matched: `large language model`, `llm`, `multimodal`

> Large language models (LLMs) have shown promising capabilities in mathematical reasoning, yet their reliability remains challenging due to reasoning failures in generated proofs. Geometry proof tasks further amplify this challenge as they require multimodal understanding of diagrams and texts and logically consistent intermediate reasoning. In this work, we first analyze LLM-generated geometry proofs to characterize recurring reasoning failure patterns and then develop a…

### 12. [Personalizing Multimodal Large Language Models: Targets, Capabilities, and Mechanisms](https://arxiv.org/abs/2612.41901)
**Rongpei Hong, Jian Lang, Fan Zhou**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.41901) · [pdf](https://arxiv.org/pdf/2612.41901)  ·  relevance 21
<br>matched: `large language model`, `llm`, `multimodal`

> Personalizing general multimodal large language models (MLLMs) into assistants that are familiar with an individual's concepts, preferences, interaction histories, and experiences has emerged as a growing research frontier. However, existing analyses provide partial guidance: the only review on multimodal personalization examines the utilization of user information in individual downstream tasks without investigating assistant-level personalization, text-only reviews…


<sub>Generated 2026-12-29 20:47 UTC via the arXiv API.</sub>

---

## Archive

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
- [2026-10-30](digests/2026-10-30.md) — 12 papers
- [2026-10-29](digests/2026-10-29.md) — 12 papers
- [2026-10-28](digests/2026-10-28.md) — 12 papers

_…and 119 earlier digests in [`digests/`](digests/)._

---

<sub>Built by [Tong Chen](https://tongchen2010.github.io). MIT licensed. Paper
metadata © their authors, via arXiv.</sub>
