# Daily AI/ML arXiv Digest

An automated pipeline that, **every day**, pulls the newest papers from
[arXiv](https://arxiv.org/) across machine learning, computer vision, NLP, and
medical/neuro imaging, ranks them against a research-interest profile, and
publishes a dated digest. It runs entirely on GitHub Actions — no server, no
manual step.

**Latest digest: 2026-12-17** · browse the full archive below.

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

# arXiv AI/ML digest — 2026-12-17

_The 12 most relevant new papers across `cs.LG`, `cs.AI`, `cs.CV`, `cs.CL`, `eess.IV`, `q-bio.NC`, ranked against a neuro-AI interest profile. Auto-generated._

### 1. [Subgroup Specific Explainable Multimodal AI for Precision Diagnosis of Mild Cognitive Impairment in Alzheimer's Disease and Related Dementias](https://arxiv.org/abs/2612.25772)
**Selva Kumar Maran, Anirudh Sowrirajan, Nagaraj D Halemani, et al.**  ·  `q-bio.QM`  ·  [abs](https://arxiv.org/abs/2612.25772) · [pdf](https://arxiv.org/pdf/2612.25772)  ·  relevance 64
<br>matched: `alzheimer`, `dementia`, `neurodegenerative`, `neuroimaging`, `interpretab`, `explainab`

> Alzheimer's disease (AD) is a multifactorial and heterogeneous neurodegenerative disorder for which early, accurate diagnosis remains a major clinical challenge. Existing artificial intelligence (AI) studies aimed at differentiating mild cognitive impairment (MCI) individuals from those of cognitively normal (CN), report considerable variability in diagnostic accuracy. In this study, we developed an interpretable deep learning framework that integrates multimodal data from…

### 2. [BrainTRACE v2: Benchmarking Vision-Language Models and Tool-Using Agents on Multi-Disease, Longitudinal Brain MRI](https://arxiv.org/abs/2612.27086)
**Qizhen Lan, Hang Zhang, Xiangchen Guan, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.27086) · [pdf](https://arxiv.org/pdf/2612.27086)  ·  relevance 30
<br>matched: `brain mri`, `longitudinal`, `agent`

> Radiologists read brain MRIs through a sequence of visual judgments across patient visits and synthesize their findings into a written report. However, existing vision-language model (VLM) benchmarks only ask isolated questions on preselected 2D slices, while medical agent benchmarks restrict brain tasks to tumor cohorts and omit written reports. To bridge these gaps, we introduce BrainTRACE v2, the first benchmark to evaluate clinical brain MRI reading from initial triage…

### 3. [Attention-based Routing for Interpretable Multimodal Brain Encoding](https://arxiv.org/abs/2612.25194)
**Pinyuan Feng, Ethan Hwang, Richard Antonello, et al.**  ·  `q-bio.NC`  ·  [abs](https://arxiv.org/abs/2612.25194) · [pdf](https://arxiv.org/pdf/2612.25194)  ·  relevance 29
<br>matched: `cortical`, `brain network`, `fmri`, `interpretab`, `multimodal`

> Understanding how the brain processes information across sensory modalities in naturalistic settings remains a central challenge in cognitive computational neuroscience. Despite recent progress in multimodal brain encoding driven by the rapid advancement of deep learning, many existing approaches combine representations from pretrained modality-specific models using static aggregation or linear readouts, and therefore do not explicitly capture how information is selectively…

### 4. [A Self-Supervised Foundation Model for Cellular Morphology in Computational Pathology](https://arxiv.org/abs/2612.26689)
**Kaiwen Sun, Qing Xia, Hui Sun, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.26689) · [pdf](https://arxiv.org/pdf/2612.26689)  ·  relevance 23
<br>matched: `self-supervised`, `foundation model`, `transformer`

> Computational pathology relies on visual representations that transfer across diagnostic and prognostic tasks. Most pathology foundation models learn from tissue patches, combining information from multiple cells and the surrounding stroma in a single regional embedding. Although effective for tissue-level analysis, this aggregation obscures subtle differences in cell morphology and makes it difficult to distinguish intrinsic cellular features from tissue architecture. We…

### 5. [Benchmarking and Advancing Physical Reasoning in Large Language Models Through Agents](https://arxiv.org/abs/2612.25837)
**Raghavendra Thakur, Bhavya Thakur**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.25837) · [pdf](https://arxiv.org/pdf/2612.25837)  ·  relevance 21
<br>matched: `large language model`, `llm`, `agent`, `retrieval-augmented`

> A robot that handles objects needs some working knowledge of how they behave, and most language systems were not built for that. We ask whether an off-the-shelf large language model (LLM), given the right scaffolding, can act as a physical reasoning engine for robotics without any specialized training. We built a 200-case benchmark covering ten physics domains from manipulation and locomotion, and specified nine agent architectures, of which seven are scored: six LLM agents…

### 6. [Human brain maps shape psychological response profiles in LLMs](https://arxiv.org/abs/2612.26929)
**Leo Chi U Seak, Veith Weilnhammer, Raymond J. Dolan**  ·  `q-bio.NC`  ·  [abs](https://arxiv.org/abs/2612.26929) · [pdf](https://arxiv.org/pdf/2612.26929)  ·  relevance 21
<br>matched: `neuroimaging`, `cortical`, `large language model`, `llm`

> Can human brain maps guide how a large language model answers psychological questionnaires? Using a fixed brain encoder, we trained adapters to align predicted brain responses to neutral text with cortical maps derived from functional neuroimaging studies. We supplied no questionnaire items or example answers during training. Maps associated with depression and anxiety each increased symptom endorsement on both questionnaires, with little change on an empathy questionnaire.…

### 7. [RingMo-Embedding: Structured Spatiotemporal Representation Learning for Earth Observation](https://arxiv.org/abs/2612.25836)
**Di Jiang, Chang Ge, Wanxuan Lu, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.25836) · [pdf](https://arxiv.org/pdf/2612.25836)  ·  relevance 20
<br>matched: `representation learning`, `foundation model`, `segmentation`, `multimodal`

> Geospatial embeddings provide reusable representations for Earth observation (EO), but features effective for surface recognition may be insufficient for predicting surface evolution or reconstructing fine spatial structures. Temporal aggregation may entangle persistent properties with gradual, recurring, and rapid changes, while spatial compression can weaken boundary and geometric information. Irregular sampling, missing modalities, and variable observation quality…

### 8. [Conditioning Placement and Inter-Agent Propagation in Joint Diffusion Models](https://arxiv.org/abs/2612.26556)
**Annajoyce Mariani, Kira Maag, Hanno Gottschalk**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.26556) · [pdf](https://arxiv.org/pdf/2612.26556)  ·  relevance 19
<br>matched: `diffusion model`, `generative model`, `transformer`, `agent`

> In a generative model for multi-agent behavior, conditioning one agent can affect the behavior of other generated agents. In iterative generators such as diffusion models, the extent of this propagation may depend on where the condition is introduced, and subsequent denoising steps can provide an indirect propagation path even when the input is introduced after all inter-agent attention operations in the current step. We investigate this effect in a transformer-based…

### 9. [Calibrating Agentic LLMs for Clinical Prediction](https://arxiv.org/abs/2612.25160)
**Zheqi Lv, Fuying Ding, Meihan Wei, et al.**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.25160) · [pdf](https://arxiv.org/pdf/2612.25160)  ·  relevance 18
<br>matched: `large language model`, `llm`, `agent`

> Agentic Large Language Models (LLMs) show great promise in clinical prediction using real-world clinical data. While recent studies have primarily examined their discrimination performance, their calibration performance (that is, whether predicted probabilities accurately reflect absolute clinical risk) remains largely unknown. This gap limits their use in high-stakes medical settings, where well-calibrated risk estimates are essential for guiding treatment and prevention…

### 10. [Skydive Duo: Bridge, Don't Swallow -- A Differentiable Latent Harness for Frozen-LM Multimodality and Full-Duplex Speech](https://arxiv.org/abs/2612.27098)
**Qize Yu, Ziteng Cui, Yue Chen, et al.**  ·  `cs.CL`  ·  [abs](https://arxiv.org/abs/2612.27098) · [pdf](https://arxiv.org/pdf/2612.27098)  ·  relevance 18
<br>matched: `foundation model`, `large language model`, `llm`, `multimodal`

> Bridging modalities matters. It determines how a large language model (LLM) perceives, reasons over, and acts upon continuous sensory streams without sacrificing post-trained intelligence. Yet prevailing designs either force the LLM to swallow raw tokens via brute-force alignment that degrades reasoning, or chain frozen models through discrete text harnesses that strip paralinguistic cues, sever gradients, and enforce turn-by-turn waiting. Observing that frozen linear layers…

### 11. [Grounding Beats Evolution: An Ablation Study of Literature-Grounded LLM Agents for Alpha Factor Research](https://arxiv.org/abs/2612.25399)
**Luca W\"urker**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.25399) · [pdf](https://arxiv.org/pdf/2612.25399)  ·  relevance 18
<br>matched: `large language model`, `llm`, `agent`

> Alpha factors are the predictive market signals at the core of systematic investing. Their discovery is automated today by evolutionary search over candidate formulas, and the newest systems place large language models inside that loop for mutation and recombination. In this paper, we built an agentic alpha-research system built in this tradition and then measured which of its parts actually earn their place. Agents ground their hypotheses in a knowledge graph over 1,723…

### 12. [Model Specializer: An Agentic System to Democratize LLM Fine-Tuning](https://arxiv.org/abs/2612.25603)
**Chufan Gao, Timo Kohlberger, Tiffany Chen, et al.**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.25603) · [pdf](https://arxiv.org/pdf/2612.25603)  ·  relevance 18
<br>matched: `large language model`, `llm`, `agent`

> Adapting large language models (LLMs) to specialized tasks can substantially improve their utility in high-stakes domains such as biomedicine, law, and climate science. However, the domain experts best positioned to define these tasks typically lack the machine learning expertise to train and evaluate models. Beyond configuring fine-tuning, there are critical machine learning methodological design decisions that existing low-code solutions do not address, such as selecting…


<sub>Generated 2026-12-17 18:25 UTC via the arXiv API.</sub>

---

## Archive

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
- [2026-10-21](digests/2026-10-21.md) — 12 papers
- [2026-10-20](digests/2026-10-20.md) — 12 papers
- [2026-10-19](digests/2026-10-19.md) — 12 papers
- [2026-10-18](digests/2026-10-18.md) — 12 papers
- [2026-10-17](digests/2026-10-17.md) — 12 papers
- [2026-10-16](digests/2026-10-16.md) — 12 papers

_…and 107 earlier digests in [`digests/`](digests/)._

---

<sub>Built by [Tong Chen](https://tongchen2010.github.io). MIT licensed. Paper
metadata © their authors, via arXiv.</sub>
