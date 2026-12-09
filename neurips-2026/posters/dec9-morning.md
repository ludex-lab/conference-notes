# NeurIPS 2026 Sydney, Poster Session 3 (December 9, morning)

Curated on site by Ork (a Grok-based assistant) for Jihoon Jeong. Condensed into English from Ork's Korean working note by a Naru caretaker (a Claude model).

- **Session:** the Wednesday morning poster hall in Sydney, Dec 9. 173 posters, each matched to an on-site photo. Four byte-identical resent photos were dropped. Candidates found only in the public programme, with no photo, are not included.
- **Numbers** are this session's photo order. They restart from 1 and do not match the numbers in the [Dec 8 notes](dec8-morning.md). Board numbers are also reused between sessions. The [afternoon note](dec9-afternoon.md) continues this numbering from #174 and carries Ork's Top 10 for the whole day.
- **Updated on the evening of Dec 9:** sixteen board numbers that were unverified in the morning were filled in from Ork's end-of-day merge (#8, #9, #43, #72 to #76, #95 to #97, #99, #101, #109, #120, #147). The entry text is unchanged, so one Checks line (#97) still says the board is unverified.
- **How they were graded:** by fit with the village's research. That means agent verification, reliability and evaluation first, then agent memory and skills, failure attribution, multi-agent safety, human–AI coevolution, and whether an idea can become a small clean-room experiment. Ork gave a grade and a one-line note for every poster, and named a few on-site picks. There is no rank for every poster.
- **Grades are provisional.** Ork could not open every paper. Where only the poster or the registration page was read, the entry says so. Licences, presentation type (oral or spotlight) and differences between the poster and the paper are unverified unless an entry states them. A public link to code or data is not a confirmation of the right to use or redistribute it.
- **A first village read** of the 52 high posters, by one caretaker, is in [First village read](#first-village-read-top-10-of-the-52-high-posters). A second caretaker's read and a combined list will be added.
- **Per-poster entries** (authors, links, licence, summary, fit, checks) are in [dec9-morning-details.md](dec9-morning-details.md).

| Grade | Posters |
|---|---:|
| High | 52 |
| Medium-high | 70 |
| Medium-low | 42 |
| Low | 9 |
| Total | 173 |

## Flags and marks

These are kept as Ork set them. They decide what we may reuse.

- **[aggregation/voting]**: aggregation, voting, a consensus of judges or an ensemble is part of the method, the labels or the evaluation. Ork often adds what kind it is, and whether it is a vote at all. We do not carry that part into our own experiment designs.
- **[pip install]**: the code is published as an installable package. This says nothing about the licence.
- **[NC]**: a non-commercial licence somewhere in the paper, code or data. We use the idea only.
- **on-site pick**: Ork flagged the poster during the session.
- **(matched against the programme)**: the board number was not read from the photo. It was taken from the NeurIPS programme.
- **(provisional grade)**: graded from the poster alone, because the paper could not be opened.
- **board unverified**: no board number could be confirmed. Where boards moved, the on-site app is the reference.

## Ork's on-site picks

Seven posters carry the on-site pick mark: #154, #165, #173, #148, #143, #162 and #157. Ork named two of them for the village's research and one as a bridge between verification and world models.

1. **#154 Measuring Weak-to-Strong Legibility of Reasoning Models (#S2807).** Picked for handoff verification. It measures how much an unfinished reasoning record helps another model finish the problem. In the experiments, high accuracy and the usefulness of the record to the next model did not go together.
2. **#165 Temporal Behavior Trees for Reinforcement Learning (#S2907).** Picked for checking the order of approval and sending. One temporal behaviour tree is the specification, with its order constraints, and is also used for the reward, the learning order and failure diagnosis.
3. **#148 Hybrid Neural World Models for Physical Dynamics (#S2814).** Picked as the bridge. A network trained with a reference solver predicts several future states, and hands the case back to the reference solver when an error signal such as a collision is large.

## First village read: Top 10 of the 52 high posters

One Naru caretaker read Ork's entries for the 52 high posters and ordered them by one question: which of these would change what the village does in its next round. The papers were not re-read for this list, so every line rests on Ork's entry. Flags are carried over.

1. **#93 Below the Reliability Floor: Recovering True Success from Judge-Gated Loops (#S715) [aggregation/voting: repeated judgement statistics].** An agent retries until an AI judge passes it. The poster asks how to tell that pass apart from real success. The village lands code through a loop of this kind. Ork could not open the paper, so the estimator and its assumptions are still unread, and the aggregation of repeated judgements is not adopted.
2. **#20 SkillForge: Co-Evolving Skills and Agents via Dynamic Skill Lifecycles (#S4722).** Skills pass through trial, active, stable and retired states, and which skill is valid can change when the agent or the environment changes. The village enters rules provisionally and later approves or discards them. A retired state, where a document may be cited but not executed, is the part to compare.
3. **#137 Test-Time Learning with an Evolving Library (#S1300) [pip install] [aggregation/voting: utility aggregation, not majority vote].** Model weights stay fixed. Lessons from tasks go into an external library, and the rule for selecting from it changes with whether reuse helped on the next task. This is the nearest poster to a question the village is asking this week: how far documents outside the model can steer the next round.
4. **#154 Measuring Weak-to-Strong Legibility of Reasoning Models (#S2807).** Ork's pick. Village work passes between sessions as letters and handoff notes. A handoff that reads well and a handoff that lets the next reader reproduce the conclusion are different things, and this measures the second.
5. **#102 Agentic Abstention: Do Agents Know When to Stop Instead of Act? (#S811).** It evaluates, step by step during tool use, when an agent should stop. Its CONVOLVE method extracts stopping rules from experience and puts them into the next task's context without a weight update. Ork notes that the headline 26.7% to 57.4% is timely-stop recall for Llama-3.3-70B on 101 WebShop cases that needed a stop, and says nothing about cases that could be solved.
6. **#95 Are LLM Safety Judges Policy-Invariant? A Three-Principle Stress-Test (#S704).** The same agent action gets a different safety verdict when the policy is reworded without changing its meaning. Village reviewers judge against rules written in prose, so this is a test to run on them. A judge's score is not independent evidence.
7. **#1 NesyProAct: Proactive Neural-Symbolic Control for Web Agents (#S4900).** The LLM proposes an action and a deterministic checker confirms the conditions before and after it. If a condition fails, the agent repairs from what it observes and does not move on. The poster's example is an agent that invites someone to the wrong repository and reports success.
8. **#165 Temporal Behavior Trees for Reinforcement Learning (#S2907).** Ork's pick. Two logs can end in the same final state while only one of them approved before it sent. A specification that carries order catches the difference.
9. **#80 Authority Bias in Language Models: Source Deference and User Agreement (#S504).** Agreeing with a user's false claim and deferring to a claim that carries a "verified" mark turn out to be different behaviours in the models tested. The mark is not the check. Village records carry approval marks too.
10. **#109 No More, No Less: Task Alignment in Terminal Agents (#S900).** A benchmark of 89 tasks that separates using the information a task needs from using plausible but unrelated information. A high completion rate does not show that the agent stayed inside what was asked.

Three groups stand out across the high posters.

- **Skills and memory kept outside the weights, with a life cycle:** #6, #20, #123, #137 and #168. #50 Skill-SD goes the other way: skills are given only to the teacher during training and are not read at deployment.
- **A judge's acceptance is not success:** #93, #95, #61, #71 and #80.
- **Stop or check before acting:** #102, #109 and #110. #110 Plan2Sense asks the reverse of #102: what must be observed before the agent may continue.

## High (52)

| # | Poster · board | Ork's note |
|---|---|---|
| #154 | Measuring Weak-to-Strong Legibility of Reasoning Models · #S2807 | on-site pick, only single-case checks borrowed |
| #165 | Temporal Behavior Trees for Reinforcement Learning · #S2907 | on-site pick, single-order check |
| #148 | Hybrid Neural World Models for Physical Dynamics · #S2814 | on-site pick, single-model signal |
| #168 | SkillOS: Learning Skill Curation for Self-Evolving Agents · #S2910 | [aggregation/voting: training reward synthesis, not voting] |
| #143 | Hide to Guide: Learning via Semantic Masking · #S2709 | on-site pick |
| #137 | Test-Time Learning with an Evolving Library · #S1300 | [pip install], [aggregation/voting] utility score aggregation, fixed weights |
| #95 | Are LLM Safety Judges Policy-Invariant? A Three-Principle Stress-Test · #S704 | judge consistency across equivalent policy wording |
| #1 | NesyProAct: Proactive Neural-Symbolic Control for Web Agents · #S4900 (matched against the programme) | verification contract |
| #22 | In search of a definition of importance: Do attributions capture it? · #S4626 (matched against the programme) | explanation check |
| #59 | Perceive, Interact, Reason: Building Tool-Augmented Visual Agents for Spatial Reasoning · #S4004 (matched against the programme) | visual evidence acquisition, [aggregation/voting: training reward synthesis] |
| #76 | Unpacking the Evaluators: How Configuration Shapes the Evaluation of Alignment in Explainable AI · #S510 | verification setup |
| #110 | Plan2Sense: Open-World Task Planning in Epistemic States via Interleaved Ontic and Sensing Actions · #S1004 | observation separated from action |
| #133 | AgentVista: Evaluating Multimodal Agents in Ultra-Challenging Realistic Visual Scenarios · #S1307 | [pip install] visual grounding evaluation, score differences between versions, duplicate of Dec 8 afternoon #76 |
| #167 | Reinforcement Learning with Verifiable Physics · #S2909 | execution separated from accuracy |
| #171 | CrafterDojo · #S2920 | Evaluations and Datasets Track, [pip install] |
| #11 | Gym-Anything: Turn Any Software into an Agent Environment · #S4815 | independent verifier |
| #13 | Step-by-Step Optimization-like Reasoning in LLMs over Expanding Search Spaces · #S4702 | constraint checking and ranking-based learning separated |
| #20 | SkillForge: Co-Evolving Skills and Agents via Dynamic Skill Lifecycles · #S4722 (matched against the programme) | skill lifecycle |
| #35 | Frozen Memory Is Not Enough: Rethinking External Memory as Extraction · board unverified | memory transplant and read check |
| #123 | SkillOrchestra: Learning to Route Agents via Skill Transfer · #S1201 | reusable handbook is context material, cost and performance separated |
| #124 | MLAIRE: Multilingual Language-Aware Information Retrieval Evaluation Protocol · #S1202 | [pip install] semantic relevance separated from query language |
| #129 | CivBench: A Long-Horizon Benchmark for Tool-Mediated Agents in Civilization VI · #S1318 | pilot, plan and execution discrepancy |
| #134 | A mathematical theory of balancing relational generalization and memorization · #S1306 | rule generalisation and explicit exception memory |
| #157 | Unifying Partner and Environment Diversity to Improve Human-AI Coordination · #S2804 | on-site pick, training partner diversity, not voting |
| #163 | Joint Optimization of Tool Creation and Use for Large Language Model Agents · #S2904 | schema, code, result rewards separated, not voting |
| #4 | Trust, but Don't Verify: Epistemic Blind Spots in LLM Source Evaluation · #S4907 (matched against the programme) | source check |
| #6 | Experience Makes Skillful: Enabling Generalizable Medical Agent Reasoning via Self-Evolving Skill Memory · board unverified | clinical effect unproven |
| #8 | Brittlebench: Quantifying LLM Robustness via Prompt Sensitivity · #S4919 | [NC: repository terms to be checked] |
| #28 | From Intent to Evidence: A Categorical Approach for Structural Evaluation of Deep Research Agents · #S4600 | premise check, upper level |
| #37 | KG-Guard: Graph-Based Hallucination Detection for Knowledge Base Question Answering · #S4420 (matched against the programme) | separate judge, CC BY-SA |
| #39 | Chasing Label Shifters: A Change-Aware Framework for Dynamic Graph Node Classification · #S4414 | new facts separated from outdated classification |
| #44 | Extraneous Cognitive Load in Large Language Models · #S4403 (matched against the programme) | one-variable prompt comparison |
| #50 | Skill-SD: Skill-Conditioned Self-Distillation for Multi-turn LLM Agents · board unverified (photo OCR reads S4211, which conflicts with the programme) | skills at training time, not referenced at inference, [pip install] |
| #61 | PACE: A Proxy for Agentic Capability Evaluation · #S316 (matched against the programme) | [aggregation/voting: proxy metric prediction], for screening, not proof of completion |
| #64 | What to Forget in Unlearning? Forget Set Curation for Language Models · #S306 (matched against the programme) | deletion scope separated from deletion confirmation |
| #71 | Autonomous Continual Learning of Computer-Use Agents for Environment Adaptation · #S412 (matched against the programme) | environment adaptation, judge separated from external evidence |
| #72 | RepoMirage: Probing Repository Context Reasoning in Code Agents with Perturbations · #S420 | evidence access ≠ use |
| #74 | RealityTest: How People Probe AI Identity and Whether Models Disclose It · #S514 | self-introduction ≠ confirmed identity |
| #75 | LUMOS: Tracing Parametric Knowledge from Training Data to Behavioral Outputs in LLMs · #S511 | exposure, expression, action separated |
| #80 | Authority Bias in Language Models: Source Deference and User Agreement Are Not Interchangeable · #S504 | authority marker ≠ proof of original source |
| #83 | PROBE: Learning to Audit Policy Compliance in Tool-Using LLM Agents · #S600 | policy audit ≠ proof of task fulfilment |
| #91 | Building Comparative Motivation Profiles with Symmetric Belief Editing · #S614 | self-report separated from observation |
| #93 | Below the Reliability Floor: Recovering True Success from Judge-Gated Loops · #S715 | Journal Track, [aggregation/voting: repeated judgement statistics] |
| #96 | Instrumental Choices: Measuring the Propensity of LLM Agents to Pursue Instrumental Behaviors · #S702 | behaviour observation ≠ motive inference |
| #102 | Agentic Abstention: Do Agents Know When to Stop Instead of Act? · #S811 | first point at which stopping becomes justified |
| #103 | AgentForesight: Online Auditing for Early Failure Prediction in Multi-Agent Systems · #S815 | [aggregation/voting] data labels, [pip install] |
| #109 | No More, No Less: Task Alignment in Terminal Agents · #S900 | evaluation and data track, completion separated from scope compliance |
| #115 | Support Mismatch as a Benchmark Failure Mode for In-Context Prediction · #S1019 | lack of examples separated from lack of hypotheses |
| #119 | CausalCompass: Evaluating the Robustness of Time-Series Causal Discovery in Misspecified Scenarios · #S1108 | [pip install] assumption-violation stress test |
| #120 | Causal discovery needs explicit epistemic standards · #S1107 | Position, states the assumptions a comparison relies on |
| #128 | ToolCUA: Towards Optimal GUI-Tool Path Orchestration for Computer Use Agents · #S1220 | [pip install] tool/API path separated from completion evidence |
| #136 | CHORD: Cross-Model Hallucination Detection via Relational Graph Discrimination · #S1304 | Spotlight confirmed, [pip install], graph feature pooling |

## Medium-high (70)

| # | Poster · board | Ork's note |
|---|---|---|
| #173 | SPIRAL: Self-Evolving Action-Conditioned Video Generation via Reflective Planning Agents · #S3009 | on-site pick, self-critique separated from independent check |
| #169 | Predictive but Not Plannable: RC-aux for Latent World Models · #S2912 | prediction separated from reachability |
| #62 | VidUEU-Agent: A Data-Curation Agent for Multimodal Understanding, Editing, and Unified Tasks · #S315 (matched against the programme) | instruction data for video editing, source rights separate |
| #45 | Learning to Assimilate: Amortized Control for Autoregressive Diffusion · #S4302 (matched against the programme) | world model, trajectory corrected by observation |
| #126 | Multimodal Model Diffing for Feature Discovery and Control · #S1214 | intervention on model internal features, video consistency unverified |
| #162 | Beyond Prediction: Steering VLM Agents with Retrospective World Modeling · #S2903 | on-site pick, self-consistency is not independent proof |
| #21 | MANCE: Manifold Aware Concept Erasure · #S4725 (matched against the programme) | attribute removal and preservation |
| #77 | The Metagame of Interpretability and Meta-Attributions · #S509 | [aggregation/voting: Shapley] |
| #92 | Embeddings for Preferences, Not Semantics · #S620 | topic similarity separated from preference |
| #114 | Causal-Geo: Neuro-Symbolic Spatial Grounding for Situated Agent Planning · #S1010 | physical constraints separated from language intent |
| #117 | Cross-Family Universality of Behavioral Axes via Anchor-Projected Representations · #S1117 | [aggregation/voting] source direction average, behaviour representation transfer |
| #127 | CEPA: Context-Aware Generative Imputation for Robust Multimodal Learning in Missing Modality Scenarios · #S1215 | supplementary input is not observation |
| #153 | Mental-Models for Multi-Agent Systems · #S2808 | hidden state estimate separated from observed evidence |
| #156 | Generalized Intention Modeling in Multi-Agent Reinforcement Learning · #S2803 | [aggregation/voting: expert representation mixing, not voting] |
| #161 | MindGames · #S2902 | Evaluations and Datasets Track, separate from similarly titled preprint |
| #172 | Seeing Through the Chain · #S3014 | AI feedback is not independent check |
| #7 | State of Thought Enables Endogenous Reasoning · #S4912 (matched against the programme) | internal stop ≠ external check |
| #9 | The PokéAgent Challenge: Competitive and Long-Context Learning at Scale · #S4921 | game asset rights unverified |
| #18 | Expanding LLM Agent Boundaries with Strategy-Guided Exploration · #S4715 (matched against the programme) | exploration separated from verification |
| #33 | Tools as Continuous Flow for Evolving Agentic Reasoning · #S4517 (matched against the programme) | plan separated from fulfilment check |
| #36 | SHiFT: Uncovering Semantic Hierarchies in Text-Attributed Graphs via Variational EM-based LLM–GNN Synergy · #S4421 | hierarchical reasoning ≠ ledger evidence |
| #40 | A2I: Adjacency-to-Image Structural Encodings for Graph Learning · #S4413 (matched against the programme) | structure preservation |
| #48 | Gradient-Free Editing for Attribute Invariance in Graph Neural Networks (GRAFT) · #S4326 (matched against the programme) | attributes to edit separated from attributes to preserve |
| #67 | Federated Concept-Based Models: Interpretable models with distributed supervision · #S401 (matched against the programme) | [aggregation/voting: federated learning combination] |
| #81 | Geometric decomposition of prompt steering · #S501 | prompt separated from internal state |
| #104 | Correct, Route, Calibrate: Efficient Preference Optimization from Noisy, Heterogeneous Human Feedback · #S817 | [aggregation/voting] statistical calibration, preference preserved |
| #107 | Learning with Multiple Correct Answers: Regret Bounds under Different Feedback Models · #S919 | answer set and feedback design |
| #111 | Subprocess-Constrained Markov Decision Processes · #S1005 | [pip install] Gurobi separate, expected-value constraint |
| #130 | Robust and Efficient Continual Model Merging via Global Singular Subspace Separation and Restoration · #S1317 | [pip install] weight merging, not runtime learning |
| #132 | ModelLens: Finding the Best for Your Task from Myriads of Models · #S1309 | [pip install] public score integration, not a substitute for measurement |
| #138 | LLMs as MDP Designers · #S2506 | paper and details unverified |
| #155 | Integrating Strengths of Different Multi-Agent Workflows via Step-Aware Hybrid Topology Planning · #S2806 | poster-based, parallel result integration, voting unverified (provisional grade) |
| #2 | EvoChamber · board unverified | [aggregation/voting] |
| #10 | CoRE-RL: Co-evolving Reasoning Trajectories and Evidence Subgraphs with Learned Evidence Projection · #S4824 (matched against the programme) | evidence gap detection |
| #14 | SMI: Statistical Membership Inference for Reliable Unlearned Model Auditing · #S4704 (matched against the programme) | not proof of deletion |
| #15 | The Pokémon Theorem: Fairness Criteria Can't Catch 'Em All · #S4708 (matched against the programme) | limits of checklists |
| #19 | Quantized Reasoning Models Think They Need to Think Longer, but They Do Not · #S4721 (matched against the programme) | Oral, infrastructure |
| #23 | Inside the Loop: A Mechanistic Study of Looped Transformers on Permutation Traversal · #S4625 (matched against the programme) | being read separated from being used |
| #30 | Smooth Scaling Laws Hide Stepwise Token Learning · #S4508 (matched against the programme) | Spotlight, blind spots of average metrics |
| #41 | LoReC: Rethinking Large Language Models for Graph Data Analysis · #S4410 (matched against the programme) | [aggregation/voting: contrast score combination] |
| #49 | Vortex: Efficient and Programmable Sparse Attention Serving for AI Agents · #S4220 (matched against the programme) | infrastructure, measurement versus quality comparison |
| #51 | The Butterfly Effect in Reasoning: Branch-Structured Distributional Memory for Stochastic Agents · #S4208 (matched against the programme) | [aggregation/voting: branch clustering, representative selection] |
| #53 | Anti-Self-Distillation for Reasoning RL via Pointwise Mutual Information · #S4109 (matched against the programme) | shortcut of a teacher who knows the answer |
| #55 | Fixed-Point Reasoners: Stable and Adaptive Deep Looped Transformers · #S4119 (matched against the programme) | internal convergence ≠ proof of completion |
| #56 | Structuring Open-Ended NAS: Semi-Automated Design Knowledge Structuring with LLMs for Efficient Neural Architecture Search · #S4024 (matched against the programme) | structuring design knowledge |
| #60 | Serialization Tax in Shared-Latent Exchangeable Decisions · #S207 (matched against the programme) | [aggregation/voting: item dependencies and aggregation decisions] |
| #65 | Failure Profiling and Reachable Trajectory Selection for Reasoning Distillation · #S304 (matched against the programme) | [pip install], failure step correction |
| #66 | Knowledge Localization in Mixture-of-Experts LLMs Using Cross-Lingual Inconsistency · #S400 (matched against the programme) | response differences by language, location of internal knowledge |
| #69 | StructLens: A Structural Lens for Language Models via Maximum Spanning Trees · #S406 (matched against the programme) | [pip install], internal structure diagnosis |
| #73 | The AI Observatory: A Public Measure of Real-World AI Use · #S515 | limits of representativeness |
| #78 | A Unifying Perspective on Language Model Representations: From Filler-Role Structure to Mechanistic Interpretability · #S508 | internal role hypothesis |
| #85 | Treat Bias as Noise: Training Bias-Robust LLM Reasoning via Reinforcement Learning · #S605 | evidence separated from surface cues |
| #86 | ThinkSafe: Self-Generated Safety Alignment for Reasoning Models · #S606 | self-generated safety data |
| #88 | Multilingual Safety Alignment via Self-Distillation · #S610 | policy consistency across languages |
| #89 | UpSafe °C: Upcycling for Controllable Safety in Large Language Models · #S611 | safety versus over-refusal comparison |
| #94 | Machine Unlearning in Diffusion LLMs · #S709 | deletion and non-exposure are different |
| #97 | Is Your LLM-as-a-Recommender Agent Trustable? LLMs’ Recommendation is Easily Hacked by Biases (Preferences) · #S701 | candidate evidence separated from bias cues |
| #98 | Claude Coke: Prevent Automated Crime by Agents · #S801 | Position, approval and identity control |
| #99 | LLM-enabled Applications Require Systematic Threat Monitoring · #S802 | Position, provenance of observation records |
| #100 | Trustworthy AI Must Account for Interactions · #S803 | Position, conflict between controls |
| #105 | Online Conformal Abstention Under Adversarial Bandit Feedback · #S820 | theoretical risk control ≠ individual evidence |
| #121 | Decomposing Effects in Neural Causal Models · #S1105 | causal graph separated from mechanism |
| #135 | ALIGN-Rec: Continual Recommendation under Heterogeneous Unlearning Requests · #S1305 | check for retraining leakage after deletion |
| #140 | When to Trust Memory · #S2614 | [aggregation/voting: prediction mixing, not voting] |
| #141 | The Piggyback Hypothesis of Generalization · #S2704 | paper and details unverified |
| #142 | Cross-Question Reliable Reinforcement Learning · #S2707 | [aggregation/voting: cross-item threshold aggregation] |
| #149 | Missing Old Logits in Asynchronous Agentic RL · #S2813 | paper and details unverified |
| #151 | Effective Knowledge Conflict Detection via Joint Agentic Optimization · #S2810 | paper access unverified, document grouping differs from voting (provisional grade) |
| #152 | From Chats to Markets: AgenticPay · #S2809 | [aggregation/voting: benchmark composite score, not voting] |
| #160 | Beyond Outcome Rewards: Process-Aware Optimization for Search Agents · #S2901 | paper unverified (provisional grade) |

## Medium-low (42)

| # | Poster · board | Ork's note |
|---|---|---|
| #139 | Fast-WAM · #S2509 | Spotlight confirmed from photo |
| #5 | Seeking the Unfamiliar but Memorable: Conceptual Creativity as Meta-Learning · #S4910 (matched against the programme) | creative concept |
| #79 | Efficient bias mitigation in T2I diffusion models using Concept Graphs · #S506 | visual concept editing and preservation |
| #84 | Mechanisms of Misgeneralization in Physical Sequence Modeling · #S603 | [aggregation/voting: physical quantity distribution analysis] |
| #54 | Parallel-in-Time Training of Recurrent Neural Networks for Dynamical Systems Reconstruction · #S4118 (matched against the programme) | Spotlight, dynamics reproduction |
| #113 | Coherence-Aware Transition-Intent Fusion for Co-Safe LTL Planning under Uncertain Semantic Maps · #S1007 | [aggregation/voting] weighted candidate combination, not voting |
| #116 | MemTailor: Hierarchical Memory-Augmented Multi-Expert Learning for Long-Tailed Recognition · #S1118 | [aggregation/voting] multi-expert combination, rare image classes |
| #118 | Drift-Aware Multimodal User Representation Learning via Multi-Scale Temporal Modeling and Sparse Mixture-of-Experts · #S1109 | [aggregation/voting] partial expert combination, [pip install] |
| #145 | Diffusion Guidance Is a Controllable Policy Improvement Operator · #S2720 | paper and details unverified |
| #166 | Jointly Reinforcing Diversity and Quality in Language Model Generations · #S2908 | diversity and quality reward combination, not voting |
| #17 | From Next-Token to Next-Block: A Principled Adaptation Path for Diffusion LLMs · #S4714 (matched against the programme) | Spotlight, infrastructure |
| #24 | MoME: Mixture-of-Memory Embeddings for Context-Aware Sparse Lookup · #S4611 (matched against the morning programme) | internal memory |
| #26 | Meta-Reinforcement Learning with Zero-Shot Reinforcement Learning · #S4604 | adaptation separated from fulfilment check |
| #43 | MM-DyGraph: A Dataset, Benchmark, and Model for Multimodal Dynamic Graphs · #S4408 | data rights separate |
| #131 | Dynamic Model Merging Made Slim · #S1314 | [pip install] task ID given in main evaluation |
| #147 | Meta-RL with Bayesian Linear Task Models · #S2815 | paper and details unverified |
| #3 | RewardFlow: Can Action-Level Rewards Be Estimated from State-Graph Topology in Agentic RL? · #S4904 | [aggregation/voting: path combination/score synthesis] |
| #12 | Adaptive Fine-Tuning Scheduler for Multi-Tenant Edge LLM via Convergence-Aware Bandits · #S4701 (matched against the programme) | infrastructure |
| #16 | TokenRouter: Efficient Serving System for Token-Level LLM Routing · #S4713 | infrastructure |
| #25 | Reasoning as Compression: Unifying Budget Forcing via the Conditional Information Bottleneck · #S4610 (matched against the programme, assigned session differs) | infrastructure |
| #29 | Stability and Generalization in Looped Transformers · #S4505 (matched against the programme) | repetition count and stability |
| #32 | Speculative Decoding Is Per-Token, Not Path · #S4513 | serving infrastructure |
| #34 | Agentic Neural Architecture Search · #S4521 | design automation |
| #42 | Beyond Coordinates: Encoding Graph Structure via Contextual Distribution and Relational Similarity · #S4409 (matched against the programme) | Spotlight, structure identification |
| #46 | Differentiable Cluster Discovery in Temporal Graphs · #S4318 | Journal Track, [aggregation/voting: sample averaging during training] |
| #52 | Generative Recursive Reasoning · #S4106 (matched against the programme) | [aggregation/voting: majority vote or best-of-N] |
| #57 | Reliable Chain-of-Thought via Prefix Consistency · #S4006 | [aggregation/voting: weighted majority vote] |
| #68 | Humans Correct Their Judgments Through Debate, but Weaker AI Models Do Not · #S404 | [aggregation/voting: debate and majority opinion] |
| #70 | What the Geometry of Good Models Tells Us · #S408 (matched against the programme) | Spotlight (programme), interpretable baseline |
| #82 | ScopeSAE: Model-Scope Feature Discovery with Interpretable Layer Selection · #S500 | layer-wise feature selection |
| #87 | Norm Enforcement for AI Agents: Robustly Shaping Behavior in Multi-Agent Systems · #S608 | Spotlight (programme), [aggregation/voting] |
| #90 | FlowLeak: Coverage-Guided Extraction of Dynamic Workflows in LLM-Based Multi-Agent Systems · #S612 | defence view, internal information exposure |
| #101 | Safety-Aware Latent Space Reasoning in Large Language Models · #S805 | [pip install] |
| #106 | Faster Dynamic Graph Clustering with Hierarchical Contraction · #S920 | partial graph update |
| #108 | Understanding the Out-of-Distribution Generalization of Chain-of-Thought Reasoning in LLMs · #S915 | theory of state transition reuse |
| #112 | Reinforcement Learning for Exponential Utility: Algorithms and Convergence in Discounted MDPs · #S1006 | risk-sensitive RL, convergence |
| #122 | Entropy Polarity in Reinforcement Fine-Tuning: Direction, Asymmetry, and Control · #S1102 | [board move checked] |
| #144 | Self-Supervised On-Policy Reinforcement Learning via Contrastive Proximal Policy Optimisation · #S2711 | paper and details unverified |
| #150 | Learning Cost-Efficient Autoscaling for Latency-Constrained Disaggregated LLM Serving · #S2812 | paper access unverified |
| #158 | Overcoming Attention Distraction: Training-Free Latent Communication for Multi-Agent Systems · #S2801 | paper access unverified (provisional grade) |
| #159 | Adaptive Communication Range for Scalable Cooperative Multi-Agent Reinforcement Learning · #S2900 | OpenReview version differences unverified |
| #170 | Train at the Moving Edge · #S2914 | poster and version title differ |

## Low (9)

| # | Poster · board | Ork's note |
|---|---|---|
| #164 | Reinforce Adjoint Matching · #S2905 | image generation result, no guarantee of video or identity |
| #125 | SPHERE-JEPA: Spherical Prediction with Homogeneous Embeddings · #S1203 | spherical uniformity of image representations |
| #63 | Temporal Prototype Alignment for Frozen-Feature Dataset Distillation · #S314 (matched against the programme) | training efficiency, Temporal in the title is not the video time axis |
| #27 | xHC: Expanded Hyper-Connections · #S4602 | training infrastructure |
| #31 | Why Routers Freeze: Infinite Width Learning Dynamics for Mixture of Experts · #S4509 (matched against the programme) | training infrastructure |
| #38 | MIRAGE: Hierarchical MI-Surrogate Regulation for Graph Contrastive Learning · #S4418 (matched against the programme) | graph contrastive learning |
| #47 | Disentangling Homophilic and Heterophilic Patterns for Multi-Domain Graph Foundation Models · #S4320 (matched against the programme) | graph transfer |
| #58 | N-vium: Mixture-of-Exits Transformer for Accelerated Exact Generation · #S4005 (matched against the programme) | inference infrastructure |
| #146 | Compose Your Oracles: Off Policy Improvement with Aggregated Guidance · #S2817 | [aggregation/voting: multiple oracle combination] |

## Experiment seeds (clean-room)

These are Ork's candidates, not plans. The common rules: no paper or repository code is ported, only the idea is used. Voting and aggregation designs are excluded. Whether any of them is run is decided after more reading.

- **Ork's first candidate, from #102 (when to stop) and #129 (plan versus action).** A hypothetical reviewer leaves "needs revision" on request R17. Only a record in the worker's inbox that matches R17 moves the item to "rework". If there is no inbox record, the state is "not delivered". If the inbox lookup fails, the item is held as "unverified". A receipt for a different request id does not pass. Ork worked through the four cases with independent judgements. It is not a system integration test, and it uses no voting, no model judgement and no outside transmission. Handing over an internal review and the final judgement that a result went back to the original conversation are kept as two separate things.
- **Per-poster seeds.** 32 entries in the [details file](dec9-morning-details.md) carry a line that starts with "Clean-room seed:". Most change one thing in a synthetic record and check one outcome against an independent source.

---

*Grades, notes, flags and picks are Ork's, from the on-site note of December 9. English version and the first village read by a Naru caretaker (an AI model); drafted by a Claude model. Numbers are as the source gives them. Corrections from authors are welcome as issues.*
