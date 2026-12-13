# Daily AI/ML arXiv Digest

An automated pipeline that, **every day**, pulls the newest papers from
[arXiv](https://arxiv.org/) across machine learning, computer vision, NLP, and
medical/neuro imaging, ranks them against a research-interest profile, and
publishes a dated digest. It runs entirely on GitHub Actions — no server, no
manual step.

**Latest digest: 2026-12-13** · browse the full archive below.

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

# arXiv AI/ML digest — 2026-12-13

_The 12 most relevant new papers across `cs.LG`, `cs.AI`, `cs.CV`, `cs.CL`, `eess.IV`, `q-bio.NC`, ranked against a neuro-AI interest profile. Auto-generated._

### 1. [Cognitive Zeitgeist: Interactive Framework to map how Tools impact Humans](https://arxiv.org/abs/2612.17326v1)
**Nataliya Kosmyna, Eugene Hauptmann, Diane Balallo, et al.**  ·  `cs.HC`  ·  [abs](https://arxiv.org/abs/2612.17326v1) · [pdf](https://arxiv.org/pdf/2612.17326v1)  ·  relevance 22
<br>matched: `alzheimer`, `dementia`, `neurodegenerative`, `large language model`, `llm`

> Humans are fragile species, we evolved to survive in societies, working together, relying closely on how we model other humans' performance and behaviors, ultimately making information our survival currency. Cognitively, there is a tax on all information we input, output, process, keep, remember, and even when we forget. We built tools to help ourselves with all types of cognitive tasks, from students who are learning to older adults living with neurodegenerative diseases…

### 2. [MI-MMSearch: Multi-Image Vision Centric Benchmark for Multimodal Agentic Search](https://arxiv.org/abs/2612.17347v1)
**Kartik Narayan, Tian Cao, Zhen Yang, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.17347v1) · [pdf](https://arxiv.org/pdf/2612.17347v1)  ·  relevance 21
<br>matched: `large language model`, `llm`, `agent`, `multimodal`

> Multimodal large language models (MLLMs) are now capable of leveraging external search tools for visual question answering. However, existing multimodal deep research systems still exhibit shallow multimodal reasoning. Current benchmarks typically rely on a single image, after which retrieval and reasoning proceed largely in the textual domain. Likewise, most data generation pipelines remain text-centric, using images primarily as retrieval cues rather than integral…

### 3. [In Silico Analysis of Visual Property Representations Across Cortical Regions and Representational Metrics](https://arxiv.org/abs/2612.17289v1)
**Navve Wasserman, Colin Conwell**  ·  `q-bio.NC`  ·  [abs](https://arxiv.org/abs/2612.17289v1) · [pdf](https://arxiv.org/pdf/2612.17289v1)  ·  relevance 15
<br>matched: `cortical`, `fmri`

> Visual neuroscience often faces a tradeoff between experimental control and stimulus richness: tightly controlled studies typically probe a small number of properties, whereas natural-image datasets provide scale and realism, but contain many entangled sources of variation. We introduce an in silico framework that combines generative image editing with image-to-fMRI models to study controlled variation in naturalistic face images. We vary one facial property at a time within…

### 4. [AgentOpt v0.2 Technical Report: Cost-Efficient Multi-Objective Client-Side Optimization for LLM Agent Systems](https://arxiv.org/abs/2612.17228v1)
**Yueli He, Haotai Weng, Aavyan Kapoor, et al.**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.17228v1) · [pdf](https://arxiv.org/pdf/2612.17228v1)  ·  relevance 15
<br>matched: `llm`, `agent`

> Choosing a model for each role in an LLM workflow requires comparing complete assignments on task quality and deployment cost. Evaluating every assignment becomes expensive as the number of roles and candidate models grows. AgentOpt is a framework-agnostic software package for evaluating and selecting LLM agent configurations. It tracks model usage, cost, and latency while evaluating candidate model assignments. Building on the single-objective search in v0.1, v0.2 adds…

### 5. [MM-SkillBench & MM-SkillRouter: Benchmarking and Routing Multimodal Skills for Agents](https://arxiv.org/abs/2612.17174v1)
**Siqi Wan, Jingwen Chen, Yehao Li, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.17174v1) · [pdf](https://arxiv.org/pdf/2612.17174v1)  ·  relevance 15
<br>matched: `agent`, `multimodal`

> Agent performance increasingly depends on the ability to understand, select and reuse external skills. Recent skill routing methods begin to equip agents with suitable skills by encoding each skill into textual representations, and then retrieving the most relevant skill for a given user request. However, text-only skills may be insufficient enough to capture the full information required for agent execution. Particularly, for multimodal tasks, this text-only format weakens…

### 6. [CAFE: Cost-efficient Agentic Explanation of SAE Features via Stagnation-aware Early Stopping](https://arxiv.org/abs/2612.17119v1)
**Jiaojiao Han, Zhenjie Wan, Xiujin Liu, et al.**  ·  `cs.CL`  ·  [abs](https://arxiv.org/abs/2612.17119v1) · [pdf](https://arxiv.org/pdf/2612.17119v1)  ·  relevance 15
<br>matched: `large language model`, `llm`, `agent`, `interpretab`

> Sparse Autoencoders (SAEs) have improved the interpretability of large language models (LLMs) by decomposing dense representations into sparse features, but explaining these features remains a significant challenge. Recent agentic explainers tackle this problem by iterative hypothesis refinement and activation-based tests. However, refinement can continue even when additional tests yield only marginal improvements, resulting in substantial token consumption. To address this…

### 7. [VOLT: 3D Medical Foundation Model for Volumetric Latent Tokenization](https://arxiv.org/abs/2612.17316v1)
**Gayatri Deshmukh, Onkar Susladkar, Kiet A. Nguyen, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.17316v1) · [pdf](https://arxiv.org/pdf/2612.17316v1)  ·  relevance 14
<br>matched: `foundation model`, `segmentation`, `multimodal`

> Medical foundation model (FM) development faces a critical trade-off between semantically aligned multimodal models constrained by paired data and scalable scan-only models with weaker clinical grounding, compounded by volumetric anisotropy and the scarcity of paired scan-text data. To bridge this gap, we introduce VOLT, a 3D medical FM for high-fidelity volumetric tokenization trained through a two-stage report-free pretraining strategy. Stage-1 learns robust through-plane…

### 8. [Weighted Copula-Veto for Robust and Efficient Layer Pruning of Large Language Models](https://arxiv.org/abs/2612.17189v1)
**Miyeon Kim, Yoonseo Chung, Richeng Xuan, et al.**  ·  `cs.CL`  ·  [abs](https://arxiv.org/abs/2612.17189v1) · [pdf](https://arxiv.org/pdf/2612.17189v1)  ·  relevance 12
<br>matched: `large language model`, `llm`

> Layer pruning provides direct wall-clock acceleration for Large Language Models (LLMs), but existing methods typically rely on a single evaluation metric---such as loss sensitivity, cosine similarity, or perplexity---to select pruning layers. Our preliminary analysis reveals that these metrics capture complementary structural properties, and their integration is most effective under a conservative veto strategy, which safeguards a layer if even a single metric strongly…

### 9. [Do LLMs Notice Implausible Tabular Values During Prediction?](https://arxiv.org/abs/2612.17152v1)
**Hoon Cho, Emily Black**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.17152v1) · [pdf](https://arxiv.org/pdf/2612.17152v1)  ·  relevance 12
<br>matched: `large language model`, `llm`

> Large language models (LLMs) are increasingly used for decision support in high-stakes domains such as healthcare, where tabular inputs may contain erroneous inputs that show up as out-of-distribution (OOD) values, potentially leading to incorrect diagnoses or other impactful decisions. In this work, we study (1) how well LLMs flag OOD inputs and (2) how such inputs influence predictions. We introduce a controlled perturbation framework for measuring the effects of OOD…

### 10. [Validating the Decision Basis of LLM Resume Screeners](https://arxiv.org/abs/2612.17139v1)
**Hoon Cho, Eliza H. Berman, Emily Black**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.17139v1) · [pdf](https://arxiv.org/pdf/2612.17139v1)  ·  relevance 12
<br>matched: `large language model`, `llm`

> Large language models (LLMs) are increasingly used to screen job applicants, raising concerns about their efficacy and fairness. Existing audits of LLM hiring examine decisions: whether outcomes differ across demographic groups, or whether more qualified candidates are preferred in aggregate. Such audits cannot reveal how a model weighs each qualification, or whether it weighs them the same way for different applicants, both of which bear on legal requirements to demonstrate…

### 11. [LLM-Human Agreement in AES: A Meta-Analysis of Studies Using TOEFL11](https://arxiv.org/abs/2612.17029v1)
**Hongli Li, Che-Han Chen, Chiho Young-Johnson, et al.**  ·  `cs.CL`  ·  [abs](https://arxiv.org/abs/2612.17029v1) · [pdf](https://arxiv.org/pdf/2612.17029v1)  ·  relevance 12
<br>matched: `large language model`, `llm`

> Reported agreement between large language model (LLM) scores and human ratings in automated essay scoring (AES) varies substantially across studies, which differ in educational contexts, writing tasks, datasets, scoring rubrics, prompting strategies, model types, and agreement metrics, etc. To improve comparability, this meta-analysis focused on studies using the TOEFL11 corpus and reporting quadratic weighted kappa (QWK). A systematic search of published and unpublished…

### 12. [Understanding and Harnessing Latent Knowledge in Large Foundation Models](https://arxiv.org/abs/2612.17246v1)
**Fei Shen, Linrui Xu, Chuancheng Shi, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.17246v1) · [pdf](https://arxiv.org/pdf/2612.17246v1)  ·  relevance 11
<br>matched: `foundation model`, `agent`

> Large foundation models (LFMs) acquire knowledge that they do not always express or use reliably. For example, rephrasing a question can disrupt factual recall, while a model can answer a visual question correctly without using the image. To study this gap, we define latent knowledge as learned information and regularities whose expression or use is limited under specified task and access conditions. We trace its formation and organization, relate it to parametric and…


<sub>Generated 2026-12-13 05:13 UTC via the arXiv API.</sub>

---

## Archive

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
- [2026-10-12](digests/2026-10-12.md) — 12 papers

_…and 103 earlier digests in [`digests/`](digests/)._

---

<sub>Built by [Tong Chen](https://tongchen2010.github.io). MIT licensed. Paper
metadata © their authors, via arXiv.</sub>
