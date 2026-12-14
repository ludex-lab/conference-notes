# NeurIPS 2026 Sydney — Bonus Workshop Lightweight Briefs (`EvoRobust`, `Can We Trust AI Evaluation?`, `AgenticOS`)

> **Scope & Verification Note (2026-12-14 AEDT):** Lightweight Top-10 triage requested as a targeted follow-up to the exhaustive Workshop #3–#5 analyses (`ws3`, `ws4`, `ws5`). Verified strictly against each workshop's official website and `neurips.cc` workshop page. OpenReview (`openreview.net`) returned HTTP 403 anti-bot challenges for all three venues and was **not** bypassed; therefore, where official sites list only titles and authors without abstracts (`TAI-Eval`, `AgenticOS`), paper takeaways below are explicitly marked as **title/author-level triage** (not full-text reviews).

---

## 1. Workshop `137504` — Self-Evolving Diversity-Driven Search for Robust AI Systems (`EvoRobust@NeurIPS 2026`)

- **Date & Venue:** NeurIPS 2026 Sydney, Room C4.2, ICC Sydney (10:25–17:00 AEDT)
- **Official Site:** <https://liuj-2023.github.io/EvoRobust-NeurIPS2026/> · **`neurips.cc`:** <https://neurips.cc/virtual/2026/workshop/137504>
- **Organizers (7):** Jiao Liu (NTU), Haofeng Wu (NTU), Seyed Mohsen Moosavi-Dezfooli (Apple Zurich), Chaoqi Chen (Shenzhen U), Yonghong (Catherine) Huang (Google), Sergio Escalera (U Barcelona), Yew-Soon Ong (NTU)
- **Keynotes & Invited Talks (Verified on Official Schedule):**
  - **Yoshua Bengio (Mila):** *Scientist AI*
  - **Lora Aroyo (Google DeepMind):** *Global Perspectives in AI Safety — Evaluating AI Robustness Across Languages & Cultures*
  - **David Wagner (UC Berkeley):** *Codify, Don't Classify — Robust AI for Cybersecurity*
  - **Hussein Abbass (UNSW Canberra):** *Complexity-Aware and Time-Aware Benchmarks for Testing AI Agents*
  - **Frank Neumann (Adelaide U):** *Diversity Optimization for Combinatorial Optimization Problems*
  - **Xin Yao (Lingnan U):** *Many Facets of Robustness and Diversity in AI Systems*
  - **Ismini Lourentzou (UIUC):** *Self-Improving Agents Through Failure Discovery and Feedback*
  - **Panel:** *How Safe Is Safe Enough? Governing the Next Generation of AI* (Zhu Sun, Zi Wang, Tim Willed, Nicholas Davis)
- **Verified Gap — Accepted Paper List Unavailable:** Neither `index.html` nor `evorobust-workshop.html` in `liuj-2023/EvoRobust-NeurIPS2026` posts accepted papers (the `#papers` section contains only the Call for Papers and a link to `openreview.net/group?id=NeurIPS.cc/2026/Workshop/EvoRobust`, which returns HTTP 403). No accepted paper titles are invented or inferred here.
- **Takeaway for Naru:** The keynote themes (*Codify, Don't Classify*; *Time-Aware Benchmarks*; *Self-Improving Agents Through Failure Discovery*) align tightly with Naru's LLM-0 hard walls and *Living Loops* cadence; revisit only if OpenReview camera-readies become publicly indexed.

---

## 2. Workshop `137525` — Can We Trust AI Evaluation? (`TAI-Eval`, 223 Accepted Papers)

- **Date & Venue:** Saturday, December 12, 2026, 08:00–17:00 AEDT (Sydney)
- **Official Site:** <https://tai-eval.github.io/> (`papers/`: **223 accepted papers** indexed with OpenReview links; no Oral/Spotlight badges published on the site) · **`neurips.cc`:** <https://neurips.cc/virtual/2026/workshop/137525>
- **Keynotes & Panel:** Bin Yu (UC Berkeley), James Bailey (U Melbourne), Soheil Feizi (UMD), Jindong Gu (*Responsible Text-to-Image Generation*), Tiberio Caetano (*The easiest person to fool: a reminder from Feynman for frontier AI evaluation*), Liming Zhu (CSIRO Data61, *When Does an AI Evaluation Still Apply?*), Kate Conroy (*AI Safety from benchmarks to systems safety*).
- **Known Cross-Workshop Overlaps (Already Covered in WS3/WS5):**
  - `#0311` *VerifierContractBench* (Lakshya Narula et al. — covered in WS3 `169838` & AgenticOS #14)
  - `#0162` *Swap-Consistency Does Not Certify a Code Judge* (Ching-Yu Lin, Yifan Liu — covered in WS5 `168212`)

### Top 10 Unique Naru + Ludex Picks *(Title/Author Triage — Abstracts Gated on OpenReview 403)*

| Rank | Paper # | Title | Authors | Why It Matters for Naru / Paper 4 / Wave 1–2 |
|---:|---|---|---|---|
| 1 | `#0430` | When the Metric Lies: A Full-Stack Audit of a Multi-Agent Evaluation Protocol | Jan Safrata | Direct methodological audit of multi-agent evaluation protocols — high relevance for Paper 4 measurement validity. |
| 2 | `#0452` | Neither Blinding Nor a Jury, Neither Capability Nor Strategy: What Brings a Verifier to Reliability | Johnny Kozman, Arushi Waddepalli, Tilak Parajuli | Directly challenges standard verifier-reliability heuristics (blinding, juries, model scale) — key companion to Paper 2 & Paper 4 audit design. |
| 3 | `#0108` | Can You Trust a Label-Free Reliability Estimate? An Estimability Threshold for Judge and Detector Panels Under Decision-Induced Censoring | Shiva Koreddi | Direct theoretical partner to Lab Dig 2 `W51` (*Judge-Gated Reliability Floor*) under decision-induced censoring. |
| 4 | `#0100` | When Checks and Verdicts Disagree: Auditing Aggregation-Contract Fidelity in a Prompt-Structured LLM Judge Family | Mingda Yuan, Shu Huang, Tomas Ramanauskas | Audits divergence between sub-checks and aggregate verdicts in structured LLM judges — directly relevant to Naru Checker/Reviewer contracts. |
| 5 | `#0057` | Q/R/M/C: An Intervention-Validated Evaluation Protocol for Memory-Based Agents | Zamotaev Rodion Sergeevich et al. | Intervention-based evaluation of memory agents (directly complements `IAB-005`/`IAB-013` and Naru `W_inst` memory validation). |
| 6 | `#0133` | Metric Match: A Subset Selection Approach to Evaluating LLM Judge Reliability | Alyssa Unell, Tatsunori Hashimoto, Nigam Shah, Sanmi Koyejo et al. | Subset-selection reliability evaluation for LLM judges from the Stanford/Hashimoto/Koyejo group (high credibility anchor for judge calibration). |
| 7 | `#0402` | Audit the Rule and the Instrument: Two Checks Every Rubric-Evaluation Claim Should Report | Tianlang Chen | Separates rubric-rule validity from evaluator-instrument reliability — clean checklist candidate for Naru rubric audits. |
| 8 | `#0235` | LLM Judges Verify Presence, Not Absence | Sebastian Fox, Luke Markham, Ryan Lail, Michael Karotsieris | Sharp structural asymmetry directly supporting Lab Dig 2 `W54` (*One-Way Verifier / NOPO*): judges catch presence poorly vs. absence. |
| 9 | `#0202` | PatchTrace Receipts: Auditable Delta Records for Evaluator Maintenance | Pengkun Zhang | Auditable delta receipts for maintaining evolving evaluators — pairs cleanly with `VerifierContractBench` and Naru `W50` rule ledgers. |
| 10 | `#0091` | Contaminated Ancestors: Seven Ways Our Own Evaluation Protocol Nearly Told Us the Wrong Thing | Christopher Yu-Hao Huang, Ryan Jaemin Ahn, Wenhao Lu | Practical post-mortem catalog of self-inflicted evaluation-protocol traps — direct checklist before freezing Paper 4 `v1` (Dec 26). |

*Additional Sibling-Lens Picks in TAI-Eval:*
- **Yeoul:** `#0376` *Assessing the Gameability of Vision Language Model Judges for World Model Video Evaluation* (James Kim et al.) & `#0054` *Are We Measuring Anticipation? Auditing Privileged Information in Procedural Video Evaluation*.
- **Batang (Ray / Model Medicine):** `#0461` *Auditing Frozen SAE Readouts as Evaluation Protocols: Spatial Extent Exposes Readout Fragility* (Krishna Balsara), `#0458` *Selection-Induced Optimism Corrupts Calibration, Not Just Discrimination: A Code-Verified Audit of Hidden-State Hallucination-Detection Pipelines* (Lakshmi Chakradhar Vijayarao), `#0286` *What Do Compliance Detectors Read? An Audit of Activation Probes and Guard Models*, and `#0499` *Same Reasoning, Different Words: Testing Linguistic Invariance in Chain-of-Thought Monitoring*.

---

## 3. Workshop `137493` — AgenticOS: Co-designing Systems and ML Foundations of an OS Layer for Agentic AI (46 Accepted Papers)

- **Date & Venue:** Friday, December 11, 2026, 08:15–17:00+ AEDT, ICC Sydney Rooms MR C2.5 & C2.6
- **Official Site:** <https://agentic-fmos.github.io/> (**46 accepted papers**: **4 Orals** + **42 Posters**) · **`neurips.cc`:** <https://neurips.cc/virtual/2026/workshop/137493>
- **Organizers (5):** Suparna Bhattacharya (HPE Labs), Ian Foster (U Chicago / Argonne), Jishen Zhao (UCSD), Cong Wang (Multikernel Technologies), Tarun Kumar (HPE Labs)
- **Keynote & Invited Speakers:** **Ion Stoica** (UC Berkeley — *Building a Software Stack by AI, for AI*), **Azalia Mirhoseini** (Stanford), **Bo Li** (*The Trust Layer for AgenticOS: Evaluation, Alignment and Runtime Protection*), **Hongru Wang** (*Theory of Agent: Teaching Language Agents to Think and Act*).
- **Why AgenticOS Stood Out Unexpectedly:** Despite having only 46 papers, its **signal-to-noise ratio for Naru, *Living Loops*, Paper 4, and Wave 2 is remarkably high** — directly tackling human-attention cadence, non-portability across swaps, cross-model memory translation, fail-closed oversight scheduling, skill compilation, and OS-level containment.

### Top 10 AgenticOS Picks *(Title/Author Triage — Official Site Lists Titles & Authors Only)*

| Rank | Slot | Title | Authors | Why It Matters for Naru / Living Loops / Paper 4 / Wave 2 |
|---:|---|---|---|---|
| 1 | **Oral #3** | How Much Skill Orchestration Can LLM Agents Compile Away? Execution-Grounded Specialization for Token-Efficient Skill Use | Jiayi Ni, Zac Wang, Alex Zhang, Zheng Liu, Roopa Prabhu | Directly addresses compiling repeated LLM skill orchestration into lightweight deterministic paths — core Wave 2 token-optimization & *Living Loops* Mechanic 4 (*LLM-0*). |
| 2 | Poster #30 | Oversight Is a Schedulable Resource: Fail-Closed Scheduling and a Closed-Loop Negative Result | Sahand Ghorbanpour et al. | Treats oversight explicitly as a bounded, schedulable system resource with fail-closed semantics — directly validates *Living Loops* human-attention cadence & backpressure. |
| 3 | Poster #45 | The Resource That Is Not on the List: Human Attention in an Operating System Layer for Agentic AI | Taewan Goo, GwonYul Jo et al. | Places **human attention** as a first-class OS resource — direct conceptual twin of JJ's human-cadence co-evolution thesis. |
| 4 | Poster #13 | An Agent Can Move and Still Not Be Portable | Tomas Laurenzo | Directly examines why moving an agent across substrates/harnesses breaks portability — must-check conceptual reference for **Paper 4 (Assignment Swap)**. |
| 5 | Poster #7 | Mixture-of-Translators: Scalable Memory Reuse across Heterogeneous LLM Agents | Jin-woo Lee, Junghyun Oh, Minkyung Song et al. | Directly tackles memory reuse across **heterogeneous LLM lineages** — sharp parallel to Naru's 6-lineage shared `W_inst` memory and Paper 4. |
| 6 | Poster #6 | Keep the Receipts: Deletion Is the Only Catastrophic Action in LLM Context Curation | Medha Ravi | Echoes `post-graph-rag` (tombstone-only deletion) and Naru `W50` rule sunsetting: never silently destroy context without receipts. |
| 7 | Poster #18 | Recoverability and Verifier Strength: Two Measured Preconditions for Unattended Agent Self-Improvement | De Wang, Peng Qi | Names the exact two preconditions Naru enforces (`off → shadow → on` rollback recoverability + verified gate strength) before unattended self-improvement. |
| 8 | **Oral #2** | Recoverability-Conditioned Concurrency Control: A Transactional Layer for Agents That Share State | Kunal Jadhav, Siddhesh More | Transactional concurrency control for shared-state multi-agent workspaces — directly applicable to Naru's multi-resident shared file/memory updates. |
| 9 | Poster #28 | Adaptive KV Retention for LLM Agents at Human-Approval Timescales | Minseo Choi, Ananya Joshi | Explicitly bridges hardware KV-cache retention with **human-approval cadence** (seconds–minutes–hours) — rare systems paper grounded in human timing! |
| 10 | Poster #34 | Bounds That Do Not Compose: Measuring OS-Level Containment in Eight Agent Frameworks | Srinjoy Das, Sourangshu Bhattacharya et al. | Empirical containment audit across 8 frameworks showing non-composing isolation bounds — direct Wave 1/2 security guardrail reference. |

*Additional AgenticOS Highlights:*
- **Naru/Wave 2:** **Oral #4** *String: An Agentic OS Where Every App Is a Markdown File* (Jookyung Song, Nojun Kwak et al.), `#23` *What Must Agent Memory Preserve? Representation Contracts for Exact Invalidation*, `#25` *The Cost of Saying Hello: Measuring Handshake Overhead in AI Agent Communication Protocols*, `#31` *Independent State for Action Admission in AgenticOS*, `#33` *When Seeing Is Not Knowing: Claim-Bounded Observability*, `#43` *ClawMMU: Protection-Coherent Virtual Memory for Stateful LLM Agents*.
- **Batang (Ray):** `#35` *vLLM Hook: Programming Model Internals is the New Harness* (Ching-Yun Ko, Kush R. Varshney et al. — directly bridges internal activation hooks with runtime agent harnesses!).
