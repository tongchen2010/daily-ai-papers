# Daily AI/ML arXiv Digest

An automated pipeline that, **every day**, pulls the newest papers from
[arXiv](https://arxiv.org/) across machine learning, computer vision, NLP, and
medical/neuro imaging, ranks them against a research-interest profile, and
publishes a dated digest. It runs entirely on GitHub Actions — no server, no
manual step.

**Latest digest: 2026-12-31** · browse the full archive below.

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

# arXiv AI/ML digest — 2026-12-31

_The 12 most relevant new papers across `cs.LG`, `cs.AI`, `cs.CV`, `cs.CL`, `eess.IV`, `q-bio.NC`, ranked against a neuro-AI interest profile. Auto-generated._

### 1. [PRISM: A Progressive Disentanglement Framework for Robust Subgraph Learning in Alzheimer's Disease Diagnosis](https://arxiv.org/abs/2612.47923)
**Xuhui Song, Ziwei Qin, Deqing Huang, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.47923) · [pdf](https://arxiv.org/pdf/2612.47923)  ·  relevance 38
<br>matched: `alzheimer`, `brain network`, `graph neural network`, `graph neural`, `gnn`, `interpretab`

> Structural magnetic resonance imaging plays a pivotal role in Alzheimer's disease diagnosis, yet its automated analysis faces a critical challenge: the performance of mainstream convolutional neural networks is inherently limited by their inability to explicitly model inter-regional brain interactions, while graph neural networks, despite being able to model such interactions, often introduce significant redundancy that compromises model interpretability. Therefore, we…

### 2. [GeoModRank: A Controlled Study of Self-Supervised Spatial Embeddings for Multimodal Geospatial Interpolation](https://arxiv.org/abs/2612.47387)
**Ocheme Anthony Ekle**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.47387) · [pdf](https://arxiv.org/pdf/2612.47387)  ·  relevance 30
<br>matched: `graph neural network`, `graph neural`, `self-supervised`, `multimodal`

> Self-supervised embeddings of geographic regions are increasingly used as general-purpose inputs for environmental and health prediction, but it is often unclear how much of their benefit comes from learning. We study this question in a synthetic setting where the data-generating process and the irreducible noise are known. We present GeoModRank, a modality-aware graph neural network trained by masked reconstruction with a Laplacian smoothness term, and evaluate its…

### 3. [Augmented Graph Neural Networks for chemical classification](https://arxiv.org/abs/2612.47896)
**Aditya Ganesh Khedekar, Simon Fl\"ugel, Fabian Neuhaus, et al.**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.47896) · [pdf](https://arxiv.org/pdf/2612.47896)  ·  relevance 29
<br>matched: `graph neural network`, `graph neural`, `transformer`

> Common approaches to molecule classification are encoder-based transformer models operating on textual representations of chemical structures (e.g., SMILES). These representations inherently lack crucial spatial and topological information required for effective molecule classification. Graph Neural Networks address this shortcoming by directly operating on a graph representation of molecules, but they do not explicitly utilize substructures, such as rings and functional…

### 4. [xSleep-RAG: Retrieval-Augmented Generation for Explainable Sleep Foundation Models](https://arxiv.org/abs/2612.47513)
**Young-Seok Kweon, Gi-Hwan Shin**  ·  `cs.CL`  ·  [abs](https://arxiv.org/abs/2612.47513) · [pdf](https://arxiv.org/pdf/2612.47513)  ·  relevance 27
<br>matched: `foundation model`, `retrieval-augmented`, `explainab`

> Sleep is essential to human health. Recent sleep foundation models use overnight polysomnography (PSG) to predict a range of diseases and have shown strong predictive performance. Even with strong performance across a cohort, individual risk scores can be difficult to interpret and trust without clinical context and supporting evidence. To provide this context, we propose xSleep-RAG, a retrieval-augmented generation framework that connects disease scores from a pretrained…

### 5. [GraphSim: A Library for GNN-based Rigid-Body Physics Prediction](https://arxiv.org/abs/2612.49119)
**Zongyao Yi, Joachim Hertzberg, Martin Atzmueller**  ·  `cs.RO`  ·  [abs](https://arxiv.org/abs/2612.49119) · [pdf](https://arxiv.org/pdf/2612.49119)  ·  relevance 23
<br>matched: `graph neural network`, `graph neural`, `gnn`, `agent`

> Graph neural network (GNN) simulators predict the motion of rigid objects in contact by encoding a scene as a graph of interacting mesh or object nodes and processing it with message passing. This encode-process-decode pipeline is shared by several published methods, but only as separate codebases, if publicly available at all, which makes them hard to compare and benchmark. We present GraphSim, a PyTorch library in which these GNN models share one common pipeline with…

### 6. [InterChartQA: Benchmarking Multimodal Large Language Models for Interaction-Driven Chart Analysis](https://arxiv.org/abs/2612.48365)
**Wenjia Hua, Shiqiang Hong, Jiaping Li, et al.**  ·  `cs.HC`  ·  [abs](https://arxiv.org/abs/2612.48365) · [pdf](https://arxiv.org/pdf/2612.48365)  ·  relevance 23
<br>matched: `large language model`, `llm`, `agent`, `multimodal`

> Interaction enables analysts to acquire evidence from changing chart states. Evaluating whether multimodal large language models (MLLMs) can do the same requires executable charts, exact reference answers, and control over the initial view and the interaction pathway. We introduce InterChartQA, a benchmark framework for interaction-driven chart analysis that meets these requirements by generating data, executable charts, and grounded questions from a single specification. A…

### 7. [TRIAGE: Trustworthy Retrieval-based Interpretability with Abstention for Grounded Explanations in Clinical Decision Support System](https://arxiv.org/abs/2612.48712)
**Lorenzo Mannocci, Francesca Naretto, Anna Monreale**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.48712) · [pdf](https://arxiv.org/pdf/2612.48712)  ·  relevance 21
<br>matched: `large language model`, `llm`, `retrieval-augmented`, `interpretab`, `explainab`

> The ability to explain Artificial Intelligence systems is increasingly important in healthcare, where predictive models support high-stakes decisions but can remain difficult for clinicians to interpret. Traditional explanation methods provide useful insights, but their outputs may still be difficult to understand. Large Language Models can address this limitation by generating natural-language explanations, but introduce risks related to hallucinations and limited…

### 8. [General-purpose LLMs outperform protein foundation models in designing protein circular permutation](https://arxiv.org/abs/2612.48402)
**Yikun Zhang, Kaiyi Jiang**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.48402) · [pdf](https://arxiv.org/pdf/2612.48402)  ·  relevance 21
<br>matched: `foundation model`, `large language model`, `llm`

> General-purpose large language models (LLMs) have shown emerging capabilities in protein design, yet their utility remains unclear for tasks where specialized protein models already excel. Here, we ask whether general-purpose LLMs can outperform specialized models on a protein design task that remains challenging for existing approaches. We examined a protein circular permutation task, which requires identifying positions at which new termini can be introduced while…

### 9. [Zero- and Multi-Event Temporal Grounding with Multimodal Large Language Model](https://arxiv.org/abs/2612.48006)
**Minghang Zheng, Jingli Wei, Hong-Yi Yang, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.48006) · [pdf](https://arxiv.org/pdf/2612.48006)  ·  relevance 21
<br>matched: `large language model`, `llm`, `multimodal`

> Video Temporal Grounding (VTG) aims to localize video segments matching a text query. Conventional VTG assumes each query corresponds to exactly one segment, which is often violated in real-world scenarios where events may occur zero, once, or multiple times. We formalize Any-Moment Temporal Grounding (AMTG), requiring models to predict an arbitrary number of segments, including none, and construct the AnyMoment dataset with zero-, single-, and multiple-segment queries.…

### 10. [Momentum Visual Margin for Mitigating Hallucinations in Diffusion Multimodal Large Language Models](https://arxiv.org/abs/2612.48331)
**Yanyu Qian, Yue Tan, Yiming Xu, et al.**  ·  `cs.CL`  ·  [abs](https://arxiv.org/abs/2612.48331) · [pdf](https://arxiv.org/pdf/2612.48331)  ·  relevance 21
<br>matched: `large language model`, `llm`, `multimodal`

> Diffusion multimodal large language models (dMLLMs) offer a promising paradigm for multimodal text generation but remain vulnerable to hallucinations. During denoising, confidence-based position selection may commit visually unsupported predictions, introducing misleading context for subsequent steps. To address this issue, we propose Momentum Visual Margin, a training-free decoding method that guides position selection using relative visual support. Specifically, we define…

### 11. [Whose Word Is Worth Checking? Verification and Expressed Support in LLM Agent Societies](https://arxiv.org/abs/2612.47323)
**Johnny Kozman, Arushi Waddepalli, Roshan Santhosh, et al.**  ·  `cs.MA`  ·  [abs](https://arxiv.org/abs/2612.47323) · [pdf](https://arxiv.org/pdf/2612.47323)  ·  relevance 18
<br>matched: `large language model`, `llm`, `agent`

> Prior work shows how large language model agents weigh conflicting reports. Whose claims will they pay to verify, and what do they say when they skip verification? We varied six speaker attributes across 4,992 pairs of simulated towns. In each pair, the same speaker named the correct concert performer in one town and the wrong one in the other. Listeners could spend $5 on a bus trip to read the poster. We logged their choices and scored support for the claim in later calls.…

### 12. [TraCo: Trajectory Compilation for Recognizing Emerging Information Needs in LLM Agents](https://arxiv.org/abs/2612.48189)
**Qiutong Chen, Tingjie Wu, Xinrui Yang, et al.**  ·  `cs.CL`  ·  [abs](https://arxiv.org/abs/2612.48189) · [pdf](https://arxiv.org/pdf/2612.48189)  ·  relevance 18
<br>matched: `large language model`, `llm`, `agent`

> Despite efforts to satisfy the information needs of large language model (LLM) agents, search itself can give rise to new needs that go unrecognized. Our analysis shows that dependencies across search steps can reveal these needs before agents actively pursue them. Many approaches rely on LLMs to infer these dependencies from interaction histories, but LLMs often struggle to integrate evidence scattered across long contexts. A similar challenge arises in incremental program…


<sub>Generated 2026-12-31 20:31 UTC via the arXiv API.</sub>

---

## Archive

- [2026-12-31](digests/2026-12-31.md) — 12 papers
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

_…and 121 earlier digests in [`digests/`](digests/)._

---

<sub>Built by [Tong Chen](https://tongchen2010.github.io). MIT licensed. Paper
metadata © their authors, via arXiv.</sub>
