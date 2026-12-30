# Daily AI/ML arXiv Digest

An automated pipeline that, **every day**, pulls the newest papers from
[arXiv](https://arxiv.org/) across machine learning, computer vision, NLP, and
medical/neuro imaging, ranks them against a research-interest profile, and
publishes a dated digest. It runs entirely on GitHub Actions — no server, no
manual step.

**Latest digest: 2026-12-30** · browse the full archive below.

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

# arXiv AI/ML digest — 2026-12-30

_The 12 most relevant new papers across `cs.LG`, `cs.AI`, `cs.CV`, `cs.CL`, `eess.IV`, `q-bio.NC`, ranked against a neuro-AI interest profile. Auto-generated._

### 1. [Structural-Content Decoupled Graph Neural Network for Efficient Web Agent World Modeling](https://arxiv.org/abs/2612.46670)
**Jiayuan Zhang, Zhangcheng Wang, Kaiquan Chen, et al.**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.46670) · [pdf](https://arxiv.org/pdf/2612.46670)  ·  relevance 43
<br>matched: `graph neural network`, `graph neural`, `gnn`, `large language model`, `llm`, `agent`

> A world model-based web agent enhances its action policy by anticipating action-induced webpage state changes. Recent large language model (LLM)-based world models adopt autoregressive generation to forecast webpage variations, incurring heavy per-action latency that limits multi-candidate lookahead during web interaction. We observe that scoring an action often depends more on which Document Object Model (DOM) elements it will change or remove than on the exact content of…

### 2. [Global Virtual Node-Enhanced Graph Neural Networks for AC Power Flow Prediction](https://arxiv.org/abs/2612.45963)
**Jen-Hao Teng, Kuan-Yu Lin**  ·  `eess.SY`  ·  [abs](https://arxiv.org/abs/2612.45963) · [pdf](https://arxiv.org/pdf/2612.45963)  ·  relevance 31
<br>matched: `graph neural network`, `graph neural`, `gnn`

> The inverse AC power flow (PF) Jacobian is generally dense, indicating that power injections can influence voltage states beyond the finite receptive field of local graph neural networks (GNNs). For operating scenarios with identical local inputs but different reference voltages, a conditional lower bound on the mean absolute prediction error is derived. This paper proposes a global virtual node (GVN)-enhanced GNN framework that integrates edge-aware local message passing…

### 3. [ST-BiT: Spatio-Temporal Bipartite Transformer Network for Interaction-Preserving EEG-Based Dementia Subtyping](https://arxiv.org/abs/2612.46307)
**Siddhant Ujjain, Vaibhav Kagathara, Pooja Singh, et al.**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.46307) · [pdf](https://arxiv.org/pdf/2612.46307)  ·  relevance 25
<br>matched: `dementia`, `gnn`, `transformer`

> EEG-based dementia classification often degrades under clinically realistic subject-wise evaluation due to non-stationarity and large inter-subject variability. A key modeling limitation is relation compression: many EEG-GNN pipelines encode functional connectivity as scalar edge weights and blur interaction structure during message passing, while models may also exploit subject-specific cues. We propose ST-BiT, a Spatio-Temporal Bipartite Transformer that represents…

### 4. [Bio-MATR: Rhythm-Aware Spectral Encoding and Sensitivity-Guided Reconstruction for EEG Representation Learning](https://arxiv.org/abs/2612.46472)
**Xinyuan Hu, Liang Zhang, Han Zhang, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.46472) · [pdf](https://arxiv.org/pdf/2612.46472)  ·  relevance 23
<br>matched: `alzheimer`, `dementia`, `representation learning`

> Electroencephalography abnormalities can manifest as transient waveform changes or sustained rhythmic alterations, requiring representations that capture both temporal morphology and spectral structure. Auxiliary reconstruction can help preserve this information, but pointwise errors do not distinguish perturbations according to their effects on temporal and spectral statistics. We propose Bio-MATR, a Bio-rhythmic Masked Attention and Temporal Reconstruction framework that…

### 5. [From Segmentation to Downstream Tasks: Agentic 3D Segmentation, Refinement, and Application in 3D Slicer](https://arxiv.org/abs/2612.45585)
**Letian Ai, Aravindan Kolandaivelu, Junichi Tokuda, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.45585) · [pdf](https://arxiv.org/pdf/2612.45585)  ·  relevance 22
<br>matched: `large language model`, `llm`, `agent`, `medical imaging`, `segmentation`

> Biomedical imaging tasks, ranging from anatomical modeling to surgical planning, often require accurate 3D segmentations tailored to their specific objectives. Existing segmentation agents primarily focus on mask generation and provide limited support for combining task-specific refinement with downstream operations. We present SlicerAgentKit, an open-source toolkit that enables large language model (LLM) agents to perform 3D segmentation, refinement, and downstream tasks…

### 6. [EduGrade-All: Diagnosing Multimodal LLMs at Knowledge-Point Granularity on Authentic K-12 Student Work](https://arxiv.org/abs/2612.46072)
**Siyu Zhang, Hehao Qin, Rui Su, et al.**  ·  `cs.CL`  ·  [abs](https://arxiv.org/abs/2612.46072) · [pdf](https://arxiv.org/pdf/2612.46072)  ·  relevance 21
<br>matched: `large language model`, `llm`, `multimodal`

> Multimodal Large Language Models (MLLMs) have achieved rapid progress across vision-language domains and are increasingly adopted for real-world applications such as automated schoolwork grading. Authentic homework grading demands end-to-end visual perception, answer-region grounding, problem solving, error verification, and -- above all -- mastery of underlying knowledge points. However, MLLMs have not been thoroughly examined on real grading tasks, leaving unclear how…

### 7. [ENS-LLM-IDS: Ensembles of Large Language Models for Network Intrusion Detection](https://arxiv.org/abs/2612.45647)
**Mustafa Abdallah**  ·  `cs.CR`  ·  [abs](https://arxiv.org/abs/2612.45647) · [pdf](https://arxiv.org/pdf/2612.45647)  ·  relevance 18
<br>matched: `large language model`, `llm`

> Network attacks continue to grow in number and complexity, which calls for accurate and adaptable intrusion detection. Large language models (LLMs) can classify network flows from a short prompt and need little or no training data. However, the performance of a single LLM varies strongly with the model, the prompting mode and the chosen examples. In this work, we study whether ensemble learning can overcome this limitation. We therefore develop ENS-LLM-IDS, a framework that…

### 8. [HistBound: Checking and Enforcing Authorization History Scopes for Persistent LLM Agents](https://arxiv.org/abs/2612.45906)
**Yinbo Yu, Jiehao Zhang, Jing Fang, et al.**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.45906) · [pdf](https://arxiv.org/pdf/2612.45906)  ·  relevance 18
<br>matched: `large language model`, `llm`, `agent`

> Persistent large language model (LLM) agents execute consequential tool-driven actions across tasks, runtime sessions, worker handoffs, and process failures. Authorizing these actions requires tracking prior approvals, protected data accesses, and cumulative resource use. However, the relevant history depends on each policy's logical authorization scope, which may not align with runtime session or principal identities. Binding authorization state to a narrower scope…

### 9. [Real Returns, Misleading Lessons: Experience Mirage in Financial LLM Agents](https://arxiv.org/abs/2612.45911)
**Yuxuan Zhao, Sijia Chen**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.45911) · [pdf](https://arxiv.org/pdf/2612.45911)  ·  relevance 18
<br>matched: `large language model`, `llm`, `agent`

> We identify experience mirage in financial large language model (LLM) agents: even real trading experiences can provide unreliable or harmful guidance. Combining statistical analyses with controlled interventions, our multi-year evaluations across six memory methods, three LLMs, and three market datasets show that this problem arises during both memory formation and memory reuse. During memory formation, trading returns reflect both market movements and trading actions.…

### 10. [Concentration Beyond Low-Price Opportunities: Evidence and Mitigation of LLM Agent-Induced EV Charging Co-Starting](https://arxiv.org/abs/2612.46279)
**Yulin Song, Chenxi Sun, Jianwei Huang**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.46279) · [pdf](https://arxiv.org/pdf/2612.46279)  ·  relevance 18
<br>matched: `large language model`, `llm`, `agent`

> Electric-vehicle (EV) charging co-starting concentrates charging load within a short time interval. We examine whether large language model (LLM)-based scheduling agents amplify this concentration beyond co-starting driven by shared low prices. A replay of 312 tasks from four households shows that LLM agents increase co-starting. We find that one-shot selection and the order of input candidates for LLM agents affect their choices among equal-cost start times. We therefore…

### 11. [Neurodegenerative Medication Recommendation via Knowledge-Guided Stepwise Optimization](https://arxiv.org/abs/2612.46991)
**Yiyang Chen, Siyuan Du, Yanfeng Wang, et al.**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.46991) · [pdf](https://arxiv.org/pdf/2612.46991)  ·  relevance 18
<br>matched: `neurodegenerative`, `longitudinal`

> Adapting medication regimens to the evolving needs of patients with neurodegenerative diseases remains challenging. Existing approaches primarily predict medication combinations, while the integration of disease-specific medical knowledge into sequential prescription revision remains less explored. To address these limitations, we propose Stepwise Credit for Optimizing Regimen Edits (SCORE), a knowledge-guided reinforcement learning framework that integrates longitudinal…

### 12. [SPOF-Bench: Matched-Budget Evaluation of Multi-Hop Fourth-Party Risk Across LLM Agents and System-1 Decision Models](https://arxiv.org/abs/2612.46406)
**Zidan Zhu**  ·  `cs.CL`  ·  [abs](https://arxiv.org/abs/2612.46406) · [pdf](https://arxiv.org/pdf/2612.46406)  ·  relevance 18
<br>matched: `large language model`, `llm`, `agent`

> Enterprise risk agents face correlated outages when nominally redundant suppliers share an unobserved upstream component. Most multi-period benchmarks summarize trajectories with a single terminal score and evaluate tool-calling large language models (LLMs) separately from single-pass System-1 decision models. We present SPOF-Bench, an open deterministic underwriting benchmark over hidden two- and three-hop vendor graphs whose upstream cores degrade and whose vendors re-wire…


<sub>Generated 2026-12-30 23:49 UTC via the arXiv API.</sub>

---

## Archive

- [2026-12-30](digests/2026-12-30.md) — 12 papers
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

_…and 120 earlier digests in [`digests/`](digests/)._

---

<sub>Built by [Tong Chen](https://tongchen2010.github.io). MIT licensed. Paper
metadata © their authors, via arXiv.</sub>
