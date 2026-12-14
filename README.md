# Daily AI/ML arXiv Digest

An automated pipeline that, **every day**, pulls the newest papers from
[arXiv](https://arxiv.org/) across machine learning, computer vision, NLP, and
medical/neuro imaging, ranks them against a research-interest profile, and
publishes a dated digest. It runs entirely on GitHub Actions — no server, no
manual step.

**Latest digest: 2026-12-14** · browse the full archive below.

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

# arXiv AI/ML digest — 2026-12-14

_The 12 most relevant new papers across `cs.LG`, `cs.AI`, `cs.CV`, `cs.CL`, `eess.IV`, `q-bio.NC`, ranked against a neuro-AI interest profile. Auto-generated._

### 1. [Multiscale Graph-Spectral Kernel Learning for Small-Sample Multimodal Alzheimer's Disease Classification](https://arxiv.org/abs/2612.18662v1)
**Aidan Chen, Chee-Ming Ting, Junn Yong Loo, et al.**  ·  `eess.SP`  ·  [abs](https://arxiv.org/abs/2612.18662v1) · [pdf](https://arxiv.org/pdf/2612.18662v1)  ·  relevance 27
<br>matched: `alzheimer`, `multimodal`

> Gray-matter (GM) and fractional-anisotropy (FA) MRI provide complementary structural information for Alzheimer's disease (AD) classification, yet identifying informative anatomical scales and cross-modal interactions remains challenging in small cohorts. Existing multimodal, graph-based, and Bayesian approaches address multiscale representation, anatomical structure, and relevance learning largely separately. We propose AG-SMKL, an Atlas-Graph Spectral Multiple Kernel…

### 2. [PolyCoSci: A Recurrent Agent Harness for Polymer Discovery with Molecular Dynamics](https://arxiv.org/abs/2612.19022v1)
**Guoyue Xu, Renzheng Zhang, Yuhan Liu, et al.**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.19022v1) · [pdf](https://arxiv.org/pdf/2612.19022v1)  ·  relevance 25
<br>matched: `graph neural network`, `graph neural`, `gnn`, `large language model`, `llm`, `agent`

> Polymers are widely used in thermal applications, but most amorphous polymers have low thermal conductivities in the range of 0.1 to 0.5 W/(m K). The chemical space of candidate polymers is enormous, and physical simulation predictions, e.g., molecular dynamics (MD), cost significant time and computational resources. To choose where to sample, experts use their knowledge and intuition of structure-property relationships to select a polymer family. Here, we present PolyCoSci,…

### 3. [Segmento: Flexible In-Context Segmentation of 3D Biomedical Imaging Datasets](https://arxiv.org/abs/2612.18696v1)
**Hallee E. Wong, Etienne Chollet, Neel Dey, et al.**  ·  `eess.IV`  ·  [abs](https://arxiv.org/abs/2612.18696v1) · [pdf](https://arxiv.org/pdf/2612.18696v1)  ·  relevance 21
<br>matched: `foundation model`, `medical imaging`, `segmentation`

> Biomedical scientists routinely image organisms, structures, and pathologies that are not represented in existing datasets or encountered during the training of segmentation foundation models. Consequently, these models often perform poorly on such data and require adaptation. While annotating a handful of volumes for fine-tuning is often feasible, retraining itself demands substantial compute and, crucially, machine learning expertise that most biomedical scientists lack.…

### 4. [Entropy-Regularized Static-Dynamic Routing of Multi-Atlas Riemannian Connectomes for Multisite RS-FMRI Classification](https://arxiv.org/abs/2612.18648v1)
**Fuad Noman, Raphael C. -W. Phan, Hernando Ombao, et al.**  ·  `eess.SP`  ·  [abs](https://arxiv.org/abs/2612.18648v1) · [pdf](https://arxiv.org/pdf/2612.18648v1)  ·  relevance 21
<br>matched: `connectome`, `fmri`

> Static functional connectivity (FC) provides stable whole-scan representations, whereas dynamic FC captures transient network reconfiguration but is more sensitive to temporal scale and estimation variability. Yet current static--dynamic and multi-atlas approaches address these dimensions separately: they do not explicitly learn a subject- and atlas-specific branch preference between whole-scan and multiscale dynamic Riemannian representations. We propose RESDAR, a…

### 5. [Distinguishing Abstraction from Withholding in LLM Agent Privacy Evaluation](https://arxiv.org/abs/2612.18837v1)
**Yi-Kai Yang, Pei-Cing Huang, Ci-Siang Chen, et al.**  ·  `cs.CR`  ·  [abs](https://arxiv.org/abs/2612.18837v1) · [pdf](https://arxiv.org/pdf/2612.18837v1)  ·  relevance 15
<br>matched: `llm`, `agent`

> Leakage-only success rates do not distinguish sharing a less detailed version of the requested information from withholding it. We study LLM redaction, in which a second model reviews an agent's outgoing messages. We compare eight defense configurations on 182 ConVerse cases in which the benchmark predefines such a version as the acceptable level of disclosure for the requested item, which we call the allowed form. Under the configuration with the lowest attack success rate…

### 6. [Autonomous Inference-Time Scaling for Multimodal Models](https://arxiv.org/abs/2612.18686v1)
**Lidia Troeshestova**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.18686v1) · [pdf](https://arxiv.org/pdf/2612.18686v1)  ·  relevance 15
<br>matched: `large language model`, `llm`, `multimodal`

> This thesis investigates inference-time scaling for text-to-image generation and instruction-guided image editing. Advances in latent diffusion and autoregressive modeling have produced multimodal large language models (MLLMs) that can interpret, generate, and edit images with a single set of weights. Existing inference-time scaling methods often rely on external multimodal or language models, increasing computational costs and limiting accessibility. We propose an…

### 7. [Everyone can See, Few can Read: A Zero-Cost Encrypted Escape Channel for Large Language Models](https://arxiv.org/abs/2612.18866v1)
**Wenchao Du, Yiming Wei, Peisheng Xu, et al.**  ·  `cs.CR`  ·  [abs](https://arxiv.org/abs/2612.18866v1) · [pdf](https://arxiv.org/pdf/2612.18866v1)  ·  relevance 14
<br>matched: `large language model`, `llm`, `agent`

> Current safety oversight of large language models (LLMs) rests on a rarely questioned assumption: if all external agent interactions are logged in plaintext, protected against tampering, and available for subsequent inspection by humans or auditing models, covert communication and escape beyond prescribed boundaries can be effectively contained. We show that in an LLM escape scenario this defense can break down without breaching sandbox permissions, using cryptographic…

### 8. [A diffusion model based on quantum-channel corruption: Application to oral cancer images](https://arxiv.org/abs/2612.18757v1)
**Ada Nuévalos-Gadea, Yolanda Vives-Gilabert, José V. Bagán, et al.**  ·  `quant-ph`  ·  [abs](https://arxiv.org/abs/2612.18757v1) · [pdf](https://arxiv.org/pdf/2612.18757v1)  ·  relevance 13
<br>matched: `diffusion model`, `medical imaging`

> Severe data scarcity and high morphological heterogeneity hinder the training of deep learning models for medical imaging. Standard diffusion models rely almost exclusively on additive Gaussian noise; we investigate whether quantum noise, traditionally viewed as an obstacle in current quantum computers, can serve as a physically motivated degradation mechanism for generative synthesis. We introduce a quantum-inspired diffusion model whose forward process simulates a…

### 9. [HarnessKG: Evolving Hypergraph Memory for LLM Context Engineering](https://arxiv.org/abs/2612.19018v1)
**João Viterbo Vieira, José P. Carvalho, A. Pedro Aguiar**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.19018v1) · [pdf](https://arxiv.org/pdf/2612.19018v1)  ·  relevance 12
<br>matched: `large language model`, `llm`

> Large language models (LLMs) have demonstrated remarkable capabilities, but continue to exhibit structural limitations. They do not inherently learn continuously or maintain persistent memory, and their reasoning can be limited and difficult to audit. The performance of LLM-based systems depends both on model weights and on their harness, the set of mechanisms that determines what information is stored, retrieved, and presented to the model. Context engineering seeks to…

### 10. [What, Where, Why: Explainable Weight-Space Debiasing of Vision-Language Models](https://arxiv.org/abs/2612.18990v1)
**Matteo Morellini, Francesco Gentile, Davide Talon, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.18990v1) · [pdf](https://arxiv.org/pdf/2612.18990v1)  ·  relevance 12
<br>matched: `interpretab`, `explainab`

> Vision-language models can base their predictions on the wrong evidence, relying on spurious context rather than class-defining visual features. Post-hoc debiasing can suppress such shortcuts without retraining the model, but often leaves unclear what is removed, where it resides, and whether useful class evidence is lost. We introduce WeFix, which discovers unknown shortcuts in CLIP and uses mechanistic explanations to guide targeted weight edits. Starting from class names,…

### 11. [TAME: Training-Free Approximate Multiplier Error Compensation for Transformer Accelerators](https://arxiv.org/abs/2612.18973v1)
**Chang Meng, Xiangfei Hu, Yuyang Ye, et al.**  ·  `cs.AR`  ·  [abs](https://arxiv.org/abs/2612.18973v1) · [pdf](https://arxiv.org/pdf/2612.18973v1)  ·  relevance 12
<br>matched: `transformer`, `large language model`, `llm`

> Approximate multipliers (AxMs) offer a promising way to reduce power consumption and latency in AI accelerators. When AxMs are used in transformer models such as large language models (LLMs) and vision transformers (ViTs), AxM errors accumulate across layers and degrade model accuracy. Existing methods recover accuracy in ViTs through AxM-aware retraining, but retraining LLMs is prohibitively expensive. To address this, we propose TAME, a training-free AxM error compensation…

### 12. [Keep the Receipts: A Justification Ledger Helps Open LLMs Approach Frontier Performance on Dialogue Revision](https://arxiv.org/abs/2612.18963v1)
**Sanjay Raghavendra, Zefang Liu, Kushal Chawla, et al.**  ·  `cs.CL`  ·  [abs](https://arxiv.org/abs/2612.18963v1) · [pdf](https://arxiv.org/pdf/2612.18963v1)  ·  relevance 12
<br>matched: `large language model`, `llm`

> Users change their minds. If a user moves a bus trip from March 3 to March 5, an assistant must update the bus, drop or update the hotel check-in and the concert date that copied the old date, keep everything else, and stay correct if the user later brings the original date back. We introduce SGD-RA (Schema-Guided Dialogue, revision-augmented), 1,065 such revisions built from the Schema-Guided Dialogue dataset, whose gold states a symbolic operator computes, and we score…


<sub>Generated 2026-12-14 04:23 UTC via the arXiv API.</sub>

---

## Archive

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
- [2026-10-16](digests/2026-10-16.md) — 12 papers
- [2026-10-15](digests/2026-10-15.md) — 12 papers
- [2026-10-14](digests/2026-10-14.md) — 12 papers
- [2026-10-13](digests/2026-10-13.md) — 12 papers

_…and 104 earlier digests in [`digests/`](digests/)._

---

<sub>Built by [Tong Chen](https://tongchen2010.github.io). MIT licensed. Paper
metadata © their authors, via arXiv.</sub>
