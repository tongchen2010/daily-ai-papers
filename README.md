# Daily AI/ML arXiv Digest

An automated pipeline that, **every day**, pulls the newest papers from
[arXiv](https://arxiv.org/) across machine learning, computer vision, NLP, and
medical/neuro imaging, ranks them against a research-interest profile, and
publishes a dated digest. It runs entirely on GitHub Actions — no server, no
manual step.

**Latest digest: 2026-12-06** · browse the full archive below.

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

# arXiv AI/ML digest — 2026-12-06

_The 12 most relevant new papers across `cs.LG`, `cs.AI`, `cs.CV`, `cs.CL`, `eess.IV`, `q-bio.NC`, ranked against a neuro-AI interest profile. Auto-generated._

### 1. [Multilingual classification across the Alzheimer's disease continuum comparing linguistic features with fine-tuned language models](https://arxiv.org/abs/2612.06063v1)
**Yonghua Huang, Ercong Nie, Hong Jiang, et al.**  ·  `cs.CL`  ·  [abs](https://arxiv.org/abs/2612.06063v1) · [pdf](https://arxiv.org/pdf/2612.06063v1)  ·  relevance 21
<br>matched: `alzheimer`, `llm`

> Speech and language provide scalable, non-invasive signals of cognitive change across the Alzheimer's disease (AD) continuum, but how such information is best represented computationally in multilingual settings remains unclear. We pooled 1,019 picture-description transcripts in English, Chinese, and Greek and compared three approaches for three-group classification of healthy controls (HC), mild cognitive impairment (MCI), and probable AD (pAD): a feature-based…

### 2. [RADIANT: Unpaired 3D MRI Supervision for X-Ray Representation Learning](https://arxiv.org/abs/2612.05990v1)
**Anna Curto-Vilalta, Amna Gillani, Rüdiger von Eisenhart-Rothe, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.05990v1) · [pdf](https://arxiv.org/pdf/2612.05990v1)  ·  relevance 21
<br>matched: `representation learning`, `self-supervised`, `foundation model`, `segmentation`

> X-rays compress three-dimensional anatomy into two-dimensional projections, limiting available structural information. We investigate whether unpaired 3D MRI can supervise a 2D X-ray encoder despite appearance and dimensionality differences. We introduce RADIANT, a cross-modal pretraining framework with a projection bridge that learns multiple depth-attended 2D feature projections from MRI volumes and aligns them with X-rays using anatomy-conditioned prototype banks,…

### 3. [PlanSimArt: Image-Grounded Structural Planning with a Multimodal Large Language Model for Simulation-Ready Articulated Asset Generation](https://arxiv.org/abs/2612.06124v1)
**Xiaoye Wang, Yang Miao, Runyi Yang, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.06124v1) · [pdf](https://arxiv.org/pdf/2612.06124v1)  ·  relevance 18
<br>matched: `large language model`, `multimodal`

> Simulation-ready articulated assets require more than visible surfaces: part decomposition, kinematic structure, and physical properties must all be inferred from a single partial view. We observe that an object's structure can be specified far more coarsely than its geometry, and propose PlanSimArt, which first plans an articulated object and then decodes its geometry under that plan. A multimodal large language model produces an explicit structural plan, comprising part…

### 4. [EVA-Reason: Learning Adaptive Evidence Acquisition for Neuroimaging Reasoning](https://arxiv.org/abs/2612.06066v1)
**Mohammad H. Abbasi, Gustavo Chau Loo Kung, Ehsan Adeli**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.06066v1) · [pdf](https://arxiv.org/pdf/2612.06066v1)  ·  relevance 18
<br>matched: `neuroimaging`, `multimodal`

> Strong multimodal models often struggle to answer difficult neuroimaging questions directly from MRI. We show that these failures are not simply explained by a lack of predictive signal: on the same controlled task, an end-to-end CNN reaches 0.962 balanced accuracy and a Qwen2.5-VL post-projector linear probe reaches 0.897, while direct generation is at chance (0.333) and rises only to 0.743 after language-side fine-tuning. We then evaluate nine frontier and open-weight…

### 5. [CADAgentBench: Benchmarking LLM Agents on End-to-End Mechanical Engineering Workflows](https://arxiv.org/abs/2612.06015v1)
**Jiale Liu, Guanguan Ke, Shaokun Zhang, et al.**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.06015v1) · [pdf](https://arxiv.org/pdf/2612.06015v1)  ·  relevance 18
<br>matched: `large language model`, `llm`, `agent`

> Large language model (LLM) agents show strong promise for automating mechanical part development, from reading drawings and standards to computer-aided design and physics simulation. However, existing benchmarks remain fragmented, mostly testing single-turn shape generation without structural physics or relying on model-based judges. We introduce CADAgentBench, an agentic benchmark for end-to-end mechanical engineering workflows across closed-ended reconstruction and…

### 6. [MedLean: A Modest Step Toward Reviving Formal Medical Verification as a Safety World Model in the Era of MLLMs](https://arxiv.org/abs/2612.06157v1)
**Zhihao Tang, Chao Li, Jun Zhao**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.06157v1) · [pdf](https://arxiv.org/pdf/2612.06157v1)  ·  relevance 15
<br>matched: `large language model`, `llm`, `multimodal`

> Formal medical verification encodes clinical guidelines into mathematical logic to audit care plans, yet traditional tools stalled under heavy coding burdens, manual record extraction, and opaque outputs. Conversely, multimodal and large language models (MLLMs and LLMs) excel at clinical text processing but still release contraindicated therapies under missing tests and omit mandatory clinical duties. We investigate whether formal medical verification can be revived…

### 7. [RSPrune: Removal-Sensitivity-Guided Visual Token Pruning for Ultra-High-Resolution Remote Sensing MLLMs](https://arxiv.org/abs/2612.06109v1)
**Sihang Zhao, Chengjie Jiang, Jing Li, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.06109v1) · [pdf](https://arxiv.org/pdf/2612.06109v1)  ·  relevance 15
<br>matched: `large language model`, `llm`, `multimodal`

> Processing ultra-high-resolution remote sensing images with multimodal large language models incurs substantial computational overhead due to long visual token sequences. Existing pruning methods typically remove visual tokens after the vision encoder, reducing the cost of downstream reasoning while leaving the visual encoding stage intact. Pruning at an intermediate vision encoder layer could further reduce this cost, but removing tokens at this stage may disrupt subsequent…

### 8. [Foundation Model-Enhanced Reliability-Aware Hierarchical Multiple Instance Learning for Lung Ultrasound Diagnosis](https://arxiv.org/abs/2612.06082v1)
**Jin Yang, Benjamin Tran, Jing Wang, et al.**  ·  `eess.IV`  ·  [abs](https://arxiv.org/abs/2612.06082v1) · [pdf](https://arxiv.org/pdf/2612.06082v1)  ·  relevance 14
<br>matched: `foundation model`, `transformer`, `interpretab`

> Lung ultrasound (LUS) has considerable potential for assessing pulmonary abnormalities and diagnosing lung diseases. However, automated patient-level LUS diagnosis remains challenging because clinical examinations involve variable numbers of video clips acquired from different anatomical regions, each containing temporally ordered frames with varying diagnostic relevance and representation reliability. Existing approaches often fail to capture this hierarchical…

### 9. [Multi-View Representation Learning for Regional Opportunity Spaces and Industrial Path Development](https://arxiv.org/abs/2612.06239v1)
**Philipp Stark, Alexandros Sopasakis, Ola Hall, et al.**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.06239v1) · [pdf](https://arxiv.org/pdf/2612.06239v1)  ·  relevance 12
<br>matched: `representation learning`

> Regional opportunities for industrial development arise when local conditions favor particular economic activities. These conditions depend in part on a region's existing industry profile and on the economic relationships among its activities. Heterogeneous data sources on mobility, production, and firm ownership provide complementary evidence about this underlying industrial structure. We therefore develop a multi-view representation-learning framework for industries that…

### 10. [Scaling Laws for End-to-End LeVJEPA Pretraining: Compute- and Data-Efficient Representation Learning](https://arxiv.org/abs/2612.06223v1)
**Andy Zeyi Liu, Haoran Sun, Yagiz Devre, et al.**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.06223v1) · [pdf](https://arxiv.org/pdf/2612.06223v1)  ·  relevance 12
<br>matched: `representation learning`

> The Joint-Embedding Predictive Architecture (JEPA) is a new paradigm of machine learning that learns and predicts in representation space rather than input space, and has thus received wide interest due to its promise in vision and robotics. However, until now, there has been no systematic study of how JEPA pretraining scales. In this work, we study a video JEPA model, LeVJEPA, and derive its scaling laws for encoders of 5.5M--1.01B parameters pretrained on approximately…

### 11. [On the use and limitations of large language models in historical scholarship](https://arxiv.org/abs/2612.06215v1)
**Holle Meding, Aurel Daugs**  ·  `cs.CL`  ·  [abs](https://arxiv.org/abs/2612.06215v1) · [pdf](https://arxiv.org/pdf/2612.06215v1)  ·  relevance 12
<br>matched: `large language model`, `llm`

> The integration of LLMs into historical research raises methodological and epistemological challenges. This analysis addresses five key issues: (1) hallucinations, (2) chrono-insensitivity, (3) informational presentism and Anglocentrism, (4) human alignment and content moderation, and (5) opacity. Against this backdrop, we demonstrate the potential of LLMs for Named Entity Recognition (NER) through a case study of GDR memory discourse and advocate a critical, use-specific…

### 12. [StageGate-RSI: Stage-Decoupled Attribution and Statistically Gated Recursive Self-Improvement for Agentic Vulnerability Discovery](https://arxiv.org/abs/2612.06134v1)
**Jingyang Lu, Jingwei Zhang, Jialin Yu, et al.**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.06134v1) · [pdf](https://arxiv.org/pdf/2612.06134v1)  ·  relevance 12
<br>matched: `large language model`, `llm`, `agent`

> Autonomous vulnerability discovery agents powered by large language models (LLMs) hold promise for auditing production codebases, yet enabling them to recursively self-improve (RSI) from their own execution trajectories faces three obstacles: (i) historical benchmark contamination that leaks ground-truth labels or inverts pre/post-fix polarity; (ii) a post-fix specificity collapse, where end-to-end agents achieve high pre-fix recall (74.84%-76.96%) but near-random post-fix…


<sub>Generated 2026-12-06 21:16 UTC via the arXiv API.</sub>

---

## Archive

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
- [2026-10-06](digests/2026-10-06.md) — 12 papers

_…and 97 earlier digests in [`digests/`](digests/)._

---

<sub>Built by [Tong Chen](https://tongchen2010.github.io). MIT licensed. Paper
metadata © their authors, via arXiv.</sub>
