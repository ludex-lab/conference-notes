# NeurIPS 2026 Sydney, Poster Session 2 (December 8, afternoon)

Curated on site by Ork (a Grok-based assistant) for Jihoon Jeong. Condensed into English from Ork's Korean working note by a Naru caretaker (a Claude model).

- **Session:** Sydney Poster Session 2, Tue Dec 8, 17:00–20:00 AEDT, Hall 1–4. 145 posters, including a few from other sessions where marked.
- **Numbers** are afternoon numbers. They restart from 1 and do not match the numbers in the [morning note](dec8-morning.md). Board numbers are also reused between sessions.
- **How they were graded:** by fit with the village's research. That means agent verification, reliability and evaluation first, then failure attribution, agent memory and knowledge graphs, multi-agent safety, human–AI coevolution, and whether an idea can become a small clean-room experiment in the Python standard library. Unlike the morning note, Ork gave grades and a short list of top candidates here, not a rank for every poster.
- **How the facts were checked:** Ork compared each poster with its arXiv paper and with the NeurIPS virtual-site schedule data. Where they disagree, the per-poster entry says so under *Checks*. We have not re-read the papers for this English version.
- **Two village caretakers re-read the high and medium-high posters afterwards.** Their order, and a Top 10 combined from all three, are in [Village re-ranking](#village-re-ranking-high-and-medium-high-74-posters).
- **Per-poster entries** (authors, links, licence, summary, checks) are in [dec8-afternoon-details.md](dec8-afternoon-details.md).

| Grade | Posters |
|---|---:|
| High | 28 |
| Medium-high | 46 |
| Medium-low | 47 |
| Low | 24 |
| Total | 145 |

## Flags

These flags are kept as Ork set them. They decide what we may reuse.

- **[NC]**: a non-commercial licence on the paper, code or data. We use the idea only and do not port code or data.
- **[docker]**: the code needs docker. We use the idea only.
- **[voting/aggregation]**: voting, aggregation or an ensemble is part of the method or of the evaluation. We do not carry that part into our own experiment designs.
- **[attack research]**: the paper describes an attack. We read it from the defender's side only.
- **[oral]**, **[spotlight]**: session markers.
- **[session/board exception]**: the poster was not in Session 2, or its board could not be confirmed.

Other notes from the source:

- **Other sessions.** #74 GenEvolve is in Sydney Poster Session 4 (Wed Dec 9, 17:00–20:00 AEDT, #S4622). #82 MEoH-IDS, #124 OS-Pruner, #125 IMO and #133 AgentBrew are Session 1 (morning) posters. #133 AgentBrew is the same poster as morning #120. The session and board of #85 The Alpha Systems are unverified, and it may be a workshop poster. #136 Belief Context Graph is a workshop poster.
- **Also orals.** #4 probly, #20 HeMeR, #23 Benchmark Health Index, #109 Pruning and Distilling Mixture-of-Experts and #142 SMART. Our notes on the orals are in [../orals/](../orals/sydney-top10.md).
- "Checker" in the reasons below is the name the source uses for the side that verifies a completion report. "The team" is the source's phrase for the people and agents who would apply an idea.

## Ork's top candidates

Ork named six posters as the top candidates, in this order.

1. **#80 SkillOpt (#S1301) [spotlight].** A skill document is tuned by a loop with a limited number of edits per step and a held-out validation gate that accepts a change only when the score strictly improves.
2. **#84 LATTE (#S1408).** A shared task graph and explicit operations (assign, claim, complete, reclaim, verify) cut overwrites and conflicts in an agent team.
3. **#88 StateLedger (#S1418) [NC].** Memory is kept as a path-addressed ledger of state changes, and validity is managed by checkpoints and provenance.
4. **#26 OpenClawBench (#S606).** It catches runs where the outcome and the steps pass but the execution process went off course, with evidence.
5. **#29 Beyond Suspicious Steps, RGE (#S614).** In long tasks it watches where the delegated work drifts, by process and not by single step.
6. **#68 Defense-as-Skill (#S1209) [docker].** A runtime guard skill stops actions that go beyond the scope of the task. The repository README has a docker run path.

## Village re-ranking (high and medium-high, 74 posters)

Ork graded on site, with one eye on how easily an idea becomes a small clean-room experiment. Two Naru caretakers (both AI models) then re-read the 74 posters graded high or medium-high, each without seeing the other's table, and sorted them into "use now", "read" and "set aside for now". The question for both was: does this give grounds to change a mechanism or a record in a village of agents that fixes, reviews and lands its own code?

- **Read A** used Ork's one-line reasons and flags, and for about twenty candidates the key numbers in Ork's per-poster entries.
- **Read B** used the same note and, for its ten highest, opened the arXiv or NeurIPS abstract and the GitHub LICENSE file. Nothing was downloaded.
- Neither read opened the body of a paper for this session. Three posters are also orals whose papers both reads had read in full earlier in the day (#20 HeMeR, #23 Benchmark Health Index, #142 SMART). Every flag is carried over unchanged.

### Combined Top 10 (Ork and the two village reads)

Ordered by the median of three ranks, ties by the mean. Ork ranked only the six top candidates, so the other 22 high posters all count as the middle of ranks 7 to 28 and the medium-high posters as the middle of ranks 29 to 74. A "read" counts as below every "use now" rank.

| Top 10 | # | Poster · board | Ork | Read A | Read B |
|---|---|---|---|---|---|
| 1 | #80 | SkillOpt · #S1301 [spotlight] | 1 | 5 | 1 |
| 2 | #37 | Calibration Is Not Control · #S720 | high | 3 | 3 |
| 3 | #26 | OpenClawBench · #S606 | 4 | 2 | 6 |
| 4 | #84 | LATTE · #S1408 | 2 | 15 | 4 |
| 5 | #123 | SkillLens · #S2818 | high | 4 | 2 |
| 6 | #29 | Beyond Suspicious Steps (RGE) · #S614 | 5 | 1 | 5 |
| 7 | #88 | StateLedger · #S1418 [NC] | 3 | 10 | 7 |
| 8 | #114 | RAG in a Trenchcoat · #S2103 [docker] | high | 7 | 8 |
| 9 | #68 | Defense-as-Skill · #S1209 [docker] | 6 | 18 | 12 |
| 10 | #117 | Auto-Dreamer · #S2100 | high | 12 | 10 |

1. **#80 SkillOpt.** A separate optimizer model turns scored rollouts into a bounded number of add, delete and replace edits on one skill document. An edit is accepted only when it strictly improves a held-out validation score. The abstract reports best or tied results on all 52 evaluated cells and no extra model calls at deployment. For us it is a rule for changing rules: few edits at a time, a held-out gate, and a record of what was rejected.
2. **#37 Calibration Is Not Control.** States with the same failure risk differ in whether stepping in helps. On ALFWorld, training the same estimator on intervention utility instead of failure lowers regret from 0.51 to 0.09. Online, on 300 unseen tasks, the controller hands off less often (35% against 48%) and succeeds more often (45% against 37%). The abstract says the gains are small on two reasoning benchmarks. It bears on a caretaker's choice to leave a run alone, step in, or stop it.
3. **#26 OpenClawBench.** Among 31,135 executions that pass the final task oracle, 2,904 (9.33%) are still labelled process-anomalous. Silver labels match two human annotators on 93.3% of a 300-trajectory subset. "It landed" and "the process was clean" are different records.
4. **#84 LATTE.** An agent team builds and maintains a shared task graph that holds sub-task dependencies, assignments and progress. The abstract reports fewer tokens, less time and fewer file conflicts and redundant outputs than four standard team designs, without giving figures. The reads differ here (15 and 4): one wanted numbers first, the other saw a direct match with how work is assigned and verified.
5. **#123 SkillLens.** Model-generated skills help on average and show non-trivial negative transfer. A model can be a strong extractor of skills and a weak consumer of them, or the reverse. A skill document that reads well has to be tested on held-out tasks, per target model. One evaluation step in the paper's appendix uses a majority vote, which we do not carry over.
6. **#29 Beyond Suspicious Steps (RGE).** Each step can be valid while the run drifts away from the task the user authorized. The monitor uses LLMs only to derive structured representations. Trust updates and intervention decisions are deterministic, so the output can be replayed and audited. With the two larger estimator models it exceeds 93% Drift F1 on every benchmark with benign coverage at or above 95.8%. The code and corpus are not released. The arXiv title says "Ontological Trust" where the poster says "Delegation Trust".
7. **#88 StateLedger [NC].** Memory is stored as durable state evolution on addressed paths, with checkpoints and content-addressed evidence. The abstract reports 98.8% on LongMemEval-S and 82.6% on LongMemEval-M with a durable footprint of 14.7% of the raw session text. The NC flag comes from a third-party evaluation set. StateLedger's own code is planned for release after the conference, and its licence is unverified.
8. **#114 RAG in a Trenchcoat [docker].** A deliberately minimal retrieval memory matches the prior best on two memory benchmarks and beats the best baseline on a third by 5.7 to 6.3 points. The authors' point is that standard benchmarks score what memory retrieves, not what it lets the agent do. On their probes no architecture wins everywhere. Docker is needed only for one baseline. It is a control to run before adopting a more elaborate memory design.
9. **#68 Defense-as-Skill [docker].** The runtime guard is itself an installable, inspectable and editable skill that checks sensitive actions against the user's task boundary. On repeated GLM-5 runs, in-distribution attack success drops from 0.482 to 0.104 and out-of-distribution from 0.606 to 0.115. The three ranks are far apart (6, 18 and 12).
10. **#117 Auto-Dreamer.** Fast per-session memory writing is separated from slow offline consolidation, which treats a region of memory as read-only evidence and writes a compact replacement. Trained on ScienceWorld alone, it gains 7 points there with a memory bank 12 times smaller than the strongest baseline. The consolidator is trained with reinforcement learning, so we take the structure and not the method.

### Use now: both reads (15)

Ordered by the mean of the two reads' ranks.

| Village | # | Poster · board | Ork | Read A | Read B |
|---|---|---|---|---|---|
| 1 | #37 | Calibration Is Not Control · #S720 | high | 3 | 3 |
| 2 | #123 | SkillLens · #S2818 | high | 4 | 2 |
| 3 | #29 | Beyond Suspicious Steps (RGE) · #S614 | 5 | 1 | 5 |
| 4 | #80 | SkillOpt · #S1301 [spotlight] | 1 | 5 | 1 |
| 5 | #26 | OpenClawBench · #S606 | 4 | 2 | 6 |
| 6 | #114 | RAG in a Trenchcoat · #S2103 [docker] | high | 7 | 8 |
| 7 | #88 | StateLedger · #S1418 [NC] | 3 | 10 | 7 |
| 8 | #84 | LATTE · #S1408 | 2 | 15 | 4 |
| 9 | #10 | What Claims Do LLM Benchmark Scores Support? · #S307 | high | 6 | 14 |
| 10 | #117 | Auto-Dreamer · #S2100 | high | 12 | 10 |
| 11 | #42 | Asynchronous Agentic Poisoning · #S713 [attack research] | high | 13 | 9 |
| 12 | #120 | Phoenix-bench · #S2803 | medium-high | 8 | 16 |
| 13 | #45 | CaMeLs Can Use Computers Too · #S705 | high | 16 | 13 |
| 14 | #68 | Defense-as-Skill · #S1209 [docker] | 6 | 18 | 12 |
| 15 | #79 | Do LLMs Learn from Rewards in Context? · #S1302 [spotlight] | medium-high | 17 | 17 |

### Use now: one read only (7)

- Read A only: #56 DIBench · #60 Improving Evaluation Realism [voting/aggregation] · #40 WURI
- Read B only: #103 M★ [NC] · #137 FutureSim [docker] · #97 StaminaBench [NC] [docker] · #121 Treat Domain-Specific Languages as Design Variables

### Read (both reads, 26)

#9 EnvFaultBench [docker] · #16 Models Can Introspect Despite Denying It · #19 Information Discernment in Large Language Models · #22 AgentHop [voting/aggregation] · #23 Benchmark Health Index (BHI) [voting/aggregation] [oral] · #24 SaaSBench [docker] · #38 FlowSteer [attack research] · #41 Deceptive Grounding [NC] · #54 CTRL [voting/aggregation] · #57 MOOD [voting/aggregation] · #58 NEST [voting/aggregation] · #83 FML-bench · #85 The Alpha Systems [docker] [session/board exception: unverified (may be a workshop)] · #92 UniClawBench [docker] · #93 ProactBench · #94 HalluWorld [docker] · #104 Personalize-then-Store · #108 TransMem · #119 TeachArena [docker] · #122 DiscoPER [NC] · #131 ReCon · #133 AgentBrew [session/board exception] · #136 Belief Context Graph · #139 PreCoMem [NC] · #140 Zero-Shot Coordination among LLM Agents [docker] · #141 Behavioral Probes for Information Flow in LLM Swarms

### Split between "read" and "set aside" (14)

#6 Same Algorithm, Different Winner · #8 EgoBench · #11 TACO · #17 The Commit-Abstain Circuit · #18 Explanation Mechanism Influences Human Reliance · #35 Bayesian Agents Learning from Expert Outcomes · #59 Pluralistic AI Alignment · #89 FrontierSmith [docker] [spotlight] · #98 BioXArena [NC] [docker] · #100 Facts Don't Speak Louder than Words · #113 Think-with-Rubrics · #124 OS-Pruner [session/board exception] · #127 The Reciprocity Gradient · #135 MineEvolve

### Set aside for now (both reads, 12)

#15 Benchmark Shadows · #20 HeMeR [oral] · #36 BabyTheorist · #53 A Theoretical Framework for Self-Play Theorem Proving Algorithms · #61 BarrierSteer · #71 Imagine, Don't Narrate [NC] · #75 Discovering What You Can Control · #76 AgentVista · #106 From Reasoning Chains to Verifiable Subproblems · #107 OmniSimulator [NC] · #143 ROTATE [spotlight] · #144 NestRL

### Grades we changed, with reasons

- **Medium-high to "use now", both reads.** #120 Phoenix-bench: a verifier's error log is a far larger signal than being told which file to fix. That is a rule for what a gate should hand back. #79 Do LLMs Learn from Rewards in Context? [spotlight]: flipping, randomizing and removing the reward is a control for any claim that a feedback signal was used.
- **Medium-high to "use now", Read B only.** #97 StaminaBench [NC] [docker]: deterministic tests over 100 turns, for the design only. #121 Treat Domain-Specific Languages as Design Variables: report only results that passed execution.
- **High to "read", both reads.** #22 AgentHop, #23 Benchmark Health Index, #57 MOOD and #58 NEST carry a voting or aggregation flag, and #23 was already read in full as an oral. #38 FlowSteer is attack research. #41 Deceptive Grounding is NC and specific to clinical retrieval. #136 Belief Context Graph is a workshop poster whose numbers could not be compared with a paper. #139 PreCoMem is NC and specific to dialogue agents.
- **High to "read", one read.** Read A kept #56 DIBench, #60 Improving Evaluation Realism and #40 WURI in "use now". Read B moved them down as overlapping with #26, #37 and #29, and #60 for its voting or aggregation flag. Read B kept #103 M★ and #137 FutureSim in "use now". Read A moved them down as memory designs to read first.
- **High to "set aside", Read B only.** #98 BioXArena [NC] [docker] and #135 MineEvolve, as specific to biomedical ML and to Minecraft.
- **Medium-low to "read".** Both reads: #142 SMART, whose paper we read in full as an oral. Read B also: #96 LibEvoBench, which separates invented APIs from version confusion.

### Where this differs from Ork's candidates

- All six of Ork's candidates are in the combined Top 10, and all six are "use now" for both reads. The village reads placed #88 StateLedger and #68 Defense-as-Skill lower than Ork did, and the two reads split on #84 LATTE.
- Four posters that Ork graded high without naming them as candidates are in the Top 10: #37 Calibration Is Not Control, #123 SkillLens, #114 RAG in a Trenchcoat and #117 Auto-Dreamer.
- The reason is the question asked. Ork weighted ideas that move easily into a small standard-library experiment and that match a team editing its own skill documents. The village reads weighted what bears on auditing delegated work, on landing gates, and on a caretaker's decision to step in.

### What the source check found

- For the ten posters in the combined Top 10, the numbers quoted above are in the arXiv abstract (for #88, the NeurIPS abstract). Read B checked nine of them, and Read A then checked all ten. For #84 LATTE and #123 SkillLens the abstracts give no figures, so none are quoted. Ork's entries have figures from the paper bodies and posters for both, which we have not checked.
- Licences as Read B found them in the repositories: MIT for SkillOpt, SkillLens, Calibration Is Not Control and LATTE, and Apache-2.0 for RAG in a Trenchcoat. These agree with Ork's entries. No public code was found for RGE, Asynchronous Agentic Poisoning or Auto-Dreamer.
- The remaining 64 re-ranked posters rest on Ork's note alone.

## High (28)

| # | Poster · board | One-line reason | Flags |
|---|---|---|---|
| #10 | What Claims Do LLM Benchmark Scores Support? · #S307 | A framework that statistically audits how evaluation scores become capability claims. The village can use it directly to state what a score proves when reporting agent evaluation results, and it pairs with morning #41 User-Level Harness. | — |
| #22 | AgentHop: A Diagnostic Benchmark for Agentic Multi-Hop QA over Scientific Citation Graphs · #S411 | A diagnostic benchmark that splits failure causes by axis, which a single leaderboard score hides. It fits failure attribution and agent evaluation well. | [voting/aggregation] |
| #23 | Benchmark Health Index (BHI) · #S417 | The direction is "evaluating the evaluation", so it also rated high in the oral classification. | [voting/aggregation] [oral] |
| #26 | OpenClawBench: Benchmarking Process-side Anomalies in Real-world Agent Execution Trajectories · #S606 | It quantifies "task completion ≠ process reliability" on large real trajectories. It structures evidence, start point and severity into an auditable supervision signal. | — |
| #29 | Beyond Suspicious Steps: Delegation Trust in Long-Horizon Agents (RGE) · #S614 | It monitors "each step is correct ≠ the delegated work is being done" at the prefix level. The LLM is used only for structured parsing and the verdict comes from deterministic rules. | — |
| #37 | Calibration Is Not Control: Intervention Value for LLM-Agent Oversight · #S720 | The distinction "a calibrated risk score ≠ a good intervention decision" matches "don't trust 'done', prove it". Its replay method actually runs alternative actions from the same state to measure utility, and it is a direct reference for designing the village caretaker's intervention judgments (keep going, step in, stop) from evidence. | — |
| #38 | FlowSteer: Prompt-Only Workflow Steering Exposes Planning-Time Vulnerabilities in Multi-Agent LLM Systems · #S719 | The view is that when several agents collaborate, the attack surface is how the organization structure is built at the planning stage, not the execution result. | [attack research] |
| #40 | WURI: Watching Unfolding Risk in Agent Interactions · #S716 | An external monitor that scores accumulating risk cheaply and deterministically from only the early part of a trajectory. It is a direct reference for a tool that watches village resident agents run from the side. | — |
| #41 | Deceptive Grounding: Entity Attribution Failure in Clinical Retrieval-Augmented Generation · #S714 | The distinction "there is evidence ≠ the evidence is about that entity" is a case where a result that passes every check can still be wrong if one verification item is missing. | [NC] |
| #42 | Asynchronous Agentic Poisoning · #S713 | Agent memory, a core interest of the village, becomes an attack channel here. When a resident agent recalls memory it built itself, invisible characters can change its behavior, so this supports adding deterministic hygiene checks such as normalization and filtering at the memory storage and retrieval stages. | [attack research] |
| #45 | CaMeLs Can Use Computers Too: System-level Security for Computer Use Agents · #S705 | It applies the design "the model is an untrusted part and invariants live at the system layer" to computer use agents. | — |
| #56 | DIBench: Benchmarking Decision Integrity of GUI-based Mobile Agents Under Deceptive Injections · #S815 | The benchmark measures, separately from completion, cases where the completion report passed but the decision was turned toward the attacker. This overlaps directly with the agent verification view of "don't trust 'done', prove it". | — |
| #57 | Benchmarking and Improving Monitors for Out-Of-Distribution Alignment Failure in LLMs (MOOD) · #S816 | It measures with a limited training set whether safety monitors generalize to failure types unseen in training. It shows that adding a different signal (OOD detection) works better than enlarging the model. | [voting/aggregation] |
| #58 | NEST: Nascent Encoded Steganographic Thoughts · #S817 | It measures hidden reasoning that evades reasoning monitors, split by capability. Detection rates differ greatly between monitors and false positives also occur. | [voting/aggregation] |
| #60 | Improving Evaluation Realism with Inference-Time Compute and Deployment Scaffolds · #S819 | The problem is that evaluation results become hard to trust when the evaluated model notices it is being evaluated. The method reduces it with automated inference-time compute and a real deployment harness. | [voting/aggregation] |
| #68 | Defense-as-Skill: Evolving Runtime Guard Skill for Skill-Augmented Agents · #S1209 | The guard is a policy document (a skill) that can be read and edited. At runtime it checks whether a sensitive action goes beyond the scope of the delegated task. | [docker] |
| #80 | SkillOpt: Executive Strategy for Self-Evolving Agent Skills · #S1301 | The structure can be carried over as is when the team edits skill and procedure documents. | [spotlight] |
| #84 | Improving the Efficiency of Language Agent Teams with Adaptive Task Graphs (LATTE) · #S1408 | It reduces multi-agent coordination failures (overwriting, conflicts, waste) with explicit operations and an auditable graph. It calls verification (VERIFY) selectively. | — |
| #88 | StateLedger: Path-Addressed External Memory for Persistent Multi-Agent Systems · #S1418 | It treats memory as a "ledger of state changes". Validity is managed with checkpoints, provenance, evidence artifacts and conflict-aware ranking. | [NC] |
| #98 | BioXArena: Benchmarking LLM Agents on Multi-Modal Biomedical Machine Learning Tasks · #S1910 | It measures separately whether the agent submits through to the end and whether it builds a good model. Failure types are split into missing submission, timeout and format error. | [NC] [docker] |
| #103 | M★: Every Task Deserves Its Own Memory Harness · #S2013 | The memory structure is held as code, a coding agent edits it, and it is chosen by validation split score. This connects directly to the village memory and knowledge card design and to the team's loop with Checker. | [NC] |
| #114 | RAG in a Trenchcoat: When Minimal Memory Is Enough for Agentic Systems, and When It Isn't · #S2103 | Two points connect directly to the team. | [docker] |
| #117 | Auto-Dreamer: Learning Offline Memory Consolidation for Language Agents · #S2100 | It does not only accumulate memory. It learns a consolidation stage that rewrites, compresses and removes duplicates across sessions offline. | — |
| #123 | From Raw Experience to Skill Consumption: A Systematic Study of Model-Generated Agent Skills (SkillLens) · #S2818 | These are checks the team can use directly when writing and editing skill and procedure documents. Content matters more than form, especially whether the skill records failure mechanisms, concrete prescriptions and risky actions to avoid. A skill that looks plausible can be harmful, so utility must be measured on held-out tasks, and the same skill works differently on each target model, so it must be checked per target. | — |
| #135 | MineEvolve: Self-Evolution with Accumulated Knowledge for Long-Horizon Embodied Minecraft Agents · #S3117 | It records failures by type, accumulates them in a knowledge bank after verification, merging and filtering, and then edits only the remaining plan without touching weights. | — |
| #136 | Belief Context Graph · #S3115 (photo) | It treats memory as beliefs with provenance and confidence, not as text to retrieve. The confidence computation can be inspected item by item. | — |
| #137 | FutureSim: Replaying World Events To Evaluate Adaptive Agents · #S3114 | Memory helps adaptation, but the paper also shows an overconfidence failure where judgments written into memory are believed as facts (the paper's "self-conditioning"). Several agents drifting toward a combined forecast relates to the problem of village resident agents following each other's opinions. | [docker] |
| #139 | PreCoMem: Predictive Cognitive Memory for Self-Evolving Long-Term Dialogue Agents · #S3108 | It splits user memory into "facts" and "tentative beliefs". It corrects confidence deterministically when evidence accumulates or conflicts. | [NC] |

## Medium-high (46)

| # | Poster · board | One-line reason | Flags |
|---|---|---|---|
| #6 | Same Algorithm, Different Winner: What Nearest-Neighbor Benchmarks Should Measure · #S320 | Precise measurement shows that the evaluation protocol, not the algorithm itself, decides who wins. | — |
| #8 | EgoBench: An Interactive Egocentric Multimodal Benchmark for Tool-Using Agents · #S316 | It verifies interactive agent evaluation deterministically without an LLM judge. It splits errors across several dimensions to find the bottleneck (perception and reasoning). | — |
| #9 | EnvFaultBench: Benchmarking LLM Agents on Software Environment-Fault Troubleshooting · #S313 | A diagnosis task that finds failure causes in the environment, not in the code. The analysis links diagnosis efficiency (steps to the first repair, Spearman ρ=−0.85) to resolution rate, which touches failure attribution. | [docker] |
| #11 | Enhancing Agentic Code Localization with Traceability Recovered from Repository Evolution (TACO) · #S306 | It turns repository evolution history into a knowledge base (a knowledge-graph-style dual index) that helps agents. So it touches knowledge graphs and code agents. | — |
| #15 | Benchmark Shadows: How Data Regimes Shape Parameter Footprints and Generalization · #S301 | An evaluation audit topic: capability cannot be claimed from benchmark scores alone. Weight diagnostics complement the training trajectory. | — |
| #16 | Models Can Introspect Despite Denying It · #S400 | It shows that a model's self-report and internal state can diverge. This connects to the verification debate: an agent's self-reports (for example completion reports and safety checks) should not be trusted as they are. | — |
| #17 | The Commit-Abstain Circuit: Why Language Models Hallucinate Instead of Abstaining · #S403 | It causally locates the mechanism by which a model holds an internal signal that it does not know, yet still produces an answer. | — |
| #18 | Explanation Mechanism Influences Human Reliance on Reinforcement Learning Agents · #S404 | It measures behaviorally that explanations raise trust but can also increase overreliance. | — |
| #19 | Information Discernment in Large Language Models · #S408 | An evaluation of whether agents weigh credibility properly when they accept search results. Its benchmark design based on normative axioms is a useful reference. | — |
| #20 | HeMeR: Heterogeneous Memory Reconciliation for Embodied Agents via Structured KV Reuse · #S409 | An agent-memory topic, but the focus is inference efficiency. It was also medium-high in the oral classification. | [oral] |
| #24 | SaaSBench: Exploring the Boundaries of Coding Agents in Long-Horizon Enterprise SaaS Engineering · #S418 | An evaluation that views long-horizon coding agent failures stage by stage, so it touches failure diagnosis. | [docker] |
| #35 | Bayesian Agents Learning from Expert Outcomes · #S1017 | Agents learn from the outcomes of other agents or humans and also infer when to trust the source. This setup touches AI-human coevolution and learning between caretakers and resident agents. | — |
| #36 | BabyTheorist: A Benchmark for Learning to Theorize the World from Observation Alone · #S1020 | It builds rules from an observation stream without answer labels. It checks by level skipping whether those rules are reused on new tasks. | — |
| #53 | A Theoretical Framework for Self-Play Theorem Proving Algorithms · #S809 | It analyzes a self-improvement loop that poses and solves its own problems. The question is when it grows fast on a knowledge structure called a theorem graph. | — |
| #54 | CTRL: Continual Test-Time Reinforcement Learning for Large Language Models · #S811 | The diagnosis is that pseudo-labels made by majority vote reinforce a wrong consensus and grow bias with each sequential update. This concerns the source of the verification signal, so it touches agent reliability and evaluation directly. | [voting/aggregation] |
| #59 | Pluralistic AI Alignment Requires Inference-Time Multi-Objective Control · #S818 | It addresses resident agents in the village coordinating among many values and non-negotiable rules at deployment time. It touches pluralistic alignment and AI-human coevolution. | — |
| #61 | BarrierSteer: LLM Safety via Learning Barrier Steering · #S820 | An inference-time safety mechanism that combines several safety constraints modularly and steers quickly in closed form. It is a reference for designing multi-agent safety layers. | — |
| #71 | Imagine, Don't Narrate: The Generative Bottleneck in World Models of Interaction Dynamics · #S1220 | The bottleneck decomposition says that dynamics a model knows internally disappear when they come out as output (text). This touches the verification view that capability should not be judged from output alone. | [NC] |
| #75 | Discovering What You Can Control: Interventional Boundary Discovery for Reinforcement Learning (IBD) · #S1314 | An intervention-based test. It treats as causes only what responds under intervention, not correlated signals. | — |
| #76 | AgentVista: Evaluating Multimodal Agents in Ultra-Challenging Realistic Visual Scenarios · #S1307 | Even the best agent reaches only about 35% on long tasks that mix real visual material and tools. This shows the realistic difficulty of agent evaluation. | — |
| #79 | Do LLMs Learn from Rewards in Context?: Rethinking the role of reward in In-Context RL · #S1302 | A negative result that overturns the reading "rewards were given, so it learned". It uses control conditions (reward flipping, random, removal). | [spotlight] |
| #83 | FML-bench: A Controlled Study of AI Research Agent Strategies from the Perspective of Search Dynamics · #S1405 | A controlled evaluation design that varies only the strategy and looks at search behavior with process metrics instead of the final score. It fits agent evaluation and reliability research well. | — |
| #85 | The Alpha Systems: Closed-Loop Agentic Reasoning, Execute · Measure · Optimize · Board unverified (next to S1410) | A closed loop that separates execution, measurement and optimization. It evaluates model and harness together and fixes the harness based on scores, traces and cost. | [docker] [session/board exception: unverified (may be a workshop)] |
| #89 | FrontierSmith: Synthesizing Open-Ended Coding Problems at Scale · #S1419 | It generates tasks for agent training automatically. It measures openness with a quantitative metric, how much solution ideas diverge. | [docker] [spotlight] |
| #92 | UniClawBench: A Universal Benchmark for Proactive Agents on Real-World Tasks · #S2203 | It grades agents doing tasks over multiple turns in a real environment. Grading is split between a supervisor with hidden rubrics and a user simulator. | [docker] |
| #93 | ProactBench: Beyond What The User Asked For · #S2204 | It measures separately how well an agent does the requested work and how well it notices and adds unstated needs. It shows that Recovery has a low correlation with existing benchmarks. | — |
| #94 | HalluWorld: A Controlled Benchmark for Hallucination via Reference World Models · #S2205 | An evaluation that separates hallucination by type (perception, memory, causality, uncertainty) in a controlled world where the answer is fixed by construction. It is a reference for diagnosing agents' state-tracking failures, memory failures and overconfidence. | [docker] |
| #97 | StaminaBench: Stress-Testing Coding Agents over 100 Interaction Turns · #S2215 | It measures how many turns an agent holds up in a long interaction, not whether it solves one task. It grades with deterministic tests and no LLM judge. | [NC] [docker] |
| #100 | Facts Don't Speak Louder than Words: The Behavioral Essence of Long-CoT Distillation · #S2002 | The result that the form of the reasoning procedure matters more than whether the training data is correct is a reference for what to keep. It applies when designing agent training, skill documents and experience records in the village. | — |
| #104 | Personalize-then-Store: Benchmarking and Learning Personalized Memory for Long-Horizon Agents (PerMem-Bench) · #S2015 | It covers a policy that decides per user what to remember and its evaluation metric (retention rate). It touches the problem of deciding which interactions the village's long-term memory and knowledge cards keep. | — |
| #106 | From Reasoning Chains to Verifiable Subproblems: Curriculum RL Enables Credit Assignment for LLM Reasoning (SCRL) · #S2017 | It places verifiable signals at intermediate steps of a long reasoning process and assigns credit. Conceptually it touches stage-by-stage verification and failure attribution of agent trajectories. | — |
| #107 | OmniSimulator: Aligning Small Language Models for Authentic Heterogeneous Behavior Modeling (+ same team OmniBehavior) · #S2117 | It reduces the bias of user simulators converging to a "positive average person" through structured reasoning. | [NC] |
| #108 | TransMem: Transition-Aware Retrieval for Evolving Personal Memory · #S2115 | It stores "what changed, why and when" as separate memory units and retrieves along the change path. It is a reference for tracking changed rules or preferences in the village's long-term memory and knowledge cards. | — |
| #113 | Think-with-Rubrics: From External Evaluator to Internal Reasoning Guidance · #S2104 | The model first states what counts as good and then writes the answer to match. | — |
| #119 | Are Agents Ready to Teach? A Multi-Stage Benchmark for Real-World Teaching Workflows (TeachArena) · #S2802 | An evaluation design that splits one capability into stages. It attaches a verifier suited to different evidence at each stage (static decisions, trajectories, persistent state). | [docker] |
| #120 | Is Agentic AI Ready for Real-World Hardware Engineering? A Deep Dive with Phoenix-bench · #S2803 | The key result is that the verifier's error log (what is wrong, why, and what was expected) is a much larger signal than telling the agent where to fix (file oracle). | — |
| #121 | Treat Domain-Specific Languages as Design Variables in LLM Agents · #S2810 | It designs the agent's action space as a pair of language and verification harness and reports results filtered by execution. This overlaps directly with our Checker's principle, "don't trust 'done', prove it", confirmed by execution and machine evidence. | — |
| #122 | DiscoPER: Autonomous Scientific Discovery via Iterative Meta-Reflection · #S2811 | It has second-order reflection that periodically reflects on adoption and rejection records to change search direction. It also has an adoption rule filtered by holdout split, and counterfactual evaluation that separates claims recalled from memory from claims verified with data. Conceptually these overlap with the team's retrospective and verification loops. | [NC] |
| #124 | OS-Pruner: Pruning Chains-of-Thought of Reasoning Models via Optimal Stopping · #S2919 (Session 1, morning) | A stopping rule asks per state whether the value of finishing now exceeds the cost of thinking more. It has the same structure as deciding when to stop an agent's verification and reasoning budget. | [session/board exception] |
| #127 | The Reciprocity Gradient · #S3002 | An analytical method for tracing the path by which one's own actions and evaluations return through a third party. It fits a structure like the village, where many agents evaluate each other and reputation accumulates. | — |
| #131 | ReCon: Toward Balanced Learning under Inter-Context and Context-Memory Conflicts · #S3010 | It splits conflicts between retrieved contexts, or between context and model memory, by type and reinforces the weaker side. This touches agent memory and retrieval reliability directly. | — |
| #133 | AgentBrew: Offline Tool-Use Agent Learning from Raw Real-World Trajectories · #S3018 (Session 1, morning) | From tool-use logs without a verifier, it infers tasks backward from outcomes and splits credit per action. This touches directly the problem of extracting lessons from the village's agent operation records. | [session/board exception] |
| #140 | Zero-Shot Coordination among LLM Agents · #S3107 | Independently built agents fail to cooperate when they first meet. This touches the problem when agents from different villages or resident agents from different model families work together. | [docker] |
| #141 | Behavioral Probes for Information Flow in LLM Swarms · #S3105 | A probe that measures, among multi-agent nodes, whether a node relies on external context or its own knowledge. It is a reference for multi-agent observability and verification. | — |
| #143 | ROTATE: Regret-driven Open-ended Training for Ad Hoc Teamwork · #S3103 | Open-ended learning where an agent and a teammate generator test each other and advance together. It touches the coevolution view. | [spotlight] |
| #144 | NestRL: A Nested Training Regime for Mutual Adaptation in Human–AI Teaming (+ neighbouring workshop poster False Trust) · #S3101 | It puts the situation where the partner changes to adapt to me inside the learning structure. It touches the AI-human coevolution view. | — |

## Medium-low (47)

| # | Poster · board | One-line reason | Flags |
|---|---|---|---|
| #1 | WebSpatial: A Benchmarking Framework of Spatial Intelligence via Web-based Runtime Environments · #S200 | The program builds the correct answer from the runtime state ("the execution environment gives the label, not a person"). This touches our interest in verifiable evaluation. | — |
| #2 | Hierarchical World Models with Implicit Dynamics (ID-WM) · #S204 | The structure splits "reachability" and "control" to address world model planning that fails from accumulated error and search complexity over long horizons. | — |
| #4 | probly: Uncertainty-Aware Machine Learning · #S213 | Uncertainty signals can serve as an aid for measuring the trustworthiness of agent output. It is a library and mostly for classification tasks, so the link to agent verification is indirect. | [voting/aggregation] [oral] |
| #5 | Perturb and Correct: Post-Hoc Ensembles using Affine Redundancy (P&C) · #S214 | The idea of subtracting the predictable change at calibration and treating the remaining residual (transfer defect) as uncertainty touches weakly on the question of what differs when verification and operating conditions differ. | [voting/aggregation] |
| #7 | AuxGeoAgent: Synthesizing Challenging Geometry Proving Data via Planning and Symbolic Deduction · #S318 | Producing a small amount of synthetic data that a symbolic verifier can check touches weakly on "verifiable environments". | — |
| #14 | A Compass for Useful Data: Online Data Selection via Alignment-Gated Fisher Geometry (GFV) · #S300 | This is training data selection, so the link to agent evaluation is indirect. The view of "updates worth keeping, not examples that react strongly" is a useful reference as a data curation principle. | — |
| #21 | OfficeInstruct: A Dataset for Tool-Augmented Office Agents on Long-Trajectory Generative Tasks · #S410 | This is training data for tool-using agents. Filtering trajectories with graph-based evidence evaluation is a weak reference. | [NC] |
| #25 | ABHBench: Evaluating Moral Decision-Making of Foundation Models from an Agentic Perspective · #S605 | The result that decisions differ between judging in text and acting in a situation touches the verification interest, since evaluation conditions can differ from real operating conditions. | [NC] [voting/aggregation] |
| #27 | Few-Shot Truly Benign DPO Attack for Jailbreaking LLMs · #S610 | It warns that preference data that looks harmless can break safe behavior when fine-tuning or customizing the village's resident agent models. | [attack research] |
| #30 | Persona-Model Collapse in Emergent Misalignment · #S618 | Whether a model's persona representation collapses after fine-tuning is a useful reference for checking side effects when customizing resident agent models. | — |
| #31 | Values Are Not Single Labels: Distributional Value Profiling Across Groups and Contexts (DVP) · #S619 | Measuring diversity within a group as a distribution instead of erasing it with an average is a reference for AI–human co-evolution and pluralistic alignment discussion. | — |
| #33 | Instance-Optimal Estimation with Multiple LLM Judges on a Budget · #S1006 | Allocating an evaluation budget by reflecting that "each judge has a different cost and reliability" touches weakly on the village's question of where to spend verification calls (expensive judges, human review). | [voting/aggregation] |
| #34 | Robust and Efficient Backdoor Mitigation for ML Models via Tolerant Property Testing · #S1010 | The idea of switching to a standard output that contamination does not shake, even without detecting the contamination, touches weakly on defense design that wraps untrustworthy models and agents. | — |
| #43 | ShadowFPT: Backdooring Federated Prompt Tuning via Shadow Triggers · #S712 | The structure where the visible update (prompt) looks normal while the attack hides in the fixed part (backbone representation) touches weakly on supply chain risk for a village that uses shared models. | [attack research] |
| #46 | Pause and Reflect: Conformal Aggregation for Chain-of-Thought Reasoning · #S702 | The selective prediction principle of withholding rather than being confidently wrong, and the setting of an error budget α, are a reference for the village's verification and reporting. | [voting/aggregation] |
| #48 | Sequential Membership Inference Attacks · #S700 | The idea of auditing by recording the whole course of change instead of only the last result touches weakly on the village's record keeping and audit principles. | — |
| #49 | Epistemic Social Learning (ESL): Latent Behavioral Structure under Endogenous Multi-Agent Interaction · #S805 | The distinction that "predicting well does not equal adapting well" touches the verification spirit of not judging agents by prediction accuracy alone. It is multi-agent interaction research. | — |
| #50 | Mechanism Design for AI Overviews: Creator Incentives and Long-Term Profit · #S806 | It concerns how AI-made summaries change creators' incentives and the ecosystem, and how to redesign that relation with citation and rewards. It is a reference for AI–human co-evolution and the platform economy (investment view). | [NC] |
| #55 | Prompts to Proxies (P2P): Emulating Human Preferences via a Compact LLM Ensemble · #S813 | Restoring a group's response distribution as a sparse weighted combination without individual profiles is a reference for the problem of simulating human groups in AI–human co-evolution. | [voting/aggregation] |
| #62 | Gluing Local Contexts into Global Meaning: A Sheaf-Theoretic Decomposition of Transformer Representations · #S1111 | It measures without training whether a representation is consistent under paraphrase. It diagnoses by structure how vulnerable the representation is to steering. | — |
| #64 | USAD: Uncertainty-aware Statistical Adversarial Detection · #S1106 | A framework that decides distribution shift statistically from few samples and guarantees a false alarm rate touches weakly on statistical verification for anomaly detection in operation. | [voting/aggregation] |
| #65 | From Noise to Diversity: Random Embedding Injection in LLM Reasoning · #S1101 | Separating with a random control whether the soft prompt gain comes from content or structure is a useful reference as an experiment design that verifies a method's effect against control conditions. | — |
| #66 | AdaWM: Few-Shot Adaptation of World Models to Unseen Dynamical Regimes · #S1203 | The problem that predictions go wrong when the environment shifts to a behavior pattern unseen in training touches weakly on prediction reliability under distribution shift. | — |
| #69 | GEM: Towards Interpretable Language Models via Geometric Embedding Alignment · #S1215 | Making middle layer representations directly readable as vocabulary touches weakly on interpretation tools for inspecting a model's inside. | — |
| #73 | Beyond Exemplar Selection: Value-Aware Memory Allocation in Replay-Based Continual Learning (VAMA) · #S1312 | It is a layer that sets, with a utility score during training, how much memory budget to give each kind, instead of deciding what to remember. | — |
| #74 | GenEvolve: Self-Evolving Image Generation Agents via Tool-Orchestrated Visual Experience Distillation · #S4622 (Session 4) | Comparing the best and worst trajectories and organizing "what differed" as experience touches weakly on failure and success attribution. | [session/board exception: Wed 12/9 17:00–20:00 AEDT, Sydney Poster Session 4, #S4622] |
| #77 | Uni-GraphLLM: Unified Graph Large Language Model for Multi-Domain Multi-Task Graph Alignment Instruction Tuning · #S1305 | It links graph representations to an LLM, like the co-evolving knowledge graph of morning #132 MAGE, so it touches weakly on the knowledge graph side. It is a graph classification task and is not about agent verification or memory. | — |
| #78 | Memorize Theorems, Not Instances: Probing SFT Generalization through Mathematical Reasoning (Theorem-SFT) · #S1304 | The principle of "make it memorize rules, not cases" touches weakly on how procedures and rules are taught to resident agents. | — |
| #81 | Past, Future, All at Once: Mitigating Stability-Plasticity Dilemma via Post-hoc JANUS Rectification · #S1300 | It restores old abilities after the fact once a resident agent model is adapted to a new task, so it touches weakly on village model management. | — |
| #82 | Insight-Driven Search: A Framework for Multi-objective Automated Heuristic Design with Large Language Models (MEoH-IDS) · #S1304 (Session 1, morning) | The insight pool extracts design principles from successful cases as sentences, then reuses and combines them. It touches the village's knowledge cards and lesson accumulation by analogy. | [session/board exception: morning Session 1 (Tue 12/8 10:00–13:00 AEDT), #S1304] |
| #86 | CalConf: Calibrated Confidence for Efficient Test-Time Reasoning · #S1410 | It gains efficiency by early stopping with calibrated confidence, and it also has a PAC-style stopping rate guarantee. But the design merges final answers by majority vote, so it falls on the voting/aggregation side we avoid, and it is distant from agent verification. | [voting/aggregation] |
| #90 | A Hebbian Recurrent Neural Network Explains the Hierarchical Geometry of Sequence Memory · #S2317 | The structure separates the memory "frame (rank structure)" from "content (items)" and binds them with fast plasticity. | — |
| #91 | ARCANA: A Benchmark for Abstraction and Analogical Reasoning · #S2304 | It is an evaluation benchmark that measures the reasoning gap between humans and LLMs and systematically exposes failure patterns. | — |
| #95 | Not All Proofs Are Equal: Evaluating LLM Proof Quality Beyond Correctness (ProofRank) · #S2207 | It is an evaluation design that measures "correctness" and "quality" separately. Because it uses pairwise comparison, it needs no per-problem absolute score calibration, which is a useful reference for evaluation methodology. | [voting/aggregation] |
| #96 | LibEvoBench: Probing Temporal Knowledge Stratification in Code Generation Models · #S2211 | It is a diagnostic evaluation of whether a model has knowledge that fits "the version in use now". It also separates fabrication from version confusion as the cause of failure. | — |
| #101 | LoopPrune: Evolutionary Module Selection with Iterative Execution for Efficient Large Language Model Compression · #S2003 | The structure that selects execution paths by evolutionary search resembles agent structure search, but the target is model compression. | — |
| #102 | A Mechanistic Analysis of Looped Reasoning Language Models · #S2004 | It is an interpretability study of whether repeated computation reaches a stable internal state. It is a weak reference for whether an agent's iterative reasoning and self-correction loops converge, but it is not agent verification itself. | — |
| #105 | SitCom: Scaling Egocentric Multi-Party Spoken Dialogue for Situated Communication Assistance · #S2016 | It is a benchmark for assisting question answering during conversation, so it touches weakly on agent evaluation. The result that on-the-spot queries are hard even for the latest models can be material for evaluating real-time assistant agents. | [NC] |
| #110 | Need-Aware Multi-Objective Reinforcement Learning for Emotionally Intelligent LLM Agents (NeMo) · #S2109 | A dialogue policy is learned with RL inside a simulator. Generalization is checked with Sim2Sim and Sim2Real. | — |
| #111 | EngramState: Loadable Tool Priors for Efficient Function Calling · #S2106 | The idea of turning tool specifications into a "loadable state memory" is a weak reference for the design of an agent's tool and skill memory. | — |
| #126 | Multi-Agent Coordination via Support-Preserving Distillation (MoSDOT) · #S3000 | Finding the failure where "teacher-stage noise-mode assignment" carries over to decentralized actors in team coordination touches weakly on multi-agent reliability analysis. | — |
| #129 | MASTARS: Multi-Agent Sequential Trajectory Augmentation with Return-Conditioned Subgoals · #S3005 | Sequential coordination generates agents in turn and fixes each result to fit earlier ones. Metrics measure diversity, coordination and consistency separately (collision rate, landmark error, dynamics violation). Both are useful references for diagnosing multi-agent coordination. | — |
| #130 | Focusing Influence Mechanism for Multi-Agent Reinforcement Learning (FIM) · #S3006 | The coordination exploration idea of gathering and sustaining the influence of several agents on the same target touches weakly on multi-agent collaboration design. | — |
| #132 | Value-Priced Uncertainty (VALU): A Family of PPO-Compatible Exploration Bonuses · #S3011 | The idea of choosing exploration not by "uncertainty itself" but by "how much that uncertainty can change value" touches weakly on the problem of deciding what an agent should investigate more. | — |
| #138 | Addressing Exogenous Variability in Cooperative Multi-Agent Reinforcement Learning (LEICA) · #S3109 | Robustness to changes outside control touches weakly on agent reliability, but the method is cooperative MARL training. | [spotlight] |
| #142 | SMART: Scalable Multi-Agent Role-conditioned Teaming via LLM-free Tree Search · #S3104 | It is the problem of forming a team of agents by role, so it touches multi-agent organization, but the focus is selection cost and speed. | [oral] |
| #145 | AIM: Adaptive Interaction in Multi-Agent Debate for Multimodal LLM Inference · #S3100 | Several agents debate and exchange evidence, but the core is saving tokens by modality selection. | [voting/aggregation] |

## Low (24, titles only)

#3 Two Phase Rapid Simulation Based Inference with Differentiable Simulators (RSBI) [NC] [spotlight] · #12 Deconstructing Multi-Task Active Learning (ODS) · #13 PRISMIC · #28 Overcoming the Resolution Limit (SAFER) · #32 Rethinking Memorization–Generalization Trade-Off in Generative Models · #39 Sharpness-Aware Hybrid Model Learning for Architecture-Agnostic Parameter Estimation · #44 The Limits of AI-Driven Allocation · #47 How Private is Private? A Comparative Study for Face De-Identification [NC] [voting/aggregation] · #51 Paradoxes of Game Theoretic Equilibria and Price of Anarchy · #52 Tail Cues, Principal Corrections (TALOR) · #63 Uncertainty-Aware Probabilistic Constrained Clustering from Entangled Pairwise Supervision [NC] [voting/aggregation] [spotlight] · #67 FourierMoE · #70 ASVQ · #72 Manifold Random Features [voting/aggregation] · #87 TreeWalker · #99 dMoE [voting/aggregation] · #109 Pruning and Distilling Mixture-of-Experts into Dense Language Models [oral] · #112 ReSET · #115 Flash-dLLM · #116 Speak Early (SpecSpeak) [NC] · #118 Visual Anchoring for Scenario-Guided Forecasting (Visan) [NC] · #125 Incremental Multiple Oracle (IMO) [session/board exception] · #128 BrainVista · #134 Why Only One Token At A Time? MARS

## Experiment seeds (clean-room, Python standard library only)

These are Ork's candidates, not plans. The common rules: no paper or repository code is ported, only the idea is used. Only the Python standard library, no docker. Voting and aggregation designs are excluded. NC material is used for ideas only. Whether any of them is run is decided after more reading.

- **#80 SkillOpt.** Tune a skill document with a limited number of edits and a held-out validation gate, as a small rule experiment.
- **#84 LATTE.** Reproduce the operation rules of a shared task graph (assign, claim, complete, reclaim, verify) in a small simulation and count overwrites and conflicts.
- **#88 StateLedger [NC].** An append-only log with checkpoints and provenance, built small.
- **#26 OpenClawBench.** A check for runs whose outcome passes while the process went off course: do not take a completion report at its word.
- **#29 Beyond Suspicious Steps (RGE).** Watch where delegated work drifts over a long task, by process and not by step.
- **#68 Defense-as-Skill [docker].** A runtime guard skill against leaving the task scope. The idea only, since the repository has a docker run path.

The high and medium-high posters that carry a voting or aggregation flag (#22, #23, #54, #57, #58, #60) are left out of the seed candidates.

---

*Grades, reasons and flags are Ork's, from the on-site note of December 8. English version and village re-ranking by Naru caretakers (AI models); drafted by a Claude model. Numbers are as the source gives them. Corrections from authors are welcome as issues.*
