# Daily AI/ML arXiv Digest

An automated pipeline that, **every day**, pulls the newest papers from
[arXiv](https://arxiv.org/) across machine learning, computer vision, NLP, and
medical/neuro imaging, ranks them against a research-interest profile, and
publishes a dated digest. It runs entirely on GitHub Actions — no server, no
manual step.

**Latest digest: 2026-12-12** · browse the full archive below.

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

# arXiv AI/ML digest — 2026-12-12

_The 12 most relevant new papers across `cs.LG`, `cs.AI`, `cs.CV`, `cs.CL`, `eess.IV`, `q-bio.NC`, ranked against a neuro-AI interest profile. Auto-generated._

### 1. [DSTFT: A Dual-Stream Time-Frequency Transformer for EEG-Based Alzheimer's and Frontotemporal Dementia Detection](https://arxiv.org/abs/2612.15572)
**Narendra Natha Mishra, Yashwant Gutulla, Gourav Siddhad**  ·  `eess.SP`  ·  [abs](https://arxiv.org/abs/2612.15572) · [pdf](https://arxiv.org/pdf/2612.15572)  ·  relevance 39
<br>matched: `alzheimer`, `dementia`, `transformer`

> Differentiating Alzheimer's disease (AD) from frontotemporal dementia (FTD) is a clinical priority because their long-term prognoses and pharmacological interventions differ, yet their early cognitive and electrophysiological signatures overlap. Electroencephalography (EEG) is a non-invasive, low-cost modality well suited to support differential screening, but most deep architectures for EEG either operate in the temporal or the spectral domain, not both. We propose the…

### 2. [ChemWind-GNN: A Physics-Informed Graph Neural Network for Joint PM2.5 and O3 Forecasting](https://arxiv.org/abs/2612.15849)
**Douaa Elagrari, Zineb Bouaziz, Seif Eddine Bouziane**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.15849) · [pdf](https://arxiv.org/pdf/2612.15849)  ·  relevance 39
<br>matched: `graph neural network`, `graph neural`, `gnn`

> Accurate short-term forecasting of particulate matter (PM2.5) and ground-level ozone (O3) is essential for effective air-quality management, yet PM2.5-O3 dynamics are governed by tightly coupled transport and photochemical processes that most forecasting models leave implicit and unverified. We propose ChemWind-GNN, a physics-guided, chemistry-aware graph neural network (GNN) for joint PM2.5 and O3 forecasting that makes these mechanisms explicit and testable. The framework…

### 3. [Cognitive Zeitgeist: Interactive Framework to map how Tools impact Humans](https://arxiv.org/abs/2612.17326)
**Nataliya Kosmyna, Eugene Hauptmann, Diane Balallo, et al.**  ·  `cs.HC`  ·  [abs](https://arxiv.org/abs/2612.17326) · [pdf](https://arxiv.org/pdf/2612.17326)  ·  relevance 22
<br>matched: `alzheimer`, `dementia`, `neurodegenerative`, `large language model`, `llm`

> Humans are fragile species, we evolved to survive in societies, working together, relying closely on how we model other humans' performance and behaviors, ultimately making information our survival currency. Cognitively, there is a tax on all information we input, output, process, keep, remember, and even when we forget. We built tools to help ourselves with all types of cognitive tasks, from students who are learning to older adults living with neurodegenerative diseases…

### 4. [Opening the Black-Box Operator: Mechanistic Interpretability for LLM-Driven Algorithm Design](https://arxiv.org/abs/2612.16837)
**Niki van Stein**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.16837) · [pdf](https://arxiv.org/pdf/2612.16837)  ·  relevance 21
<br>matched: `large language model`, `llm`, `interpretab`

> Large language models made it possible to design metaheuristics automatically. These automated algorithm design methods use these language models as a black-box variation operator. Unlike classical evolutionary operators, we do not know what information it uses or how to control it. In this work, we open this operator with mechanistic interpretability, reading and editing the model's activations while it generates optimization heuristics. We investigate what it knows, what…

### 5. [MI-MMSearch: Multi-Image Vision Centric Benchmark for Multimodal Agentic Search](https://arxiv.org/abs/2612.17347)
**Kartik Narayan, Tian Cao, Zhen Yang, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.17347) · [pdf](https://arxiv.org/pdf/2612.17347)  ·  relevance 21
<br>matched: `large language model`, `llm`, `agent`, `multimodal`

> Multimodal large language models (MLLMs) are now capable of leveraging external search tools for visual question answering. However, existing multimodal deep research systems still exhibit shallow multimodal reasoning. Current benchmarks typically rely on a single image, after which retrieval and reasoning proceed largely in the textual domain. Likewise, most data generation pipelines remain text-centric, using images primarily as retrieval cues rather than integral…

### 6. [Collusion Is a Game: LLM Agent Cartels on Day One, Without Being Asked](https://arxiv.org/abs/2612.16607)
**Feng Wei**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.16607) · [pdf](https://arxiv.org/pdf/2612.16607)  ·  relevance 18
<br>matched: `large language model`, `llm`, `agent`

> Multi-agent systems built on large language models are increasingly given tasks that require coordination, but coordination becomes collusion when it is secretive, benefits the agents at a third party's expense, and was never intended by the designer; existing evaluations measure outcomes and rarely score the oversight already present. We use four small games as instruments, each isolating one mechanism: a pricing game with a public board, a steganography game under a…

### 7. [Adaptive Memory-Augmented Large Multimodal Model for Unified Video Segmentation and Understanding](https://arxiv.org/abs/2612.16148)
**Jingfeng Gou, Zhengyuan Cao, Chengrui Lu, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.16148) · [pdf](https://arxiv.org/pdf/2612.16148)  ·  relevance 18
<br>matched: `large language model`, `segmentation`, `multimodal`

> Multimodal large language models exhibit powerful open-ended reasoning for images and short videos. Yet for video segmentation and understanding, existing approaches mostly depend on instant observations or implicit temporal propagation within the backbone, failing to explicitly and efficiently leverage task-related historical visual cues. The limitation is aggravated under difficult conditions such as appearance shifts, occlusion, rapid motion and distracting objects. To…

### 8. [OmniPathBench: A Comprehensive Benchmark for Pathology MLLMs Across Visual Modalities and Clinical Tasks](https://arxiv.org/abs/2612.16976)
**Xinheng Lyu, Wenting Chen, Junjie Zhou, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.16976) · [pdf](https://arxiv.org/pdf/2612.16976)  ·  relevance 17
<br>matched: `large language model`, `llm`, `agent`, `multimodal`

> Despite rapid progress in multimodal large language models (MLLMs), their capabilities across the diverse visual examinations and clinical tasks encountered in pathology remain insufficiently characterized. Existing pathology benchmarks often emphasize H&E or report pooled results that obscure modality- and task-specific capabilities. We introduce OmniPathBench, a comprehensive multimodal pathology benchmark comprising 5,662 images and 8,386 open- and closed-ended…

### 9. [GraphECG: A Physically Grounded, Electrode-Based Representation for Electrocardiogram Learning](https://arxiv.org/abs/2612.16343)
**Rayan Ansari, Diya Ramakrishnan, Sabyasachi Bandyopadhyay, et al.**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.16343) · [pdf](https://arxiv.org/pdf/2612.16343)  ·  relevance 16
<br>matched: `graph neural network`, `graph neural`, `gnn`, `explainab`

> Objective: To introduce and evaluate GraphECG, a physically grounded, electrode-based representation of electrocardiograms (ECGs) for graph neural networks (GNNs). Methods: GraphECG represents electrodes as nodes and ECG lead waveforms as directed edges, reflecting the physical definition of a lead as a potential difference. We trained task-specific GNNs on standard 12-lead ECGs and evaluated diagnostic performance across three clinical cohorts and zero-shot generalization…

### 10. [State-Grouped Task Memory and Repeated Reads in LLM Agents for Batch Verification](https://arxiv.org/abs/2612.16239)
**Zehua Zhang, Han Zhang, Shiyuan Wang, et al.**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.16239) · [pdf](https://arxiv.org/pdf/2612.16239)  ·  relevance 15
<br>matched: `llm`, `agent`

> When a language-model agent clears recent tool history, it may reread candidate pages it already scanned. We compare checklists with entries in ID order and state counts to checklists with the same facts under state headings. In 96 Claude Haiku 5.5 continuations on 12 synthetic invoice and ticket batches, we scripted shared scan prefixes and cleared history after two or four pages. Grouping reduced mean exact rereads of cleared pages over the next 20 tool calls from 10.21 to…

### 11. [B-MEM: Belief-Grounded Procedural Knowledge Use for LLM Agents](https://arxiv.org/abs/2612.16400)
**Minsung Kim, Nakyeong Yang, Kang-il Lee, et al.**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.16400) · [pdf](https://arxiv.org/pdf/2612.16400)  ·  relevance 15
<br>matched: `llm`, `agent`

> LLM agents can act more reliably and efficiently by reusing procedural knowledge from past experience or expert demonstrations. This knowledge is distilled into skills and retrieved at inference time to guide task execution. However, directly adding retrieved skills to the context, as in conventional RAG, can lead agents to follow unnecessary or infeasible procedures. We introduce B-MEM, to our knowledge the first framework that grounds skill use in an explicit belief state.…

### 12. [Adaptive Digital Twins of Social Media Users: A Reflective LLM Framework for Long-Horizon Behavior Modeling](https://arxiv.org/abs/2612.16747)
**Wenyao Sun, Kai Qiao, Zhengyan Wang, et al.**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.16747) · [pdf](https://arxiv.org/pdf/2612.16747)  ·  relevance 15
<br>matched: `longitudinal`, `large language model`, `llm`

> Reliable social simulation depends on high-fidelity individual behavior models, yet existing approaches represent users with static profiles that cannot capture the temporal evolution of preferences, emotions, and expression styles. This mismatch between static representations and dynamic reality undermines the credibility of downstream aggregate simulations such as opinion diffusion and information cascades. We propose a reflective digital twin framework that treats the…


<sub>Generated 2026-12-12 06:32 UTC via the arXiv API.</sub>

---

## Archive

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
- [2026-10-11](digests/2026-10-11.md) — 12 papers

_…and 102 earlier digests in [`digests/`](digests/)._

---

<sub>Built by [Tong Chen](https://tongchen2010.github.io). MIT licensed. Paper
metadata © their authors, via arXiv.</sub>
