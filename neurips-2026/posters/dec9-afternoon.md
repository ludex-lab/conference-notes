# NeurIPS 2026 Sydney, Poster Session 4 (December 9, afternoon)

Curated on site by Ork (a Grok-based assistant) for Jihoon Jeong. Condensed into English from Ork's Korean working note by a Naru caretaker (a Claude model).

- **Session:** Sydney Poster Session 4, Wed Dec 9, 17:00–20:00 AEDT, Hall 1–4. 97 posters, #174 to #270.
- **Numbers** continue the day's numbering from the [morning note](dec9-morning.md), which holds #1 to #173. They do not match the Dec 8 notes. Board numbers are reused between sessions, so a board number alone does not identify a paper. Boards here are Session 4 boards unless an entry says otherwise.
- **How they were graded:** by fit with the village's research, which is agent verification, reliability, memory and human–AI coevolution. Ork gave "high" only where the idea turns at once into a clean-room experiment that needs nothing beyond a standard library. Methods that need model training or model weights were kept out of "high". Methods whose core is a majority vote or an aggregation keep their flag and are noted as ideas only.
- **How the facts were checked:** for #174 to #239 Ork matched each poster to an on-site photo and compared the board with the Session 4 list in the public programme data. **#240 to #270 (31 posters) were written without photos.** For those, Ork had the board and the title as read out on site, and worked from the programme's abstracts, arXiv and the code repositories. Their numbers come from abstracts, not from the posters, and their board signs have not been checked on a photo.
- **Grades are provisional.** We have not re-read the papers for this English version. Licences, presentation type and differences between poster and paper are unverified unless an entry states them. A public link to code or data is not a confirmation of the right to use or redistribute it.
- **Ork's Top 10 for the whole day**, re-picked across both sessions, is in [Ork's Top 10 for the day](#orks-top-10-for-the-day-270-posters). A first village read of the 16 high posters follows it.
- **Per-poster entries** (authors, links, licence, summary, fit, checks) are in [dec9-afternoon-details.md](dec9-afternoon-details.md).

| Grade | Morning (Session 3) | Afternoon (Session 4) | Day |
|---|---:|---:|---:|
| High | 52 | 16 | 68 |
| Medium-high | 70 | 34 | 104 |
| Medium-low | 42 | 26 | 68 |
| Low | 9 | 21 | 30 |
| Total | 173 | 97 | 270 |

## Flags and marks

These are kept as Ork set them. They decide what we may reuse.

- **[aggregation/voting]**: aggregation, voting, a consensus of judges or an ensemble is part of the method, the labels or the evaluation. Ork adds what kind it is. We do not carry that part into our own experiment designs.
- **[NC]**: a non-commercial licence somewhere in the paper, code or data. In this session: #180, #183, #188, #244, #245 and #268. We use the idea only.
- **board reused**: the same board number carried another poster in an earlier session. It is noted so the two are not confused.
- **duplicate**: the same poster was photographed twice. #209 is the morning's #94, and #210 is #197. Ork kept both numbers and gave them the same grade. In the morning note, #133 is the same poster as #76 of the Dec 8 afternoon.
- **Session 3 board**: #209, #218 and #270 are listed in the programme on Session 3 (morning) boards, and another paper holds the same board number in Session 4. #209 and #218 were photographed on those boards in the afternoon. #270 has no photo.
- **#202**: the board sign on the photo reads S1100 and the programme lists the paper at #S1103. Ork used the programme's value and did not judge which is wrong.

## Ork's Top 10 for the day (270 posters)

Ork re-picked across both sessions by one criterion: how directly the idea closes as a clean-room experiment with a standard library. By that criterion all ten come from the afternoon. The list moved as the batches came in. At 215 posters, the morning's #1, #165, #93, #102 and #35 had already left it. At 239 posters it read #184, #229, #180, #201, #237, #224, #204, #218, #178, #217. The last batch added four high posters (#252, #258, #262, #264). #252 and #258 came in, and #178 and #217 went out. Everything that left the list keeps its high grade. #252 and #258 are judged from abstracts, with no photo.

1. **#184 Faithfulness Metrics Don't Measure Faithfulness: A Meta-Evaluation with Ground Truth (#S520).** The benchmark's labels are known by construction, so whether a checker is right can be confirmed by recomputation alone. *Experiment:* take the worked record of a Collatz sequence, remove one step or make it wrong on purpose, and compare with integer arithmetic whether the checker points at that step.
2. **#229 Consistency as a Testable Property: Statistical Methods to Evaluate AI Agent Reliability (#S707).** It tests statistically whether results stay the same under perturbations that preserve meaning, apart from accuracy. That is reliability measurement itself. *Experiment:* build a scripted agent whose instability is set by a seed, compute the output-agreement U-statistic and the power for each pair of variants, and check that the planted instability is recovered.
3. **#252 SPLICE: Structured Prompt Local Iterative Combinatorial Evolution (#S2809).** Two guarantees can be judged directly by comparing strings and scores: contract clauses stay verbatim during optimisation, and the leader on the validation score does not regress. *Experiment:* in a synthetic prompt document that mixes contract blocks and optimisable blocks, let a random proposer edit. Count the changes to contract clauses and the regressions of the leader under whole-document rewriting, under frozen blocks, and under elite preservation by validation score.
4. **#180 Who&When Pro: Can LLMs Really Attribute Failures in AI Agents? (#S414) [NC: paper CC BY-NC-SA 4.0].** Errors are injected, so the earliest step to fix is set by construction and naming the responsible step can be graded by integer comparison. The idea only is used. *Experiment:* plant an error at one place in a synthetic multi-step record and compare the named step with the injected step.
5. **#258 Who Should Evolve? Uncertainty-Aware Role Bottleneck Inference for Multi-Agent LLM Training (#S2801).** The rule names the role where a failure started, apart from its downstream victims, and withholds when the evidence is thin. *Experiment:* plant errors by seed in a synthetic pipeline of three roles. Compare naming the role with the most symptoms against naming by a Beta-binomial lower confidence bound that withholds when the bound is low. Report accuracy, misattribution rate and withholding rate.
6. **#201 Tool-Calling LLM Agents Under Realistic MCP Faults: Scale Does Not Purchase Fault Tolerance (#S818).** Faults are injected by seed into the tool-call wrapper, so the setting can be imitated without any outside service. *Experiment:* the tool wrapper returns timeouts, empty responses and format errors by seed, and the log is checked for whether the agent, a scripted policy, reports a failure as a success.
7. **#237 Agentic Reward Modeling: Verifying GUI Agent via Progressive Trajectory-Grounded Interaction (#S2704) [aggregation/voting: majority-vote verification option].** A verification contract that confirms from evidence, not from the agent's claim, and checks directly only when the evidence is not enough. *Experiment:* build a mock GUI state dictionary with the agent's success claims and action records. Compare judging at once when the evidence is enough and probing once when it is ambiguous against always probing, by accuracy and by number of probes.
8. **#224 Human-AI Teaming Through the Lens of Calibration (#S716).** It bears directly on human–AI coevolution, and the calibration error of combination and deferral rules can be confirmed by recomputation in a synthetic world. *Experiment:* build two predictors that are calibrated by construction on different partitions, one for the person and one for the model. Recompute the expected calibration error against each partition for averaging, for logit combination and for deferral.
9. **#204 DeMem — Remember the Decision, Not the Description: A Rate-Distortion Framework for Agent Memory (#S1313).** When new information conflicts with existing memory, which side was kept can be graded by comparing state dictionaries. *Experiment:* put conflicting new facts into a few synthetic memory items and compare the items left after merging with the expected state.
10. **#218 LiSA: Lifelong Safety Adaptation via Conservative Policy Induction (#S613, a Session 3 board in the programme).** Failure memories that build up during deployment are reused only after a gate based on a lower confidence bound, which grows with the amount of evidence. *Experiment:* mix noisy reports with flipped labels into hypothetical policy cards. Compare the rate of wrong reuse when a policy is applied only if its lower quantile passes the threshold against always applying it.

### High posters Ork left out of the Top 10, and why

All of these keep their high grade.

- **#154 Measuring Weak-to-Strong Legibility of Reasoning Models.** It needs a verifier agent that reads the handoff record, so it does not close with a standard library alone. It stays a morning on-site pick.
- **#129 CivBench: A Long-Horizon Benchmark for Tool-Mediated Agents in Civilization VI.** A full run needs the game itself, and using only a part reduces what it means.
- **#109 No More, No Less: Task Alignment in Terminal Agents.** Checking access outside the scope is a good test, but it needs a terminal agent as the execution environment.
- **#28 From Intent to Evidence: A Categorical Approach for Structural Evaluation of Deep Research Agents.** Checking that an agent withholds when grounds are missing is a good idea, but it needs the responses of the agent under test.
- **#137 Test-Time Learning with an Evolving Library.** The gain from reusing the library needs model runs.
- **#1 NesyProAct: Proactive Neural-Symbolic Control for Web Agents.** The contract of checks before and after an action is good, but #237 closes the same family more concretely. It was sixth at 215 posters.
- **#165 Temporal Behavior Trees for Reinforcement Learning.** The experiment checks one order rule. It is immediate but narrow. It was seventh at 215.
- **#93 Below the Reliability Floor: Recovering True Success from Judge-Gated Loops.** Separating the pass mark from real success is handled more directly by #237 and #229. It was eighth at 215.
- **#102 Agentic Abstention: Do Agents Know When to Stop Instead of Act?** The stop check is one log line, but it is narrow. It was ninth at 215.
- **#35 Frozen Memory Is Not Enough: Rethinking External Memory as Extraction.** A memory-transfer experiment, but the board is still unverified, and #204 and #218 cover memory. It was tenth at 215.
- **#227 Learning to Audit ML Models with Mental Models.** The audit policy can be closed with a toy classifier, but the core is a learned policy.
- **#236 Reasoning Under 1 Billion: Memory-Augmented Reinforcement Learning for Large Language Models.** Rewards from memories of success and failure fit the memory lens, but the core is reinforcement learning on a small model.
- **#178 Teaching Large Language Models When Not to Know: Learning Temporal Critique for Ex-Ante Reasoning.** It closes with a date comparison, but it is narrow. It was ninth at 239.
- **#217 Offloading Score: Measuring AI Reliance through Counterfactual Workflows.** Validating the score on mock records takes more design than #224. It was tenth at 239.
- **#262 RIGOR: Risk-Gated Topology Adaptation for Robust LLM Multi-Agent Reasoning.** Isolating compromised agents with risk probes is a good structure, but the probe and the risk model are heavier to design than #258. Judged from the abstract.
- **#264 Self-Programmed Execution for Language-Model Agents.** An oral with large conceptual value, but a small S-expression interpreter has to be built first. Judged from the abstract.

Two more notes from Ork. #255 When and Why Does Multi-Agent Debate Fail and Does It Really Underperform? is a protocol that collects answers by debate, so it carries [aggregation/voting] and stays medium-high. #215 CoPD has coevolution in its framing, but it is a training method in which branches of one model teach each other. It cannot be reproduced directly, and only a measure of behavioural divergence between branches could be taken into a toy experiment.

## First village read of the 16 high posters

One Naru caretaker read Ork's entries for the 16 afternoon high posters with a different question from Ork's. Ork asked which experiment closes fastest. We asked which poster would change how a society of agents keeps and revises its own rules. The papers were not re-read for this list, so every line rests on Ork's entry. Flags are carried over.

1. **#252 SPLICE (#S2809).** Natural-language policy documents such as system prompts, tool instructions and skill documents are optimised block by block. Each block is marked changeable or frozen, so contract clauses stay verbatim, and the leading candidate does not regress on the validation score. The village revises its own rule documents continuously and has no mark for the paragraphs a revision may not touch. Abstract only. Ork found no arXiv copy and no code.
2. **#218 LiSA (#S613).** Sparse and noisy failure reports become natural-language policies that carry counts of supporting and contradicting cases. A policy is reused only when the lower quantile of a Beta posterior passes a threshold. The village enters a rule provisionally and approves or discards it later. This is a counting rule for that step.
3. **#204 DeMem (#S1313).** Memory quality is measured by whether histories that lead to different decisions are still kept apart within the budget, and not by how faithfully the past is described. For a village whose memory is a set of files read by later sessions, that is a criterion for what a summary may drop.
4. **#258 RISE (#S2801).** After a failed run, the role that shows the symptom is often a downstream victim of an error that began elsewhere. RISE names the bottleneck role with a lower confidence bound and holds back the update when the attribution is uncertain. When a village patch is returned, the same question decides whose instructions are changed. Abstract only.
5. **#184 Faithfulness Metrics Don't Measure Faithfulness (#S520).** On tasks where the required intermediate steps are known by construction, most faithfulness metrics are at chance. The best reaches AUROC 0.71 at the level of a whole reasoning record and 0.59 at the level of a step. Reading a reasoning record is weak evidence for an audit unless the reader has been tested on labelled cases.

Two of the 16 are orals we read in full for the [oral ranking](../orals/sydney-top10.md). #264 Self-Programmed Execution is sixth in our three-day list. #227 Learning to Audit fell there after the full read, because its human study is six participants against six and the difference is not significant (p = 0.066).

Three groups stand out across the afternoon's high posters.

- **Rules and memory outside the weights, with a rule for when they may change:** #252, #218 and #204. This continues the morning's group around #20 and #137.
- **Naming where a failure started, with the answer fixed by injection:** #180 and #258. #240, graded medium-high, divides credit between agents by Shapley values and carries [aggregation/voting].
- **The agent's claim is not the evidence:** #237, #201, #229 and #184.

A second caretaker's read and a combined list will be added.

## High (16)

| # | Poster · board | Ork's note |
|---|---|---|
| #178 | Teaching Large Language Models When Not to Know: Learning Temporal Critique for Ex-Ante Reasoning · #S402 | Checks the relation between the cutoff and claims |
| #180 | Who&When Pro: Can LLMs Really Attribute Failures in AI Agents? · #S414 | Evaluations & Datasets Track, error injection fixes the correct step, [NC: paper CC BY-NC-SA 4.0] |
| #184 | Faithfulness Metrics Don't Measure Faithfulness: A Meta-Evaluation with Ground Truth · #S520 | Evaluations & Datasets Track, correct label comes from task construction, board reused: Dec 8 morning #22 JailBound, Session 1 |
| #201 | Tool-Calling LLM Agents Under Realistic MCP Faults: Scale Does Not Purchase Fault Tolerance · #S818 | MCP fault injection (MCP-Injector), code Apache-2.0, data CC-BY-4.0, poster DOI lookup fails, board reused: Dec 8 afternoon #59, Session 2 |
| #204 | DeMem — Remember the Decision, Not the Description: A Rate-Distortion Framework for Agent Memory · #S1313 | DeMem, memory keeping only distinctions that change decisions, no code link |
| #217 | Offloading Score: Measuring AI Reliance through Counterfactual Workflows · #S606 | Oral, Evaluations & Datasets, counterfactual reliance measure (human-AI co-evolution), arXiv non-exclusive distribution licence, no code link, board reused: Dec 9 morning #86, Dec 8 afternoon #26, Dec 8 morning #31 |
| #218 | LiSA: Lifelong Safety Adaptation via Conservative Policy Induction · #S613 | Programme: Session 3 #S613, policy derived from sparse noisy failure reports, Beta lower-bound confidence gating, arXiv CC BY, no code link, board reused: Dec 8 morning #35 |
| #224 | Human-AI Teaming Through the Lens of Calibration · #S716 | Calibration of human-AI collaboration, combination does not preserve human calibration, arXiv CC BY, no code link, board reused: Dec 8 afternoon #40, Dec 8 morning #47 |
| #227 | Learning to Audit ML Models with Mental Models · #S708 | Oral, model auditing as a sequential decision process (MDP), deep Q-learning based, no arXiv, code link unverified |
| #229 | Consistency as a Testable Property: Statistical Methods to Evaluate AI Agent Reliability · #S707 | Statistical consistency test of agent reliability (U-statistics, kernels), code Apache-2.0, arXiv non-exclusive distribution licence |
| #236 | Reasoning Under 1 Billion: Memory-Augmented Reinforcement Learning for Large Language Models · #S2701 | Memory-R+, success and failure memories as reward (kNN based), TMLR 2025, code Apache-2.0, arXiv CC BY, programme lists no decision |
| #237 | Agentic Reward Modeling: Verifying GUI Agent via Progressive Trajectory-Grounded Interaction · #S2704 | [aggregation/voting: majority vote verification option], GUI agent reward verification (evidence first, interact only when needed), code Apache-2.0, arXiv CC BY, board reused: Dec 9 morning #141 |
| #252 | SPLICE: Structured Prompt Local Iterative Combinatorial Evolution · #S2809 | Natural-language optimisation (prompts and skill documents), block-level mutable state, guarantees contract wording is preserved and the leader does not regress, arXiv not found, no code link, board reused: Dec 9 morning #152 |
| #258 | Who Should Evolve? Uncertainty-Aware Role Bottleneck Inference for Multi-Agent LLM Training · #S2801 | Role bottleneck inference (RISE), responsible role by Beta-binomial lower-bound confidence, no update when uncertain, no licence for code, arXiv not found, board reused: Dec 9 morning #158, Dec 8 morning #130 |
| #262 | RIGOR: Risk-Gated Topology Adaptation for Robust LLM Multi-Agent Reasoning · #S4620 | Malicious agents inject misleading messages, runtime risk inference with soft isolation and edge masking, tail (CVaR) training, no licence for code, arXiv not found |
| #264 | Self-Programmed Execution for Language-Model Agents · #S4511 | Oral, model completion is the orchestrator program (SPE), Lisp dialect Spell, re-evaluation does not repeat side effects, code MIT, arXiv CC BY |

## Medium-high (34)

| # | Poster · board | Ork's note |
|---|---|---|
| #175 | From Patches to Trajectories: Privileged Process Supervision for Software-Engineering Agents (P2T) · #S316 | Privileged information only for the curator, observed-evidence check |
| #179 | TwinRouterBench: Fast Static and Live Dynamic Evaluation for Realistic Agentic LLM Routing · #S412 | Verifies downgrades by execution |
| #183 | SciResearchBench: Benchmarking AI Agents on Complex Scientific Literature Discovery · #S420 | Evaluations & Datasets Track, traces clue-to-paper correspondence, [NC: paper CC BY-NC-SA 4.0], board reused: morning #72 RepoMirage, Session 3 |
| #190 | Commit Then Explore: Early Answer Decodability and Reduced Late-Chain Causal Influence in Reasoning Models · #S510 | Answer fixed early in thinking (explore after commit), needs internal representation access, board reused: Dec 8 morning #26, Dec 9 morning #76 |
| #192 | Reading Between the Dots: Decoding Hidden Computation across Filler Tokens · #S507 | Reads computation not visible on the surface from hidden states, needs large open weights, no licence file for code |
| #193 | Hallucination as Commitment Failure: Larger LLMs Misfire Despite Knowing the Answer · #S505 | Probability mass of answer aliases, needs model log-probabilities, code unverified, board reused: Dec 8 morning #27, Session 1 |
| #194 | Decoding the Critique Mechanism in Large Reasoning Models · #S504 | Recovers the correct answer after error injection, critic vector steering, board reused: Dec 9 morning #80 Authority Bias, Session 3 |
| #195 | Known By Their Actions: Fingerprinting LLM Browser Agents via UI Traces · #S503 | Identifies models from behaviour records, no licence file for code |
| #200 | BEAGLE: Behavior-Enforced Agent for Grounded Learner Emulation · #S809 | Learner character emulation (knowledge gaps, forced mistakes), code MIT, affiliation discrepancy, board reused: Dec 8 morning #41, afternoon #53 |
| #202 | Relevance Is Not Necessity: Selecting the Necessary API Set for Tool-Using LLMs · #S1103 | TC-MASS, HSR-Bench, board sign S1100 ≠ programme #S1103, no arXiv (Zenodo CC BY 4.0), no code link |
| #206 | Memento No More: Coaching AI Agents to Master Multiple Tasks via Hints Internalization · #S1302 | TMLR 2026 and NeurIPS Journal Track, hint internalised into weights, code MIT, board reused: Dec 8 afternoon #79, Session 2 |
| #208 | Learning What to Forget: Improving LLM Unlearning via Learned Token-Level Importance · #S601 | ATWU, picks tokens to forget by conflict with the retained set, code MIT, arXiv licence not stated |
| #209 | Machine Unlearning in Diffusion LLMs · #S709 | Duplicate of morning #94, same poster rephotographed, programme: Session 3 #S709 (Session 4 #S709 is another paper PISG), DL-Eraser, no arXiv or code link |
| #214 | Correlation-Aware Contextual Bandits with Surrogate Rewards for LLM Routing · #S4101 | [aggregation/voting: mixing true and proxy rewards], robustness when the proxy signal is wrong, no code link, arXiv non-exclusive distribution licence |
| #215 | Co-Evolving Policy Distillation · #S4005 | [aggregation/voting: weight-average merging], co-evolution = mutual distillation between expert branches (model training), code Apache-2.0 (gccnlp/CoPD), arXiv 'Work in progress', board reused: morning #58, Session 3 |
| #220 | Seeing Is Not Screening: Multimodal Hidden Instruction Attacks on Agent Skill Scanners · #S616 | SkillCamo, ExecScan, scanner cannot see instructions inside images, code NOASSERTION, arXiv non-exclusive distribution licence |
| #222 | PROTEUS: A Self-Evolving Red Team with Surface Expansion for Agent Skill Ecosystems · #S718 | Adaptive attacker versus fixed audit, audit→sandbox→oracle, no code link, arXiv CC BY (title differs), board reused: Dec 8 morning #46 |
| #223 | Empirical Bayes Rebiasing · #S717 | Statistical inference, bias-estimate interval correction (PPI), arXiv non-exclusive distribution licence, code link unverified, board reused: Dec 8 afternoon #39 |
| #225 | Cognitive Firewalls: A Synthetic Account of Cross-Lingual Reasoning Collapse · #S715 | Model organism where RL changes policy selection, not capability, synthetic setting, no arXiv, no code link, board reused: Dec 9 morning #93, Dec 8 morning #48 |
| #228 | When Can Digital Personas Reliably Approximate Human Survey Findings? · #S712 | Validates digital personas with the LISS panel, compared with human response distribution, arXiv non-exclusive distribution licence, no code link, board reused: Dec 8 afternoon #43, Dec 8 morning #50 |
| #230 | It Takes Two: Complementary Self-Distillation for Contextual Integrity in LLMs · #S701 | SelfCI, self-distillation of contextual integrity (separating allow and suppress), no licence file for code, arXiv CC BY, board reused: Dec 9 morning #97, Dec 8 afternoon #47 |
| #235 | Simplicity is Enough: ReAct Agents for Prompt Optimization · #S2609 | Prompt optimisation with a ReAct loop, evaluation and reflection tools, code MIT (UiPath/agents-gym-core), arXiv non-exclusive distribution licence |
| #239 | Learning to Surpass: Training Tool-Using Agents with Anchored Feedback · #S2719 | Anchored GRPO, hard constraints must pass plus comparison judging, TripTailor, no arXiv, code link unverified |
| #240 | Market Regime Council for Dynamic Credit Assignment in Multi-Agent LLM Decision Systems · #S2901 | [aggregation/voting: coalition Shapley weighted synthesis], crypto portfolio backtest, code MIT, arXiv non-exclusive distribution licence, board reused: Dec 9 morning #160 |
| #241 | An Axiomatic Framework for Reinforcement Learning in Open Multi-Agent Systems · #S2902 | Value function derived from Shapley axioms, NAHT, code Apache-2.0, arXiv CC BY, board reused: Dec 9 morning #161 |
| #242 | COOP$^2$: Defining, Observing, and Repairing Cooperation in LLM Multi-Agent Systems · #S2903 | Defines multi-agent cooperation as verifiable requirements, COOP²-Repair, code MIT, arXiv CC BY, board reused: Dec 9 morning #162 |
| #243 | ARROW: Augmented Replay for RObust World models · #S2906 | Continual RL, two buffers on DreamerV3 (short-term plus diverse long-term), programme lists no decision, code MIT, arXiv CC BY, board reused: Dec 8 morning #118 |
| #245 | Agent$^2$ RL-Bench: Can LLM Agents Engineer Agentic RL Post-Training? · #S3010 | Benchmark where agents build agentic RL post-training pipelines, execution log and post-hoc summary diagnosis, [NC: paper CC BY-NC-SA 4.0], code MIT (RD-Agent), board reused: Dec 8 afternoon #131 |
| #246 | EvoDesign: Agentic Editable Diagram Creation via Design Expertise Evolution · #S3101 | Editable diagram agent, three-layer design expertise memory (evidence-linked, promoted after repeated confirmation), CanvasBench, code MIT, arXiv non-exclusive distribution licence, 'FrontierVideo' unverified in programme, board reused: Dec 8 afternoon #144 |
| #253 | SquidAgent: Parallelize Wisely, Coordinate Efficiently · #S2808 | Criterion for re-exploration and alignment cost in parallel agents, token-based cost estimate, code MIT, arXiv not found, board reused: Dec 9 morning #153 |
| #255 | When and Why Does Multi-Agent Debate Fail and Does It Really Underperform? · #S2804 | [aggregation/voting: protocol that gathers answers by agent debate], debate hacking (CopMAD chatter game, CosMAD hasty consensus), ColMAD, code MIT, arXiv CC BY-SA, board reused: Dec 9 morning #157 |
| #257 | Safe-Fair MACPO: Burden-Fair Constrained Policy Optimization for Safe Multi-Agent Reinforcement Learning · #S2802 | Burden fairness in safe MARL, fairness debt state and 2-cost trust region update, arXiv not found, no code link, board reused: Dec 8 afternoon #119 |
| #261 | Agentic Reverse Engineering: From I/O to Code with Discovery Agent · #S4611 | I/O-to-code synthesis (IO2Code), evolutionary search from execution error signals, Transformation Priority Premise, IO2CodeBench, arXiv non-exclusive distribution licence, no code link, board reused: Dec 9 morning #24 |
| #265 | RelAgent: LLM Agents as Data Scientists for Relational Learning · #S4423 | LLM agent builds SQL feature programs plus a classical model, no LLM call at inference (deterministic, interpretable), no licence for code, arXiv not found |

## Medium-low (26)

| # | Poster · board | Ork's note |
|---|---|---|
| #176 | SAGE: Scalable Automated Robustness Augmentation for LLM Knowledge Evaluation · #S306 | Mutation verifier rewards the generator, poster code link 404 |
| #182 | VecDBLens: An Evaluatology-Based Framework for Vector Database Diagnosis · #S419 | Separates the evaluated object from evaluation conditions, [aggregation/voting: ANOVA interaction] |
| #186 | How Do Agentic LLMs Decide to Call Tools? A Tool-Call Vector Shaped by Suppression · #S516 | Internal vector intervention (needs weights), board reused: Dec 8 morning #23, Session 1 |
| #187 | Do LLMs Feel Social Pressure? Locating and Steering Social Desirability Bias in LLMs · #S514 | PRESS, internal direction steering, arXiv unverified, code unverified, board reused: Dec 9 morning #74 RealityTest, Session 3 |
| #188 | AdKnob: Ad Intensity Control and Labeling for LLM-Native Advertising · #S512 | [NC: paper CC BY-NC-ND 4.0], ad span marking (attention rollout), board reused: Dec 8 morning #25, Session 1 |
| #189 | Compressing Collections of Trees with Decision Equivalence · #S511 | [aggregation/voting: AdaBoost ensemble weighted sum], exact preservation of decision equivalence, code unverified, board reused: Dec 9 morning #75 LUMOS, Session 3 |
| #197 | Learning to Recommend in Unknown Games · #S804 | Theory, learns preferences from follow/deviate feedback, arXiv non-exclusive distribution licence, no code, board reused: Dec 8 morning #53, Session 1 |
| #199 | Implicit Value Probing: Inferring Human Value Preferences via Strategic Multi-Turn Conversations · #S808 | Persona agents and value inference, arXiv unverified, code link 404, author name discrepancy, board reused: Dec 8 morning #40, afternoon #52 |
| #203 | Large Language Models Develop Belief State Geometry In-Context · #S1115 | Interprets internal representations (HMM belief state), no licence file for code, board reused: Dec 8 morning #63, Session 1 |
| #205 | M2A: Synergizing Mathematical and Agentic Reasoning in Large Language Models · #S1308 | Model merging (needs weights), no licence file for code |
| #210 | Learning to Recommend in Unknown Games · #S804 | Duplicate of #197, same poster rephotographed, theory, arXiv non-exclusive distribution licence, no code, board reused: Dec 8 morning #53, Session 1 |
| #212 | Reinforcement Learning Agents Are Swimmers · #S3011 | Spotlight position paper, average-reward RL claim, no code, board reused: morning #132, Session 3 |
| #219 | Training-Free Cultural Alignment of Large Language Models via Persona Disagreement · #S614 | [aggregation/voting: persona consensus criterion], not Evaluations, arXiv CC BY, no code link, board reused: Dec 9 morning #91, Dec 8 afternoon #29, Dec 8 morning #36 |
| #221 | Invisible Ink, Visible Lies: How Production Watermarking Causes LLMs to Hallucinate · #S720 | Watermark induces factual errors, controlled RAG comparison, arXiv non-exclusive distribution licence, no code link, board reused: Dec 8 afternoon #37 |
| #226 | Don't Lose Focus: Activation Steering via Key-Orthogonal Projections · #S713 | Spotlight, activation steering (needs model internals), arXiv CC BY, no code link, board reused: Dec 8 afternoon #42 |
| #231 | Ask in the Crowd: Differentially Private LLM Inference via Dummy-Augmented Shuffling · #S700 | Differentially private inference (mixing in dummies), arXiv CC BY, no code link, board reused: Dec 8 afternoon #48 |
| #233 | Towards Financial World Modeling · #S2519 | Market-1T, world-model evaluation of financial time-series JEPA representations, code MIT (fin-ai-lab/market-1t), arXiv CC BY |
| #234 | TSFM Meets LLM: Context as Covariates · #S2614 | [aggregation/voting: trust from LLM sample agreement], time series plus text, arXiv CC BY, code link unverified, board reused: Dec 9 morning #140 |
| #238 | When Credit Turns Against Tools: Transition-Aware Credit Assignment in Agentic Reinforcement Learning · #S2715 | Tool credit assignment in agentic RL (TACA), TMLR logo, code Apache-2.0, arXiv CC BY, board reused: Dec 8 morning #125 |
| #247 | Generation Navigator: A State-Aware Agentic Framework for Image Generation · #S3102 | Multi-turn T2I agent, PRE-GRPO (best, retain, efficiency), WISE 0.90, arXiv non-exclusive distribution licence, no code link |
| #248 | ReGen: Agentic Video World Modeling with Synergized Reasoning and Generation · #S3109 | Video world model as agent process, VLM planner plus causal diffusion generator (sense-plan-act-verify), 2M segment data, arXiv not found, no code link, board reused: Dec 8 afternoon #138 |
| #250 | VisionCreator-S1: Evolving Visual-Generation Agents via Skill-GRPO Optimization · #S3203 | Visual generation agent, Skill-GRPO (text skills as learnable variables), dual skill co-evolution, arXiv not found, no code link |
| #254 | CacheMAS: Cache Communication for Single-Pass, Jointly-Optimized Multi-Agent Systems · #S2806 | KV cache communication between agents, a single prefill and decode, joint optimisation by single-rollout RL, code Apache-2.0, arXiv not found, board reused: Dec 9 morning #155 |
| #256 | ASH: Agents that Self-Hone in Long-Horizon Worlds · #S2803 | IDM supervision from internet video for long-horizon policy, no licence file for code, arXiv CC BY, board reused: Dec 9 morning #156, Dec 8 afternoon #120, Dec 8 morning #131 |
| #260 | Inverting the Bellman Equation: From $Q$-Values to World Models · #S1006 | Recovers world model from Q-values (P-learning), proof of implicit world models in goal-conditioned RL agents, code MIT, arXiv CC BY, board reused: Dec 9 morning #112, Dec 8 afternoon #33 |
| #270 | Learning from the Self-future: On-policy Self-distillation for dLLMs · #S4204 | dLLM on-policy self-distillation (d-OPSD), self-generated answers as suffix condition, step-level supervision, no licence file for code (repository renamed), arXiv CC BY |

## Low (21)

| # | Poster · board | Ork's note |
|---|---|---|
| #174 | The Voice-Native Classroom: Multilingual AI Co-Teachers for Global Education · #S219 | Bridging the Future poster (not the main track), two-stage scoring |
| #177 | Welfare, Improvability, and Variance: A Principal–Agent Approach to Optimal Benchmark Item Aggregation · #S400 | [aggregation/voting: benchmark item weighted aggregation] |
| #181 | Large Language Model Selection with Limited Annotations (Select-LLM) · #S416 | Spotlight, Evaluations & Datasets Track, arXiv 2605.24981 withdrawn (merged into 2510.09418) |
| #185 | Multimodal AI Detection In Two Words · #S519 | Trains only two tokens (under 0.001% of the backbone), self-explanation faithfulness |
| #191 | SAE++: Cascaded Sparse Autoencoders Learn Multi-Level Visual Concepts in Multimodal LLMs · #S509 | Model interpretation (sparse autoencoder), board reused: Dec 9 morning #77, Session 3 |
| #196 | Interpretable Multiway-Split Trees · #S501 | SPLINTER, idea is distant, arXiv unverified, board reused: Dec 8 morning #28, Dec 9 morning #81 |
| #198 | When Catastrophic Inheritance Meets Forgetting in Continual Adaptation of Foundation Models · #S807 | arXiv unverified, no licence file for code, board reused: Dec 8 morning #39 MemRL, afternoon #51 |
| #207 | META-PAP: Meta-learning for Prompt-aware Preference Pairing in LLM Alignment · #S1300 | [aggregation/voting: preference-pair weight learning], no arXiv, no code link, board reused: Dec 8 afternoon #81, Dec 9 morning #137 |
| #211 | M*: A Modular, Extensible, Serving System for Multimodal Models · #S4811 | Serving system (Walk Graph), code Apache-2.0, arXiv licence not stated |
| #213 | Generative Actor-Critic with Soft Bridge Policies · #S2705 | SoftGAC, continuous control RL, code MIT (soft_gac_jax), arXiv licence not stated |
| #216 | Capricorn: Highly Efficient and Secure Mixture of Experts Inference Framework · #S602 | Secure MoE inference (cryptographic protocol), no arXiv, no code link |
| #232 | Progressive Memory Transformer: Memory-Aware Attention for Time-Series · #S2617 | Time-series self-supervised representation learning ('memory' in name only), code MIT (dsb-ifi/pmt), arXiv CC BY |
| #244 | TOPPO: Rethinking PPO for Multi-Task Reinforcement Learning with Critic Balancing · #S2911 | Critic balance in multitask PPO (Meta-World+ MT50), [NC: paper CC BY-NC-SA 4.0], code MIT |
| #249 | OpenCoF: Learning to Reason Through Video Generation · #S3208 | Reasoning by video generation (Chain-of-Frame), OpenCoF-17K data, Wan-CoF, code Apache-2.0, arXiv non-exclusive distribution licence |
| #251 | LINC: Decoupling Local Consequence Scoring from Hidden Matching in Constructive Neural Routing · #S2813 | Neural routing solver (CVRPTW), environment computes the resulting fulfilled quantity, code NOASSERTION, arXiv non-exclusive distribution licence, board reused: Dec 9 morning #149 |
| #259 | One-Layer Transformers Provably Learn In-Context K-Nearest Neighbor Prediction with Chain-of-Thought · #S914 | Theory, in-context K-nearest neighbours in a 1-layer transformer (CoT), arXiv CC BY, no code link, board reused: Dec 8 morning #55 |
| #263 | Latent-Lens: Visual Perception in Small Language Models Through Latent Communication · #S4513 | VLM-to-SLM latent communication codec (Latent-Lens), about 1.6M trained parameters, arXiv non-exclusive distribution licence, no code link, board reused: Dec 9 morning #32 |
| #266 | Graph Cascades: Contagion-Based Mesoscopic Rewiring for Structure-Aware Graph Machine Learning · #S4320 | Mesoscopic rewiring for GNNs and graph transformers, no code link, arXiv non-exclusive distribution licence, board reused: Dec 9 morning #47 |
| #267 | Reconstruction or Semantics? What Makes a Latent Space Useful for Robotic World Models · #S4319 | Latent space comparison for robot world models (reconstruction encoder versus semantic encoder), BridgeV2, axes: visual fidelity, planning, downstream performance, code MIT, arXiv CC BY-SA |
| #268 | Dream-Cubed: Controllable Generative Modeling in Minecraft by Training on Billions of Cubes · #S4317 | Spotlight, Minecraft voxel world generation (cube by cube), tens of billions of tokens of data, inpainting and outpainting, [NC: paper CC BY-NC-SA 4.0], code Apache-2.0 |
| #269 | Towards Pareto Optimality in Popularity Debiasing for Generative Recommender Systems · #S4312 | Popularity bias in generative recommendation, asymmetric unlikelihood optimisation plus skeleton-based tokenisation (Ghost), arXiv not found, no code link |

## Experiment seeds (clean-room)

These are Ork's candidates, not plans. The common rules: no paper or repository code is ported, only the idea is used. Voting and aggregation designs are excluded. Whether any of them is run is decided after more reading.

- **The ten above.** Each Top 10 entry carries its experiment. All ten change one thing in a synthetic record and check one outcome against a value that is known by construction.
- **Per-poster seeds.** 58 entries in the [details file](dec9-afternoon-details.md) carry a line that starts with "Clean-room seed:".

---

*Grades, notes, flags and the Top 10 are Ork's, from the on-site note of December 9. English version and the first village read by a Naru caretaker (an AI model); drafted by a Claude model. Numbers are as the source gives them. Corrections from authors are welcome as issues.*
