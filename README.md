# Daily AI/ML arXiv Digest

An automated pipeline that, **every day**, pulls the newest papers from
[arXiv](https://arxiv.org/) across machine learning, computer vision, NLP, and
medical/neuro imaging, ranks them against a research-interest profile, and
publishes a dated digest. It runs entirely on GitHub Actions — no server, no
manual step.

**Latest digest: 2026-12-08** · browse the full archive below.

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

# arXiv AI/ML digest — 2026-12-08

_The 12 most relevant new papers across `cs.LG`, `cs.AI`, `cs.CV`, `cs.CL`, `eess.IV`, `q-bio.NC`, ranked against a neuro-AI interest profile. Auto-generated._

### 1. [Scaling Enables Generalist Brain MRI Foundation Models](https://arxiv.org/abs/2612.07385)
**Asbj{\o}rn Munk, Stefano Cerri, Jakob Ambsdorf, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.07385) · [pdf](https://arxiv.org/pdf/2612.07385)  ·  relevance 28
<br>matched: `brain mri`, `foundation model`, `transformer`, `segmentation`

> Foundation models have emerged as generalists in vision and language, yet brain MRI foundation models typically excel at either classification or segmentation, but not both. Here we show that scale overcomes this trade-off. We introduce BIG-FOMO, a family of 3D vision transformers with up to 1B parameters, pretrained on 2.8M scans from 981 public sources at native resolution. Across 30 tasks, BIG-FOMO outperforms 15 existing methods in overall rank and achieves…

### 2. [Electron Density as an Inductive Bias for Molecular Representation Learning](https://arxiv.org/abs/2612.07781)
**Ellis Baker, Shriya Peruri, Timothy Somerset, et al.**  ·  `physics.chem-ph`  ·  [abs](https://arxiv.org/abs/2612.07781) · [pdf](https://arxiv.org/pdf/2612.07781)  ·  relevance 23
<br>matched: `graph neural network`, `graph neural`, `representation learning`, `transformer`

> The choice of molecular representation introduces an inductive bias that can influence the ability of machine learning methods to predict molecular properties. Since the ground-state electron density is determined by the nuclei for a given electronic state, its explicit representation does not in principle provide additional information. However, representing this information in terms of the electron density may facilitate learning, particularly in the low-data regimes…

### 3. [MoDE: An Interpretable Multimodal Dynamic Emulator for Hashimoto Thyroiditis Diagnosis](https://arxiv.org/abs/2612.06984)
**YanXiang Chen, Jinyu Wang**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.06984) · [pdf](https://arxiv.org/pdf/2612.06984)  ·  relevance 21
<br>matched: `longitudinal`, `interpretab`, `multimodal`

> Hashimoto Thyroiditis (HT), a prevalent and heterogeneous autoimmune disorder, presents significant challenges in the clinic due to its high sparsity and irregular visits. Existing models predominantly rely on imputation that ignores the uncertainty of filling data and are constrained to discrete point-wise predictions, failing to capture continuous, interpretable disease dynamics. In this paper, we propose MoDE, an interpretable framework that unifies diagnosis with…

### 4. [Advancing Multimodal Large Language Models for Oracle Bone Inscription Interpretation via Grounded Chain-of-Thought](https://arxiv.org/abs/2612.07018)
**Zijian Chen, Wenjie Hua, Tingzhu Chen, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.07018) · [pdf](https://arxiv.org/pdf/2612.07018)  ·  relevance 21
<br>matched: `large language model`, `llm`, `multimodal`

> Accurate Oracle Bone Inscriptions (OBI) interpretation often involves progressive visual focusing and contextual reasoning, characteristics commonly observed in expert workflows. While recent Multimodal Large Language Models (MLLMs) demonstrate promising OBI understanding capabilities, their holistic perception paradigm tends to process the entire rubbing as a monolithic visual input, overlooking the intrinsic reading order of the inscribed characters. To address this…

### 5. [From RAGs to rich responses. Enhancing LLM reliability through retrieval-augmented generation](https://arxiv.org/abs/2612.07324)
**Holle Meding, Aurel Daugs**  ·  `cs.CL`  ·  [abs](https://arxiv.org/abs/2612.07324) · [pdf](https://arxiv.org/pdf/2612.07324)  ·  relevance 21
<br>matched: `large language model`, `llm`, `retrieval-augmented`

> How can Large Language Models (LLMs) be made reliable for historical research? This article tests a retrieval-augmented generation (RAG) pipeline combining models with vector-based retrieval from a corpus of the German newspaper DER SPIEGEL. Results show that while RAG reduces hallucinations, results vary in quality. We argue that its value depends on domain expertise, parameter optimisation, and transparent documentation, supporting but not replacing historical…

### 6. [Towards Non-Transferable Multimodal Large Language Models via Language-Guided Visual Nullification](https://arxiv.org/abs/2612.06931)
**Zhifang Zhang, Weitong Chen, Olaf Maennel, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.06931) · [pdf](https://arxiv.org/pdf/2612.06931)  ·  relevance 21
<br>matched: `large language model`, `llm`, `multimodal`

> Specialized multimodal large language models (MLLMs) are costly to build, as fine-tuning them requires high-quality data and substantial compute, making their intellectual property (IP) worth protecting. Beyond controlling who may use a model, non-transferable learning (NTL) restricts it to its authorized domain by pushing unauthorized representations away from authorized ones and degrading the outputs on the unauthorized examples. However, existing NTL methods target…

### 7. [Neural Parametric Connectome: An Anatomically Grounded Auto-Decoder for Diffusion MRI Signal](https://arxiv.org/abs/2612.06669)
**James Yu, Alexander Asturias, Bhavya R. Shah**  ·  `eess.IV`  ·  [abs](https://arxiv.org/abs/2612.06669) · [pdf](https://arxiv.org/pdf/2612.06669)  ·  relevance 21
<br>matched: `connectome`, `diffusion mri`

> Multi-shell diffusion magnetic resonance imaging (MRI) provides information about tissue microstructure and white-matter connections, however, dense angular sampling requires multiple acquisitions and sampling methods and parameters may differ between institutions. Conventional spherical harmonic interpolation estimates the signal between measured gradient directions with fixed, predefined basis functions: it constrains what can be represented, degrades when sampling is…

### 8. [Evaluating AI Large Language Models for Multimodal Sentiment Analysis: A Brief Inter-Rater Reliability Study of Political Expressions in X](https://arxiv.org/abs/2612.07862)
**Jos\'e-Mar\'ia Guti\'errez-Mart\'inez, Luis de-Marcos, Manuel Goyanes**  ·  `cs.CL`  ·  [abs](https://arxiv.org/abs/2612.07862) · [pdf](https://arxiv.org/pdf/2612.07862)  ·  relevance 21
<br>matched: `large language model`, `llm`, `multimodal`

> The emergence of large language models (LLMs) and their application to content analysis in the context of natural language processing (NLP) has opened new avenues for research. One promising area is the use of artificial intelligence for sentiment analysis, an increasingly popular empirical approach to understanding people's emotions, attitudes, and opinions. In this study, we conduct an exploratory assessment of the sentiment inference capabilities of several leading large…

### 9. [Concept Bottleneck Multimodal LLM](https://arxiv.org/abs/2612.06589)
**Balaji Darur, Kabir Jamadar, Sanjoy Chowdhury, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.06589) · [pdf](https://arxiv.org/pdf/2612.06589)  ·  relevance 20
<br>matched: `llm`, `segmentation`, `multimodal`

> Multimodal LLMs can now ground their captions: every object they mention arrives with a segmentation mask showing where the model looked. What the model recognised stays hidden. The mask answers where and the words answer what, and nothing in these architectures requires the two to come from the same place. Concept Bottleneck Models make a prediction readable by routing it through inspectable concepts, but they have been confined to classification over a vocabulary fixed…

### 10. [Conflict-Aware Neuro-Symbolic Fusion for Interpretable Multi-Omics Cancer Prognosis](https://arxiv.org/abs/2612.06695)
**Ahmad Hussein, Mukesh Prasad, Ali Braytee**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.06695) · [pdf](https://arxiv.org/pdf/2612.06695)  ·  relevance 18
<br>matched: `large language model`, `llm`, `interpretab`, `multimodal`

> Multimodal cancer prognosis integrates molecular and histopathological evidence, yet disagreement between modality-specific predictions remains poorly characterised. We present a conflict-aware neuro-symbolic framework to quantify patient-level disagreement, examine its biological associations, and assess constrained refinement. Twelve predefined cancer-related concepts guide interpretable representations of five molecular modalities, complemented by histopathology…

### 11. [LIMBO: LLM-Guided Interpretable Mechanism-Calibrated Bayesian Optimization](https://arxiv.org/abs/2612.06880)
**Mingyuan Hou, Qiaozhu Zhai, Wenkai Zhang, et al.**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.06880) · [pdf](https://arxiv.org/pdf/2612.06880)  ·  relevance 18
<br>matched: `llm`, `interpretab`

> LLM-assisted Bayesian optimization (BO) has shown promise for accelerating expensive black-box optimization by leveraging semantic and contextual knowledge that standard BO often ignores. Existing methods typically use LLMs to propose candidates, initialize the search, or provide preferences, but rarely validate or calibrate hypotheses against observations, potentially leaving hallucinated knowledge to undermine optimization performance and surrogate reliability. To address…

### 12. [PhysioBind: Multimodal Alignment and Generation of 3D Keypoints Sequence, IMU, EMG, and Text with Explainable AI Support](https://arxiv.org/abs/2612.07834)
**Md Shadman Aadeeb, Riasat Azim, Swakkhar Shatabda**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.07834) · [pdf](https://arxiv.org/pdf/2612.07834)  ·  relevance 18
<br>matched: `explainab`, `multimodal`

> Multimodal alignment and multimodal generation are two important technologies that are vastly used in the field of Artificial Intelligence (AI). Due to multimodal alignment, AI models are able to detect the similarity between two different modalities of data by transforming them into a similar format of the same dimension. Multimodal generation enables an AI model to generate one modality of data from another using this common format. In this research, 4 different modalities…


<sub>Generated 2026-12-08 02:58 UTC via the arXiv API.</sub>

---

## Archive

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
- [2026-10-07](digests/2026-10-07.md) — 12 papers

_…and 98 earlier digests in [`digests/`](digests/)._

---

<sub>Built by [Tong Chen](https://tongchen2010.github.io). MIT licensed. Paper
metadata © their authors, via arXiv.</sub>
