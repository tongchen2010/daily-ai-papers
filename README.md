# Daily AI/ML arXiv Digest

An automated pipeline that, **every day**, pulls the newest papers from
[arXiv](https://arxiv.org/) across machine learning, computer vision, NLP, and
medical/neuro imaging, ranks them against a research-interest profile, and
publishes a dated digest. It runs entirely on GitHub Actions — no server, no
manual step.

**Latest digest: 2026-12-02** · browse the full archive below.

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

# arXiv AI/ML digest — 2026-12-02

_The 12 most relevant new papers across `cs.LG`, `cs.AI`, `cs.CV`, `cs.CL`, `eess.IV`, `q-bio.NC`, ranked against a neuro-AI interest profile. Auto-generated._

### 1. [PatientSpace: A multimodal graph-based latent representation framework for modeling neurodegenerative disease heterogeneity](https://arxiv.org/abs/2612.00036)
**Dorian Manouvriez (Univ. Lille, CNRS, Inserm, et al.**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.00036) · [pdf](https://arxiv.org/pdf/2612.00036)  ·  relevance 51
<br>matched: `alzheimer`, `dementia`, `neurodegenerative`, `neuroimaging`, `disease progression`, `longitudinal`

> Neurodegenerative diseases such as Alzheimer's disease (AD) and frontotemporal dementia (FTD) exhibit substantial biological and clinical heterogeneity, complicating diagnosis, subtype characterization, and prediction of disease progression. We introduce PatientSpace, a multimodal graph-based latent representation framework designed to model neurodegenerative disease heterogeneity using T1-weighted MRI and FDG-PET. PatientSpace is built upon a structured variational…

### 2. [Explainable Modeling of Picture Description Behavior with Vision-Language Alignment for Alzheimer's Detection](https://arxiv.org/abs/2612.02381)
**Lukas Mulzer, Tom\'as Arias-Vergara, Andreas Maier, et al.**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.02381) · [pdf](https://arxiv.org/pdf/2612.02381)  ·  relevance 35
<br>matched: `alzheimer`, `neuroimaging`, `interpretab`, `explainab`

> Alzheimer's disease (AD) is a growing global health burden, yet established diagnostic pathways, which combine cognitive testing, neuroimaging, and fluid biomarkers, remain invasive, costly, or of limited accessibility. Picture description speech offers a low-cost, non-invasive window onto early cognitive and linguistic change, but the high-performing models applied to it are typically opaque, limiting clinical interpretability. We investigate whether pragmatic and…

### 3. [Logic Gate Graph Neural Networks with Exact Count-Preserving Rules](https://arxiv.org/abs/2612.02147)
**Dehn Xu, Tim Katzke, Emmanuel M\"uller**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.02147) · [pdf](https://arxiv.org/pdf/2612.02147)  ·  relevance 34
<br>matched: `graph neural network`, `graph neural`, `gnn`, `explainab`

> Many Graph Neural Network (GNN) explainers select influential subgraphs for local predictions, but do not show which patterns the GNN uses across a class. Logic-based explanations address this with logical rules over combinations of subgraph patterns (motifs). However, these rules act as surrogates to the trained GNN and can disagree with the model. Self-explainable logic GNNs, such as LogiX-GIN, train continuous units and binarize them afterward, so their rules likewise…

### 4. [Quantum Graph Neural Networks for Jet Tagging on Quantum Hardware](https://arxiv.org/abs/2609.04367)
**Benjamin Jobilal, Jinghong Yang, Trevor Smith, et al.**  ·  `hep-ph`  ·  [abs](https://arxiv.org/abs/2609.04367) · [pdf](https://arxiv.org/pdf/2609.04367)  ·  relevance 34
<br>matched: `graph neural network`, `graph neural`, `gnn`, `interpretab`

> Jets are central to the physics programs of both current and future colliders, from precision Standard Model measurements and searches for new physics at the Large Hadron Collider to studies of nucleon structure at the future Electron-Ion Collider. Motivated by these applications, we explore quantum machine learning for jet classification and present a permutation-invariant Quantum Graph Neural Network (QGNN) applied to particle-cloud representations of jets. We apply the…

### 5. [Where Modal Logic Meets Machine Learning: Graph Neural Networks](https://arxiv.org/abs/2612.02011)
**Antti Kuusito, Carsten Lutz**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.02011) · [pdf](https://arxiv.org/pdf/2612.02011)  ·  relevance 33
<br>matched: `graph neural network`, `graph neural`, `gnn`, `transformer`

> Graph neural networks (GNNs) are a popular graph learning model whose expressive power is closely linked to that of modal logic. In this survey, we provide an overview of the known connections between GNNs and modal logic. We cover expressive power, static analysis, verification, explanation, graph transformers, as well as expressive extensions that take GNNs beyond the Weisfeiler-Leman barrier.

### 6. [Adapting Foundation Models for Lesion-Aware Retrieval in 3D Neuroimaging](https://arxiv.org/abs/2612.02201)
**Simon L\'ecluse, Matthis Maillard, Th\'eo Estienne, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.02201) · [pdf](https://arxiv.org/pdf/2612.02201)  ·  relevance 29
<br>matched: `neuroimaging`, `brain mri`, `foundation model`

> Content-based image retrieval (CBIR) holds immense potential as a tool for clinical decision support and as a core component of modern medical AI workflows. However, retrieving localized lesions remains a significant challenge: generalist foundation models struggle to isolate subtle pathological signals from surrounding healthy tissue, and existing evaluation standards lack the capacity to assess lesion-specific retrieval for localized abnormalities. To bridge this gap, we…

### 7. [What sets the depth of a graph neural network on a power grid: topology, line weights and their arrangement](https://arxiv.org/abs/2612.00581)
**Nikhil Ravi**  ·  `eess.SP`  ·  [abs](https://arxiv.org/abs/2612.00581) · [pdf](https://arxiv.org/pdf/2612.00581)  ·  relevance 27
<br>matched: `graph neural network`, `graph neural`

> Graph neural networks have been proposed for power flow and outage screening, with their number of layers chosen by trial. Each layer of a linear message-passing network that repeats the grid's Laplacian adds one degree to a polynomial filter in it; the depth such a network needs is therefore the order of a filter that approximates the inverse of the Laplacian. Classical approximation theory shows that this order grows as the square root of a condition number taken once the…

### 8. [Explaining Knowledge Utilization in Heterogeneous GNNs for 3D Semantic Scene Graphs](https://arxiv.org/abs/2612.01472)
**Tim Stelzner, Marian Renz, Felix Igelbrink, et al.**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.01472) · [pdf](https://arxiv.org/pdf/2612.01472)  ·  relevance 24
<br>matched: `graph neural network`, `graph neural`, `gnn`, `explainab`

> 3D Semantic Scene Graphs (3DSSGs) are an essential representation for embodied AI, effectively modeling environments by combining geometry, semantics, and relational information. Such 3DSSGs can be inferred using specialized heterogeneous Graph Neural Networks (Heterogeneous GNNs (H-GNNs)) by integrating complex, multi-modal sensory observations, which are increasingly augmented with external knowledge graphs (KGs) to improve relational reasoning. However, the black-box…

### 9. [Same Patient, Same Disease: One Anatomy-Aware Embedding for 2D-3D Brain MRI Retrieval](https://arxiv.org/abs/2612.01945)
**Anxin Guo, Bohan Zhan, Yu Fang, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.01945) · [pdf](https://arxiv.org/pdf/2612.01945)  ·  relevance 23
<br>matched: `neuroimaging`, `brain mri`, `retrieval-augmented`

> Retrieving relevant prior cases is a long-standing need in neuroimaging and increasingly the step that grounds retrieval-augmented medical AI in real patient data. For brain MRI, it serves two needs: finding earlier scans of the same patient, and finding other patients with a similar disease. These two notions of similarity diverge: brains that look nearly identical can carry different diagnoses. Both become harder when the query is a few 2D slices and the database holds 3D…

### 10. [Who Is in the Image? Benchmarking Any Identity Anonymization in Multimodal Large Language Models](https://arxiv.org/abs/2612.01883)
**Simone Caldarella, Matteo Farina, Rahaf Aljundi, et al.**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.01883) · [pdf](https://arxiv.org/pdf/2612.01883)  ·  relevance 21
<br>matched: `large language model`, `llm`, `multimodal`

> We study the novel problem of preventing identity leakage of any individual in Multimodal Large Language Models (MLLMs). To enable standardized evaluation in this new setting, we introduce TUTUS, a multimodal benchmark that assesses anonymization along three complementary desiderata: identity suppression, utility preservation, and robustness to malicious inputs. Using TUTUS, we conduct a systematic evaluation of both training-free and post-training alignment strategies for…

### 11. [GLIMPSE: Grounding LLM Agents In Live Map Services through Probing, Sampling, and Execution](https://arxiv.org/abs/2612.00323)
**Marzieh Mehdizadeh, Nathan Brown, Ricardo Castro Garcia**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.00323) · [pdf](https://arxiv.org/pdf/2612.00323)  ·  relevance 21
<br>matched: `large language model`, `llm`, `agent`, `retrieval-augmented`

> Public map services change over time, and their catalog descriptions often omit the field names and values needed to answer a spatial question. We present GLIMPSE, a system in which large language model agents search a catalog of 730 ArcGIS layers, inspect live schemas, sample stored values, and test filters. A deterministic verifier guides revisions to each spatial query plan. We evaluate GLIMPSE on GeoPlan-Bench, a benchmark of 291 requests, including 255 generated from…

### 12. [Knowing Where Is Not Enough: Evaluating Multimodal Evidence Acquisition in Search Agents](https://arxiv.org/abs/2612.02456)
**John Lau, Ziheng Tan, Chenyu Lu, et al.**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.02456) · [pdf](https://arxiv.org/pdf/2612.02456)  ·  relevance 21
<br>matched: `large language model`, `llm`, `agent`, `multimodal`

> Agentic search enables agents to discover relevant sources and acquire evidence to support reasoning, planning, and decision-making. End-to-end evaluations combine these abilities, making failures after source discovery difficult to diagnose. As such, we introduce InSite-Bench, comprising 802 tasks across 145 real-world websites. Each task specifies a starting URL and source boundary for studying evidence acquisition within a site. We measure task success across…


<sub>Generated 2026-12-02 11:47 UTC via the arXiv API.</sub>

---

## Archive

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
- [2026-10-04](digests/2026-10-04.md) — 12 papers
- [2026-10-03](digests/2026-10-03.md) — 12 papers
- [2026-10-02](digests/2026-10-02.md) — 12 papers
- [2026-10-01](digests/2026-10-01.md) — 12 papers

_…and 93 earlier digests in [`digests/`](digests/)._

---

<sub>Built by [Tong Chen](https://tongchen2010.github.io). MIT licensed. Paper
metadata © their authors, via arXiv.</sub>
