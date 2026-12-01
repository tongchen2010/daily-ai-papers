# Daily AI/ML arXiv Digest

An automated pipeline that, **every day**, pulls the newest papers from
[arXiv](https://arxiv.org/) across machine learning, computer vision, NLP, and
medical/neuro imaging, ranks them against a research-interest profile, and
publishes a dated digest. It runs entirely on GitHub Actions — no server, no
manual step.

**Latest digest: 2026-12-01** · browse the full archive below.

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

# arXiv AI/ML digest — 2026-12-01

_The 12 most relevant new papers across `cs.LG`, `cs.AI`, `cs.CV`, `cs.CL`, `eess.IV`, `q-bio.NC`, ranked against a neuro-AI interest profile. Auto-generated._

### 1. [HINT-AD: Hierarchical and Interpretable Transformer for Speech-Based Alzheimer's Disease Staging and Marker Discovery](https://arxiv.org/abs/2611.36884)
**Yang Han, Jacqueline CK Lam, Victor OK Li, et al.**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2611.36884) · [pdf](https://arxiv.org/pdf/2611.36884)  ·  relevance 41
<br>matched: `alzheimer`, `neuroimaging`, `longitudinal`, `transformer`, `interpretab`

> Speech-based studies of cognitive impairment often distinguish patients from cognitively normal controls. We study cross-sectional staging within mild cognitive impairment (MCI): can a picture description distinguish an early MCI (eMCI) label from a late MCI (lMCI) label at the same assessment? HINT-AD uses marker-specific queries to retrieve acoustic evidence and transcript spans. Four successive stages carry phonological, syntactic, semantic, and cognitive-linguistic…

### 2. [Benchmarking EEG Foundation Models for Decoding Alzheimer's Disease-Relevant Neural Dynamics](https://arxiv.org/abs/2611.36759)
**Konstantinos Barmpas, Na Lee, Yannis Panagakis, et al.**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2611.36759) · [pdf](https://arxiv.org/pdf/2611.36759)  ·  relevance 32
<br>matched: `alzheimer`, `foundation model`, `disease progression`

> Early detection and measurement of Alzheimer's disease (AD) has the potential to delay disease progression, yet existing fluid-based and imaging diagnostic and monitoring approaches are often costly and typically used only after clinical symptoms appear. Electroencephalography (EEG) offers a low-cost, non-invasive and portable alternative, but substantial inter-subject variability has limited its potential as a practical screening tool. EEG foundation models (EEG-FMs),…

### 3. [Multifidelity Graph Neural Networks for 3D Flow Prediction in Aircraft Design Optimization](https://arxiv.org/abs/2611.36651)
**Mark Sperry, Dean E. Bryson, John T. Hwang**  ·  `cs.CE`  ·  [abs](https://arxiv.org/abs/2611.36651) · [pdf](https://arxiv.org/pdf/2611.36651)  ·  relevance 31
<br>matched: `graph neural network`, `graph neural`, `gnn`

> A major bottleneck in high-fidelity, adjoint-based aircraft multidisciplinary design optimization (MDO) is the cost of repeatedly evaluating computational fluid dynamics (CFD) models. Modern scientific machine learning models for aerodynamics are computationally efficient, but often focus on 2D prediction, are single-fidelity, or are not considered for use in gradient-based optimization. We present a multifidelity graph neural network (GNN) method for 3D flow prediction and…

### 4. [ADD-Net+: A Leakage-Free and Explainable Deep Learning Framework for Alzheimer's Disease Staging from MRI](https://arxiv.org/abs/2611.35032)
**Timothy Oluwapelumi Adeyemi**  ·  `eess.IV`  ·  [abs](https://arxiv.org/abs/2611.35032) · [pdf](https://arxiv.org/pdf/2611.35032)  ·  relevance 30
<br>matched: `alzheimer`, `interpretab`, `explainab`

> Alzheimer's disease (AD) staging from MRI is often benchmarked against ADD-Net, whose evaluation protocol applies SMOTETomek resampling before train/validation/test partitioning. This ordering creates a risk of information leakage across splits that may lead to optimistic estimates of model generalisation. We introduce ADD-Net+, a leakage-free, attention-enhanced, explainable convolutional framework that enforces stratified partitioning before any resampling, embeds…

### 5. [Explaining Without Forgetting: Bridging Off-the-Shelf Detectors with a Multimodal LLM for Explainable Deepfake Detection](https://arxiv.org/abs/2611.35875)
**Evlampios Apostolidis, Dimitrios Kaltsios, Vasileios Mezaris**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2611.35875) · [pdf](https://arxiv.org/pdf/2611.35875)  ·  relevance 30
<br>matched: `large language model`, `llm`, `explainab`, `multimodal`

> State-of-the-art deepfake detectors can be highly accurate but operate as black boxes, and their decisions are typically explained through saliency maps that show where a detector focuses but not why, leaving the interpretation to human experts. To explain decisions in natural language while retaining the forensic capability of such detectors, we propose EwF (Explaining without Forgetting), a detector-agnostic framework in which a frozen, off-the-shelf deepfake detector acts…

### 6. [J3PA: A Predictive Approach to Self-Supervised 3D Representation Learning on Point Clouds](https://arxiv.org/abs/2611.35165)
**Pauline N\"asslander, Willem Verbeke, Adam Lilja, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2611.35165) · [pdf](https://arxiv.org/pdf/2611.35165)  ·  relevance 29
<br>matched: `representation learning`, `self-supervised`, `foundation model`, `transformer`

> Learning versatile representations from unlabelled LiDAR point clouds is crucial for systems that perceive and interact with physical environments. While joint-embedding predictive architectures (JEPAs) have had great success in images and video, prior work on self-supervised learning (SSL) for point clouds has largely focused on invariance-based methods. We address positional information leakage when adapting JEPA for point clouds and introduce a sparse deformable attention…

### 7. [Neuro-Duo-MIL: A Dual-Branch DINOv3 Framework for Leakage-Aware Alzheimer's Disease Classification Using 2D MRI and Clinical Data](https://arxiv.org/abs/2611.37692)
**Rafiul Arefeen Islam, Rihila Sumayya, Adib Ahmed, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2611.37692) · [pdf](https://arxiv.org/pdf/2611.37692)  ·  relevance 26
<br>matched: `alzheimer`, `neurodegenerative`, `multimodal`

> Alzheimer's Disease (AD) is one of the most challenging neurodegenerative disorders to diagnose early. Most automated methods rely on a single modality, or on full 3D MRI volumes whose computational cost limits large-scale deployment. We present a subject-level multimodal framework combining axial and coronal 2D MRI slices with clinical and cognitive data. Two separate DINOv3 branches extract features from both views, while multi-instance learning and attention mechanisms…

### 8. [Reducing Hallucinations in Multimodal LLMs with Modality-Aware Sparse Autoencoders](https://arxiv.org/abs/2611.36866)
**Zhongyuan Liang, Thomas Hartvigsen, Irene Y. Chen, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2611.36866) · [pdf](https://arxiv.org/pdf/2611.36866)  ·  relevance 24
<br>matched: `large language model`, `llm`, `interpretab`, `multimodal`

> Multimodal large language models (MLLMs) often hallucinate visual content absent from input images. Preference optimization is a common post-training approach to mitigate hallucinations, but existing preference signals often rely on LLM judges that can favor linguistic style over visual grounding. We thus introduce Modality-Aware Sparse Autoencoders (MA-SAE), an SAE architecture that separates vision-specific, text-specific, and cross-modal features to provide a visual…

### 9. [MMPact: Autonomous Multimodal Context Compaction for LLM Agents](https://arxiv.org/abs/2611.36644)
**Feng Luo, Yang Zhang, Yujian Liu, et al.**  ·  `cs.CL`  ·  [abs](https://arxiv.org/abs/2611.36644) · [pdf](https://arxiv.org/pdf/2611.36644)  ·  relevance 24
<br>matched: `llm`, `agent`, `multimodal`

> LLM agents rely on context compaction to condense accumulating interaction trajectories into concise summaries for continued task execution within context limits. For multimodal agents, however, text-only summaries may discard visual details that are difficult to describe or whose relevance to follow-up tasks is not yet known. Retaining images with text can preserve these details, but requires deciding which images to retain and how to compress them within a limited token…

### 10. [Agree to Disagree: Multimodal Autonomous Negotiation and Calibration for Entity Representation Learning](https://arxiv.org/abs/2611.36986)
**Chenyi Xiong, Yan Zhang, Yueluan Huang, et al.**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2611.36986) · [pdf](https://arxiv.org/pdf/2611.36986)  ·  relevance 23
<br>matched: `representation learning`, `agent`, `multimodal`

> Learning high-quality multimodal entity representations is essential for advancing reasoning tasks such as multimodal knowledge graph completion (MMKGC). However, rigid alignment in existing fusion strategies can bias representations toward a dominant anchor modality, weakening fine-grained complementary cues and propagating noisy signals into relational reasoning. To address these limitations, we propose MANoR, a Multimodal Autonomous Negotiation framework for calibrated…

### 11. [RadContour: Can Frozen Multimodal LLMs Segment 3D Medical Images?](https://arxiv.org/abs/2611.36109)
**Abdullah Hamdi, Carlos Hinojosa**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2611.36109) · [pdf](https://arxiv.org/pdf/2611.36109)  ·  relevance 23
<br>matched: `large language model`, `llm`, `segmentation`, `multimodal`

> Segmenting anatomies and pathologies in 3D medical images underpins diagnosis, treatment planning, and disease monitoring. Yet dense 3D labels are among the scarcest data in medicine, and segmentation models trained on them generalize poorly beyond their training distribution. General-purpose Multimodal Large Language Models (MLLMs) are not trained to segment volumes, but they already know much of the anatomy and radiology a clinician describes in words. We present…

### 12. [How Well Do Clinical Foundation Models Leverage Structured Health Data and Waveforms?](https://arxiv.org/abs/2611.36621)
**Megha Thukral, Yusuf Ali, Harish Haresamudram, et al.**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2611.36621) · [pdf](https://arxiv.org/pdf/2611.36621)  ·  relevance 22
<br>matched: `foundation model`, `large language model`, `llm`, `medical imaging`, `multimodal`

> Multimodal Medical Large Language Models (MedLLMs) are increasingly being explored in various healthcare settings. So far, existing efforts have predominantly focused on integrating structured electronic health records (EHR) with medical imaging and text data. However, relatively little is known about the capability of such models to jointly leverage paired EHR data and physiological waveforms. This is particularly important given the broad real-world usage and availability…


<sub>Generated 2026-12-01 03:50 UTC via the arXiv API.</sub>

---

## Archive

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
- [2026-10-01](digests/2026-10-01.md) — 12 papers
- [2026-09-30](digests/2026-09-30.md) — 12 papers

_…and 92 earlier digests in [`digests/`](digests/)._

---

<sub>Built by [Tong Chen](https://tongchen2010.github.io). MIT licensed. Paper
metadata © their authors, via arXiv.</sub>
