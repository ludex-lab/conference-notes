# NeurIPS 2026 — alphaXiv Trending Top 50 Analysis (All 3 Sites: Sydney · Atlanta · Paris)

> **Collection Snapshot:** Fetched `2026-12-14 AEDT` from <https://www.alphaxiv.org/conferences/neurips/2026> and its public conference papers feed (`api.alphaxiv.org/conferences/v1/neurips/2026/papers`).
> **Why This Matters:** Our on-site coverage focused on **Sydney** (6,065 papers; 3,774 indexed on alphaXiv). Checking alphaXiv's conference-wide ranking surfaces the highest-attention papers across **all three NeurIPS 2026 sites** (**Sydney + Atlanta + Paris**), revealing major **Atlanta** and **Paris** hits that never appeared on the Sydney poster floor — including `Recursive Language Models` (#1), `SkillRL` (#3), `Language Models Need Sleep` (#6), `Persona Vectors` (#10), `LeWorldModel` (#17), `Agents' Last Exam` (#18), `SkillsBench` (#23), `Evolving Agent Teams` (#33), and `AUTOMEM` (#42).
> **Overlap Audit:** Every paper below is cross-checked against our existing `neurips-2026/` conference notes (`noted` = already covered in our Sydney orals/spotlights/posters; `new` = first surfaced here). **40 of the Top 50 (80%) are new to our notes.**

---

## 1. Macro Signal — What Dominated NeurIPS 2026 Community Attention?

Looking across the Top 50 by community upvotes and views, four dominant waves define NeurIPS 2026:

1. **Self-Evolving Agent Skills & External Memory Architecture (15 of Top 50 — the single biggest agent wave):**
   - A massive convergence around **frozen backbones + evolving external skills / file-system memory / runtime RL** — literally the exact paradigm of Naru's *Living Loops* and Paper 4!
   - Flagship cluster: `#1 Recursive Language Models` (MIT), `#3 SkillRL`, `#6 Language Models Need Sleep`, `#9 Hyperagents`, `#14 Recursive Multi-Agent Systems`, `#15 SkillOS`, `#19 SkillOpt` (Spotlight, 19.9K★), `#23 SkillsBench`, `#25 δ-Mem`, `#27 MemRL`, `#32 AVO`, `#33 Evolving Agent Teams` (UC Berkeley / Ion Stoica), `#37 MemSkill`, `#42 AUTOMEM` (Stanford), `#47 AutoScientists` (Harvard).
   - **Crucial Empirical Warning (`#23 SkillsBench`, 7,326 trajectories):** Curated skills raise pass rate **+16.4 pp**, whereas **self-generated skills net -1.3 pp** — proving uncurated self-authorship fails and **validation-gated curation** (`#19 SkillOpt`, `#15 SkillOS`, Naru `W54`/`off → shadow → on`) is the decisive bottleneck.
2. **World Models, JEPA & Interactive Video Engines (8 of Top 50 — Yeoul goldmine):**
   - `#2 Generative Modeling via Drifting` (Kaiming He, Oral), `#8 Position: Next-Generation Game Engines Should Be Built on Interactive Generative Video`, `#11 When does LeJEPA learn a World Model?` (LeCun), `#16 Thinking with Visual Primitives` (DeepSeek/PKU), `#17 LeWorldModel` (Mila/LeCun, 25K views, 4.7K★), `#22 Fast-WAM` (Spotlight, 110 ms real-time), `#24 Masked Visual Actions`, `#30 Reconstruction or Semantics?`.
3. **Evaluation Realism, CoT Skepticism & Diversity-Driven Search (5 of Top 50):**
   - `#5 Chain-of-Thought Is Not Explainability` (Oxford, 26.5K views — #2 most-viewed paper overall!), `#18 Agents' Last Exam` (UC Berkeley: 1,490 real professional workflows, **2.6% full-pass** on hardest tier), `#28 Test Time Search Requires Training for Diversity` (MIT: GRPO kills diversity; proposes Vector Policy Optimization), `#40 FutureSim`, `#43 ProgramBench`.
4. **Continuous Diffusion/Flow Language Models, On-Policy Distillation & Interpretability (10+ of Top 50):**
   - `#7 ELF`, `#12 Self-Distilled RLVR`, `#20 Cola DLM`, `#44 Many Faces of On-Policy Distillation`, `#10 Persona Vectors` (Anthropic — preventative steering / immunizing against trait drift), `#21 Finetuning with Sampling` (Harvard: SFT without forgetting), `#35 Beyond Semantics` (reasonless intermediate tokens).

---

## 2. Complete Top 50 Table (Verified alphaXiv Metrics, 2026-12-14)

| Rank | Status | arXiv / ID | Tier · Track · Site | Votes | Views | GitHub ★ | Lead Orgs | Title |
|---:|:---:|---|---|---:|---:|---:|---|---|
| 1 | **new** | [2512.24601](https://www.alphaxiv.org/abs/2512.24601) | Poster · Main · Atlanta | 847 | 32,594 | 5,825 | MIT | **Recursive Language Models** |
| 2 | noted | [2602.04770](https://www.alphaxiv.org/abs/2602.04770) | **Oral** · Main · Atlanta | 677 | 19,204 | 626 | MIT, Harvard | **Generative Modeling via Drifting** |
| 3 | **new** | [2602.08234](https://www.alphaxiv.org/abs/2602.08234) | Poster · Main · Atlanta | 580 | 16,000 | 1,069 | UNC, UChicago | **SkillRL: Evolving Agents via Recursive Skill-Augmented RL** |
| 4 | **new** | [2508.10104](https://www.alphaxiv.org/abs/2508.10104) | Poster · Journal · Paris | 546 | 18,734 | 11,919 | Meta AI, INRIA | **DINOv3** |
| 5 | **new** | [2611.31271](https://www.alphaxiv.org/abs/2611.31271) | Poster · Position · Sydney | 533 | 26,535 | — | Oxford | **Chain-of-Thought Is Not Explainability** |
| 6 | **new** | [2605.26099](https://www.alphaxiv.org/abs/2605.26099) | Poster · Main · Atlanta | 467 | 9,058 | 5 | CMU, UMD | **Language Models Need Sleep** |
| 7 | **new** | [2605.10938](https://www.alphaxiv.org/abs/2605.10938) | Poster · Main · Sydney | 456 | 10,887 | 1,067 | MIT | **ELF: Embedded Language Flows** |
| 8 | **new** | [2503.17359](https://www.alphaxiv.org/abs/2503.17359) | Poster · Position · Sydney | 441 | 5,673 | — | HKU, HKUST, KuaiShou | **Position: Next-Generation Game Engines Should Be Built on Interactive Generative Video** |
| 9 | noted | [2603.19461](https://www.alphaxiv.org/abs/2603.19461) | Poster · Main · Sydney | 433 | 10,476 | 2,974 | UBC, Vector, Edinburgh | **Hyperagents** |
| 10 | **new** | [2507.21509](https://www.alphaxiv.org/abs/2507.21509) | Poster · Main · Atlanta | 428 | 8,387 | 488 | UT Austin, Anthropic | **Persona Vectors: Monitoring and Controlling Character Traits in Language Models** |
| 11 | noted | [2605.26379](https://www.alphaxiv.org/abs/2605.26379) | Poster · Main · Sydney | 426 | 7,840 | — | CSHL, NYU, Brown | **When does LeJEPA learn a World Model?** |
| 12 | noted | [2604.03128](https://www.alphaxiv.org/abs/2604.03128) | **Spotlight** · Main · Sydney | 416 | 9,935 | 84 | CAS, UCAS | **Self-Distilled RLVR** |
| 13 | noted | [2605.19376](https://www.alphaxiv.org/abs/2605.19376) | Poster · Main · Sydney | 394 | 7,086 | — | KAIST, Mila | **Probabilistic Recursive Reasoning** |
| 14 | **new** | [2604.25917](https://www.alphaxiv.org/abs/2604.25917) | Poster · Main · Sydney | 387 | 6,189 | 5,199 | UIUC, Stanford, NVIDIA | **Recursive Multi-Agent Systems** |
| 15 | noted | [2605.06614](https://www.alphaxiv.org/abs/2605.06614) | Poster · Main · Sydney | 369 | 5,504 | — | UIUC, Google Cloud, MIT | **SkillOS: Learning Skill Curation for Self-Evolving Agents** |
| 16 | **new** | [2604.visual-primitives](https://www.alphaxiv.org/abs/2604.visual-primitives) | **Spotlight** · Main · Paris | 368 | 9,887 | 200 | PKU, DeepSeek, Tsinghua | **Thinking with Visual Primitives** |
| 17 | **new** | [2603.19312](https://www.alphaxiv.org/abs/2603.19312) | Poster · Main · Paris | 365 | 25,084 | 4,698 | Mila, UdeM, NYU | **LeWorldModel: Stable End-to-End JEPA from Pixels** |
| 18 | **new** | [2606.05405](https://www.alphaxiv.org/abs/2606.05405) | Poster · E&D · Atlanta | 358 | 10,236 | — | UC Berkeley | **Agents' Last Exam** |
| 19 | noted | [2605.23904](https://www.alphaxiv.org/abs/2605.23904) | **Spotlight** · Main · Sydney | 353 | 11,666 | 19,871 | Microsoft, SJTU | **SkillOpt: Executive Strategy for Self-Evolving Agent Skills** |
| 20 | **new** | [2605.06548](https://www.alphaxiv.org/abs/2605.06548) | **Spotlight** · Main · Sydney | 335 | 7,087 | 301 | ByteDance Seed, HKU | **Continuous Latent Diffusion Language Model (Cola DLM)** |
| 21 | **new** | [2610.02140](https://www.alphaxiv.org/abs/2610.02140) | Poster · Main · Sydney | 331 | 5,634 | — | Harvard | **Finetuning with Sampling: Make SFT Generalize, Not Forget** |
| 22 | noted | [2603.16666](https://www.alphaxiv.org/abs/2603.16666) | **Spotlight** · Main · Sydney | 323 | 13,565 | 1,698 | Tsinghua, Galaxea AI | **Fast-WAM: Do World Action Models Need Test-time Future Imagination?** |
| 23 | **new** | [2602.12670](https://www.alphaxiv.org/abs/2602.12670) | Poster · E&D · Atlanta | 322 | 9,024 | 1,963 | BenchFlow, Amazon, OSU | **SkillsBench: Benchmarking How Well Agent Skills Work Across Diverse Tasks** |
| 24 | **new** | [2607.19343](https://www.alphaxiv.org/abs/2607.19343) | Poster · Main · Sydney | 297 | 3,604 | 114 | Stanford, UMD | **Masked Visual Actions for Unified World Modeling** |
| 25 | **new** | [2605.12357](https://www.alphaxiv.org/abs/2605.12357) | Poster · Main · Paris | 294 | 4,194 | 271 | NTU, FDU | **$\delta$-Mem: Efficient Online Memory For Large Language Models** |
| 26 | **new** | [2608.hawkeye...](https://www.alphaxiv.org/abs/2608.hawkeye-hardware-aware-gpu-kernel-optimization) | Poster · Main · Sydney | 286 | 4,594 | — | — | **Hawkeye: Hardware-Aware GPU Kernel Optimization with Minimal Supervision** |
| 27 | noted | [2601.03192](https://www.alphaxiv.org/abs/2601.03192) | Poster · Main · Sydney | 277 | 5,931 | 208 | SJTU, Xidian, NUS | **MemRL: Self-Evolving Agents via Runtime RL on Episodic Memory** |
| 28 | **new** | [2605.22817](https://www.alphaxiv.org/abs/2605.22817) | Poster · Main · Sydney | 266 | 3,284 | — | MIT, Improbable AI | **Test Time Search Requires Training for Diversity** |
| 29 | **new** | [2604.28190](https://www.alphaxiv.org/abs/2604.28190) | **Oral** · Main · Atlanta | 252 | 4,108 | 584 | USC, CMU | **Representation Fréchet Loss for Visual Generation** |
| 30 | noted | [2605.06388](https://www.alphaxiv.org/abs/2605.06388) | Poster · E&D · Sydney | 240 | 3,026 | 82 | Mila | **Reconstruction or Semantics? What Makes a Latent Space Useful for Robotic World Models** |
| 31 | **new** | [2607.16097](https://www.alphaxiv.org/abs/2607.16097) | Poster · Main · Atlanta | 233 | 4,241 | — | NYU, Modal | **Understanding Reasoning from Pretraining to Post-Training: Chess as a Controlled Testbed** |
| 32 | **new** | [2603.24517](https://www.alphaxiv.org/abs/2603.24517) | Poster · Main · Atlanta | 225 | 3,847 | 4 | NVIDIA | **AVO: Agentic Variation Operators for Autonomous Evolutionary Search** |
| 33 | **new** | [2610.36848](https://www.alphaxiv.org/abs/2610.36848) | Poster · Main · Atlanta | 220 | 4,050 | 143 | UC Berkeley | **Evolving Agent Teams** |
| 34 | **new** | [2605.23902](https://www.alphaxiv.org/abs/2605.23902) | Poster · Main · Sydney | 219 | 3,171 | 1,098 | NVIDIA | **PiD: Fast and High-Resolution Latent Decoding with Pixel Diffusion** |
| 35 | **new** | [2505.13775](https://www.alphaxiv.org/abs/2505.13775) | Poster · Journal · Sydney | 217 | 10,503 | — | ASU | **Beyond Semantics: The Unreasonable Effectiveness of Reasonless Intermediate Tokens** |
| 36 | **new** | [2604.24763](https://www.alphaxiv.org/abs/2604.24763) | Poster · Main · Sydney | 213 | 3,440 | — | Meta AI, HKU | **Tuna-2: Pixel Embeddings Beat Vision Encoders for Multimodal Understanding and Generation** |
| 37 | **new** | [2602.02474](https://www.alphaxiv.org/abs/2602.02474) | Poster · Main · Sydney | 195 | 4,249 | 629 | NTU | **MemSkill: Learning and Evolving Memory Skills for Self-Evolving Agents** |
| 38 | **new** | [2511.08567](https://www.alphaxiv.org/abs/2511.08567) | Poster · Main · Atlanta | 189 | 4,971 | — | Meta, UT Austin | **The Path Not Taken: RLVR Learns Off the Principals** |
| 39 | **new** | [2605.27734](https://www.alphaxiv.org/abs/2605.27734) | Poster · Main · Sydney | 189 | 3,202 | — | EPFL, Cambridge | **Learn from your own latents and not from tokens: A sample-complexity theory** |
| 40 | noted | [2605.15188](https://www.alphaxiv.org/abs/2605.15188) | Poster · E&D · Sydney | 184 | 4,264 | 62 | ELLIS Tübingen, MPI | **FutureSim: Replaying World Events to Evaluate Adaptive Agents** |
| 41 | **new** | [2605.19943](https://www.alphaxiv.org/abs/2605.19943) | Poster · Main · Sydney | 184 | 2,489 | — | Mila, McGill | **Probabilistic Tiny Recursive Model** |
| 42 | **new** | [2607.01224](https://www.alphaxiv.org/abs/2607.01224) | Poster · Main · Atlanta | 181 | 2,128 | — | Stanford | **AUTOMEM: Automated Learning of Memory as a Cognitive Skill** |
| 43 | **new** | [2605.03546](https://www.alphaxiv.org/abs/2605.03546) | Poster · E&D · Paris | 175 | 3,078 | 997 | Meta, Stanford | **ProgramBench: Can Language Models Rebuild Programs From Scratch?** |
| 44 | **new** | [2605.11182](https://www.alphaxiv.org/abs/2605.11182) | Poster · Main · Atlanta | 173 | 3,267 | — | UIUC, RUC | **The Many Faces of On-Policy Distillation: Pitfalls, Mechanisms, and Fixes** |
| 45 | noted | [2606.18206](https://www.alphaxiv.org/abs/2606.18206) | Poster · Main · Sydney | 170 | 2,752 | 37 | ELLIS Tübingen, MPI | **Fixed-Point Reasoning: Stable and Adaptive Deep Looped Models** |
| 46 | **new** | [2605.18740](https://www.alphaxiv.org/abs/2605.18740) | Poster · Main · Sydney | 167 | 3,829 | 358 | CAS, UCAS | **Vision-OPD: Learning to See Fine Details for Multimodal LLMs via On-Policy Self-Distillation** |
| 47 | **new** | [2605.28655](https://www.alphaxiv.org/abs/2605.28655) | Poster · Main · Sydney | 160 | 1,965 | 807 | Harvard | **AutoScientists: Self-Organizing Agent Teams for Long-Running Scientific Experimentation** |
| 48 | **new** | [2605.31604](https://www.alphaxiv.org/abs/2605.31604) | Poster · Main · Sydney | 157 | 2,219 | — | HKU, ByteDance Seed | **Representation Forcing for Bottleneck-Free Unified Multimodal Models** |
| 49 | **new** | [2503.06917](https://www.alphaxiv.org/abs/2503.06917) | Poster · Main · Sydney | 155 | 2,193 | 3 | Google Research, Duke | **Sample-Efficient Optimization over Generative Priors via Coarse Learnability** |
| 50 | **new** | [2605.05204](https://www.alphaxiv.org/abs/2605.05204) | Poster · Main · Sydney | 150 | 2,284 | 340 | HKUST, Alibaba | **D-OPSD: On-Policy Self-Distillation for Continuously Tuning Step-Distilled Diffusion Models** |

---

## 3. High-Impact New Discoveries by Lens (`new` Papers Only)

### 3.1 Naru + Ludex Lens — Top 10 New Discoveries
1. **`#23` `2602.12670` *SkillsBench* (BenchFlow/Amazon, Atlanta, 1,963★):** Paired benchmark of **84 tasks / 7,326 trajectories** with deterministic verifiers: **curated Skills lift pass rate +16.4 pp** (`+7.2` to `+24.8 pp`, 18/84 tasks regress), while **self-generated Skills net -1.3 pp**. Directly validates Naru's gated skill promotion (`W54`, `off → shadow → on`) and **Paper 4's** paired evaluation standard!
2. **`#42` `2607.01224` *AUTOMEM* (Stanford, Atlanta):** Promotes file-system operations to first-class memory actions and optimizes memory structure + proficiency in a two-loop system. **Optimizing memory alone yields 2×–4× gains** on Crafter/MiniHack/NetHack, lifting a **32B open-weight model to Claude Opus 4.5 / Gemini 3.1 Pro parity**. Landmark empirical support for *Living Loops* and Paper 4 H1!
3. **`#1` `2512.24601` *Recursive Language Models* (MIT — Alex Zhang, Tim Kraska, Omar Khattab, Atlanta, 847 votes / 32.6K views / 5.8K★):** Treats long prompts as an external environment the LLM programmatically inspects and recursively sub-calls — beating compaction by **+26%** and Claude Code by **+13%** on GPT-5, and lifting `RLM-Qwen3-8B` by **+28%** near vanilla GPT-5. Key architecture reference for Naru long-context / Wave 2 delegation.
4. **`#33` `2610.36848` *Evolving Agent Teams* (UC Berkeley — Joseph Gonzalez, Ion Stoica, Atlanta):** Escapes coding local optima via (1) a central supervisor that diagnoses local optima and **restructures team roles** and (2) a **persistent file system** (strategy tree + evolution log + per-team artifacts), beating production FlashInfer MLA decode kernel **1.2×** on 36/47 workloads. Direct empirical counterpoint in the *Unhobbling vs. Governance* essay!
5. **`#47` `2605.28655` *AutoScientists* (Harvard — Marinka Zitnik, Sydney, 807★):** Decentralized self-organizing agent teams reading a shared experimental state, critiquing proposals before spending compute, and **exchanging both successful and failed findings** — reaching target validation bpb **1.9× faster** than single-agent autoresearch (7 vs. 0 accepted improvements from a strong champion). Direct twin of Naru's multi-resident research village!
6. **`#18` `2606.05405` *Agents' Last Exam* (UC Berkeley, Atlanta, 10.2K views):** 1,490 real professional tasks across 55 O\*NET subdomains with deterministic deliverable scoring — average full-pass on the hardest tier is only **2.6%**. Strong external benchmark anchor for *benchmark saturation vs. real-world reliability*.
7. **`#3` `2602.08234` *SkillRL* (UNC/UChicago, Atlanta, 1,069★) & `#37` `2602.02474` *MemSkill* (NTU, Sydney, 629★):** Both distill noisy raw trajectories into hierarchical/evolvable skill libraries (`SkillBank` +15.3%; `MemSkill` closed-loop controller + designer evolving extract/consolidate/prune skills). Direct siblings to `#15 SkillOS` & `#19 SkillOpt`.
8. **`#6` `2605.26099` *Language Models Need Sleep* (CMU/UMD, Atlanta, 467 votes):** Weight-space analog of Naru's `Sleep` organ — offline recurrent passes consolidate accumulated context into fast SSM weights before clearing the KV cache, with deeper reasoning gains scaling with sleep duration $N$.
9. **`#5` `2611.31271` *Chain-of-Thought Is Not Explainability* (Oxford, Sydney Position, 26.5K views — #2 most-viewed paper!):** Argues current CoT rationales are neither necessary nor sufficient for trustworthy interpretability. Direct Position-Track companion to Lab Dig 2 `W52` (*CoT Evidence Licensor*).
10. **`#28` `2605.22817` *Test Time Search Requires Training for Diversity* (MIT, Sydney):** Proves standard scalar RL (GRPO) collapses diversity needed for search and proposes Vector Policy Optimization (VPO) over multi-criterion Pareto fronts — direct mathematical anchor for diversity-preserving co-evolution.

*(Also note `#14` `2604.25917` **Recursive Multi-Agent Systems** [UIUC/Stanford/NVIDIA, 5.2K★: latent-space recursive MAS cutting tokens 34.6–75.6%], `#25` `2605.12357` **$\delta$-Mem** [8×8 online associative memory state, 1.31× on MemoryAgentBench], and `#32` `2603.24517` **AVO** [NVIDIA: coding agents as evolutionary variation operators].)*

### 3.2 Yeoul Lens — Top 5 New Discoveries
1. **`#17` `2603.19312` *LeWorldModel* (Mila / Yann LeCun, Paris, 25.1K views, 4,698★):** First stable end-to-end JEPA from raw pixels with just **2 loss terms** (~15M params, trainable on 1 GPU in hours, **48× faster planning** than foundation world models, physical surprise detection). **Must-share with Yeoul.**
2. **`#8` `2503.17359` *Position: Next-Generation Game Engines Should Be Built on Interactive Generative Video* (HKU/HKUST/KuaiShou, Sydney, 441 votes):** Defines Generative Game Engines (GGE), six functional modules, and an L0–L4 maturity roadmap — direct strategic map for Yeoul!
3. **`#16` `2604.visual-primitives` *Thinking with Visual Primitives* (PKU/DeepSeek/Tsinghua, Paris Spotlight):** Solves the "Reference Gap" of text-only CoT in MLLMs using visual primitives.
4. **`#24` `2607.19343` *Masked Visual Actions for Unified World Modeling* (Stanford/UMD, Sydney)** & **`#4` `2508.10104` *DINOv3* (Meta AI, Paris, 11.9K★)** & **`#34` `2605.23902` *PiD* (NVIDIA, 1.1K★)**.

### 3.3 Batang (Ray / Model Medicine) — Top 3 New Discoveries
1. **`#10` `2507.21509` *Persona Vectors: Monitoring and Controlling Character Traits in Language Models* (Anthropic / UT Austin, Atlanta, 428 votes, 488★):** Automated extraction of activation-space directions for evil, sycophancy, and hallucination; monitors deployment drift, flags risky training samples, and introduces **preventative steering** ("immunizing" models during fine-tuning). **Crown-jewel reference for Batang/Model Medicine + MTI!**
2. **`#21` `2610.02140` *Finetuning with Sampling: Make SFT Generalize, Not Forget* (Harvard, Sydney)** — directly connects to EWC/forgetting diagnostics.
3. **`#35` `2505.13775` *Beyond Semantics: The Unreasonable Effectiveness of Reasonless Intermediate Tokens* (ASU, Sydney Journal, 10.5K views)** — pairs with `#5 CoT Is Not Explainability` on why intermediate tokens work without faithful semantic reasoning.
