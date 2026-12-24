# Daily AI/ML arXiv Digest

An automated pipeline that, **every day**, pulls the newest papers from
[arXiv](https://arxiv.org/) across machine learning, computer vision, NLP, and
medical/neuro imaging, ranks them against a research-interest profile, and
publishes a dated digest. It runs entirely on GitHub Actions — no server, no
manual step.

**Latest digest: 2026-12-24** · browse the full archive below.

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

# arXiv AI/ML digest — 2026-12-24

_The 12 most relevant new papers across `cs.LG`, `cs.AI`, `cs.CV`, `cs.CL`, `eess.IV`, `q-bio.NC`, ranked against a neuro-AI interest profile. Auto-generated._

### 1. [NIFS: Neuro-Inspired Interpretable Image-to-fMRI Synthesis via Semantic Probes](https://arxiv.org/abs/2612.39262)
**Guoying Sun, Weiyu Guo, Tong Shao, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.39262) · [pdf](https://arxiv.org/pdf/2612.39262)  ·  relevance 22
<br>matched: `cortical`, `fmri`, `interpretab`

> Neural encoding models aim to synthesize brain responses from visual stimuli, providing a computational perspective on human visual understanding. Functional magnetic resonance imaging (fMRI) offers high spatial resolution, but predicting fMRI responses from images is challenging because of the semantic gap between pixels and neural activations and the scarcity of costly fMRI data. Conventional approaches rely on pretrained feature spaces optimized for vision-language tasks…

### 2. [AnaGlyph: Contrastive Representation Learning for a Topology-Aware LLM on Analog Circuit Netlists](https://arxiv.org/abs/2612.38761)
**Mohsen Ahmadzadeh, Jiaqi Wang, Georges Gielen**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.38761) · [pdf](https://arxiv.org/pdf/2612.38761)  ·  relevance 21
<br>matched: `representation learning`, `llm`

> LLM-based analog EDA can support many tasks, such as netlist generation, documentation, retrieval, correction, and sizing-oriented design support, but it is blocked by a representation mismatch: the functional meaning of a SPICE-native netlist is carried by topology and device roles, whereas a generic language model represents the netlist primarily as a token sequence. This problem is aggravated by scarce, often proprietary, and weakly standardized analog netlist data across…

### 3. [Multimodal Retrieval-Augmented Generation for Brazilian Regulatory Documents: A Case Study with Multi-Hop, Table and Image Questions](https://arxiv.org/abs/2612.37853)
**Thiago B. Pereira, Maria Laura P. V. Lima, Frederico L. Strey, et al.**  ·  `cs.IR`  ·  [abs](https://arxiv.org/abs/2612.37853) · [pdf](https://arxiv.org/pdf/2612.37853)  ·  relevance 21
<br>matched: `llm`, `retrieval-augmented`, `multimodal`

> Retrieval-augmented generation (RAG) is a natural approach for chatbots that answer questions about public regulations. Normative collections, however, constitute a particularly challenging domain because they usually combine running text with tables and figures, and their answers often depend on relations among acts spread across several documents. This paper investigates RAG for the regulatory documents of a Brazilian federal agency. We propose a pipeline that combines…

### 4. [AdaMem: Adaptive Memory Selection and Ordering for LLM Agents via Reinforcement Learning](https://arxiv.org/abs/2612.38351)
**Xiaolong Sun, Liang Chen**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.38351) · [pdf](https://arxiv.org/pdf/2612.38351)  ·  relevance 20
<br>matched: `transformer`, `large language model`, `llm`, `agent`

> Large language model (LLM) agents have limited space for past experience in their prompts. Similar examples may repeat information, and the order of examples can affect performance. We propose AdaMem, which retrieves candidate memories and uses a Transformer pointer policy to select and order distinct examples for a frozen LLM. We train the selector from task outcomes using Self-Verification Group Relative Policy Optimization (SV-GRPO). SV-GRPO rewards task success and…

### 5. [Assessing consciousness during text processing: Neural correlates of the J-space in large language models](https://arxiv.org/abs/2612.38943)
**Pierre Orhan, Laurent Bonnasse-Gahot, Lina Jeantin, et al.**  ·  `q-bio.NC`  ·  [abs](https://arxiv.org/abs/2612.38943) · [pdf](https://arxiv.org/pdf/2612.38943)  ·  relevance 19
<br>matched: `cortical`, `fmri`, `large language model`, `llm`

> When we attend to a story, which brain operations unfold unconsciously, and which encode the current content of our consciousness? To address this issue, we evaluated the neural correlates of the J-space, a subframe of large language models (LLMs) which contains reportable contents. We tested the hypothesis that the J-space is analogous to the conscious Global Neuronal Workspace (GNW) thought to underlie conscious processing in humans. During fMRI, while participants heard…

### 6. [Don't Just Flag Errors, Show Models a Way Forward - SteerGen: Steering LLM agents with data-temporal policies](https://arxiv.org/abs/2612.39241)
**Debangshu Banerjee, Hrishi Sunder, Changming Xu, et al.**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.39241) · [pdf](https://arxiv.org/pdf/2612.39241)  ·  relevance 18
<br>matched: `large language model`, `llm`, `agent`

> Large language model (LLM) agents increasingly perform tasks such as resolving customer support requests and making bookings. These tasks require agents to follow domain-specific policies across multiple tool calls. Existing guardrails can miss the future consequences of proposed actions, and many offer little guidance after a rejection. This leaves the model with little context for correcting its mistake, often leading to task abandonment or repeated errors. We aim to steer…

### 7. [The Geometry of Forgetting Depends on the Optimizer: Effective Interference Spectra in Multimodal LLM Post-Training](https://arxiv.org/abs/2612.39713)
**Nolan Ho, Menghan Zheng**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.39713) · [pdf](https://arxiv.org/pdf/2612.39713)  ·  relevance 18
<br>matched: `llm`, `multimodal`

> Unified multimodal LLMs share backbone weights across vision, audio, and text while exhibiting separated modality gradient subspaces. Yet orthogonal projection onto calibrated subspaces frequently fails to prevent held-out forgetting, and switching optimizers shifts cross-modal KL divergence by orders of magnitude at matched displacement. We present a local diagnostic framework and empirical mechanism audit centered on the Effective Interference Operator K_{X->Y} = F_Y^{1/2}…

### 8. [Tau2Braak: MRI-Free Tau-PET Braak Staging via Discrete Flow Matching for Alzheimer's Disease](https://arxiv.org/abs/2612.38638)
**Saurav Dosi, Wanbin Tan, Hassan Rivaz, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.38638) · [pdf](https://arxiv.org/pdf/2612.38638)  ·  relevance 18
<br>matched: `alzheimer`

> Most positron emission tomography (PET) studies of Alzheimer's disease report amyloid positivity, whereas Tau-PET Braak staging shows how far neurofibrillary tangles have spread. Automated Braak staging needs a structural MRI, a second scan that adds cost and is often unavailable, or replaces the subject's anatomy with a population template. We hypothesize that Tau-PET alone suffices and present Tau2Braak, which stages a single [18F]MK-6240 Tau-PET scan from Braak 0 to VI,…

### 9. [Causal Hypergraph Memory for Self-Evolving Multimodal Multilingual Agentic RAG](https://arxiv.org/abs/2612.39079)
**Tendai Mukande, Blessed Ziyambe, Ruvimbo Maud Munetsi, et al.**  ·  `cs.IR`  ·  [abs](https://arxiv.org/abs/2612.39079) · [pdf](https://arxiv.org/pdf/2612.39079)  ·  relevance 18
<br>matched: `agent`, `retrieval-augmented`, `multimodal`

> Multimodal multilingual Retrieval-Augmented Generation (MMRAG) seeks to retrieve relevant information across diverse modalities and languages. Most existing approaches rely on pairwise similarity and static memories, limiting their ability to capture higher-order relationships and adapt to evolving knowledge, especially for low-resource languages. To address these issues, we propose RMMMCHM, a causal hypergraph memory framework for self-evolving multimodal MMRAG. RM$^3$CHM…

### 10. [Co-Evolving Large Language Model with Vehicle Routing Solver: An LLM-Evolved Hybrid Genetic Search](https://arxiv.org/abs/2612.39417)
**Zihao Guo, Yiding Shi, Xia Jiang, et al.**  ·  `cs.NE`  ·  [abs](https://arxiv.org/abs/2612.39417) · [pdf](https://arxiv.org/pdf/2612.39417)  ·  relevance 18
<br>matched: `large language model`, `llm`

> Vehicle Routing Problems (VRPs) are a fundamental class of combinatorial optimization problems aimed to find high-quality routes for vehicles under operational constraints. Despite decades of study in operations research, VRPs remain computationally challenging due to their NP-hardness, with additional difficulty introduced by the diverse constraint structures that arise across different variants. Hybrid Genetic Search (HGS) has emerged as a state-of-the-art metaheuristic…

### 11. [Beyond Markup: Interactivity-Aware DOM Filtering for LLM-Based Web Agents](https://arxiv.org/abs/2612.38033)
**Thassilo M. Schiepanski, Yauhen Shulitski**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.38033) · [pdf](https://arxiv.org/pdf/2612.38033)  ·  relevance 18
<br>matched: `large language model`, `llm`, `agent`

> Web agents based on large language models (LLMs) commonly perceive user interfaces (UIs) through Document Object Model (DOM) snapshots, which enable agent task success rates comparable to those achieved with screenshots. Unlike the rendered UI, however, the DOM also encodes elements that a user cannot perceive or interact with, such as hidden modals or disabled controls. As LLMs are sensitive to irrelevant context, such elements might add noise, whilst certainly inflating…

### 12. [SchedAgent: Towards Closing Long-Standing Open Instances in Job Shop Scheduling with LLM Agents](https://arxiv.org/abs/2612.38480)
**Kuan Xu, Ni Zhang, Zhiguang Cao**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.38480) · [pdf](https://arxiv.org/pdf/2612.38480)  ·  relevance 18
<br>matched: `large language model`, `llm`, `agent`

> Job shop and flexible job shop scheduling underlie production planning in discrete manufacturing, yet even extensively studied benchmarks retain long-standing gaps between the best known schedules and proven lower bounds. These gaps limit how precisely industrial scheduling software can be assessed. Large language model agents can write and run programs to narrow them, but many runs fail, and the failures differ in what they rule out. This article presents SchedAgent, an…


<sub>Generated 2026-12-24 19:30 UTC via the arXiv API.</sub>

---

## Archive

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
- [2026-10-28](digests/2026-10-28.md) — 12 papers
- [2026-10-27](digests/2026-10-27.md) — 12 papers
- [2026-10-26](digests/2026-10-26.md) — 12 papers
- [2026-10-25](digests/2026-10-25.md) — 12 papers
- [2026-10-24](digests/2026-10-24.md) — 12 papers
- [2026-10-23](digests/2026-10-23.md) — 12 papers

_…and 114 earlier digests in [`digests/`](digests/)._

---

<sub>Built by [Tong Chen](https://tongchen2010.github.io). MIT licensed. Paper
metadata © their authors, via arXiv.</sub>
