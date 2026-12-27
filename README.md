# Daily AI/ML arXiv Digest

An automated pipeline that, **every day**, pulls the newest papers from
[arXiv](https://arxiv.org/) across machine learning, computer vision, NLP, and
medical/neuro imaging, ranks them against a research-interest profile, and
publishes a dated digest. It runs entirely on GitHub Actions — no server, no
manual step.

**Latest digest: 2026-12-27** · browse the full archive below.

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

# arXiv AI/ML digest — 2026-12-27

_The 12 most relevant new papers across `cs.LG`, `cs.AI`, `cs.CV`, `cs.CL`, `eess.IV`, `q-bio.NC`, ranked against a neuro-AI interest profile. Auto-generated._

### 1. [DemenCare: Caregiver-Centric Metrics and Pilot Evaluation for Informal Dementia Caregiver Support](https://arxiv.org/abs/2612.41344v1)
**Tyler Morris, Carter Whitworth, Jennifer Martindale-Adams, et al.**  ·  `cs.CL`  ·  [abs](https://arxiv.org/abs/2612.41344v1) · [pdf](https://arxiv.org/pdf/2612.41344v1)  ·  relevance 30
<br>matched: `alzheimer`, `dementia`, `large language model`, `llm`, `retrieval-augmented`

> Informal caregivers of persons with Alzheimer's disease and related dementias often need timely, practical, and emotionally supportive guidance, yet existing large language model (LLM) evaluations for healthcare primarily emphasize clinical correctness, retrieval faithfulness, or general text quality. These criteria are necessary but insufficient for dementia caregiver support, where a response may be factually accurate while still being too abstract, emotionally…

### 2. [Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning](https://arxiv.org/abs/2612.41432v1)
**Abdelrahman Elsayed, Ahmed Heakl, Abdelrahman Shaker, et al.**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.41432v1) · [pdf](https://arxiv.org/pdf/2612.41432v1)  ·  relevance 21
<br>matched: `transformer`, `large language model`, `llm`, `interpretab`

> Large language models (LLMs) can explain an algorithm far better than they can execute it themselves in text. Instead, we ask the LLM to write a single step of the algorithm into the weights of a block, and a looped transformer repeats the block as many times as the input needs. We call this looped weight-space programming. On Maze-Hard, a written transformer with 20K weights solves 100% of the test mazes, yet gradient descent on the same architecture solves 0%. Even with a…

### 3. [CADFlow: Evaluating Multimodal Agents on Productivity Tasks via Professional CAD Workflows](https://arxiv.org/abs/2612.41332v1)
**Yuchi Wang, Xinyu Fang, Rongyao Fang, et al.**  ·  `cs.CL`  ·  [abs](https://arxiv.org/abs/2612.41332v1) · [pdf](https://arxiv.org/pdf/2612.41332v1)  ·  relevance 21
<br>matched: `large language model`, `llm`, `agent`, `multimodal`

> Multimodal large language models are increasingly deployed as agents for professional work, making it essential to evaluate whether advances in their capabilities translate into reliable completion of workflows traditionally carried out by human experts. We study this question through computer-aided design (CAD), a representative productivity domain that demands visual-spatial reasoning and long-horizon tool use while providing explicit constraints for reliable evaluation.…

### 4. [Audit Starvation: When Budget-Constrained Oversight of LLM Agents Neglects Violation Types, and What Fixes It](https://arxiv.org/abs/2612.41276v1)
**Aymen Fakhreddine**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.41276v1) · [pdf](https://arxiv.org/pdf/2612.41276v1)  ·  relevance 18
<br>matched: `large language model`, `llm`, `agent`

> We investigate how budget-constrained oversight of agents built on large language models (LLMs) distributes human audits across kinds of instruction violations. Such oversight rests on imperfect monitors and a small audit budget, usually spent on the actions the monitors score as most suspicious. Ranking by the true likelihood ratio of the monitor scores maximizes overall violation recall at a fixed budget under the assumed deployment distribution, but overall recall…

### 5. [One Native MLLM to Unify Streaming Spatial Reasoning and Reconstruction](https://arxiv.org/abs/2612.41456v1)
**Yiran Guan, Cheng Wang, Yuhan Liu, et al.**  ·  `cs.CV`  ·  [abs](https://arxiv.org/abs/2612.41456v1) · [pdf](https://arxiv.org/pdf/2612.41456v1)  ·  relevance 15
<br>matched: `large language model`, `llm`, `multimodal`

> Answering spatial questions about a video stream requires understanding its geometry, and recovering depth and camera pose makes this understanding explicit. Yet 3D reconstruction models only recover geometry without reasoning, whereas multimodal large language models (MLLMs) output no or only partial geometry, or rely on a separate 3D module. We present Uspace, a native MLLM that unifies streaming spatial reasoning and 3D reconstruction. In a single causal pass over the…

### 6. [Cross-Carrier Composition Attacks: A Novel Attack Surface in Pluggable LLM Agent Harnesses](https://arxiv.org/abs/2612.41397v1)
**Muchan Deng, Xiaoyu Zhang, Shuai Wang, et al.**  ·  `cs.CR`  ·  [abs](https://arxiv.org/abs/2612.41397v1) · [pdf](https://arxiv.org/pdf/2612.41397v1)  ·  relevance 15
<br>matched: `llm`, `agent`

> A pluggable LLM agent harness extends its capabilities with third-party components from different carriers, namely skills, memory, and MCP tools. Prior work has proposed defenses for such components, but most apply to a single carrier. In this paper, we reveal cross-carrier composition attacks, a new class of threats in which two modified components from different carriers each pass their own security review and cause no violation individually, yet violate a security…

### 7. [Semantically-guided Dynamic Metric Learning for Zero-Shot Urban Traffic State Inference: Leveraging LLM-Augmented Knowledge Graphs](https://arxiv.org/abs/2612.41272v1)
**Guilong Li, Qionghua Liao, Junlin He, et al.**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.41272v1) · [pdf](https://arxiv.org/pdf/2612.41272v1)  ·  relevance 15
<br>matched: `large language model`, `llm`, `interpretab`

> Comprehensive traffic state awareness is essential for modern transportation management, yet full sensor coverage across urban transportation systems remains impractical due to cost constraints. To bridge this gap, this study targets zero-shot urban traffic state inference for unseen nodes lacking detector deployment by proposing a Semantically-guided Dynamic Metric Learning (SDML) framework. Unlike existing methods tied to spatial proximity, SDML constructs a Large Language…

### 8. [MIF-Diag: LLM-based metric-log fusion for metrics-insufficient fault diagnosis in big-data platforms](https://arxiv.org/abs/2612.41219v1)
**Xuewei Chen, Gou Tan, Pengfei Chen**  ·  `cs.SE`  ·  [abs](https://arxiv.org/abs/2612.41219v1) · [pdf](https://arxiv.org/pdf/2612.41219v1)  ·  relevance 15
<br>matched: `large language model`, `llm`, `multimodal`

> Fault diagnosis is important for timely recovery in big-data platforms. Existing multimodal methods combine metrics and logs for fault diagnosis. However, metrics collected within a monitoring window can provide limited information for distinguishing fault types. Existing studies mainly examine the effect of removing metrics and provide limited evidence about fault diagnosis under this condition. We define such cases as metrics-insufficient faults (MIFs) and construct…

### 9. [SAT: A SOM-Attention Transformer for Topology-Preserving and Interpretable Student Orientation Prediction](https://arxiv.org/abs/2612.41157v1)
**Mohammed Amine El Mrabet, Morad Badrani, Hicham El Mrabet, et al.**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.41157v1) · [pdf](https://arxiv.org/pdf/2612.41157v1)  ·  relevance 15
<br>matched: `transformer`, `interpretab`

> Accurate prediction of student academic orientations is key to effective academic advising and individualized academic counseling. This requires models that are not only highly predictive but also produce interpretable, population-level representations of student profiles. Kohonen Self Organizing Maps (SOMs) do preserve the topology of the data but are not trained end-to-end for the purpose of prediction. We present the SOM-Attention Transformer (SAT) which incorporates a…

### 10. [FactorLLM1.0 Technical Report](https://arxiv.org/abs/2612.41077v1)
**Yuehan Jin, Ziyang Xu, Kaiqi Zhong, et al.**  ·  `cs.CL`  ·  [abs](https://arxiv.org/abs/2612.41077v1) · [pdf](https://arxiv.org/pdf/2612.41077v1)  ·  relevance 15
<br>matched: `large language model`, `llm`, `explainab`

> We introduce FactorLLM1.0, an effort to build a high-performing large language model for the specialized task of quantitative factor mining. We construct diverse reasoning-oriented training data from three complementary sources: financial research reports, public factor libraries with operator documentation, and backtest-screened distillation from strong language models. We use supervised fine-tuning (SFT) to adapt Qwen3.8-27B. To evaluate both factor-mining knowledge and…

### 11. [ForeGuard: Task-Grounded Predictive Multimodal Safety for Embodied Agents](https://arxiv.org/abs/2612.41074v1)
**Bohao Liao, Boyu Deng, Qipeng Song, et al.**  ·  `cs.LG`  ·  [abs](https://arxiv.org/abs/2612.41074v1) · [pdf](https://arxiv.org/pdf/2612.41074v1)  ·  relevance 15
<br>matched: `agent`, `multimodal`

> Embodied agents follow natural language instructions by repeatedly observing and acting on their surroundings. External messages can distort an agent's interpretation of its task, and each action changes what the agent sees and does next. Existing safeguards often overlook the distinct relationships among modalities that determine each risk. Predictions based on fixed action sequences also miss how agents respond to future observations. We introduce ForeGuard, a…

### 12. [Turning Sampling Uncertainty into Risk Guarantees for MLLM-Based Video Temporal Grounding](https://arxiv.org/abs/2612.41065v1)
**Ao Li, Yongxin Ge, Huijun Liu, et al.**  ·  `cs.AI`  ·  [abs](https://arxiv.org/abs/2612.41065v1) · [pdf](https://arxiv.org/pdf/2612.41065v1)  ·  relevance 15
<br>matched: `large language model`, `llm`, `multimodal`

> Multimodal large language models are now the prevailing approach to video temporal grounding, verbalizing the timestamps of a queried moment in a textual response. Such a response is equally fluent whether its timestamps are accurate or erroneous, providing no calibrated indication of how reliable the estimate is. In this paper, we formalize reliable temporal grounding as a risk control problem and turn the point estimate into an interval with a bound on the risk of missing…


<sub>Generated 2026-12-27 18:28 UTC via the arXiv API.</sub>

---

## Archive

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
- [2026-10-29](digests/2026-10-29.md) — 12 papers
- [2026-10-28](digests/2026-10-28.md) — 12 papers
- [2026-10-27](digests/2026-10-27.md) — 12 papers
- [2026-10-26](digests/2026-10-26.md) — 12 papers

_…and 117 earlier digests in [`digests/`](digests/)._

---

<sub>Built by [Tong Chen](https://tongchen2010.github.io). MIT licensed. Paper
metadata © their authors, via arXiv.</sub>
