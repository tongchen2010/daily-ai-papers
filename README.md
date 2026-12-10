# Daily AI/ML arXiv Digest

An automated pipeline that, **every day**, pulls the newest papers from
[arXiv](https://arxiv.org/) across machine learning, computer vision, NLP, and
medical/neuro imaging, ranks them against a research-interest profile, and
publishes a dated digest. It runs entirely on GitHub Actions — no server, no
manual step.

**Latest digest: 2026-12-10** · browse the full archive below.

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

# arXiv AI/ML digest — 2026-12-10

_The 12 most relevant new papers across `cs.LG`, `cs.AI`, `cs.CV`, `cs.CL`, `eess.IV`, `q-bio.NC`, ranked against a neuro-AI interest profile. Auto-generated._

### 1. [Laplacian Moment Features for Graph Neural Networks with Applications to Telecommunications Fraud Detection](https://arxiv.org/abs/2612.12686)
**Satoshi Kanno, Hiroki Goto, Yoshi-aki Shimada, et al.**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.12686) · [pdf](https://arxiv.org/pdf/2612.12686)  ·  relevance 31
<br>matched: `graph neural network`, `graph neural`, `gnn`

> Graph neural networks (GNNs) have achieved strong performance on graph-structured data, but standard message-passing architectures can struggle to distinguish structures with similar local neighborhoods. We introduce finite-power Laplacian moments derived from the Hodge Laplacian as multiscale, higher-order structural features for augmenting GNN representations. Unlike Betti numbers, which describe global topology, finite-power Laplacian moments retain information from…

### 2. [PM1: A Multimodal Foundation Model for Genomes, Phenotypes, and Images at Biobank Scale](https://arxiv.org/abs/2612.12226)
**Christophe Thomassin, Mar\c{c}al Comajoan Cara, Margarita Geleta, et al.**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.12226) · [pdf](https://arxiv.org/pdf/2612.12226)  ·  relevance 27
<br>matched: `foundation model`, `transformer`, `medical imaging`, `interpretab`, `multimodal`

> Precision medicine relies on integrating diverse patient data, including genetic variants, clinical phenotypes, and medical imaging, to inform personalized prevention, diagnosis, and treatment. However, learning general patient-level representations from these heterogeneous modalities remains challenging due to their high dimensionality and pervasive missingness. We propose Precision Medicine 1 (PM1), a multimodal foundation model that learns patient-level representations…

### 3. [Homework in the Wild: Revealing the Perception-Reasoning Imbalance in Multimodal Foundation Models](https://arxiv.org/abs/2612.13392)
**Fan Gao, Yahui Liu, Zhaoxing Zhang, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.13392) · [pdf](https://arxiv.org/pdf/2612.13392)  ·  relevance 24
<br>matched: `foundation model`, `large language model`, `llm`, `multimodal`

> Recent multimodal large language models (MLLMs) can solve Olympiad-level reasoning problems from clean images yet struggle to read basic symbols and spatial relations in human-legible photographs. We term this mismatch between advanced reasoning and fragile visual perception the Perception-Reasoning Imbalance. To investigate this imbalance, we introduce Homework in the Wild (HIW-100), a benchmark comprising 100 homework problem groups that pair naturally captured student…

### 4. [Connectome-guided qubit layout for a quantum generative model of brain activity](https://arxiv.org/abs/2612.13528)
**Milan Nemy**  ·  `quant-ph`  ·  [abs](https://arxiv.org/abs/2612.13528) · [pdf](https://arxiv.org/pdf/2612.13528)  ·  relevance 24
<br>matched: `connectome`, `diffusion mri`, `functional mri`, `generative model`

> Near-term quantum processors couple each qubit to at most four neighbours, and a generative model that runs without routing can therefore represent only a small, fixed set of pairwise interactions. Which variables are placed on neighbouring qubits then becomes the central modelling decision. We show that independent prior knowledge about the data can guide this decision, using the human brain as a test case: white-matter connectivity measured by diffusion MRI determines…

### 5. [GNN-GVAE pipeline for DNA-gyrase inhibitor antibiotic discovery: a case study on ChEMBL data](https://arxiv.org/abs/2612.12201)
**Mohamed Maharoof, Alireza Daneshkhah, Amir Ghajar, et al.**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.12201) · [pdf](https://arxiv.org/pdf/2612.12201)  ·  relevance 21
<br>matched: `graph neural network`, `graph neural`, `gnn`

> A DNA gyrase inhibitor antibiotic is a type of antibacterial drug that kills bacteria by blocking the DNA gyrase enzyme, which bacteria need to copy and repair their DNA. Discovering new drugs in this class is critically important because they offer a potent way to combat resistant bacterial infections, especially for Gram negative bacteria like E. coli, where many existing antibiotics are failing. In this study, we present a GNN GVAE pipeline applied as a case study for DNA…

### 6. [Robustness in Foundation Models](https://arxiv.org/abs/2612.12299)
**Ghassan AlRegib, Mohit Prabhushankar**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.12299) · [pdf](https://arxiv.org/pdf/2612.12299)  ·  relevance 21
<br>matched: `self-supervised`, `foundation model`, `transformer`, `explainab`, `multimodal`

> Foundation models have transformed artificial intelligence by providing general-purpose representations that can be adapted to a wide range of tasks and modalities. As these models become increasingly integrated into real-world systems, robustness can no longer be viewed as a single property evaluated at deployment. Instead, robustness emerges throughout the entire lifecycle of a foundation model, from pretraining and adaptation to deployment, monitoring, and human…

### 7. [Hierarchical Capability Diagnosis: Threshold-Free Diagnosis of Multimodal LLMs from a Single Image](https://arxiv.org/abs/2612.12011)
**Bhrij Patel, Soumya Suvra Ghosal, Ramasuri Narayanam, et al.**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.12011) · [pdf](https://arxiv.org/pdf/2612.12011)  ·  relevance 21
<br>matched: `large language model`, `llm`, `multimodal`

> We propose Hierarchical Capability Diagnosis (HCD), a novel exploration strategy for diagnosing the visual question answering (VQA) capabilities of multimodal large language models (MLLMs). Given an image and a target MLLM, and with no labeled data, practitioners need to know which questions a target model answers reliably, which only sometimes, and which never. We formalize this problem as capability--reward discovery. It differs from failure discovery, which searches for…

### 8. [Tri-Component Attention Profiling for Training-Time Backdoor Defense in Multimodal Large Language Models](https://arxiv.org/abs/2612.13048)
**Hao Fang, Mingzu Liu, Xiankai Lu, et al.**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.13048) · [pdf](https://arxiv.org/pdf/2612.13048)  ·  relevance 21
<br>matched: `large language model`, `llm`, `multimodal`

> Fine-tuning multimodal large language models (MLLMs) on externally supplied data exposes them to backdoor attacks. Existing defenses based on spatial attention concentration struggle with distributed visual and textual triggers, while post-hoc purification requires an additional fine-tuning run. We observe that backdoor activation alters how deep attention heads allocate attention across system instructions, visual tokens, and user queries. This observation motivates…

### 9. [Interpretable Specifications for Sequential Refinement of LLM Output](https://arxiv.org/abs/2612.11784)
**Samuel Chege Maina, Felermino D. M. A. Ali, Elizabeth A. Ankrah**  ·  `cs.CL`  ·  [abs](https://arxiv.org/abs/2612.11784) · [pdf](https://arxiv.org/pdf/2612.11784)  ·  relevance 21
<br>matched: `large language model`, `llm`, `interpretab`

> Cross-lingual deployment of large language models requires adapting task instructions across languages, potentially inducing instruction interpretation drift: the loss of constraints, required elements, and prohibitions despite high surface-level semantic similarity. Detecting drift is insufficient; effective deployment requires mechanisms to repair it. We introduce Specification-Guided Output Refinement (SGOR), which improves cross-lingual instruction compliance by…

### 10. [Multimodal large language models can match human raters when comparing the quality of photoacoustic images](https://arxiv.org/abs/2612.13242)
**Janek Gr\"ohl, Bruna Cotrufo, Rakshana Murugan, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.13242) · [pdf](https://arxiv.org/pdf/2612.13242)  ·  relevance 21
<br>matched: `large language model`, `llm`, `multimodal`

> Multimodal large language models (MLLMs) increasingly read medical images, but photoacoustic (PA) images are rare in training data. We benchmarked eleven MLLMs on 436 human-labelled images from nine PA datasets, rating single images and comparing two versions of an object (two-alternative forced choice, 2AFC). The models named PA as the modality in only 6\% of answers, mostly taking it for ultrasound, MRI or CT. Rating single images, open models agreed weakly with human…

### 11. [RiboLoop: A parameter-efficient and interpretable RNA foundation Model](https://arxiv.org/abs/2612.12434)
**Jiahao Zhang (Fakhri), Shiyu Jiang (Fakhri), Xinyue Xu (Fakhri), et al.**  ·  `q-bio.BM`  ·  [abs](https://arxiv.org/abs/2612.12434) · [pdf](https://arxiv.org/pdf/2612.12434)  ·  relevance 20
<br>matched: `foundation model`, `transformer`, `interpretab`

> RNA language models learn from unlabeled sequences to predict RNA structure, interactions, and function. However, how these different types of biological information emerge during computation remains unclear. Here, we introduce RiboLoop, a family of RNA foundation models that repeatedly apply shared Transformer layers, enabling greater computational depth without additional parameters while allowing representations traceable across successive loops. Across 31 non-coding RNA…

### 12. [Grounded, Automated, and Explainable: A Neurosymbolic Framework for Robot Affordance Reasoning](https://arxiv.org/abs/2612.13060)
**Bastien Dussard (LAAS-RIS, LAAS), Guillaume Sarthou (LAAS-RIS, et al.**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.13060) · [pdf](https://arxiv.org/pdf/2612.13060)  ·  relevance 20
<br>matched: `large language model`, `llm`, `agent`, `interpretab`, `explainab`

> For autonomous robots to operate effectively in dynamic and social environments, they must possess an understanding of their physical capabilities and the objects they can interact with, to determine which action possibilities they afford (affordances). While ontologies provide an interpretable foundation for knowledge representation in robotics, existing approaches often struggle to combine low-level hardware descriptions with high-level multi-agent reasoning and…


<sub>Generated 2026-12-10 04:08 UTC via the arXiv API.</sub>

---

## Archive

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
- [2026-10-16](digests/2026-10-16.md) — 12 papers
- [2026-10-15](digests/2026-10-15.md) — 12 papers
- [2026-10-14](digests/2026-10-14.md) — 12 papers
- [2026-10-13](digests/2026-10-13.md) — 12 papers
- [2026-10-12](digests/2026-10-12.md) — 12 papers
- [2026-10-11](digests/2026-10-11.md) — 12 papers
- [2026-10-10](digests/2026-10-10.md) — 12 papers
- [2026-10-09](digests/2026-10-09.md) — 12 papers

_…and 100 earlier digests in [`digests/`](digests/)._

---

<sub>Built by [Tong Chen](https://tongchen2010.github.io). MIT licensed. Paper
metadata © their authors, via arXiv.</sub>
