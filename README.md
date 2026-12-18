# Daily AI/ML arXiv Digest

An automated pipeline that, **every day**, pulls the newest papers from
[arXiv](https://arxiv.org/) across machine learning, computer vision, NLP, and
medical/neuro imaging, ranks them against a research-interest profile, and
publishes a dated digest. It runs entirely on GitHub Actions — no server, no
manual step.

**Latest digest: 2026-12-18** · browse the full archive below.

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

# arXiv AI/ML digest — 2026-12-18

_The 12 most relevant new papers across `cs.LG`, `cs.AI`, `cs.CV`, `cs.CL`, `eess.IV`, `q-bio.NC`, ranked against a neuro-AI interest profile. Auto-generated._

### 1. [A Modular Multi agent AI Explanation Framework and Causal Association Study for Risk Analysis of Alzheimer's Disease](https://arxiv.org/abs/2612.27684)
**Siyuan Chen, Fahad Mostafa**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.27684) · [pdf](https://arxiv.org/pdf/2612.27684)  ·  relevance 35
<br>matched: `alzheimer`, `dementia`, `agent`, `interpretab`, `explainab`

> Alzheimer disease (AD) is the leading cause of dementia worldwide and a major public health challenge. Machine learning (ML) can achieve strong predictive performance, but prediction alone does not distinguish clinical predictors from potentially modifiable factors. We developed ML models for AD classification, identified global and patient specific determinants using explainable artificial intelligence (XAI), evaluated lifestyle associations using double machine learning…

### 2. [Assessing Cross-Cohort Generalization of Medical Foundation Models for MRI-based Alzheimer's Disease Classification](https://arxiv.org/abs/2612.28298)
**Kaouther Mouheb, Gennady V. Roshchupkin, Racha Badreddine, et al.**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.28298) · [pdf](https://arxiv.org/pdf/2612.28298)  ·  relevance 32
<br>matched: `alzheimer`, `dementia`, `foundation model`

> Foundation models (FMs) are trained to learn generalizable features that can be adapted to downstream tasks with limited labeled data. However, their features may encode cohort-specific information that could bias downstream classifiers toward the cohort used for adaptation. We investigated whether the separability of the adaptation and target cohorts in the FM feature space is associated with cross-cohort performance in Alzheimer's disease (AD) classification. We used 3095…

### 3. [Comparing approaches to screening for cognitive impairment during sleep studies in the George B. Moody PhysioNet Challenge 2026](https://arxiv.org/abs/2612.29308)
**Xavier A Velez, Audrey Weigle, Qichen Li, et al.**  ·  `q-bio.QM`  ·  [abs](https://arxiv.org/abs/2612.29308) · [pdf](https://arxiv.org/pdf/2612.29308)  ·  relevance 28
<br>matched: `alzheimer`, `dementia`, `cortical`, `representation learning`, `foundation model`, `large language model`

> Sleep disturbances are associated with early neurodegeneration, and polysomnography (PSG) captures electrocortical, motor, autonomic, and respiratory physiology that may contain biomarkers of cognitive decline. The George B. Moody PhysioNet Challenge 2026 asked teams to predict mild cognitive impairment, Alzheimer's disease, or dementia one to six years after a clinical PSG. Submissions were evaluated using age-conditioned AUROC (AC-AUROC) on data from a held-out…

### 4. [Noise Effects on CNN, Transformer, and MambaOut Architectures in Brain MRI Classification](https://arxiv.org/abs/2612.27562)
**Mohammad Hosseini, Seyed Hossein Hosseini DolatAbadi, Ahmad Reza Naghsh-Nilchi**  ·  `eess.IV`  ·  [abs](https://arxiv.org/abs/2612.27562) · [pdf](https://arxiv.org/pdf/2612.27562)  ·  relevance 27
<br>matched: `brain mri`, `transformer`, `mamba`

> A key aspect of computer-aided diagnosis is the classification of brain tumors based on magnetic resonance imaging (MRI); however, the presence of noise in the images can cause deep learning models, despite their high accuracy, to experience a significant drop in performance. In this study, a systematic analysis for the multi-class classification of brain tumors was conducted using the BDNeuro-MRI dataset, evaluating four deep learning architectures: ResNet50, DenseNet161,…

### 5. [CARDIO: An Echocardiography Foundation Model through Decoupled Self-supervised Learning of Cardiac Structure and Motion](https://arxiv.org/abs/2612.29373)
**Xiyuan Wei, Siqi Guo, Fahim Ahmed Zaman, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.29373) · [pdf](https://arxiv.org/pdf/2612.29373)  ·  relevance 25
<br>matched: `representation learning`, `self-supervised`, `foundation model`

> Echocardiography is central to assessing cardiac structure and function. Large collections of clinical echocardiograms enable the development of foundation models through self-supervised learning. However, learning representations that capture both clinically meaningful structural features and myocardial motion remains challenging because these complementary aspects require modeling distinct spatial and temporal patterns. We introduce CARDIO, an echocardiography foundation…

### 6. [Leveraging Similar Patient Context from Longitudinal EHRs to Enhance LLM Clinical Prediction](https://arxiv.org/abs/2612.27409)
**Zijian Xu, Hongyu Chen, Qi Xu, et al.**  ·  `cs.CL`  ·  [abs](https://arxiv.org/abs/2612.27409) · [pdf](https://arxiv.org/pdf/2612.27409)  ·  relevance 24
<br>matched: `foundation model`, `longitudinal`, `large language model`, `llm`

> Large language models (LLMs) can analyze textualized longitudinal electronic health records (EHRs), but their predictions are sensitive to the information provided as context. We investigated whether retrieving clinically relevant historical patients provides high quality, patient-specific context that improves clinical prediction. Using MIMIC-IV v2.2, we evaluated prolonged hospital length of stay of seven days or longer (LongLOS) and intensive care unit transfer after a…

### 7. [$M^3$-DETECT: Black-Box Auditing of Benchmark Contamination in Medical Multimodal Large Language Models](https://arxiv.org/abs/2612.28670)
**Yuezhe Yang, Xingbo Dong, Hao Wang, et al.**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.28670) · [pdf](https://arxiv.org/pdf/2612.28670)  ·  relevance 21
<br>matched: `large language model`, `llm`, `multimodal`

> Benchmark contamination can overstate the performance of medical multimodal large language models (MLLMs), yet independent evaluators rarely have access to model internals or training corpora. Generated reports alone are difficult to interpret because radiology templates, prompt sensitivity, and language familiarity can all resemble training-data reuse. We present $M^3$-DETECT, a black-box audit that uses only generated responses and organizes the analysis into three layers.…

### 8. [AutoGGO: LLM-Driven Auto Discovery of Guidance Graph for Lifelong Multi-Agent Path Finding](https://arxiv.org/abs/2612.27881)
**Yulun Zhang, Yimin Tang, Erdem B{\i}y{\i}k, et al.**  ·  `cs.MA`  ·  [abs](https://arxiv.org/abs/2612.27881) · [pdf](https://arxiv.org/pdf/2612.27881)  ·  relevance 21
<br>matched: `large language model`, `llm`, `agent`, `explainab`

> Multi-Agent Path Finding (MAPF) seeks collision-free paths from agents' starts to their goals. Lifelong MAPF (LMAPF) continuously assigns agents new goals upon reaching their current ones. Prior work shows that optimizing a \emph{guidance graph} can mitigate congestion and improve throughput, measured in goals reached per timestep. A guidance graph is a directed weighted graph encoding moves in both directions and waits, with edge weights specifying action costs. Existing…

### 9. [TimeCheck: What Really Improves Video Temporal Grounding in Multimodal LLMs?](https://arxiv.org/abs/2612.27970)
**Ali Asgarov, Adhitya Srinivasan, Hani Alomari, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.27970) · [pdf](https://arxiv.org/pdf/2612.27970)  ·  relevance 21
<br>matched: `large language model`, `llm`, `multimodal`

> Video temporal grounding (VTG) asks a model to find the video moment that a text query describes. Recent methods based on multimodal large language models (MLLMs) report improvements, but often together with new training data, inputs, or base models, so it is unclear what produces a gain. We present TimeCheck, a systematic study that fixes one base model (Qwen3-VL-8B), its training data, and its input, and varies one training-time or test-time method at a time on three…

### 10. [Enhancing 3D Medical MLLM via Reverse Chain-of-Thought Reasoning](https://arxiv.org/abs/2612.28370)
**Weiwei Cao, Jianqin Liu, Shiyuan Ma, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.28370) · [pdf](https://arxiv.org/pdf/2612.28370)  ·  relevance 21
<br>matched: `transformer`, `large language model`, `llm`, `medical imaging`, `multimodal`

> Reasoning multimodal large language models (MLLMs) excel in general domains, but extending this success to 3D medical imaging remains challenging. Most existing medical MLLMs typically following a forward reasoning paradigm that progresses from image observations to sign detection and finally to disease identification. However, in 3D medical images where diagnostic-related signals are sparse and subtle, sign detection is often as difficult as recognizing disease semantics…

### 11. [When the target is still in the input: how added corruptions change what masked pretraining learns in medical imaging](https://arxiv.org/abs/2612.29120)
**Tirthajit Baruah, Punit Rathore**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.29120) · [pdf](https://arxiv.org/pdf/2612.29120)  ·  relevance 20
<br>matched: `self-supervised`, `transformer`, `medical imaging`, `segmentation`

> Self-supervised pretraining for medical images often restores patches damaged by multiple corruptions simultaneously, such as masking, noise, and rotation, on the assumption that each corruption teaches something useful. In our initial experiments, which varied corruption strengths, how corruptions are combined, and auxiliary objectives, no combination reliably improved on its best component. To understand why, we study the simplest composite case in a controlled setup…

### 12. [A Unified Framework for Automated Report Generation from Multi-Sequence Fetal Brain MRI](https://arxiv.org/abs/2612.27888)
**Xuguang Bai, Hongjia Yang, Zhonghan Wang, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.27888) · [pdf](https://arxiv.org/pdf/2612.27888)  ·  relevance 20
<br>matched: `neuroimaging`, `brain mri`

> Fetal magnetic resonance imaging (MRI) complements prenatal ultrasound in assessing fetal brain abnormalities and obstetric conditions. However, reviewing images across multiple sequences and planes is time-consuming, and radiologists specializing in fetal MRI are scarce. Automated report generation could reduce radiologists' workload but remains largely unexplored in fetal MRI. To fill this gap, we propose FetalRep, a unified two-stage framework for multi-sequence fetal…


<sub>Generated 2026-12-18 18:06 UTC via the arXiv API.</sub>

---

## Archive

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
- [2026-10-19](digests/2026-10-19.md) — 12 papers
- [2026-10-18](digests/2026-10-18.md) — 12 papers
- [2026-10-17](digests/2026-10-17.md) — 12 papers

_…and 108 earlier digests in [`digests/`](digests/)._

---

<sub>Built by [Tong Chen](https://tongchen2010.github.io). MIT licensed. Paper
metadata © their authors, via arXiv.</sub>
