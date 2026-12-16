# Daily AI/ML arXiv Digest

An automated pipeline that, **every day**, pulls the newest papers from
[arXiv](https://arxiv.org/) across machine learning, computer vision, NLP, and
medical/neuro imaging, ranks them against a research-interest profile, and
publishes a dated digest. It runs entirely on GitHub Actions — no server, no
manual step.

**Latest digest: 2026-12-16** · browse the full archive below.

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

# arXiv AI/ML digest — 2026-12-16

_The 12 most relevant new papers across `cs.LG`, `cs.AI`, `cs.CV`, `cs.CL`, `eess.IV`, `q-bio.NC`, ranked against a neuro-AI interest profile. Auto-generated._

### 1. [SPOT: Spotting Product incOnsistencies Through Multimodal Representation Learning](https://arxiv.org/abs/2612.24215)
**Federico Cocchi, Virginia Negri, Brayan Impata**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.24215) · [pdf](https://arxiv.org/pdf/2612.24215)  ·  relevance 25
<br>matched: `representation learning`, `medical imaging`, `multimodal`

> Grounded multimodal systems presuppose that the evidence they consume is mutually supporting--that visual and textual elements describing the same entity agree. Verifying that this holds is a fundamental challenge in any domain where structured metadata accompanies visual content, from e-commerce product pages and digital publishing to medical imaging catalogs. We study the problem in e-commerce, where product images, titles, bullet points, and descriptions must remain…

### 2. [NERVE: Noise-Variability-Robust EEG Foundation Model with Soft Electrode-Cortical Interactions](https://arxiv.org/abs/2612.23873)
**Hyunwoo Seo, Byeongyeon So, Jiwon Kim, et al.**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.23873) · [pdf](https://arxiv.org/pdf/2612.23873)  ·  relevance 23
<br>matched: `cortical`, `foundation model`, `transformer`

> Electroencephalography (EEG) is central to brain-computer interfaces (BCIs) and many clinical applications, measuring electrical brain activity. Recently, EEG foundation models have gained attention as task-agnostic, universal representation learners, addressing heterogeneity across tasks and datasets. However, prior work largely focuses on handling signals with diverse formats and often overlooks signal acquisition challenges, including low signal-to-noise ratios (SNR),…

### 3. [An Evidence-Constrained Multi-Agent Framework Driven by LLM for Auditable Mechanical Design with Closed-Loop Design-Analysis Verification](https://arxiv.org/abs/2612.22966)
**Haoxuan Liu, Mingjiu Yang, Yaxuan Bo, et al.**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.22966) · [pdf](https://arxiv.org/pdf/2612.22966)  ·  relevance 21
<br>matched: `large language model`, `llm`, `agent`, `retrieval-augmented`

> To address issues in applying large language model (LLM) agents to long-cycle mechanical design, such as knowledge retrieved via retrieval-augmented generation (RAG) not being enforced as computational prerequisites, unreliable representation of engineering states through dialogue history, outdated results propagating due to lack of dependency-aware failure mechanisms for parameter changes, and process standards relying on fragile prompting rather than code-level…

### 4. [Tangram-DGU: Benchmarking Design Generation and Understanding in Multimodal Large Language Models](https://arxiv.org/abs/2612.24433)
**Zeping Li, Martin Bell, Fang Chen, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.24433) · [pdf](https://arxiv.org/pdf/2612.24433)  ·  relevance 21
<br>matched: `large language model`, `llm`, `multimodal`

> Real-world design requires arranging elements in appropriate spatial configurations so that the resulting composition is both geometrically coherent and semantically expressive. Human observers naturally group spatially proximate elements into perceptual wholes, allowing meaning to emerge from their composition. Multimodal Large Language Models (MLLMs) are rapidly reshaping design workflows, yet their ability to generate and understand such compositional designs has not been…

### 5. [CompJudge: Fine-Grained Comparative Evaluation using Multimodal LLM for Subject-Driven Generation](https://arxiv.org/abs/2612.23734)
**Nam Hyeon-Woo, Wenbin Ouyang, Ciprian Corneanu**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.23734) · [pdf](https://arxiv.org/pdf/2612.23734)  ·  relevance 21
<br>matched: `llm`, `interpretab`, `multimodal`

> Subject-driven generation (SDG) evaluation using multi-modal LLMs (MLLMs) provides better interpretability and stronger alignment with human judgment than traditional embedding-based methods. However, MLLM-as-a-Judge scores are limited in differentiating between error and error-free SDG images. In this paper, we propose CompJudge, which overcomes these limitations by introducing comparative capabilities to MLLM-as-a-Judge and recalibrating scores based on comparison results.…

### 6. [Composed Image Retrieval for Cultural Heritage Collections through Query Reformulation with Generative Multimodal Large Language Models](https://arxiv.org/abs/2612.24609)
**Fan Xu, Yahanaa Mathansingh, Luis A. Leiva**  ·  `cs.IR`  ·  [abs](https://arxiv.org/abs/2612.24609) · [pdf](https://arxiv.org/pdf/2612.24609)  ·  relevance 21
<br>matched: `large language model`, `llm`, `multimodal`

> Composed Image Retrieval (CIR) aims to retrieve target images from an image gallery by combining a reference image with a textual modifier describing desired semantic changes. While recent CIR approaches operate primarily in a shared multimodal embedding space to perform CIR tasks, this paper empirically investigates a generative single-modality formulation for cultural heritage collections. Using a CIR benchmark designed for Galleries, Libraries, Archives, and Museums…

### 7. [NeoGFM: A Prior-Fitted Graph Foundation Model for Node and Link Tasks](https://arxiv.org/abs/2612.25112)
**Borun Shi, Alfred Clemedtson**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.25112) · [pdf](https://arxiv.org/pdf/2612.25112)  ·  relevance 20
<br>matched: `graph neural network`, `graph neural`, `foundation model`, `transformer`

> Graphs naturally represent a variety of real-world connected data. Many graph problems map to predictive tasks on nodes and edges. Classical algorithmic methods and supervised machine learning models such as graph neural networks have been used to solve such problems. However, they often underperform, are bottlenecked by expressiveness, or require significant end-user expertise. Recent advances in prior-data fitted networks on tabular data have revolutionized classification…

### 8. [Multimodal Foundation Models for Natural Hazard Monitoring and Forecasting: Methods, Benchmarks, and Perspectives](https://arxiv.org/abs/2612.23292)
**Qingsong Xu, Yao Li, Jonathan L. Bamber, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.23292) · [pdf](https://arxiv.org/pdf/2612.23292)  ·  relevance 20
<br>matched: `foundation model`, `agent`, `multimodal`

> As climate change intensifies and human exposure expands, effective monitoring and forecasting of natural hazards are increasingly important for disaster risk reduction. Yet monitoring and forecasting have largely developed as separate research streams: monitoring focuses on extracting observed hazard states from Earth observation (EO) data, whereas forecasting seeks to predict their subsequent spatiotemporal evolution. This fragmentation limits systematic comparison across…

### 9. [Scalable Runtime Safety Enforcement for Tool-Using LLM Agents via Learned Safety Games](https://arxiv.org/abs/2612.23339)
**Ruiyang Xu, Shimeng Dai, Xinyu Qiu, et al.**  ·  `cs.CR`  ·  [abs](https://arxiv.org/abs/2612.23339) · [pdf](https://arxiv.org/pdf/2612.23339)  ·  relevance 18
<br>matched: `large language model`, `llm`, `agent`

> Tool-using large language model (LLM) agents increasingly operate as stateful software systems, making safe execution of external actions a key reliability concern. Prompt-injection attacks can induce harmful tool calls, while runtime defenses based on exact model checking face state-space explosion. We propose a scalable runtime shielding framework that formulates tool-call enforcement as a two-player safety game and learns intervention strategies through self-play and…

### 10. [Agentic AI for Real-World Evidence-Driven Eligibility Optimization in Clinical Trials](https://arxiv.org/abs/2612.23428)
**Xiaodi Li, Sai Vuruma, Sunyang Fu, et al.**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.23428) · [pdf](https://arxiv.org/pdf/2612.23428)  ·  relevance 18
<br>matched: `alzheimer`, `longitudinal`, `agent`, `interpretab`

> Objective: To develop and evaluate an agentic AI framework for optimizing clinical trial eligibility by integrating protocol information, real-world feasibility, and treatment-outcome heterogeneity, using Alzheimer's disease trial NCT00428389 and Mayo Clinic data. Methods: We adapted the trial to longitudinal medication trajectories, defining donepezil-only, donepezil-to-rivastigmine switching, and rivastigmine-only cohorts. Criteria were classified as strict inclusion,…

### 11. [A multi-sequence MRI foundation model for rectal cancer assessment](https://arxiv.org/abs/2612.23765)
**Jia Yu, Qiong Ma, Liheng Liu, et al.**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.23765) · [pdf](https://arxiv.org/pdf/2612.23765)  ·  relevance 18
<br>matched: `foundation model`, `transformer`, `medical imaging`, `multimodal`

> Rectal magnetic resonance imaging (MRI) guides rectal cancer management, yet qualitative interpretation suffers from inter-observer variability, while existing models remain task-specific or lack staging specificity. Here we present RectalFM, a disease-focused vision--language foundation model pretrained on 21,626 routine rectal MRI examinations and reports using hierarchical multi-sequence aggregation, multimodal supervision and random sequence dropout. Across 1,646…

### 12. [Coordinated Participatory Sensing in Cities through Large Language Model Agents](https://arxiv.org/abs/2612.23952)
**Xusen Guo, Mingxing Peng, Hai Yang, et al.**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.23952) · [pdf](https://arxiv.org/pdf/2612.23952)  ·  relevance 18
<br>matched: `large language model`, `llm`, `agent`

> Participatory sensing can extend urban observation beyond fixed monitoring infrastructure, but coordinating sensing needs with distributed participant mobility under changing urban conditions remains challenging. We present CoSense, a framework for participatory sensing in cities, using role-specific large language model (LLM) agents to coordinate route generation, participant recruitment, and plan adaptation under explicit mobility and environmental constraints. We evaluate…


<sub>Generated 2026-12-16 21:44 UTC via the arXiv API.</sub>

---

## Archive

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
- [2026-10-16](digests/2026-10-16.md) — 12 papers
- [2026-10-15](digests/2026-10-15.md) — 12 papers

_…and 106 earlier digests in [`digests/`](digests/)._

---

<sub>Built by [Tong Chen](https://tongchen2010.github.io). MIT licensed. Paper
metadata © their authors, via arXiv.</sub>
