# Daily AI/ML arXiv Digest

An automated pipeline that, **every day**, pulls the newest papers from
[arXiv](https://arxiv.org/) across machine learning, computer vision, NLP, and
medical/neuro imaging, ranks them against a research-interest profile, and
publishes a dated digest. It runs entirely on GitHub Actions — no server, no
manual step.

**Latest digest: 2026-12-25** · browse the full archive below.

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

# arXiv AI/ML digest — 2026-12-25

_The 12 most relevant new papers across `cs.LG`, `cs.AI`, `cs.CV`, `cs.CL`, `eess.IV`, `q-bio.NC`, ranked against a neuro-AI interest profile. Auto-generated._

### 1. [Information-based Invariance, Equivariance, and Expressivity for Graph Neural Networks](https://arxiv.org/abs/2612.41026)
**Jasmin Mousavi, Bishwash KC, Kellen Sullivan, et al.**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.41026) · [pdf](https://arxiv.org/pdf/2612.41026)  ·  relevance 31
<br>matched: `graph neural network`, `graph neural`, `gnn`

> Graph Neural Networks (GNNs) leverage the topology of graphs to learn informative representations. It is known that the same information is often represented in nonisomorphic forms. In this paper, we postulate that GNNs should be invariant/equivariant and expressive with respect to these variations. We introduce the notions of invariance/equivariance of GNNs with respect to these variations and prove that current GNN architectures are not invariant/equivariant to these…

### 2. [DemenCare: Caregiver-Centric Metrics and Pilot Evaluation for Informal Dementia Caregiver Support](https://arxiv.org/abs/2612.41344)
**Tyler Morris, Carter Whitworth, Jennifer Martindale-Adams, et al.**  ·  `cs.CL`  ·  [abs](https://arxiv.org/abs/2612.41344) · [pdf](https://arxiv.org/pdf/2612.41344)  ·  relevance 30
<br>matched: `alzheimer`, `dementia`, `large language model`, `llm`, `retrieval-augmented`

> Informal caregivers of persons with Alzheimer's disease and related dementias often need timely, practical, and emotionally supportive guidance, yet existing large language model (LLM) evaluations for healthcare primarily emphasize clinical correctness, retrieval faithfulness, or general text quality. These criteria are necessary but insufficient for dementia caregiver support, where a response may be factually accurate while still being too abstract, emotionally…

### 3. [Detecting Alzheimer's Disease from Speech with Whisper: Dual Acoustic-Linguistic Analysis and Contextual Coherence via Full-Transcript Prompting](https://arxiv.org/abs/2612.40611)
**Jinpeng Li, Wei-Qiang Zhang**  ·  `eess.AS`  ·  [abs](https://arxiv.org/abs/2612.40611) · [pdf](https://arxiv.org/pdf/2612.40611)  ·  relevance 23
<br>matched: `alzheimer`, `neurodegenerative`

> Alzheimer's disease (AD), a progressive neurodegenerative disorder exhibiting accelerating prevalence in aging societies, necessitates innovative early detection methods to enable timely clinical interventions. This study presents a novel framework leveraging Whisper---a state-of-the-art multilingual speech recognition model---for comprehensive AD detection through dual acoustic-linguistic analysis and systematic transfer learning optimization. To overcome Whisper's…

### 4. [ORIGIN-0: Embracing Action-Centric Physical AI Pretraining](https://arxiv.org/abs/2612.40796)
**Zikang Zhou, Chantong Wang, Hongxin Chen, et al.**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.40796) · [pdf](https://arxiv.org/pdf/2612.40796)  ·  relevance 22
<br>matched: `representation learning`, `self-supervised`, `foundation model`, `transformer`, `large language model`, `llm`

> While multimodal large language models (MLLMs) have unlocked scaling in the digital world, the path toward physical intelligence remains fragmented across vision-language-action models, world-action models, and action-conditioned world models. Beneath this fragmentation lies a foundational question: what learning objective and architecture make Physical AI scalable? Just as language-centric next-token prediction underpins MLLMs, this research explores the same rationale for…

### 5. [Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning](https://arxiv.org/abs/2612.41432)
**Abdelrahman Elsayed, Ahmed Heakl, Abdelrahman Shaker, et al.**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.41432) · [pdf](https://arxiv.org/pdf/2612.41432)  ·  relevance 21
<br>matched: `transformer`, `large language model`, `llm`, `interpretab`

> Large language models (LLMs) can explain an algorithm far better than they can execute it themselves in text. Instead, we ask the LLM to write a single step of the algorithm into the weights of a block, and a looped transformer repeats the block as many times as the input needs. We call this looped weight-space programming. On Maze-Hard, a written transformer with 20K weights solves 100% of the test mazes, yet gradient descent on the same architecture solves 0%. Even with a…

### 6. [Clinically Motivated Frequency Constraints Improve Transformer-Based EEG Classification of Dementia](https://arxiv.org/abs/2612.40004)
**Bryce Ma, Taida Li**  ·  `eess.SP`  ·  [abs](https://arxiv.org/abs/2612.40004) · [pdf](https://arxiv.org/pdf/2612.40004)  ·  relevance 21
<br>matched: `dementia`, `transformer`

> Deep learning models for dementia detection using electroencephalography (EEG) typically rely on broadband signals, including frequency components that may be irrelevant to dementia detection. We hypothesized that restricting the input signal to certain frequency bands which have been established to link to dementia would improve the model's performance. We discovered that a simple preprocessing step, applying a 1--13 Hz bandpass filter covering the delta, theta, and alpha…

### 7. [Scalable Benchmarking of Large Language Model Errors of Omission in Longitudinal Electronic Health Records](https://arxiv.org/abs/2612.40628)
**Scott Fleming (Sprinter Health), Arjun Beniwal (SmarterDx), Shreyas Bhave (SmarterDx), et al.**  ·  `cs.CL`  ·  [abs](https://arxiv.org/abs/2612.40628) · [pdf](https://arxiv.org/pdf/2612.40628)  ·  relevance 21
<br>matched: `longitudinal`, `large language model`, `llm`

> When answering questions over longitudinal electronic health records (EHRs), large language models (LLMs) routinely commit errors of omission, leaving important patient history out of the response. These errors remain poorly measured because identifying them requires checking each response against the full patient record, which scales poorly and is expensive for clinicians. We developed BlindSpot, an automated, open-weight framework that generates synthetic EHR instructions…

### 8. [Chain-of-Thought Helps Multimodal LLMs See Through Degraded Images](https://arxiv.org/abs/2612.40152)
**Chaerin Kong, Nojun Kwak**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.40152) · [pdf](https://arxiv.org/pdf/2612.40152)  ·  relevance 21
<br>matched: `large language model`, `llm`, `multimodal`

> Chain-of-thought (CoT) reasoning has advanced the problem-solving capabilities of large language models, yet its benefits for multimodal models remain mixed, particularly in visual spatial reasoning. In this work, we show that image quality is a key factor in understanding this discrepancy. Across five benchmarks, nine image degradation types, three severity levels and seven multimodal large language models, CoT better preserves accuracy than direct responses under image…

### 9. [PlayForge: Test-Time Training of Multimodal Agents for End-to-End Game Creation](https://arxiv.org/abs/2612.40781)
**Zheng Zhang, Qi Chai, Yibo Gu, et al.**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.40781) · [pdf](https://arxiv.org/pdf/2612.40781)  ·  relevance 21
<br>matched: `large language model`, `llm`, `agent`, `multimodal`

> Large language model (LLM) agents have shown strong potential in automated game creation. However, existing methods mostly rely on prompt-driven multi-agent pipelines with frozen visual perception and fixed review orders, or static policies trained only before deployment. On an unseen game, even frontier coding loops struggle to locate brief visual bugs in long playtest videos without burning massive token budgets, and often break working features during blind multi-round…

### 10. [When Multi-Institutional Dataset Aggregation Masks Shortcut-like Behavior in Foundation Models for Medical Imaging](https://arxiv.org/abs/2612.40841)
**Elodie Germani, Fatima Zeineddine, Charbel Mourad, et al.**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.40841) · [pdf](https://arxiv.org/pdf/2612.40841)  ·  relevance 21
<br>matched: `foundation model`, `medical imaging`

> Foundation Models are increasingly used in medical imaging, yet their behavior under severe domain heterogeneity remains poorly understood. We study pretrained image encoders as feature extractors for mammography classification across ten datasets spanning diverse acquisition pipelines, populations, and geographic regions. Classifiers trained on aggregated heterogeneous data exhibit dataset-dependent failure modes, with substantial disparities in error rates, confidence, and…

### 11. [FOCAL: Decoupling Conflicting Objectives in LLM Domain Adaptation via Temporal Orthogonalization](https://arxiv.org/abs/2612.40641)
**Nitin Vetcha, Ashwin K M, Kai Wang, et al.**  ·  `cs.CL`  ·  [abs](https://arxiv.org/abs/2612.40641) · [pdf](https://arxiv.org/pdf/2612.40641)  ·  relevance 21
<br>matched: `large language model`, `llm`, `domain adaptation`

> Adapting large language models (LLMs) to specialized domains remains challenging because existing methods, particularly bi-level meta-learning, couple generalization and adaptation objectives into a single nested optimization. We identify that this coupling induces severe gradient interference under heterogeneous task distributions, forcing models into "compromise" solutions that fail to specialize. To resolve this structural bottleneck, we propose FOCAL (Foundation-Oriented…

### 12. [CADFlow: Evaluating Multimodal Agents on Productivity Tasks via Professional CAD Workflows](https://arxiv.org/abs/2612.41332)
**Yuchi Wang, Xinyu Fang, Rongyao Fang, et al.**  ·  `cs.CL`  ·  [abs](https://arxiv.org/abs/2612.41332) · [pdf](https://arxiv.org/pdf/2612.41332)  ·  relevance 21
<br>matched: `large language model`, `llm`, `agent`, `multimodal`

> Multimodal large language models are increasingly deployed as agents for professional work, making it essential to evaluate whether advances in their capabilities translate into reliable completion of workflows traditionally carried out by human experts. We study this question through computer-aided design (CAD), a representative productivity domain that demands visual-spatial reasoning and long-horizon tool use while providing explicit constraints for reliable evaluation.…


<sub>Generated 2026-12-25 19:19 UTC via the arXiv API.</sub>

---

## Archive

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
- [2026-10-27](digests/2026-10-27.md) — 12 papers
- [2026-10-26](digests/2026-10-26.md) — 12 papers
- [2026-10-25](digests/2026-10-25.md) — 12 papers
- [2026-10-24](digests/2026-10-24.md) — 12 papers

_…and 115 earlier digests in [`digests/`](digests/)._

---

<sub>Built by [Tong Chen](https://tongchen2010.github.io). MIT licensed. Paper
metadata © their authors, via arXiv.</sub>
