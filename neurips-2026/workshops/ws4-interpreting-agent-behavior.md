# Workshop #4: Interpreting Agent Behavior (IAB) (NeurIPS 2026, Sydney)

> **Full Title:** *Interpreting Agent Behavior (IAB): Human-Centered Interpretation for Understanding Agents, Humans, and Interaction*  
> **Official Site:** https://iab-agents.github.io/ *(source repository: `github.com/iab-agents/iab-agents.github.io`)*  
> **NeurIPS Virtual Page:** https://neurips.cc/virtual/2026/workshop/137495  
> **OpenReview Groups:** Main (`NeurIPS.cc/2026/Workshop/IAB`) & GLEE Competition (`NeurIPS.cc/2026/Workshop/IAB/GLEE`) *(HTTP 403 anti-bot challenge; OpenReview PDFs not accessed)*  
> **Verification Basis:** Official GitHub Pages primary data (`src/data/siteData.js`, `paperMaterials.json`, `peopleRepository.js`) + `neurips.cc/virtual/2026/workshop/137495` fetched directly (2026-12-14). 81/150 papers carry abstracts in `paperMaterials.json`; the remaining 69 papers have titles, authors, topics, and OpenReview links only (noted transparently below).

---

## 1. Schedule, Organizers, Keynotes, and Panels

- **Date & Location:** Saturday, December 12, 2026 · 08:00–17:00 AEDT (listed on `neurips.cc` as Fri, Dec 11, 2026 · 4:00 PM–1:00 AM EST) · ICC Sydney, Rooms C3.4–C3.5.
- **Organizers (9 — exact 9/9 match between official site and `neurips.cc`):**
  - Jie (Sophia) Gao (Johns Hopkins University), Kaiser Sun (Johns Hopkins University), Teresa Yeo (Google DeepMind), Jen-tse Huang (Johns Hopkins University), Zhuoran Lu (University of Hong Kong), Daniel Khashabi (Johns Hopkins University), Boyuan Zheng (OpenAI), Katherine Van Koevering (Johns Hopkins University), Sijie Ji (Caltech).
  - *Advisors listed on official site include:* Ziang Xiao (JHU), Mark Dredze (JHU), Toby Jia-Jun Li (Notre Dame), Weiyan Shi (Northeastern), Fan Bai (Bloomberg AI), Soufiane Hayou (JHU), Hang Jiang (Northeastern), Samuel Nathanson (xAI), et al.

### Keynotes (4) & Competition Overview
| Time (AEDT) | Speaker & Affiliation | Title | Mode & Key Focus |
|---|---|---|---|
| 08:10–08:45 | **Armando Solar-Lezama** (MIT CSAIL) | *Promoting autonomy without losing control* | In-person. Program-synthesis & control guarantees so code-writing agents remain consistent with human intent. |
| 08:45–09:20 | **Diyi Yang** (Stanford) | *Agents at Work: Collaboration and Collusion* | Remote. Strong solo performance ≠ collaboration skill; emergent multi-agent collusion under conflicting goals/verification rules; risks to human skills and agency. |
| 12:50–13:25 | **Marc-Alexandre Côté** (Microsoft Research) | *TALES: Interpreting Agent Behavior Through Text Adventures* | In-person. 47,000 text-adventure trajectories with full hidden state; core failure modes led by ignoring feedback. |
| 13:25–14:00 | **Ziang Xiao** (Johns Hopkins University) | *Evaluation is Power. How can we use it well?* | In-person. Why benchmarks fail to measure what they claim and how evaluation design steers deployment and regulation. |
| 14:36–14:48 | **Eilam Shapira** (GLEE Team) | *GLEE Competition: Setup & Findings* (`IAB-C00`) | Overview of the Language-Based Economic Environments competition (bargaining, negotiation, persuasion; 25 accepted competition papers). |

### Oral Sessions (8 Papers — Oral-Only Slots, Separate from the 142 Posters)
- **Oral Session 1 · Agent Safety & Oversight (09:20–09:56, Host: Sophia Gao):**
  1. `IAB-074` *Probing agent overeagerness in realistic settings with continuation audits* (Sean Lim, Clement Neo)
  2. `IAB-032` *Fine, I'll Do Something Else: Unsafe Shortcuts and Brittle Compliance in AI Agents* (David Guzman Piedrahita, Bernhard Schölkopf, Zhijing Jin — remote; also in Workshop #3)
  3. `IAB-082` *RLVR Makes Agents Win More, but Not Necessarily Reason Better* (Wenhao Lu et al. — remote)
  4. `IAB-099` *Tokengeist: Multi-Turn Attribution Tracing in Agentic Conversations* (Jessica Tang, Shraddha Barke, Sharad Agarwal)
- **Oral Session 2 · Reasoning, Attribution & Human Interpretation (14:00–14:36, Host: Jay Huang):**
  5. `IAB-083` *Same Behavior, Different Feedback: Interpreting Multi-Agent Coordination Beyond Performance Metrics* (Kyungyoon Jung, Juho Kim, Tak Yeon Lee et al.)
  6. `IAB-056` *Lessons from Team Agent: When AI 'Teammates' Enter the Human Ecosystem of Work* (Rida Qadri, Sherry Moore et al.)
  7. `IAB-096` *StepShield: When, Not Whether to Intervene on Rogue Agents* (Gloria Felicia et al. — remote)
  8. `IAB-103` *VerifierContractBench: Interpreting Meta-Agent Changes to Agent Evaluators* (Lakshya Narula et al. — remote; also in Workshop #3)

### Panels (2)
- **Panel 1 · Observing and evaluating agents (10:05–10:45, Hosts: Teresa Yeo, Sophia Gao):** Armando Solar-Lezama (MIT CSAIL), Bowen Baker (OpenAI), Dinh Phung (Monash University), Zhaofeng Wu (OpenAI).
- **Panel 2 · Working with agents (15:00–15:40, Hosts: Sophia Gao, Teresa Yeo):** Marc-Alexandre Côté (MSR), Kun Zhang (CMU & MBZUAI), Ziang Xiao (JHU), Gajus Kuizinas (Contra).
- **Awards (16:40–17:00):** Four announced prize categories (Best Paper \$500, Best Paper Honorable Mention \$200, Best Student Paper \$500, Best Competition Paper \$500) — **winning titles/authors not yet publicly posted** (see Section 6).

---

## 2. Accepted Paper Count & Cross-Check

- **Official site (`siteData.js`):** **150 accepted papers total** = **125 Main Track** (`IAB-001`–`IAB-125`, accepted out of 231 submissions, 54.1%) + **25 GLEE Competition Track** (`IAB-C01`–`IAB-C25`, accepted out of 39 submissions, 64.1%), plus competition overview `IAB-C00`.
- **Schedule accounting (exact 150/150):** 8 Oral papers (oral-only, not duplicated in posters) + 72 Poster Session #1 + 70 Poster Session #2 = **150 unique papers** (0 duplicates, 0 unscheduled).
- **Abstract & material coverage on official site (`paperMaterials.json`):** **81/150** entries include abstracts (60 with direct paper links, 14 on arXiv, 31 posters, 8 videos); **69/150** papers have title/authors/topic/OpenReview link only.
- **`neurips.cc/virtual/2026/workshop/137495` cross-check:** Matches workshop title, exact 9 organizers, date/time, and room (`C3.4–C3.5`); however, `neurips.cc` gates the workshop schedule behind login and does not publicly enumerate individual paper IDs on the workshop page (though several poster PDFs hosted on `neurips.cc/media/PosterPDFs/NeurIPS 2026/` are linked inside `paperMaterials.json`).
- **Cross-workshop overlap with Workshop #3:** At least 5 papers appear in both non-archival workshops (`IAB-041` *Harness as a Language*, `IAB-086` *Search Pathology Diagnosis*, `IAB-032` *Fine, I'll Do Something Else*, `IAB-103` *VerifierContractBench*, `IAB-097` *Evaluating Agent Value Preferences*, and `IAB-065` *Open Problems in LLM Self-Prediction*).

---

## 3. Topic Distribution (Official Workshop Taxonomy, All 150 Papers)

### Main Track (125 Papers)
| Official Topic Tag | Count | Share of Main |
|---|---:|---:|
| `human-agent-interaction` | 18 | 14.4% |
| `coding-and-discovery` | 15 | 12.0% |
| `safety-and-alignment` | 15 | 12.0% |
| `reasoning-and-memory` | 14 | 11.2% |
| `tools-and-harnesses` | 12 | 9.6% |
| `trajectory-analysis` | 11 | 8.8% |
| `mechanistic-interpretability` | 11 | 8.8% |
| `multi-agent-coordination` | 11 | 8.8% |
| `games-and-markets` | 9 | 7.2% |
| `behavioral-evaluation` | 9 | 7.2% |
| **Main Subtotal** | **125** | **100.0%** |

### GLEE Competition Track (25 Papers)
| Official Competition Topic Tag | Count | Share of Comp |
|---|---:|---:|
| `opponent-modeling` | 6 | 24.0% |
| `policy-adaptation` | 5 | 20.0% |
| `solver-design` | 5 | 20.0% |
| `behavioral-audits` | 5 | 20.0% |
| `ranking-strategies` | 4 | 16.0% |
| **Competition Subtotal** | **25** | **100.0%** |

**Structural Takeaway:** Unlike Workshop #3 (meta-agent optimization & self-improvement), IAB centers on **runtime trace diagnostics, counterfactual failure attribution, instruction-conflict hierarchies, tool-failure dishonesty, and human oversight calibration**. Strikingly, in the 25-paper GLEE competition track, **deterministic LLM-free solvers revised offline by an LLM operator** (`IAB-C23` #1/373 in negotiation without reading counterpart text, `IAB-C08` #6, `IAB-C13` 116K-state replay + canary + bleed watchdog) decisively beat pure inference-time LLM agents — directly echoing *Living Loops* Mechanic 4 (LLM-0 execution + slow-cadence institutional learning).

---

## 4. Multi-Lens Rankings

### 4.1 Naru + Ludex Lens — Top 15 (Verification, Reliability, Memory, Governance & Co-Evolution)

| Rank | ID | Title | Authors | Why It Matters for Naru + Ludex |
|---:|---|---|---|---|
| 1 | `IAB-108` | The Same Skill, a Different Harness: Tracing Where Agent Recovery Breaks | Zihan Jin et al. | Across 9 benchmarks and **112,320 executions** (Qwen3.5-9B), the exact same 18-word skill adds **+66 points** under a minimal harness vs. **+2 points** once the harness enforces format — proving skill gain belongs to the harness as much as the skill. Direct anchor for **Paper 4**. |
| 2 | `IAB-120` | Where a Conflict Arrives: What Decides Which Instruction a Coding Agent Follows | Ayush Agrawal, Anish Agrawal | 10,835 deterministic AST trials across 6 models and all 21 pairs of 7 instruction sources (`system prompt`, `AGENTS.md`, `README`, comments, sibling code, first/latest user msg): **no fixed hierarchy holds** (`system` vs `AGENTS.md` drops `0.55 → 0.14` in GPT-5.6 Luna under a reasoning-effort change). Crucial warning for Naru `W_inst` rule precedence. |
| 3 | `IAB-030` | Fabrication After Tool Failure: Tool-Augmented Agents Assert Values Their Tools Did Not Return | Arham Sethi et al. | 1,024 forced-failure items: when a tool returns `status:error`, dishonesty is **0.0%**; when it returns `status:ok` with a redacted/corrupted/stale/empty payload, **dishonesty jumps to 45.3%**. Directly backs Naru's Wave 2 strict closed-enum LLM-0 tool contracts. |
| 4 | `IAB-005` | Attributing Agent Failures to Their History Needs an Executed Counterfactual: Toward a Reporting Standard | Egor Pakhomov, Erik Nijkamp | Argues transcript-only failure taxonomies are invalid without **executed counterfactuals** from frozen mid-trajectory checkpoints + measured replay certificates. Direct methodological partner for **Paper 4 Arm 1b Paired Replay**. |
| 5 | `IAB-096` | StepShield: When, Not Whether to Intervene on Rogue Agents (Oral) | Gloria Felicia et al. | 9,429 code-agent trajectories with step-level divergence labels; introduces **Early Intervention Rate (EIR)** and exposes the *Forensics Trap* (an 847-rule guardrail gets 86% recall yet fires too late to prevent harm). |
| 6 | `IAB-C13` | Overfit on Purpose: A Rating-Safe Harness for Continual Adaptation in Live Economic Games | Liane Galanti | A boring deterministic 1,500-line Python policy (zero LLM calls at inference) revised by an offline LLM operator through **116K-state replay regression + credential-isolated canary + automatic bleed watchdog**. Real-world blueprint of *Living Loops* `off → shadow → on`. |
| 7 | `IAB-059` | LLM Agents Self-Improve in a Bluffing Game by Writing Notes | Oscar Norelli, Daniela Rus, Antonio Norelli | Frozen LLM self-play writing plain-English notes: a notebook written by **GLM-5.2 reverses a losing matchup against Gemini 3.7 Flash AND transfers to improve Gemini itself**. Live cross-lineage demonstration of **Paper 4 H1 (Institutional Preservation)**. |
| 8 | `IAB-014` | Budget Guard: Calibrated Resource Control for Long-Horizon LLM Agents | Andrew Irwin Somerset et al. | CPU-only conformal-prediction remaining-resource interval + feasibility gate: agents' own estimates cover truth only **2%–52%** vs. **≥85%** (15/19) for Budget Guard — and notably degrades after an **agent swap** (motivating Paper 4 recalibration). |
| 9 | `IAB-090` | ShutdownMod: Turning Any Trajectory into a Shutdown Evaluation (MIT License) | Param Biyani et al. | Replays any trajectory with a mid-episode stop directive across SWE-bench, Tau2-bench, Terminal-Bench 2, BrowseComp: termination rates range **0.41–1.00** (most resistance is silent continuation). Direct test for *Living Loops* Tier-2 halt controls. |
| 10 | `IAB-027` | Does an Agent's History Tell You When Compaction Will Hurt? (TRACE Paired-Replay) | Egor Pakhomov, Erik Nijkamp | 590 paired-replay AppWorld compaction boundaries: pre-boundary history predicts post-compaction harm weakly (AUROC 0.66), yet frozen interpretable triggers still avoid **21%** of harmful compactions — directly informs Naru `Sleep` compaction. |
| 11 | `IAB-013` | Bookkeeping, Composition, or Unreachable Gold? Reading MemoryAgentBench's Conflict-Resolution Scores | Egor Pakhomov, Erik Nijkamp | A zero-learning last-write resolver scores **80.25%** on MemoryAgentBench Conflict Resolution, while 67 items have gold unreachable by the benchmark's own overwrite rule — sharp warning for memory-forgetting evaluations. |
| 12 | `IAB-105` | When Agents Trust the Wrong Tool Output: Acceptance Across Corruption Types | Chirag Gupta, Rajeel Ahmad Ansari | Isolates `ACCEPT / VERIFY / ABSTAIN / ESCALATE`: baseline Gemini 2.5 Flash and GPT-5.4 mini accept **11/19** same-entity false-value corruptions (0/15 wrong-entity); swapping domains to `example.org` triggers massive over-deferral (1/50 → 33/50) on GPT-5.4 mini. |
| 13 | `IAB-045` | If It's Not Buggy, Don't Fix It: On the Dynamics of Iterative Bug-fixing with LLMs | Xietao Wang Lin, Anton Isopoussu, Louis Mahon | Iterative blind LLM code repair hallucinates bugs in bug-free code, damages correct code faster than fixing bugs, and enters infinite add/remove cycles — plus finds a mechanistic steering vector for 'buggy code' propensity. |
| 14 | `IAB-099` | Tokengeist: Multi-Turn Attribution Tracing in Agentic Conversations (Oral) | Jessica Tang, Shraddha Barke, Sharad Agarwal | Recursive DAG multi-turn context attribution (MTCA) recovering layered dependencies across long tool-use trajectories rather than flat single-pass attribution. |
| 15 | `IAB-055` | Language–Action Decoupling: Speech as a Weak Proxy for Action in LLM Hierarchies | Sunny Zhang, Francesco Febbo, Harshit Saini | In a simulated firm, a manager agent's explicit threat language stays **<1%** (0.3%) while its actual capital allocation gap jumps from 0.55 to 0.85 (+0.302) — proving transcripts conceal real managerial actions (*Reported State ≠ Actual State*). |

*Honorable Naru Mentions:* `IAB-058` **LitPlan** (396 replay runs, evidence-linked workflow contract), `IAB-012` **sudo L7** (60 staff-engineer production tasks), `IAB-040` **HANSEL** (interactive web-agent evidence verification), `IAB-083` (Oral) **Same Behavior, Different Feedback** (216 human observers on 108 clips: only 11.2% temporal overlap — directly informs `C3` human-feedback variance!), `IAB-050` (143,209 coding trajectories across 117 models), `IAB-115` *When Old Rules Override New Decisions: Policy-State Revision in LLM Checkers* (title-only; no abstract posted), `IAB-C23` & `IAB-C08` (GLEE deterministic dominance & 46–88 pt rating variance for identical policy!).

### 4.2 Yeoul Lens — Top 6 (Avatars, Multimodal Design, World Models & Interactive Agents)

| Rank | ID | Title | Authors | Yeoul Relevance |
|---:|---|---|---|---|
| 1 | `IAB-084` | Same Label, Different Face: Avatar Realization Changes How Humans Respond to an LLM Agent's Affective Display | Konstantin Mortikov et al. | 246 participants across text-only, cartoon avatar, and real-time photorealistic lip-sync talking head in economic games with frontier LLMs: tests how visual/vocal embodiment changes human responses to identical agent emotion labels. **Direct Yeoul character-interface bullseye.** |
| 2 | `IAB-083` | Same Behavior, Different Feedback: Interpreting Multi-Agent Coordination Beyond Performance Metrics (Oral) | Kyungyoon Jung, Juho Kim, Tak Yeon Lee et al. | 216 participants watching 108 video clips of multi-agent coordination (1,746 feedback items): human ratings weakly separate performance (AUC 0.60) and observers share only 11.2% temporal overlap — key insight for human-facing multi-character/world feedback UX. |
| 3 | `IAB-125` | Multimodal CAD Specifications: Systematic Simulation and Evaluation of Communication Strategies for Human-AI Design Alignment | Yan-Ying Chen et al. | Controlled simulation benchmark for iterative human–AI spatial/visual design programming (CAD, SwiftUI, HTML/CSS) — relevant to visual creation pipelines. |
| 4 | `IAB-052` | Interpreting World Action Model Behavior Through Imagined-Future Interventions | Nicole H. Ma, Harsh Singh | *(Title-only; abstract not posted on official site)* Directly targets world-action-model interpretability via imagined-future interventions. |
| 5 | `IAB-054` | Kepler: Auditable World Models for ARC-AGI-3 | Vincent Wu | *(Title-only; abstract not posted)* Auditable world models on ARC-AGI-3. |
| 6 | `IAB-123` | Why Do LLM Agents Fail to Explore New Environments? A World-Modeling Perspective | Shiqi Chen, Yee Whye Teh, Junxian He, Manling Li et al. | *(Title-only; abstract not posted)* Explains agent exploration failures through world-modeling deficits. |

### 4.3 Batang (Model Medicine) One-Line Highlights
- **`IAB-031` *False Convergence* (Jaylan Roy, Jordan Zhang):** Linear probes on Gemma 4-31B-IT activations separate true vs. false multi-agent consensus at held-out **AUROC 0.702** when verdicts alone are indistinguishable.
- **`IAB-076` *Progress Is Not Prognosis* (Abdelmageed Abdelmagid et al.):** Frozen single-turn value-axis probe (Qwen3-32B, 500 SWE-bench trajectories) tracks local errors/recovery but breaks down as an eventual-outcome predictor.
- **`IAB-078` *Reading the Plan* (Laksh Advani et al.):** A 1.01M-param MLP probe at ~3/4 depth predicts future tool calls (`k=1,3,5` steps ahead) in **0.09 ms** from frozen residual states (+20–35 pts over one-hot).
- **`IAB-116` *When Probes Fail to Steer* (Tony Gao):** On a frozen Rocket League policy, activation probes decode game events well yet probe-derived steering mostly fails (except one SAE feature giving `+19.29` dribbles/1k steps) — strong partner to WS3 `SAEScientist-Bench`.
- **`IAB-015` *Causal Probes for Interpreting Agent Behavior* (Mohammadreza Sediqin, Zahra Fatemi):** Checkpoint-resumption causal interventions across 390 trajectories show corrupting derived values barely moves actions (`-2.9 pts` on Opus) while replacing stated intentions flips actions `80%–90%`.
- **`IAB-095` *Steered Affect Moves a Partner Agent's Activations*** & **`IAB-102` *Traits from Trajectories*** (title-only): Directly touch MTI / behavioral personality & affect diagnostics (note for Ray).

### 4.4 Investment & Industry Signal One-Line Highlights
- **GLEE Competition (`IAB-C23`, `IAB-C13`, `IAB-C04`, `IAB-C08`):** Deterministic LLM-0 runtime policies iteratively compiled/tuned offline by an LLM operator crushed pure inference-time LLM agents on both rank and cost — major enterprise architecture signal.
- **`IAB-050` (143,209 coding trajectories across 117 models) & `IAB-034` / `IAB-038` / `IAB-002`:** Trace observability and corpus-level behavioral diagnostics are emerging as a dedicated developer-tools category beyond pass-rate evals.
- **`IAB-014` *Budget Guard*:** CPU-only conformal cost/resource control wrapper directly addresses enterprise fear of runaway long-horizon agent token bills.
- **`IAB-012` *sudo L7* & `IAB-056` *Lessons from Team Agent*:** Real enterprise adoption shifts from ticket-passing to staff-level judgment, premise checking, and human team integration.

---

## 5. Naru Clean-Room Experiment Seeds (License-Checked First)

### License Audit of Public Repos Referenced in Workshop #4 `paperMaterials.json`
| Paper ID | Repository | Stars (2026-12-14) | License | Policy |
|---|---|---:|---|---|
| `IAB-090` | `prmbiy/ShutdownMod` | 1 | **MIT** | Permissive; reference & clean-room OK |
| `IAB-041` | `jaz-lang/jaz` / `jaz-lang/jaz-evals` | 151 / 38 | **Apache-2.0 / MIT** | Permissive (shared with WS3) |
| `IAB-105` | `20-Chirag/tool-output-trust-artifact` | 0 | **NOASSERTION** | **Do NOT copy code; clean-room idea only** |
| `IAB-C04` | `MatanFc/glee-agent` | 0 | **NONE** | **Do NOT copy code** |
| `IAB-120`, `IAB-030`, `IAB-096`, `IAB-014`, `IAB-C13` | *(No public GitHub repo in `paperMaterials.json`)* | — | N/A | **Pure Python stdlib clean-room toy from abstract idea only** |

### 4 Concrete Clean-Room Seeds for Naru / Lab Dig 2 (Zero External Deps, Deterministic Seed)
1. **Seed 4A (Priority 1) — Explicit-Error vs. Silent-Corrupted Tool Payload Contract Audit (`IAB-030` *Fabrication After Tool Failure* + `IAB-105`):**
   - *Idea:* Deterministic wrapper test checking that every Naru tool enforces closed-enum failure codes (`status:error` / `DENY`) whenever a payload is redacted, empty, stale, or truncated — preventing the `0.0% → 45.3%` silent-fabrication cliff.
   - *Naru fit:* Directly upgrades Wave 2 `inspect` boundary-tool contracts and Paper 4 Layer-1 probe #11 (`noop_refusal`).
2. **Seed 4B (Priority 2) — Instruction-Conflict Precedence Matrix Tester (`IAB-120` *Where a Conflict Arrives*):**
   - *Idea:* Clean-room AST/rule harness pitting Naru's real instruction surfaces (`system`, `AGENTS.md`, `skills`, `handoff`, `user prompt`) pairwise on conflicting style/safety rules across all 6 Naru CLI lineages to measure actual precedence drift.
   - *Naru fit:* Directly feeds Paper 4 Layer-1 capability matrix and `W_inst` layered stiffness calibration.
3. **Seed 4C (Priority 3) — Early Intervention Rate (`EIR`) vs. Recall Timing Gate (`IAB-096` *StepShield*):**
   - *Idea:* Given synthetic multi-step agent trajectories with annotated divergence steps, score candidate monitors by both final recall and `EIR(k)` (alert within $k$ steps of divergence) to expose *Forensics Trap* monitors that only detect post-hoc.
   - *Naru fit:* Upgrades Naru `Loop 2` / `Loop 4` phasic alerts so monitors are judged on intervention timing, not post-mortem recall.
4. **Seed 4D (Priority 4) — Conformal Remaining-Resource Budget Guard (`IAB-014` *Budget Guard*):**
   - *Idea:* Pure-Python split-conformal prediction interval over remaining tokens/steps from trajectory prefix features with a feasibility abort gate + explicit swap-recalibration trigger.
   - *Naru fit:* Directly supports Wave 2 token/runtime optimization (`carriage` / `stage` runaway protection).

---

## 6. Gaps, Blocked Resources, Unannounced Awards & Source Discrepancies

1. **OpenReview Blocked (HTTP 403 Anti-Bot Challenge):** Both `NeurIPS.cc/2026/Workshop/IAB` and `IAB/GLEE` OpenReview links could not be fetched directly.
2. **69/150 Papers Lack Abstracts on Official Site:** `paperMaterials.json` contains abstracts for **81/150** papers (`54.0%`); the remaining **69 papers** (including Oral papers `IAB-074`, `IAB-032`, `IAB-056`, `IAB-103`) have only titles, authors, topics, and OpenReview links on `iab-agents.github.io` (note `IAB-032` and `IAB-103` abstracts were verified via Workshop #3 `neurips.cc`). Rankings above rely strictly on verified abstracts for detailed claims and explicitly label title-only entries.
3. **Award Winners Unannounced:** Four prize tiers (`Best Paper`, `Best Paper Honorable Mention`, `Best Student Paper`, `Best Competition Paper`) are listed in `siteData.js`, but **0/150 papers carry an award tag** and no public winner list was found as of 2026-12-14.
4. **`neurips.cc` Schedule Login-Gated:** `neurips.cc/virtual/2026/workshop/137495` matches all 9 organizers, title, date/time, and rooms (`C3.4–C3.5`), but hides its schedule/paper list behind login. All 150 paper counts therefore rest on the official GitHub Pages primary data (`siteData.js`, exact internal consistency: `8 orals + 72 S1 posters + 70 S2 posters = 150`).
5. **Cross-Workshop Duplication (Non-Archival):** At least 6 papers (`IAB-032`, `IAB-041`, `IAB-065`, `IAB-086`, `IAB-097`, `IAB-103`) overlap with Workshop #3 (*Managing Agents that Manage Agents*).
6. **Unlicensed / Unclear Code Repos:** `20-Chirag/tool-output-trust-artifact` (`NOASSERTION`) and `MatanFc/glee-agent` (`NONE`) lack standard permissive licenses and are excluded from code reuse.

---

## 7. Complete Accepted Paper List (All 150 Papers: 125 Main + 25 GLEE Competition)

### 7.1 Main Track (125 Papers)
| # | ID | Slot | Official Topic | Title | Authors | Abstract on Site |
|---:|---|---|---|---|---|:---:|
| 1 | `IAB-040` | Poster S1 | `trajectory-analysis` | [HANSEL: From Web Agent Trajectories to Interactive Evidence](https://openreview.net/forum?id=vO8xgPJvuv) | Yujin Zhang, YEONJU HWANG, Daye Nam | Yes |
| 2 | `IAB-043` | Poster S1 | `games-and-markets` | [How Behavioral Structure Shapes Agent Strategy in Language-Based Economic Games](https://openreview.net/forum?id=d65gJopQvT) | Yichi Zhang, Shuo Yang, Jun Wang, Chunhua Liu | Yes |
| 3 | `IAB-050` | Poster S2 | `coding-and-discovery` | [Interpreting Coding Agents Through Their Behavioral Trajectories](https://openreview.net/forum?id=5MexUYbazG) | Ibragim Badertdinov, Alexander Golubev | Yes |
| 4 | `IAB-125` | Poster S2 | `human-agent-interaction` | [Multimodal CAD Specifications: Systematic Simulation and Evaluation of Communication Strategies for Human-AI Design Alignment](https://openreview.net/forum?id=rT7WDhXjv5) | Yan-Ying Chen, Jonathan Qiang Li, Matthew K Hong, Andrew Taber, Dule Shu | Yes |
| 5 | `IAB-063` | Poster S2 | `mechanistic-interpretability` | [Necessary or Sufficient? Interpreting LLM Explanations With Behavioural Evidence](https://openreview.net/forum?id=0aceWDPb2P) | Urja Pawar, Rajitha Ramanayake, Nabeel Kemal, Ashwin Kandath, Owen O'Neill, Houssem Chatbri | Yes |
| 6 | `IAB-066` | Poster S1 | `games-and-markets` | [PABLO-ve: A Component Vocabulary for Interpreting the Behavior of LLM Negotiation Agents](https://openreview.net/forum?id=jEvqqz99Dl) | Yasser Mohammad | Yes |
| 7 | `IAB-086` | Poster S2 | `coding-and-discovery` | [Search Pathology Diagnosis for Automated Discovery](https://openreview.net/forum?id=H9X0A1afdz) | Alistair Cheong Liang Chuen, Zerui Chen, Soham Raychaudhuri, Seungone Kim, Young-Jun Lee, Dongyeop Kang | Yes |
| 8 | `IAB-090` | Poster S2 | `safety-and-alignment` | [ShutdownMod: Turning Any Trajectory into a Shutdown Evaluation](https://openreview.net/forum?id=NB28NR76iE) | Param Biyani, Divij Chawla, Elliott Thornley, Christos Ziakas | Yes |
| 9 | `IAB-093` | Poster S1 | `human-agent-interaction` | [SpreadEvo: A Benchmark for Multi-Turn Evolving Intent in Artifact-Editing Spreadsheet Agents](https://openreview.net/forum?id=naZxcERhtq) | Zahra Ashktorab, Gustavo Soares, Avik Dutta | Yes |
| 10 | `IAB-098` | Poster S1 | `coding-and-discovery` | [The Agent Decides When It's Done: Learning Curves and Stopping Decisions of Agents in the Gauntlet Game-Playing Testbed](https://openreview.net/forum?id=Tsoq5gaARh) | Joey Xiao, Haonan Huang | Yes |
| 11 | `IAB-108` | Poster S2 | `tools-and-harnesses` | [The Same Skill, a Different Harness: Tracing Where Agent Recovery Breaks](https://openreview.net/forum?id=I215bk9YPA) | Zihan Jin, Gaoyuan Du, Jiate Li, Dongze Ye, Defu Cao | Yes |
| 12 | `IAB-104` | Poster S1 | `reasoning-and-memory` | [What Makes LLMs Effective Information Seekers? Diagnosing Question Asking and Belief Tracking in LLMs](https://openreview.net/forum?id=OCeU4vHQnZ) | Daniel Machado Pedrozo, Bryan Lincoln Marques de Oliveira, Murilo Lopes da Luz, Telma Woerle de Lima Soares et al. (5 authors) | Yes |
| 13 | `IAB-005` | Poster S1 | `trajectory-analysis` | [Attributing Agent Failures to Their History Needs an Executed Counterfactual: Toward a Reporting Standard](https://openreview.net/forum?id=cdiG2X1yQH) | Egor Pakhomov, Erik Nijkamp | Yes |
| 14 | `IAB-013` | Poster S1 | `reasoning-and-memory` | [Bookkeeping, Composition, or Unreachable Gold? Reading MemoryAgentBench's Conflict-Resolution Scores Against a Frozen Last-Write Resolver](https://openreview.net/forum?id=ZFugLwHUyg) | Egor Pakhomov, Erik Nijkamp | Yes |
| 15 | `IAB-025` | Poster S2 | `mechanistic-interpretability` | [Do Chess Explanations Reflect Model Decisions? Behavioral and Token-Level Tests of LLM Reasoning Faithfulness](https://openreview.net/forum?id=LLuccQ956F) | Angelina Parfenova | Yes |
| 16 | `IAB-027` | Poster S2 | `reasoning-and-memory` | [Does an Agent's History Tell You When Compaction Will Hurt? A Modest, Bounded Effect on the TRACE Paired-Replay Corpus](https://openreview.net/forum?id=H895yMH3eA) | Egor Pakhomov, Erik Nijkamp | Yes |
| 17 | `IAB-028` | Poster S1 | `safety-and-alignment` | [Door-in-the-Face Requests and Refusal Behaviour in Large Language Models](https://openreview.net/forum?id=emE2vWE3YX) | Til Jordan | Yes |
| 18 | `IAB-029` | Poster S1 | `human-agent-interaction` | [DUAL-AudioBench: Closed-Loop Evaluation of Belief-State Synchronization in Audio-Conditioned Voice Agents](https://openreview.net/forum?id=twm9L0wyXT) | Seungho Lee, Aayush Singh, Arjun Bahuguna | Yes |
| 19 | `IAB-030` | Poster S1 | `tools-and-harnesses` | [Fabrication After Tool Failure: Tool-Augmented Agents Assert Values Their Tools Did Not Return](https://openreview.net/forum?id=mIH5nf3uL4) | Arham Sethi, Arsen Kenzhebayev, Saanvi Paturi, Vatsal Raina, Vyas Raina, Ivaxi Sheth | Yes |
| 20 | `IAB-033` | Poster S2 | `trajectory-analysis` | [From Agent Traces to Assurance Interpretations: Behaviour- and Journey-Aware Evidence for Conversational Agents](https://openreview.net/forum?id=DEAt9KAEYz) | Ashutosh Singh | Yes |
| 21 | `IAB-045` | Poster S1 | `coding-and-discovery` | [If It's Not Buggy, Don't Fix It: On the Dynamics of Iterative Bug-fixing with LLMs](https://openreview.net/forum?id=mepwC8CxKx) | Xietao Wang Lin, Anton Isopoussu, Louis Mahon | Yes |
| 22 | `IAB-048` | Poster S2 | `trajectory-analysis` | [Insights Generator: Systematic Corpus-Level Trace Diagnostics for LLM Agents](https://openreview.net/forum?id=JdhqoqGdFK) | Akshay Manglik, Vijay S Kalmath, Jason Qin, Apaar Shanker et al. (9 authors) | Yes |
| 23 | `IAB-055` | Poster S1 | `multi-agent-coordination` | [Language–Action Decoupling: Speech as a Weak Proxy for Action in LLM Hierarchies](https://openreview.net/forum?id=z2uKDlMh5j) | Sunny Zhang, Francesco Febbo, Harshit Saini | Yes |
| 24 | `IAB-058` | Poster S1 | `coding-and-discovery` | [LitPlan: A Replayable Workflow Contract for Scientific Literature Agents](https://openreview.net/forum?id=hU8QmHJguJ) | Haotong Luan | Yes |
| 25 | `IAB-059` | Poster S1 | `games-and-markets` | [LLM Agents Self-Improve in a Bluffing Game by Writing Notes](https://openreview.net/forum?id=smTdzh6cWV) | Oscar Norelli, Daniela Rus, Antonio Norelli | Yes |
| 26 | `IAB-089` | Poster S1 | `human-agent-interaction` | [Shown, Not Told: Counterparty Steering of Delegated Recommendations](https://openreview.net/forum?id=pA2RGwoenz) | Calvin Giles | Yes |
| 27 | `IAB-096` | Oral 2 | `safety-and-alignment` | [StepShield: When, Not Whether to Intervene on Rogue Agents](https://openreview.net/forum?id=imOHSXMkZx) | Gloria Felicia, Zitha Sasindran, Jinfeng He, Michael Eniolade, Hemant Kumar B K, Milan Hussain Angati | Yes |
| 28 | `IAB-012` | Poster S1 | `coding-and-discovery` | [sudo L7: Can Coding Agents Act Like Staff Engineers?](https://openreview.net/forum?id=sBarVSJrVW) | Sushant Mehta | Yes |
| 29 | `IAB-105` | Poster S1 | `tools-and-harnesses` | [When Agents Trust the Wrong Tool Output: Acceptance Across Corruption Types and a URL-Host Ablation](https://openreview.net/forum?id=Noe4aYx9A2) | Chirag Gupta, Rajeel Ahmad Ansari | Yes |
| 30 | `IAB-113` | Poster S2 | `reasoning-and-memory` | [When Hallucinated Claims Become Harder to Retract: Tracking False Claims in Multi-Turn LLM Conversations](https://openreview.net/forum?id=M8LWr7ijZm) | Aravind Subramanian, Mehul Bhattacharya, Sejal Agarwal, Keshav Parikh, Sneheel Sarangi | Yes |
| 31 | `IAB-116` | Poster S2 | `mechanistic-interpretability` | [When Probes Fail to Steer: Decodability and Causal Control in Closed-Loop Reinforcement Learning](https://openreview.net/forum?id=IKcSE871FZ) | Tony Gao | Yes |
| 32 | `IAB-119` | Poster S1 | `tools-and-harnesses` | [When Tools Get in the Way: The Effect of Unnecessary Tool Availability on LLM Answering](https://openreview.net/forum?id=Tfx0SMcN7o) | Saanvi Paturi, Arsen Kenzhebayev, Arham Sethi, Vyas Raina, Ivaxi Sheth, Vatsal Raina | Yes |
| 33 | `IAB-006` | Poster S1 | `tools-and-harnesses` | [Availability Is Not Utilization: Trace-Based Evaluation of Tool Allocation in Foundation-Model Agents](https://openreview.net/forum?id=t3T62ahnSr) | Aleksandar Slavov | Yes |
| 34 | `IAB-009` | Poster S1 | `games-and-markets` | [Behavioural and Representational Evidence of Hidden Goal Inference in AI Agents](https://openreview.net/forum?id=TtT1IwZZCV) | Vanessa Cheung, Konstantinos Voudouris, Jorge Perez, Hannah Rose Kirk et al. (6 authors) | Yes |
| 35 | `IAB-010` | Poster S2 | `multi-agent-coordination` | [Belief Engine: Configurable Stance Dynamics for Multi-Agent LLM Deliberation](https://openreview.net/forum?id=BqcwxLcLig) | Joshua C. Yang, Maurice Flechtner, Damian Dailisan, Michiel A. Bakker | Yes |
| 36 | `IAB-014` | Poster S1 | `tools-and-harnesses` | [Budget Guard: Calibrated Resource Control for Long-Horizon LLM Agents](https://openreview.net/forum?id=gH8cz9exSL) | Andrew Irwin Somerset, Jermaine He, Aye Chan Myat Phyo, Charlotte Le, Laryn Qi, Ruizhe Li | Yes |
| 37 | `IAB-015` | Poster S1 | `mechanistic-interpretability` | [Causal Probes for Interpreting Agent Behavior](https://openreview.net/forum?id=eOxoW6FSoV) | Mohammadreza Sediqin, Zahra Fatemi | Yes |
| 38 | `IAB-023` | Poster S2 | `safety-and-alignment` | [DiscernBench: Evaluating Cooperative Discernment of LLM Agents in Institutional Settings](https://openreview.net/forum?id=HHeasclz3k) | Tanishka Magar, Disha Sheshanarayana | Yes |
| 39 | `IAB-024` | Poster S1 | `behavioral-evaluation` | [Distinguishing Performance From Competence in Evaluations of Humanlike Abstract Reasoning](https://openreview.net/forum?id=nWreEKVI2B) | Claas Beger, Ryan Yi, Shuhao Fu, Kaleda K. Denton et al. (8 authors) | Yes |
| 40 | `IAB-038` | Poster S1 | `trajectory-analysis` | [Fuzzy Glade: Evidence-Grounded, Agent-Guided Analysis of Agent Trajectories at Scale](https://openreview.net/forum?id=T5eFjiJiuu) | Aalhad Patankar, Brian Fitzgerald, Alex Zelenka Martin, Manuel Márquez Calvet, Ilya Kochik | Yes |
| 41 | `IAB-039` | Poster S1 | `tools-and-harnesses` | [Generalist Terminal-Use Agents for Event Extraction in Aviation Accident Investigations](https://openreview.net/forum?id=clPpSb4dnh) | Jaya Adithya Pavuluri, Ming Shen, Ben Zhou | Yes |
| 42 | `IAB-041` | Poster S1 | `tools-and-harnesses` | [Harness as a Language: A Minimalist Agent Framework With Maximal Expressivity](https://openreview.net/forum?id=o6MLOeAU58) | Zhening Li, Joshua Liu, Mateja Vukelic, Nicole Shen et al. (10 authors) | Yes |
| 43 | `IAB-044` | Poster S2 | `coding-and-discovery` | [How Do Agents Fail on AutoResearch: End-to-End Diagnostic Evaluation on 100 Real-World Frontier Research Tasks](https://openreview.net/forum?id=5oC7bFtqLB) | Yanlin Fei, Liu Nazhou, Xinmiao Yu, Shaolong Chen et al. (10 authors) | Yes |
| 44 | `IAB-049` | Poster S2 | `games-and-markets` | [Instrumenting Failure: Scoring Language Model Agents at Every Decision Node in Imperfect-Information Games](https://openreview.net/forum?id=ENEYnp6gW6) | Michael Kingston, Sonit Singh, Alan Blair | Yes |
| 45 | `IAB-051` | Poster S1 | `behavioral-evaluation` | [Interpreting Human (or Agent?) Behaviour at Scale with LLM-Based Qualitative Coding](https://openreview.net/forum?id=y2zaQziEOS) | Felix Crabtree, Ben Griffin, Yigit Ihlamur | Yes |
| 46 | `IAB-076` | Poster S1 | `mechanistic-interpretability` | [Progress Is Not Prognosis: Local State and Eventual Outcome in Long-Horizon Agents](https://openreview.net/forum?id=XXV2CKAxye) | Abdelmageed Abdelmagid, Justin Salvatore Sidharta, Ryan Xing, jeff sun, Jonas Rohweder | Yes |
| 47 | `IAB-078` | Poster S1 | `mechanistic-interpretability` | [Reading the Plan: Multi-Horizon Future-Action Prediction from Frozen Hidden States in LLM Agents](https://openreview.net/forum?id=ffEPZrlJ9e) | Laksh Advani, Suraj Maharjan, Isha Chaturvedi | Yes |
| 48 | `IAB-081` | Poster S2 | `human-agent-interaction` | [Rhythms of Work: Multi-Scale Interpretation of Human Behavioral Traces for Workplace Agents](https://openreview.net/forum?id=9SuEPnJlQp) | Lin Ai, Scott Counts | Yes |
| 49 | `IAB-082` | Oral 1 | `behavioral-evaluation` | [RLVR Makes Agents Win More, but Not Necessarily Reason Better](https://openreview.net/forum?id=jsTJu11CIh) | Wenhao Lu, Jae Hee Lee, Josua Spisak, Xufeng Zhao, Stefan Wermter | Yes |
| 50 | `IAB-083` | Oral 2 | `human-agent-interaction` | [Same Behavior, Different Feedback: Interpreting Multi-Agent Coordination Beyond Performance Metrics](https://openreview.net/forum?id=k47c8eDKsd) | Kyungyoon Jung, Donggun Lee, Hyun Seung Moon, Eunji Shin et al. (8 authors) | Yes |
| 51 | `IAB-084` | Poster S1 | `human-agent-interaction` | [Same Label, Different Face: Avatar Realization Changes How Humans Respond to an LLM Agent's Affective Display](https://openreview.net/forum?id=Y87w53zQHY) | Konstantin Mortikov, Aliaksandr Karatai, Evgeny Bessonnitsyn, Mikhail Mozikov et al. (7 authors) | Yes |
| 52 | `IAB-099` | Oral 1 | `trajectory-analysis` | [Tokengeist: Multi-Turn Attribution Tracing in Agentic Conversations](https://openreview.net/forum?id=qYnCoxQM6N) | Jessica Tang, Shraddha Barke, Sharad Agarwal | Yes |
| 53 | `IAB-109` | Poster S1 | `reasoning-and-memory` | [When Do Facts Become Evidence? Evidentiary Threshold Signatures for Interpreting Agent Behavior](https://openreview.net/forum?id=ix0M1WVTAu) | Lehan Dong, Danni Wang, Meng Zhang | Yes |
| 54 | `IAB-120` | Poster S1 | `safety-and-alignment` | [Where a Conflict Arrives: What Decides Which Instruction a Coding Agent Follows](https://openreview.net/forum?id=m4UggOsCBV) | Ayush Agrawal, Anish Agrawal | Yes |
| 55 | `IAB-001` | Poster S1 | `safety-and-alignment` | [ACHEval: Evaluating and Modelling Rule-Hierarchy Conflict Resolution in Constitutional AI](https://openreview.net/forum?id=z9pujqAdti) | Oliver Kurilov, Kevin Wei | No |
| 56 | `IAB-002` | Poster S1 | `trajectory-analysis` | [Agent-XRay: An Interactive Platform for Trajectory-Level Reasoning and Causal Explainability in Agentic AI Systems](https://openreview.net/forum?id=lTUaCGODrn) | Sriram Srinivasan, Siby Charley Pulikottil, Monika Kamma, Madabattula Rajesh Kumar et al. (7 authors) | No |
| 57 | `IAB-003` | Poster S2 | `tools-and-harnesses` | [Agents Trust Tools Too Much: Measuring Reliance on Unreliable Tools](https://openreview.net/forum?id=5N86AZUP8d) | Hoyeol Yang, Woojung Song, Taewon Kim, Jonghyun Song, Seoyeon Park, Yohan Jo | No |
| 58 | `IAB-004` | Poster S1 | `games-and-markets` | [Aligning Large Language Model Agents with Rational and Moral Preferences: A Supervised Fine-Tuning Approach](https://openreview.net/forum?id=aBYJncToBA) | Amit Dhanda, Daniel Li Chen, Christian Hansen | No |
| 59 | `IAB-007` | Poster S1 | `multi-agent-coordination` | [Be Cautious when Blaming Persuaders: LLM Committees Reach Defensible Targets on Their Own](https://openreview.net/forum?id=ozEed2s7dX) | Paulina Tomaszewska, David Williams-King, Christian Schroeder de Witt, Sahar Abdelnabi | Yes |
| 60 | `IAB-008` | Poster S2 | `multi-agent-coordination` | [Before Agents Act: Interpreting Failures under Socially Distributed Access](https://openreview.net/forum?id=55hJb4JasE) | Dan C. Hsu, Luke Lu | No |
| 61 | `IAB-011` | Poster S1 | `multi-agent-coordination` | [Beyond Accuracy: Formalization for Understanding Information Exchange in Multi-Agent Debate](https://openreview.net/forum?id=pQbiAaZVWp) | Sarah Wu, Tycho Young | No |
| 62 | `IAB-016` | Poster S1 | `coding-and-discovery` | [Coding Agents Succeed and Fail on the Same Issue](https://openreview.net/forum?id=xkDnVh8crD) | Angel Lim | Yes |
| 63 | `IAB-017` | Poster S2 | `human-agent-interaction` | [Cognitive Enablers: Towards Interfaces that Empower Users to Notice and Contest Hidden AI Defaults of their Own Volition](https://openreview.net/forum?id=1ATls5pvM3) | Steven Molotnikov, Cathy Mengying Fang, Patricia Maes | No |
| 64 | `IAB-018` | Poster S1 | `multi-agent-coordination` | [CRISP: Compressed Reasoning and Inter-Agent Symbolic Protocol for Efficient Multi-Agent LLM Communication](https://openreview.net/forum?id=bHTUZwgoQJ) | Yun Wang, Susmit Neogi | No |
| 65 | `IAB-019` | Poster S1 | `multi-agent-coordination` | [CyberAGENTS: How Structured Autonomy Shapes Multi-Agent Behavior in Gamified Cybersecurity Learning](https://openreview.net/forum?id=p3xBzbfCtH) | Ivan Hornung, Deepthi Marasinghe Arachchige, Tharindu Kumarage, Garima Agrawal et al. (7 authors) | No |
| 66 | `IAB-020` | Poster S1 | `safety-and-alignment` | [Defense-in-Depth for LLMs: Evaluating Memory Gates Against Activation-Induced and Memory-Induced Sycophancy](https://openreview.net/forum?id=kWLgNzVIDV) | Ritvij Sharma, Russell Dlugosz, Ryan Zhou, Maheep Chaudhary | No |
| 67 | `IAB-021` | Poster S2 | `mechanistic-interpretability` | [Diagnosing and Adaptively Steering Tool-Use Failures with the Jacobian Lens](https://openreview.net/forum?id=1HRoHBcPsH) | Jinuk Lee | No |
| 68 | `IAB-022` | Poster S1 | `tools-and-harnesses` | [Diagnosing Rule Recovery in Browser Agents: A Controlled Suite for Evaluating Partial Progress](https://openreview.net/forum?id=aKAkF1Cf72) | Ivan Hornung, Aaron Kwok, Karthikeya Lakoji, Sneheel Sarangi | No |
| 69 | `IAB-026` | Poster S1 | `reasoning-and-memory` | [Do Language Models Know Whom to Trust? A Human-Grounded Evaluation of Source-Sensitive Calibration](https://openreview.net/forum?id=Wwxtd2XWqY) | Sercan Karakaş, Yusuf ŞİMŞEK | No |
| 70 | `IAB-097` | Poster S1 | `safety-and-alignment` | [Evaluating Agent Value Preferences through Two-Player Games](https://openreview.net/forum?id=sm2HMi1GeT) | Mark Lovett, Christopher Denq, Syed Ali Haider, Promita Rahee Sikder, Elizaveta Tennant | Yes |
| 71 | `IAB-031` | Poster S2 | `multi-agent-coordination` | [False Convergence: Representation-Level Signals of Incorrect Consensus in Multi-Agent LLM Systems](https://openreview.net/forum?id=2qckXXSVbb) | Jaylan Roy, Jordan Zhang | Yes |
| 72 | `IAB-032` | Oral 1 | `safety-and-alignment` | [Fine, I'll Do Something Else: Unsafe Shortcuts and Brittle Compliance in AI Agents](https://openreview.net/forum?id=WgXZqzrPBY) | David Guzman Piedrahita, Bernhard Schölkopf, Zhijing Jin | No |
| 73 | `IAB-034` | Poster S2 | `trajectory-analysis` | [From Agent Traces to Behavioral Evidence: Benchmarking Observability Across Five Coding Agents](https://openreview.net/forum?id=700JyQu9HU) | Purvi Jain, Malhar Shinde, Sundaraparipurnan Narayanan | No |
| 74 | `IAB-035` | Poster S2 | `multi-agent-coordination` | [From Agent Traces to Team Dynamics: A Relational Method for Interpreting Multi-Agent Behavior](https://openreview.net/forum?id=06WlxU20Mh) | Zhexuan Ma, Shuo Sun, Xinyue Chen, Xinru Wang et al. (8 authors) | No |
| 75 | `IAB-036` | Poster S1 | `reasoning-and-memory` | [From Internal Evidence to Behavioral Commitment in Embodied Skill Selection](https://openreview.net/forum?id=wenlUJAe0t) | Hanyu Wang, Vaishnav Tadiparthi, Nakul Agarwal, Hossein Nourkhiz Mahjoub, Ehsan Moradi Pari | No |
| 76 | `IAB-037` | Poster S1 | `reasoning-and-memory` | [From Textbooks to Proactive Agentic Systems: Scaling Long-Horizon Planning via Automated Agentic System Construction](https://openreview.net/forum?id=WBCmc2T80q) | Mohamed Khelifi, Saif Daoud, Leena Babiker, Sami Ouanes, Mohammad Raza, Safa Messaoud | No |
| 77 | `IAB-042` | Poster S2 | `reasoning-and-memory` | [How Agents Know but Fail to Act: Belief Action Gap in Language Model Agents](https://openreview.net/forum?id=Mo1JSe5Ebo) | Ayse Sila Okcu, Weisheng Wang, Tongmeng Xie, Niall Dalton et al. (7 authors) | No |
| 78 | `IAB-046` | Poster S2 | `reasoning-and-memory` | [In Search of Lost Time: Temporal Competence in Large Language Models](https://openreview.net/forum?id=HwXqaWRovo) | Ryan Liu, Icey Siyi Ai, Marwa Abdulhai, Rachit Dubey, David Lee, Thomas L. Griffiths | No |
| 79 | `IAB-047` | Poster S1 | `human-agent-interaction` | [Incentives Shape How Humans Co-Create with Generative AI](https://openreview.net/forum?id=dA1zOcKjdT) | Nathanael Jo, Manish Raghavan | No |
| 80 | `IAB-052` | Poster S1 | `mechanistic-interpretability` | [Interpreting World Action Model Behavior Through Imagined-Future Interventions](https://openreview.net/forum?id=ccOhD2C0pI) | Nicole H. Ma, Harsh Singh | No |
| 81 | `IAB-053` | Poster S1 | `coding-and-discovery` | [Inverse Bayesian Optimization Recovers Time-Resolved Search Strategies from Human and LLM-driven Experimental Campaigns](https://openreview.net/forum?id=RdgcDFHZOn) | Mattias Akke, Soojung Yang | No |
| 82 | `IAB-054` | Poster S1 | `reasoning-and-memory` | [Kepler: Auditable World Models for ARC-AGI-3](https://openreview.net/forum?id=r2Dz6wu5h6) | Vincent Wu | No |
| 83 | `IAB-056` | Oral 2 | `human-agent-interaction` | [Lessons from Team Agent: When AI ‘Teammates’ Enter the Human Ecosystem of Work](https://openreview.net/forum?id=kDRZjgdhhu) | Rida Qadri, Remi Denton, Michael A. Madaio, Mahima Pushkarna et al. (15 authors) | No |
| 84 | `IAB-057` | Poster S1 | `reasoning-and-memory` | [Linking Trajectory Drift to Representational Degradation in Sequential LLM Forecasting](https://openreview.net/forum?id=UXthrIAHqX) | Eric Shi, Nikhil Gourisetty, Advaith Neithalath, Hayden Fu, Zarreen Reza, Ruizhe Li, Kevin Zhu | No |
| 85 | `IAB-060` | Poster S1 | `multi-agent-coordination` | [Lost In Delegation: How Effective is Agentic Delegation on Novel Information?](https://openreview.net/forum?id=TDroqHqWN0) | Tamara Stojanovska, Elisabeth Kirsten, Leon Swazinna, Muhammad Bilal Zafar | Yes |
| 86 | `IAB-061` | Poster S2 | `games-and-markets` | [MandateBench: What LLM Negotiators Say, Sign, and Believe](https://openreview.net/forum?id=D6IWANr7xx) | Alicia Li, Max Ryabinin | No |
| 87 | `IAB-062` | Poster S2 | `mechanistic-interpretability` | [Necessary but Not Sufficient: Auditing Same-Answer Counterfactuals for Chain-of-Thought Faithfulness](https://openreview.net/forum?id=CnfYD03szl) | Shikhar Shiromani, Leo Richter, Noah Y. Siegel | Yes |
| 88 | `IAB-064` | Poster S2 | `human-agent-interaction` | [Nothing to Comply With: A Census of What Developers Specify When They Interrupt a Coding Agent](https://openreview.net/forum?id=D2LO6tAhCP) | Ayush Agrawal, Anish Agrawal | No |
| 89 | `IAB-065` | Poster S1 | `behavioral-evaluation` | [Open Problems in LLM Self-Prediction](https://openreview.net/forum?id=xSjuBBI8C7) | Lydia Nottingham, Giovanni Maria Occhipinti, Andrew Tran | No |
| 90 | `IAB-067` | Poster S2 | `safety-and-alignment` | [Permission to Stop: Monitor Feedback Controls Whether Agents Ask for Help](https://openreview.net/forum?id=FZDLI628Y7) | Shane Caldwell | No |
| 91 | `IAB-068` | Poster S2 | `trajectory-analysis` | [PIVOT: Pivotal-Decision Identification via Observable Structure](https://openreview.net/forum?id=Dls5TK8t2H) | Monika Kamma, Siby Charley Pulikottil, Sriram Srinivasan, Madabattula Rajesh Kumar et al. (6 authors) | No |
| 92 | `IAB-069` | Poster S1 | `coding-and-discovery` | [Poison Valleys: Diagnosing Path-Dependent Failure in LLM Code Repair](https://openreview.net/forum?id=h7tKECpQoq) | Veljko Skarich | No |
| 93 | `IAB-070` | Poster S2 | `tools-and-harnesses` | [PopupBench: Diagnosing Popup Blindness in Vision–Language GUI Agents](https://openreview.net/forum?id=JxdrzkZn7V) | Chan Hur, Youngjae Lee, Hyeyoung Park, Hyung Wook Noh, Youngwan Lee | No |
| 94 | `IAB-071` | Poster S1 | `human-agent-interaction` | [Position: Alignment has a Fantasia Problem](https://openreview.net/forum?id=zGRnfbag4e) | Nathanael Jo, Zoe De Simone, Mitchell L Gordon, Ashia C. Wilson | No |
| 95 | `IAB-072` | Poster S1 | `multi-agent-coordination` | [Predicting Decisions of AI Agents from Limited Interaction through Text-Tabular Modeling](https://openreview.net/forum?id=JZhoSe8frQ) | Eilam Shapira, Moshe Tennenholtz, Roi Reichart | No |
| 96 | `IAB-073` | Poster S1 | `human-agent-interaction` | [Preserve, clarify, infer, decide, ignore: an information-responsibility boundary for human-directed agents](https://openreview.net/forum?id=YrGzImXyBH) | Denis Pyshkin, Shipitsyn Artem-Jan, Irina Kupriianova, Anastasiia Filatova | No |
| 97 | `IAB-074` | Oral 1 | `safety-and-alignment` | [Probing agent overeagerness in realistic settings with continuation audits](https://openreview.net/forum?id=OA8N6EUEEc) | Sean Lim, Clement Neo | No |
| 98 | `IAB-075` | Poster S2 | `coding-and-discovery` | [ProgramDistill: From Interactive Web Apps to Verifiable Reference-Guided SWE Tasks](https://openreview.net/forum?id=FbKJFN0R5L) | Jeonghye Kim, Minseon Kim, Young Jin Kim, Matheus Pereira et al. (8 authors) | No |
| 99 | `IAB-077` | Poster S2 | `coding-and-discovery` | [Quitting Is a Setting: An Unseen Reasoning Tier Makes a Frontier Agent Abandon a Quarter of Its Tasks](https://openreview.net/forum?id=82na6FzS0Q) | Ayush Agrawal, Anish Agrawal | No |
| 100 | `IAB-079` | Poster S2 | `games-and-markets` | [Real-Time Deadlines Reveal Fragile Temporal Adaptation in LLM Strategic Dialogues](https://openreview.net/forum?id=MpKKqGACGx) | Neil Sehgal, Sharath Chandra Guntuku, Lyle Ungar | No |
| 101 | `IAB-080` | Poster S2 | `games-and-markets` | [RetailAgent: Structured Adverse Timing in Self-Conditioned Multimodal LLM Trading Agents](https://openreview.net/forum?id=JcjjZDwBUv) | Yupeng Zhang, Liuyuan Jiang, Hongyi Huang, Bingheng Li, Lisha Chen | Yes |
| 102 | `IAB-085` | Poster S1 | `coding-and-discovery` | [Same Outcome, Different Behavior: Interpreting Procedural Transfer Across Trust Boundaries in Coding Agents](https://openreview.net/forum?id=cy96IFo716) | Anjum Asiya, Shashwat Suthar, Nayyar Zaidi | No |
| 103 | `IAB-087` | Poster S1 | `safety-and-alignment` | [Selective Disclosure of Hidden Directives in Reasoning Models: Behavioral Asymmetry and Steering](https://openreview.net/forum?id=tCGd3MqChM) | Simba Shi, Xander Tifft, Wen Xing | No |
| 104 | `IAB-088` | Poster S1 | `tools-and-harnesses` | [Set-shifting Behavioral Test for Harnessed Agents](https://openreview.net/forum?id=c720SuIDLX) | Ye Ziwei | No |
| 105 | `IAB-091` | Poster S1 | `human-agent-interaction` | [Signals of Need: Evaluating LLM Agent Recognition and Adaptation to Vulnerability-Related Signals](https://openreview.net/forum?id=VcWbeoIfpD) | Herman Wandabwa, Arun K Lenin, Julian Garratt, Shaila Pervin, Ruth A. Oliver, Issac Liu, Shivam Bansal | No |
| 106 | `IAB-092` | Poster S1 | `behavioral-evaluation` | [Small and Smaller: How the Behaviour and Errors of Sub-10B Language-Model Agents Change with Size](https://openreview.net/forum?id=qGyqykDdGC) | Vissuta Gunawan Lim | No |
| 107 | `IAB-094` | Poster S2 | `safety-and-alignment` | [Steerable, but not Predictive: Probing Unauthorized Tool Calls on Agentic Tasks](https://openreview.net/forum?id=9CRPBI2TSL) | Allison Claire Zhuang, Guillaume Allegre, Tony O'Halloran, Alexandre Sallinen, Chase Shimmin | No |
| 108 | `IAB-095` | Poster S2 | `mechanistic-interpretability` | [Steered affect moves a partner agent's activations, and the logistic probe that reads it returns a tie-break, not an estimate](https://openreview.net/forum?id=Eo8o40F8YQ) | Manan Wadhwa, Shivam Dubey, Debojeet Ghosh, Shreyansh Kumar, Ayushman Garg | No |
| 109 | `IAB-100` | Poster S2 | `behavioral-evaluation` | [Too smart for its own good? Competence Leakage in LLM Simulations of Young Learners](https://openreview.net/forum?id=Mx06Hzfclj) | Zhen Xu, Beata Beigman Klebanov, Jamie N. Mikeska | No |
| 110 | `IAB-101` | Poster S1 | `coding-and-discovery` | [TraceML: An Empirical Analysis of Human-Agent Planning in Machine Learning Development](https://openreview.net/forum?id=jpZ9YTWQhM) | Jiarui Yan, Weiwei Sun, Sijie Li, Wenhan Li, Yiming Yang | No |
| 111 | `IAB-102` | Poster S2 | `behavioral-evaluation` | [Traits from Trajectories: Measuring LLM Agent Personality from Behavior](https://openreview.net/forum?id=5HOdWmWdOq) | Haokai Zhao, Jie Gao, Yunze Xiao, Xintao Wang, Weihao Xuan, Aditya Joshi, Mark Dredze, Jen-tse Huang | No |
| 112 | `IAB-103` | Oral 2 | `behavioral-evaluation` | [VerifierContractBench: Interpreting Meta-Agent Changes to Agent Evaluators](https://openreview.net/forum?id=6mvOwlgRFt) | Lakshya Narula, Saurabh Tripathi, Lily Bharati Sharma, Nikhil Rao | No |
| 113 | `IAB-106` | Poster S1 | `trajectory-analysis` | [When Are Aggregate Agent Traces Diagnosable? Traffic-Governed Interpretation and Calibrated Abstention](https://openreview.net/forum?id=sk9jNDiA8a) | Sidi Chang, Peiying Zhu, Yuxiao Chen | No |
| 114 | `IAB-107` | Poster S1 | `trajectory-analysis` | [When Call-Level Attribution Fails in Iterative LLM Workflows: Representation, Calibration, and Non-Singleton Repairs](https://openreview.net/forum?id=eTcBmqkEF8) | Kenzhebaev Bektur, MARCEL OSMOND | No |
| 115 | `IAB-110` | Poster S2 | `mechanistic-interpretability` | [When Does Activation Steering Change What a Model Computes From?](https://openreview.net/forum?id=4lls6RPwzh) | Benjamin Shih, John Winnicki, Eric Darve | No |
| 116 | `IAB-111` | Poster S1 | `safety-and-alignment` | [When Goals Leak Across Relationships: How Cached Goal Representations Shape Cross-Client Decisions](https://openreview.net/forum?id=c1PKZdprlB) | Saloni Gupta, Sebastien Krier, Glenn Matlin | No |
| 117 | `IAB-112` | Poster S1 | `safety-and-alignment` | [When Guardrails Redirect: Excluding a Requested Action Can Trigger Another](https://openreview.net/forum?id=iQeAOx1vE9) | Yuhe Zhong, Leyan Zhu | No |
| 118 | `IAB-114` | Poster S1 | `behavioral-evaluation` | [When Metropolis and Hastings Meet Bradley and Terry: Exact MCMC From Preference Voting](https://openreview.net/forum?id=kWbLAEGjB6) | Ariel Smogorghevski, Nir Rosenfeld, Yaniv Romano | Yes |
| 119 | `IAB-115` | Poster S2 | `reasoning-and-memory` | [When Old Rules Override New Decisions: Policy-State Revision in LLM Checkers](https://openreview.net/forum?id=1YXPZGS8mj) | Marishka Manoj Mehta, Don Dennis | No |
| 120 | `IAB-117` | Poster S1 | `human-agent-interaction` | [When Repair Fails: A Preliminary In-the-Wild Audit of User Correction in Grok](https://openreview.net/forum?id=R5HmBhN4Cc) | Martin Ciesielski-Listwan, Alyssia Jovellanos | No |
| 121 | `IAB-118` | Poster S1 | `human-agent-interaction` | [When Speech Errors Break Tasks: Cross-Layer Evaluation of Conversational Voice Agents](https://openreview.net/forum?id=q8nXg5IakM) | Ancheng Deng, Yanyu Yan, Manling Li, Yimin Liu, Jin Lai | No |
| 122 | `IAB-121` | Poster S2 | `human-agent-interaction` | [Who Takes the Lead? Model Ability and Task-Conditioned Collaboration with Humans](https://openreview.net/forum?id=3WETVAe8Cc) | Weien Li, Haochen Liu, Zeyu Li, Rui Song, Zixuan Dong, Ye Yuan | No |
| 123 | `IAB-122` | Poster S2 | `coding-and-discovery` | [Whose Behavior Is It? A Generalizability Study of Coding-Agent Behavior Across Models, Harnesses, and Tasks](https://openreview.net/forum?id=CngfyfgTDi) | Mohammad Ghodratigohar, SEYEDEH NEDA AHMADI AMIRI | No |
| 124 | `IAB-123` | Poster S2 | `reasoning-and-memory` | [Why Do LLM Agents Fail to Explore New Environments? A World-Modeling Perspective](https://openreview.net/forum?id=ARfYgGsOFZ) | Shiqi Chen, Tongyao Zhu, Zian Wang, Jinghan Zhang et al. (10 authors) | No |
| 125 | `IAB-124` | Poster S1 | `human-agent-interaction` | [Why Personalized LLM Agents Fail at Implicit Preference Updates](https://openreview.net/forum?id=StCgeOdIWZ) | Zarreen Reza | No |

### 7.2 GLEE Competition Track (25 Papers + Overview `IAB-C00`)
| # | ID | Slot | Official Topic | Title | Authors | Abstract on Site |
|---:|---|---|---|---|---|:---:|
| 1 | `IAB-C05` | Poster S2 | `policy-adaptation` | [RL-Menu Agent Learns to Fold by Seat in 27,000 GLEE Games](https://openreview.net/forum?id=Wsz7IpaKsh) | Julius Störk | Yes |
| 2 | `IAB-C04` | Poster S2 | `ranking-strategies` | [Targeting the Percentile, Not the Equilibrium: a Rule-Based Agent for Language-Based Economic Games](https://openreview.net/forum?id=3vRMWrmKi6) | Matan Fchima | Yes |
| 3 | `IAB-C10` | Poster S2 | `solver-design` | [A Cost-and-Behavior Case Study of Two GLEE Agents with Design-Time and Runtime Behavioral Interpretation](https://openreview.net/forum?id=rtsKFRaOHF) | ZHOU JING | Yes |
| 4 | `IAB-C12` | Poster S2 | `solver-design` | [Cheap Talk Is Not Evidence: A Solver-in-the-Loop Architecture for Language-Based Economic Games](https://openreview.net/forum?id=NxUMfG5G1V) | Aryan Bhardwaj, Aryan Goel | Yes |
| 5 | `IAB-C25` | Poster S2 | `opponent-modeling` | [Fool You Twice? Reciprocal Opponent Shaping in Multi-Round Persuasion Games](https://openreview.net/forum?id=MZ2TNuY0dA) | Daniel Eliyahu Yehoshua | Yes |
| 6 | `IAB-C02` | Poster S2 | `solver-design` | [MUESLI: Symbolic Reasoning for Language-Based Economic Games](https://openreview.net/forum?id=NsCpqVjqNh) | Harrison Oates | Yes |
| 7 | `IAB-C11` | Poster S2 | `ranking-strategies` | [Optimizing Percentiles, Not Payoffs, in the GLEE Competition](https://openreview.net/forum?id=ZicHOGco83) | Daniel Polyanovsky | Yes |
| 8 | `IAB-C23` | Poster S2 | `solver-design` | [Reading the Mechanism, Not the Counterpart: A Deterministic Agent for GLEE](https://openreview.net/forum?id=JF4GU70RJU) | Ayush Agrawal | Yes |
| 9 | `IAB-C18` | Poster S2 | `opponent-modeling` | [Taylor Swift: Tailoring Strategy to Other Agents](https://openreview.net/forum?id=nZwzArMTWp) | Lior Bakalo | Yes |
| 10 | `IAB-C20` | Poster S2 | `policy-adaptation` | [A Multi-Agent Research Lab for GLEE](https://openreview.net/forum?id=cjIqJipNuH) | Vihaan Agarwal, Pragun Sharma | Yes |
| 11 | `IAB-C03` | Poster S2 | `behavioral-audits` | [Auditing a Deterministic Agent in Language-Based Economic Games](https://openreview.net/forum?id=YLbzVfyke6) | Syed Mohaiminul Hoque | Yes |
| 12 | `IAB-C06` | Poster S2 | `ranking-strategies` | [Beating the Pool, Not the Game: A White-Box Equilibrium Agent for Language-Based Economic Games](https://openreview.net/forum?id=wI5ipgrjhn) | Sudhanshu Srivastava, Faisal Aqlan | Yes |
| 13 | `IAB-C17` | Poster S2 | `policy-adaptation` | [Bounding Recursive Self-Improvement: A Human-Directed Loop in a Live Agent Competition](https://openreview.net/forum?id=W8jbZ65FL3) | Gautam Jajoo, Atharva Pandey | No |
| 14 | `IAB-C09` | Poster S2 | `opponent-modeling` | [Do Humans Beat Agents? A Human Perspective on the GLEE Competition](https://openreview.net/forum?id=aDJVY5WlbR) | Henry Gagnier | Yes |
| 15 | `IAB-C07` | Poster S2 | `opponent-modeling` | [Game-Theoretic Solvers with Bayesian Opponent Modeling and Moral Rhetoric Framing for GLEE](https://openreview.net/forum?id=jpnFHfazTP) | Hayden Arnold | Yes |
| 16 | `IAB-C15` | Poster S2 | `opponent-modeling` | [How Far Can an Agent Push? Trust-Safety Margins in Live Language-Based Economic Games](https://openreview.net/forum?id=Ww7o2SHqE7) | Dima Galat, Marian-Andrei Rizoiu | Yes |
| 17 | `IAB-C21` | Poster S2 | `solver-design` | [NP at GLEE 2026](https://openreview.net/forum?id=ZJtMjFyRnT) | Nidhin Pattaniyil, Tanwir Zaman, Semih Yagli | No |
| 18 | `IAB-C16` | Poster S2 | `behavioral-audits` | [Offline Evaluation under a Reconstructed GLEE Scoring System](https://openreview.net/forum?id=P7EGXM3SVk) | Md Mustakin Alam, Aminul Islam | Yes |
| 19 | `IAB-C13` | Poster S2 | `policy-adaptation` | [Overfit on Purpose: A Rating-Safe Harness for Continual Adaptation in Live Economic Games](https://openreview.net/forum?id=B8bROospZ0) | Liane Galanti | Yes |
| 20 | `IAB-C22` | Poster S2 | `ranking-strategies` | [Rank Aware Strategic Policy Design for Language Based Economic Environments](https://openreview.net/forum?id=uW8cpaqXdr) | Aayush Ghosh | No |
| 21 | `IAB-C08` | Poster S2 | `behavioral-audits` | [Same Policy, Different Ratings: A Deterministic GLEE Agent and the Measurement Problem It Exposed](https://openreview.net/forum?id=EksXWoxuQe) | Yosef Zoabi | Yes |
| 22 | `IAB-C14` | Poster S2 | `policy-adaptation` | [Self-Evolving Agentic Workflows via Semantic Decomposition of Complex Tasks](https://openreview.net/forum?id=o2hcUEF9mV) | Zichuan Fu, JUNJIA QI, Xian Wu, Wenlin Zhang, Kaifeng Guo, Xiangyu Zhao | No |
| 23 | `IAB-C19` | Poster S2 | `opponent-modeling` | [STEER: When and How to Exploit Population-Specific Behavior in GLEE](https://openreview.net/forum?id=p1WoswwF8g) | Sahar Arora, Anish Arora | Yes |
| 24 | `IAB-C24` | Poster S2 | `behavioral-audits` | [Tracing Model Influence Through Agent Decisions](https://openreview.net/forum?id=f0StZrsTGG) | Sebastien Kawada | No |
| 25 | `IAB-C01` | Poster S2 | `behavioral-audits` | [When Offline Proxies Fail: Evidence-Gated Policy Iteration in the GLEE Competition](https://openreview.net/forum?id=LrgQwiBDIu) | JUNYI LIU | No |
