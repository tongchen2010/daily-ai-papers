# Daily AI/ML arXiv Digest

An automated pipeline that, **every day**, pulls the newest papers from
[arXiv](https://arxiv.org/) across machine learning, computer vision, NLP, and
medical/neuro imaging, ranks them against a research-interest profile, and
publishes a dated digest. It runs entirely on GitHub Actions — no server, no
manual step.

**Latest digest: 2026-12-23** · browse the full archive below.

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

# arXiv AI/ML digest — 2026-12-23

_The 12 most relevant new papers across `cs.LG`, `cs.AI`, `cs.CV`, `cs.CL`, `eess.IV`, `q-bio.NC`, ranked against a neuro-AI interest profile. Auto-generated._

### 1. [On the Robustness of Geometric Graph Neural Networks to Manifold Perturbations](https://arxiv.org/abs/2612.35909)
**Caio F. Deberaldini Netto, Joshua Brown, Luana Ruiz**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.35909) · [pdf](https://arxiv.org/pdf/2612.35909)  ·  relevance 31
<br>matched: `graph neural network`, `graph neural`, `gnn`

> When graph neural networks (GNNs) are trained on graphs built from embeddings of manifold-valued data, the graph operator is tied to the data itself, so that perturbing a handful of embeddings can reshape every edge of the underlying kernel. Whether this fragility propagates to the output of the trained GNN is the question we address in this paper. Starting from a perturbation model at the level of the embeddings, we derive deterministic, expected, and high-probability…

### 2. [Organ-System Representation Learning for Interpretable Pre-operative Mortality Prediction](https://arxiv.org/abs/2612.35532)
**Thrisha Rajkumar, James Pope, Natalie Blencowe, et al.**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.35532) · [pdf](https://arxiv.org/pdf/2612.35532)  ·  relevance 27
<br>matched: `representation learning`, `self-supervised`, `transformer`, `interpretab`

> Representation learning can compress complex clinical records into a single patient embedding for downstream tasks such as mortality prediction. The problem is that the learned features have no obvious clinical meaning, making it difficult for clinicians to tell why a model predicts high or low risk for an individual patient. We extend this approach by organising pre-operative data into eight organ systems and using a shared transformer to learn a separate embedding for each…

### 3. [Graph Neural Networks for Capturing System Structure in Surrogate Simulation Models](https://arxiv.org/abs/2612.36302)
**Wang Cen, Peter J. Haas**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.36302) · [pdf](https://arxiv.org/pdf/2612.36302)  ·  relevance 27
<br>matched: `graph neural network`, `graph neural`

> For large, complex simulation models, metamodeling enables rapid operational prediction and simulation-based optimization over many alternative designs. Existing metamodeling methods, including stochastic kriging and standard neural networks, are limited to fixed-length numerical input vectors and scalar outputs, and cannot handle settings where a simulation model's structure (e.g., a queueing network topology or stochastic activity network layout) varies across designs. We…

### 4. [Does GPT-6.3 Astra End the Era of Task-Specific Models in Medical Imaging? An Empirical Study Across Multiple Tasks and Datasets](https://arxiv.org/abs/2612.36356)
**Bangwei Guo, Guoning Zhang, Yang Zhou, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.36356) · [pdf](https://arxiv.org/pdf/2612.36356)  ·  relevance 23
<br>matched: `large language model`, `llm`, `medical imaging`, `segmentation`, `multimodal`

> Medical image analysis has long relied on specialist models developed for individual tasks. The emergence of increasingly capable general-purpose multimodal large language models (MLLMs), such as GPT-6.3 Astra, raises a fundamental question: Do we still need task-specific models in medical imaging? To investigate this question, we conduct a large-scale, multi-dataset empirical study across 19 public datasets and a private clinical cohort, comparing GPT-6.3 Astra with 41…

### 5. [MicroAgent: Agentic Learning for Microstructure Quantification from Diffusion MRI](https://arxiv.org/abs/2612.36086)
**Jialan Zheng, Zihan Li, Xun Yuan, et al.**  ·  `physics.med-ph`  ·  [abs](https://arxiv.org/abs/2612.36086) · [pdf](https://arxiv.org/pdf/2612.36086)  ·  relevance 22
<br>matched: `diffusion mri`, `self-supervised`, `diffusion model`, `agent`

> Self-supervised learning can improve microstructure quantification from sparsely sampled diffusion MRI (dMRI), but its performance depends on data-specific choices of input representation, network architecture, and training strategy. We present MicroAgent, a physics-informed agentic framework that learns to design self-supervised quantification algorithms conditioned on data characteristics and the target diffusion model. Using in-context reinforcement learning (ICRL),…

### 6. [Scaling Graph Neural Bandits to Million-Molecule Virtual Screening](https://arxiv.org/abs/2612.37496)
**Zakaria Shams Siam, Yongchan Hong, Vsevolod Katritch, et al.**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.37496) · [pdf](https://arxiv.org/pdf/2612.37496)  ·  relevance 21
<br>matched: `graph neural network`, `graph neural`, `gnn`

> Molecules are naturally represented as graphs, making graph neural networks well suited for virtual screening. However, scaling graph-bandit methods to millions of molecules remains computationally challenging. Graph neural network phased elimination (GNN-PE) is theoretically grounded but repeatedly retrains its model and rescans the entire candidate pool for uncertainty-based exploration and confidence-based elimination. We introduce ScaleGNN-PE, which makes…

### 7. [Know-Surgery: An Agent-Ready Workbench for Knowledge Injection, Editing, and Unlearning in LLMs and VLMs](https://arxiv.org/abs/2612.36849)
**Mingxuan Liu, Pengfei Cao, Zhuoran Jin, et al.**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.36849) · [pdf](https://arxiv.org/pdf/2612.36849)  ·  relevance 21
<br>matched: `large language model`, `llm`, `agent`, `multimodal`

> Deployed large language models (LLMs) and vision-language models (VLMs) require continual and controllable knowledge updates to incorporate new information, correct outdated associations, and reduce the influence of sensitive data. Yet existing toolkits primarily address individual operations, requiring repeated adaptation across tasks, models, and datasets. We present Know-Surgery, an agent-ready workbench that unifies knowledge injection, editing, and unlearning,…

### 8. [Machine Unlearning via Decomposable LoRA Adaptation for Brain MRI Segmentation](https://arxiv.org/abs/2612.36013)
**Adhitya Kamakshidasan, Tyler Richards, Tolga Tasdizen**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.36013) · [pdf](https://arxiv.org/pdf/2612.36013)  ·  relevance 21
<br>matched: `brain mri`, `segmentation`

> A patient may initially share data for medical AI research but may later withdraw consent. By then, the data may have already shaped an AI model that took substantial time and computing resources to train. We investigate how to remove the contributions of such patients without retraining the model or losing what the model has learned from other patients, in the context of whole-tumor glioma segmentation on brain MRI. Building on low-rank adaptation (LoRA), we train a…

### 9. [Diagnosing Target Preservation for Reliable MLLM-Based Referring Video Object Segmentation](https://arxiv.org/abs/2612.37236)
**Jiyuan Xu, Jiahao Nie, Shuai Chen, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.37236) · [pdf](https://arxiv.org/pdf/2612.37236)  ·  relevance 21
<br>matched: `large language model`, `llm`, `segmentation`, `multimodal`

> Referring video object segmentation requires identifying a language-specified target and preserving its identity throughout a video. However, mean segmentation accuracy alone provides limited insight into system reliability and the sources of failure. In this work, we investigate target preservation in a multimodal large language model-based pipeline by tracing frame-level proposals, reference masks, and propagated predictions. We find that reference errors often originate…

### 10. [Geometric Deep Learning for Molecular Modelling and Design](https://arxiv.org/abs/2612.35952)
**Chaitanya K. Joshi**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.35952) · [pdf](https://arxiv.org/pdf/2612.35952)  ·  relevance 20
<br>matched: `graph neural network`, `graph neural`, `representation learning`, `generative model`, `transformer`, `large language model`

> Molecules are the foundations of biological life and physical materials. Computational modelling of molecular behaviour remains a grand challenge as molecules span a spectrum of complexity: from periodic crystals to non-periodic biomolecules; from small drug-like molecules to massive proteins; and from data-rich to data-scarce domains. Despite this diversity, all molecular systems share fundamental building blocks: atoms and their interactions in 3D space governed by…

### 11. [Are You an Agent? MAC-Layer Detection of LLM-Agent Traffic with O-RAN dApps](https://arxiv.org/abs/2612.36490)
**Valerio Triolo, Emilio Paolini, Luca Valcarenghi**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.36490) · [pdf](https://arxiv.org/pdf/2612.36490)  ·  relevance 20
<br>matched: `transformer`, `large language model`, `llm`, `agent`

> Large Language Model (LLM) agents are a new kind of traffic source: they autonomously chain model calls and tool invocations, with no human in the loop between steps. A Radio Access Network (RAN) that recognizes this traffic could handle it with specific policies (e.g., dedicated scheduling or slicing). However, packet encryption, such as Encrypted Client Hello and DNS over HTTPS, prevents the gNB from using payload or server names for traffic classification. Nevertheless,…

### 12. [LLMs as Trustors: Trustworthiness Evaluation and Task Delegation in Large Language Models](https://arxiv.org/abs/2612.37295)
**Filippo Cantucci, Rino Falcone**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.37295) · [pdf](https://arxiv.org/pdf/2612.37295)  ·  relevance 20
<br>matched: `large language model`, `llm`, `agent`

> LLM-based agents increasingly act as trustors in hybrid multi-agent systems, delegating tasks to humans and other agents. According to the socio-cognitive model of trust, task delegation should depend on the trustee's competence and willingness, which form its trustworthiness, and on the adequacy of the context, which can affect delegation although it is not a characteristic of the trustee. We present two studies examining whether LLMs rely on these components when…


<sub>Generated 2026-12-23 19:35 UTC via the arXiv API.</sub>

---

## Archive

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
- [2026-10-23](digests/2026-10-23.md) — 12 papers
- [2026-10-22](digests/2026-10-22.md) — 12 papers

_…and 113 earlier digests in [`digests/`](digests/)._

---

<sub>Built by [Tong Chen](https://tongchen2010.github.io). MIT licensed. Paper
metadata © their authors, via arXiv.</sub>
