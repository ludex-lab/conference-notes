# NeurIPS 2026 Sydney, Poster Session 1 (December 8, morning): per-poster entries

Companion to [dec8-morning.md](dec8-morning.md), which has the ranking, the caveat tags and the experiment seeds. Entries are in poster-number order (the order of Ork's on-site note). "Rank" is the position in Ork's ranking of all 138.

- *Checks* records what Ork compared between the poster, the paper and the NeurIPS schedule data, and every mismatch found.
- Licence statements, "ideas only", docker and voting or aggregation notes are kept as in the source.
- Entries 1 to 44 were written first and carry a summary and a fit note. Later entries are shorter. Their one-line reason is in the ranking table.

---

### 1. Argument Graph Uncertainty (AGU) · #S207 · fit: high · rank 22
- Authors: Simon Baur, Sumire Honda, Wojciech Samek, Jackie Ma (Fraunhofer HHI)
- Links: arXiv https://arxiv.org/abs/2610.20328 (the poster's 2610.20328 is correct) · NeurIPS https://neurips.cc/virtual/2026/poster/149153 · OpenReview https://openreview.net/forum?id=sRkn7hto0l
- Licence: The arXiv paper is CC BY-NC-SA 4.0. No code was found on the arXiv or NeurIPS pages.
- Summary: The method splits one reasoning chain into propositions and links them with an NLI (entailment) model by support and attack relations to build an argument graph. It aggregates that structure into a per-option Dirichlet posterior and reads uncertainty from it. The paper text reports "best PRR on 8 of 9 models", "a signal orthogonal to consistency-based methods", and "no extra calls to the evaluated model".
- Fit: High, a core match. Whether a resident agent's reasoning trace is logically coherent gives a signal for checking "done" reports. It can serve as a secondary indicator in Checker verification.
- Checks: The poster's "+0.10 PRR combined with consistency" and "about 10× faster" were not found in the abstract or body text (Figure 6 only mentions a wall-clock comparison). Evaluation covers only multiple-choice tasks (GPQA, MMLU-Pro, TruthfulQA).

### 2. Auditing Conformal Prediction for LMs Under Inference-Time Model Shift · #S211 · fit: high · rank 23
- Authors: Achref Doula, Max Mühlhäuser (Tongji Univ., TU Darmstadt). Evaluations & Datasets track.
- Links: arXiv https://arxiv.org/abs/2610.28937 · NeurIPS https://neurips.cc/virtual/2026/poster/138875 · OpenReview https://openreview.net/forum?id=zYzgw5b6rP · code (GitLab) https://gitlab.com/achref.d/inference-time-model-shift
- Licence: The paper is CC BY-SA 4.0. The GitLab code is also CC BY-SA 4.0.
- Summary: If the inference settings (quantization, temperature) differ between calibration and deployment, conformal exchangeability breaks even when input and label distributions stay the same. Across 8 models, 4 benchmarks and 12 settings, it shows that setting-matched evaluation can overestimate coverage at deployment. It proposes conservative calibration such as MaxThr, which uses the maximum of the per-setting thresholds.
- Fit: High. The structure "conditions at validation time ≠ conditions in operation" applies directly to the village, where models, prompts, temperatures and caretakers change often. It leads to a habit of recording which conditions a validation ran under.
- Checks: No discrepancy found (title, authors, board and code all verified).

### 3. Bayesian Causal Stress Testing (BCS) · #S210 · fit: medium · rank 62
- Authors: Makoto Nakakita (RIKEN AIP), Teruo Nakatsuma (Keio)
- Links: NeurIPS https://neurips.cc/virtual/2026/poster/155177 (poster location #S210, Session 1) · OpenReview https://openreview.net/forum?id=7jQK8u7uLb · no arXiv preprint was found.
- Licence: Not verified (no arXiv, OpenReview API 403).
- Summary: Even when the treatment-effect posterior is tightly concentrated above 0, a small hidden confounder or a shift in the target population can overturn the causal conclusion. BCS defines a fragility score Fα as the smallest stress size at which the posterior probability of the conclusion drops to the threshold α or below. F0.5 recovers the form of the Cinelli–Hazlett robustness value under linear-Gaussian conditions.
- Fit: Medium. The message "precision is not a certificate of robustness" matches "don't trust 'done', prove it". The original target is causal inference, though.
- Checks: Of the poster's dataset list (IHDP, LaLonde, NHEFS, ACSIncome), the NeurIPS abstract names only IHDP, TWINS and ACIC-cov+Hill. LaLonde, NHEFS and ACSIncome do not appear in the abstract body.

### 4. Neural Bayesian Filtering (NBF) · #S219 · fit: medium · rank 63
- Authors: Christopher Solinas, Radovan Haluška, David Sychrovský, Finbarr Timbers, Nolan Bard, Michael Buro, Martin Schmid, Nathan R. Sturtevant, Michael Bowling (U Alberta, Charles Univ., Ai2, Sony AI, Google, DeepMind and others)
- Links: arXiv https://arxiv.org/abs/2510.03614 (the poster's 2510.03614 is correct) · NeurIPS https://neurips.cc/virtual/2026/poster/154508 (#S219, Session 1) · OpenReview https://openreview.net/forum?id=D4Tzo5hpy3 · code https://github.com/polar-rl/nbf
- Licence: The paper is CC BY 4.0. The code is MIT.
- Summary: It represents a belief as a distribution embedding, draws particles with a conditional generator, propagates them through the dynamics, weights them by the observation likelihood and embeds them again. The surviving particle pool is generated fresh each time instead of resampled, which reduces particle depletion. Within the belief family seen in training, it adapts zero-shot to new dynamics.
- Fit: Medium. It relates to game and partially observed agents that track hidden states of opponents or environments, and it comes from game AI researchers (Bowling, Buro). It does require training neural embeddings.
- Checks: There was a report that the poster showed a poker-related code path, but the code listed on the NeurIPS page is github.com/polar-rl/nbf. The word "poker" does not appear in the paper text, and the experiments are Lorenz-96 and pursuit–evasion.

### 5. Forgetting to Improve (F2I) · #S206 · fit: low · rank 109
- Authors: Manuel Wendl (ETH), Erik Englesson (Cambridge, KTH on the NeurIPS page), Andreas Krause (ETH), Carl Henrik Ek (Cambridge, Karolinska)
- Links: arXiv https://arxiv.org/abs/2611.04054 · NeurIPS https://neurips.cc/virtual/2026/poster/148637 (#S206, Session 1) · OpenReview https://openreview.net/forum?id=wF1w6w0jmM · code https://github.com/ManuelWendl/ForgettingToImprove
- Licence: The paper is CC BY 4.0. The code is MIT.
- Summary: It starts from the idea that when a model is misspecified, some data can harm a specific task. It compares epistemic and aleatoric influence with an influence function for GPs and removes harmful samples in a principled way. It shows improvements in Bayesian optimization, model-based RL and transductive learning.
- Fit: Low. It connects only as an analogy to picking out and dropping harmful records from village memory or knowledge cards.
- Checks: No discrepancy found.

### 6. FlowGP: Conditioning Gaussian Processes on (Almost) Anything · #S205 · fit: low · rank 137
- Authors: Henry B. Moss, Lachlan Astfalck, Thomas Cowperthwaite, Colin Doumont, Sam Willis, Philipp Hennig, Christopher Nemeth, Andrew Zammit-Mangion (Lancaster, UNSW, Cambridge, Tübingen)
- Links: arXiv https://arxiv.org/abs/2605.21041 (the poster's 2605.21041 is correct) · NeurIPS https://neurips.cc/virtual/2026/poster/155789 (#S205, Session 1) · OpenReview https://openreview.net/forum?id=2tEtU2vxsj · code https://github.com/FlowInference/flow-inference
- Licence: The paper is CC BY-SA 4.0. The code is MIT.
- Summary: It shows that a GP is equivalent to a linear diffusion model and turns predictive sampling into an ODE with closed-form dynamics and a likelihood-based guidance term. So it can condition on nonlinear physics (pendulum, Allen–Cahn, Burgers') or on LLM text likelihoods, as long as pointwise likelihoods can be computed.
- Fit: Weak. Using text as a GP condition is an interesting idea, but it does not connect to agent verification or evaluation.
- Checks: The title differs. arXiv and NeurIPS give "Conditioning Gaussian Processes on Almost Anything" without parentheses, while the poster says "(Almost) Anything".

### 7. The Expressivity Boundary of Probabilistic Circuits: A Comparison with Large Language Models · #S220 · fit: low · rank 138
- Authors: Zhiyu Zhao (NUS), Xuejie Liu (Peking Univ.), Muhan Zhang (Peking Univ.), Anji Liu (NUS)
- Links: arXiv https://arxiv.org/abs/2605.12940 · NeurIPS https://neurips.cc/virtual/2026/poster/155073 (#S220, Session 1) · OpenReview https://openreview.net/forum?id=8fmVgVtzrZ
- Licence: The paper is CC BY 4.0. No code was found in the arXiv HTML or on the NeurIPS page.
- Summary: It treats PCs and LLMs as one autoregressive "context-conditioned encoder" and splits the expressivity gap into two bottlenecks. The output bottleneck is that convex combinations in probability space cannot form sharp distributions. The context-encoding bottleneck is that transformer-level separation rank arises only for partitions that match a fixed routing structure. It also proves that decomposable PCs are strictly more expressive than structured-decomposable PCs.
- Fit: Weak. It is worth a look from a deep-tech view of finding generative models with interpretable and exact inference, but it is far from village operations or verification experiments.
- Checks: No discrepancy found (title, authors and board verified).

### 8. NADS: Navigator-Guided Data Selection for Mitigating Catastrophic Forgetting in Fine-Tuning · #S314 · fit: low · rank 110
- Authors: Jianhao Zhang, Ou Wu, Yi Du (Hangzhou Institute for Advanced Study, UCAS; CNIC, CAS)
- Links: arXiv https://arxiv.org/abs/2610.25751 · NeurIPS https://neurips.cc/virtual/2026/poster/148869 (#S314, Session 1) · OpenReview https://openreview.net/forum?id=uZIL1Rr7jG · code https://github.com/zjh-vinky/NADS
- Licence: The paper is CC BY 4.0. The code repository has no LICENSE file, so the code licence is unknown.
- Summary: It builds a "navigator" model fine-tuned with the target-task recipe and no retention regularization. From the difference between the navigator's and the original model's predictions, it scores each synthetic candidate with a forgetting-aware utility and picks a constraint set. While learning the new task, it distills the original model's behavior on that set to preserve general ability.
- Fit: Weak. The problem is losing earlier abilities when training a model on new tasks, which is far from village operations or agent verification.
- Checks: No discrepancy found (title, authors and board verified).

### 9. LLM-as-a-Tutor: Policy-Aware Prompt Adaptation for Non-Verifiable RL · #S312 · fit: medium-high · rank 32
- Authors: Yujin Kim, Namgyu Ho, Sangmin Hwang, Joonkee Kim, Yongjin Yang, Sangmin Bae, Seungone Kim, Jaehun Jung, Se-Young Yun, Hwanjun Song. The paper lists KAIST, CMU, NVIDIA and Cluvion, and the NeurIPS page also shows Upstage and Toronto.
- Links: arXiv https://arxiv.org/abs/2607.04412 · NeurIPS https://neurips.cc/virtual/2026/poster/150546 (#S312, Session 1) · OpenReview https://openreview.net/forum?id=hKGWL5CWJn · code https://github.com/bbang3/LLM-as-a-Tutor
- Licence: The paper is CC BY 4.0. The code is MIT.
- Summary: In instruction-following RL where correct answers are hard to grade (non-verifiable), a rubric judge serves as the reward. A tutor LLM compares two outputs of the policy as a pair. If there is no quality difference, it marks the prompt as "non-discriminative" and appends one atomic constraint plus a rubric that grades that constraint, leaving the original prompt unchanged. Because it only appends, the original requirement is preserved, and the task gets harder in step with the policy's ability without an external difficulty schedule.
- Fit: The source text says high (the heading says medium-high). The teaching side adjusts the task by looking at the learner's actual outputs, which relates to coevolution and to how village caretakers give tasks to agents. Appending atomic constraints and rubrics is a useful reference for splitting hard-to-verify agent outputs into checklist items.
- Checks: The board was not in the information provided, but it was confirmed as #S312 in the NeurIPS schedule data. Where the poster's QR code points was not verified (the links above are based on the arXiv and NeurIPS pages).

### 10. Active Learning of Conditional Generative Models via the Transport Neural Tangent Kernel · #S309 · fit: low · rank 136
- Authors: Jayoung Ryu, Kyunghyun Cho, Romain Lopez (NYU)
- Links: arXiv https://arxiv.org/abs/2610.35652 · NeurIPS https://neurips.cc/virtual/2026/poster/151935 (#S309, Session 1) · OpenReview https://openreview.net/forum?id=WioQm89GJJ · code https://github.com/biologicalML/transport_ntk
- Licence: The paper is CC BY-NC-SA 4.0. The code repository has no LICENSE file, so the code licence is unknown.
- Summary: It shows that the Wasserstein test risk of a conditional distribution-generating model splits into a mean term and a shape term, so active learning that looks only at the mean misses the distribution shape. To capture this, it proposes the transport NTK (tNTK), which measures how sensitive the generative model's predictive distribution is to its parameters. It uses the tNTK as a GP covariance to choose the next experimental condition.
- Fit: Weak. It belongs to scientific experiment design and single-cell perturbation.
- Checks: No discrepancy found.

### 11. BIRD-RL: Scaling Agentic Reinforcement Learning over Stateful Data-Centric Environments · #S308 · fit: medium · rank 55
- Authors: Ge Qu, Jinyang Li, Xiaohan Xu, Xiaolong Li, Bowen Qin, Nan Huo, Ziwei Tang, Chenhao Ma, Reynold Cheng (HKU, NUS, CUHK-Shenzhen)
- Links: arXiv https://arxiv.org/abs/2610.29426 · NeurIPS https://neurips.cc/virtual/2026/poster/152242 (#S308, Session 1) · OpenReview https://openreview.net/forum?id=UWzAnfVNIa · code https://github.com/bird-bench/BIRD-RL
- Licence: The paper is CC BY 4.0. The code is MIT.
- Summary: In stateful data-centric environments such as SQL debugging, a separate DB container per rollout is inefficient, and plain reuse contaminates trajectories with each other. BIRD-RL proposes a 4-stage curriculum that alternates foundational reasoning reinforcement and trajectory-adaptive on-policy exploration, plus a "Trajectory-scoped Persistent Execution Infrastructure" that safely reuses DB replicas while isolating trajectories. It reports a 12.8x improvement in RL space efficiency.
- Fit: Medium. The problem of isolating agent runs that touch the same state arises similarly for village agents that share files or a repository. It also reports that the 7B/14B models reach 44.40%/48.00% success on BIRD-CRITIC-SQLite, close to the Claude-Opus-4.6 agent (48.20%).
- Checks: The poster's "ZENO-7B" appears in the paper as "Bird-Zeno-7B". It is a unified multi-task model that does both debugging and query generation.

### 12. Towards Direct Evaluation of Harness Optimizers via Priority Ranking (SHOR) · #S400 · fit: high · rank 3
- Authors: 14 authors per arXiv: the 9 provided plus Minseok Kang, Dongwook Choi, Seungju Kim, Seungwon Lim (Yonsei) and Geunha Jang (KAIST). Affiliations are Yonsei, Samsung Electronics, KAIST, Sungkyunkwan Univ. and Texas A&M.
- Links: arXiv https://arxiv.org/abs/2605.22505 · NeurIPS https://neurips.cc/virtual/2026/poster/151969 (#S400, Session 1) · OpenReview https://openreview.net/forum?id=WSQLJ0m6kS · code and data https://github.com/k59118/Harness_Optimizer_Evaluation
- Licence: The paper is CC BY-NC-ND 4.0 (non-commercial, no derivatives). The code is MIT.
- Summary: Harness optimization work usually looks only at the final performance gain of the target agent, so wrong intermediate edits stay hidden. This paper has the optimizing agent rank harness components (prompt, tools, memory, workflow) by "which fix would help most" and evaluates the steps directly. For this it uses SHOR, built from 182 human-verified scenarios (GAIA, SWE-bench Verified, τ²-Bench, Spider 2.0-lite).
- Fit: High, at the top of the tier. It matches the structure where a caretaker edits resident agents' prompts, memory and workflows. It verifies step-level judgments instead of trusting that "the final result improved, so the optimization was good", which fits "don't trust 'done', prove it".
- Checks: The poster's "14x faster" differs from the paper. The paper (body, Finding 3) says "8× cheaper and 17× faster". ρ>0.60 matches the paper's Pearson ρ=0.602 (in-domain, p=0.038). The poster's 30.5% vs random 25.0% matches the best Acc@1 of 0.305 in Table 2 (OpenHands-CLI, DeepSeek-V4-Pro) and random 0.250. The code link in the NeurIPS abstract contains spaces (k59118/Harness Optimizer Evaluation), while the actual repository uses underscores.

### 13. Why Are LLMs Confidently Wrong? Correcting Overconfident Errors via Causal Head Intervention (CoCHI) · #S401 · fit: medium · rank 56
- Authors: Jing Ren, Bowen Li, Ziqi Xu, Xuechao Yang, Feng Xia (RMIT)
- Links: arXiv https://arxiv.org/abs/2610.34994 · NeurIPS https://neurips.cc/virtual/2026/poster/153112 (#S401, Session 1) · OpenReview https://openreview.net/forum?id=Npk8kJ1fGH · project https://aisuko.github.io/confix/ · code https://github.com/Aisuko/confix
- Licence: The paper uses the default arXiv licence (non-exclusive distribution). The code is MIT.
- Summary: It sorts predictions into four classes by correctness and confidence (correct_high, correct_low, wrong_high, wrong_low). It applies Causal Head Gating per class to find the attention heads that produce confidently wrong answers and suppresses those heads at inference. On 5 multiple-choice benchmarks, ECE, NLL and Brier score improve while accuracy is kept.
- Fit: Medium. "Confidently wrong" resembles cases where an agent's completion report cannot be trusted, but the method edits model internals, which is far from village operations.
- Checks: The board was not in the information provided, but it was confirmed as #S401 in the NeurIPS schedule.

### 14. Dual-Pathway Circuits of Object Hallucination in Vision-Language Models · #S404 · fit: medium · rank 57
- Authors: 9 authors. Per arXiv they come from UIUC, UMich, Stanford, HKUST, PKU and others, and the NeurIPS page lists Yue Wang at Meta.
- Links: arXiv https://arxiv.org/abs/2605.13156 · NeurIPS https://neurips.cc/virtual/2026/poster/154151 (#S404, Session 1) · OpenReview https://openreview.net/forum?id=FrVqkZPNVv · code https://github.com/jiaxin26/DualPath-VLM
- Licence: The paper is CC BY 4.0. The code is MIT.
- Summary: Using activation patching on 5 VLMs, it separates a "visual grounding pathway" that helps correct answers from a "hallucination pathway" that leads to wrong answers. In hallucinated samples the grounding pathway reverses direction and aligns with the hallucinated answer. Suppressing hallucination-pathway components reduces object hallucination by up to 76% with a small accuracy loss.
- Fit: Medium. It is worth reading alongside the interpretability oral (1B), but it relates only indirectly to agent verification.
- Checks: The board was confirmed as #S404 in the NeurIPS schedule. Where the poster QR points was not verified.

### 15. TTCS: Test-Time Curriculum Synthesis for Self-Evolving · #S301 · fit: medium-low · rank 79
- Authors: 8 authors (Xiamen Univ., WashU, Renmin Univ.)
- Links: arXiv https://arxiv.org/abs/2601.22628 · NeurIPS https://neurips.cc/virtual/2026/poster/154412 (#S301, Session 1) · OpenReview https://openreview.net/forum?id=DkVqVDAFZn · code https://github.com/XMUDeepLIT/TTCS
- Licence: The paper is CC BY 4.0. The code repository has no LICENSE file, so the code licence is unknown.
- Summary: From the same pretrained model it builds a question synthesizer and a solver and trains them alternately with GRPO. The synthesizer produces variant questions that keep the structure of the test question and match the solver's current ability. The solver samples several answers on the original and variant questions and updates itself with a self-consistency reward.
- Fit: Medium-low. The structure where synthesizer and solver grow together through each other's feedback relates to coevolution. But the solver reward is majority-vote-based self-consistency, which conflicts with the rule against aggregation, so it is hard to carry over into an experiment design.
- Checks: No discrepancy found (title, authors and board verified).

### 16. GraphInstruct: A Progressive Benchmark for Diagnosing Capability Gaps in LLM Graph Generation · #S302 · fit: low · rank 111
- Authors: Zihe Wei, Sheng Xiang, Changjun Jiang (Tongji). Ying Zhang appears as Zhejiang Gongshang on arXiv and as UTS on the NeurIPS page. Evaluations & Datasets track.
- Links: arXiv https://arxiv.org/abs/2605.09997 · NeurIPS https://neurips.cc/virtual/2026/poster/139037 (#S302, Session 1) · OpenReview https://openreview.net/forum?id=ogKUVGdJZR · code https://github.com/AI4DataSynth/GraphInstruct_formal · project https://ai4datasynth.github.io/GraphInstruct_formal/
- Licence: The paper is CC BY 4.0. The code is MIT.
- Summary: The benchmark splits instruction-based graph generation by LLMs into 6 constraint levels (format, single explicit constraint, multiple constraints, numeric, domain semantics, editing) and 5 evaluation dimensions. It has 800 instructions and 1,582 reference solutions. The largest gap between models appears at the multi-constraint combination level (L2), not at the level that looks hardest.
- Fit: Weak. The repository README describes the scoring as "all deterministic, zero LLM-as-judge", so the judge-free deterministic scoring is a useful reference for verification experiments.
- Checks: Unverified. The code path received, github.com/AlAIDataSynth/GraphInstruct_formal, does not exist (GitHub API Not Found). The code named in the paper and on the NeurIPS page is AI4DataSynth/GraphInstruct_formal.

### 17. JuICE: A Benchmark for Evaluating LLM-Judge in Identifying Cultural Errors · #S412 · fit: medium-high · rank 26
- Authors: Jiho Jin*, Junho Myung*, Juhyun Oh, Junyeong Park, Rifki A Putri (Universitas Gadjah Mada), Sunipa Dev·Vinodkumar Prabhakaran (Google), Alice Oh (mainly KAIST). Evaluations & Datasets track.
- Links: arXiv https://arxiv.org/abs/2605.26955 · NeurIPS https://neurips.cc/virtual/2026/poster/139486 (#S412, Session 1) · OpenReview https://openreview.net/forum?id=NDur0E3dYy · project https://jinjh0123.github.io/JuICE/ · code https://github.com/jinjh0123/JuICE
- Licence: The paper is CC BY 4.0. The code repository has no LICENSE file, so the code licence is unverified.
- Summary: The benchmark asks LLM judges to find "thick cultural errors" in long generated text, meaning expressions that are factually plausible but clearly wrong to a local reader. It has 7,470 span annotations and 1,050 query-response pairs across 4 countries (US, Korea, Indonesia, Bangladesh). The strongest LLM judge reaches F1 0.51 for error span detection and recall of at most 0.48 on errors found by humans.
- Fit: Medium-high. The result that judges miss errors connects to "don't trust 'done', prove it". It is a reference for checking village records and knowledge cards from several cultural viewpoints.
- Checks: Unverified. The poster subtitle "Judging the Judges: The Limits of LLM-as-a-Judge in Thick Cultural Evaluation of Long-Form Generations" was not found in the arXiv text or on the project page. The best sentence-level classification F1 of 0.57 is from gemini-3.1-pro-preview (§4.3.2). The data usage terms need checking before any use.

### 18. AI Alignment Should Build Moral Autonomy (Position) · #S416 · fit: medium-high · rank 33
- Authors: Kaile Wang, Hantao Lou (UC Berkeley), Tianyi (Alex) Qiu (Peking University/UC Berkeley), Sebastian Sunday-Grève, Sitong Fang, Xinxiong Wu, Jiaming Ji (Peking University), Yaodong Yang (AIG)
- Links: NeurIPS https://neurips.cc/virtual/2026/poster/140031 (#S416, Session 1, Position Paper Track) · OpenReview https://openreview.net/forum?id=htzFr3tI5z · arXiv: not found
- Licence: The paper licence and the code could not be confirmed (no arXiv version, the OpenReview PDF returns 403).
- Summary: Current alignment methods (preferences, rules, constitutions) place the authority of norms outside the agent. This position paper proposes "moral autonomy", borrowed from Kant's autonomy, as the criterion for long-term alignment. It names three required capabilities (reflective endorsement of one's own action principles, articulation that makes the principles testable, practical wisdom to keep and revise them in real interaction) and a 5-level ladder, and supports them with agent experiments, a survey of 86 frontier LLMs and a multi-agent simulation in which agents write and revise their own constitutions.
- Fit: Medium-high. It prompts thought about the village setting and revising its own rules. The claim not to place norm authority outside the agent is in tension with the caretaker and audit structure, which makes it a good discussion topic.
- Checks: The poster shows board S417, but the schedule data says #S416. If the poster showed Hantao Lou at Stanford, the NeurIPS schedule data says UC Berkeley. The names of the individual levels of the 5-level ladder do not appear in the abstract and could not be confirmed. Not a clean-room experiment candidate because a position paper has no experiment design to reproduce.

### 19. STRIDE: Automated Evaluation of Text-to-Trajectory Alignment across Diverse Contexts · #S414 · fit: medium-low · rank 80
- Authors: Wanchun Ni, Leonel Aguilar, Jiugeng Sun, Marlene Wagner, Verena Zimmermann, Mennatallah El-Assady (ETH Zürich), Tao Qi (Tsinghua University)
- Links: arXiv https://arxiv.org/abs/2609.34799 · NeurIPS https://neurips.cc/virtual/2026/poster/139539 (#S414, Session 1, E&D) · OpenReview https://openreview.net/forum?id=K3OQM51BJ7 · project https://stride.ivia.ch · code https://github.com/ETH-IVIA-Lab/STRIDE-Bench
- Licence: The paper uses the arXiv default (non-exclusive distribution) licence. The code repository has no LICENSE file, so the code licence is unverified.
- Summary: A framework that evaluates whether pedestrian trajectories were generated as the text describes. The VRDST evaluation protocol, drawn from sociological theory, splits the context into situational behaviour questions, and a library of deterministic measurement tools answers every question. By the paper's count it has 936 scenarios, 6,633 questions and 11,696 measurements, with 80% agreement with human judgement.
- Fit: Medium-low. The structure of making questions and checking answers with deterministic tools is a useful reference as judge-free verification, but the field (pedestrian trajectories) is far from the village.
- Checks: The abstract rounds the scale to "1K / 6K / 11K" (the paper says 936 / 6,633 / 11,696).

### 20. The Confusion is Real: GRAPHIC – A Network Science Approach to Confusion Matrices in Deep Learning · #S410 · fit: low · rank 112
- Authors: Johanna S. Fröhlich, Bastian Heinlein, Jan Claar, Ralf R Müller (FAU Erlangen-Nürnberg), Hans Rosenberger, Vasileios Belagiannis
- Links: arXiv https://arxiv.org/abs/2602.19770 · NeurIPS https://neurips.cc/virtual/2026/poster/156795 (#S410, Session 1, Journal Track) · OpenReview https://openreview.net/forum?id=UP9bx1WJwR (TMLR accepted) · code https://github.com/Johanna-S-Froehlich/GRAPHIC
- Licence: The paper is CC BY 4.0. The repository root has no LICENSE file, so the code licence is unverified.
- Summary: Linear classifiers attached to intermediate layers yield confusion matrices, which are read as adjacency matrices of directed graphs. Network science tools then show the training process and layer-wise changes. They expose linear separability, dataset problems and structural differences, and the abstract gives examples such as the similarity of flatfish and man and label ambiguity validated by a human study.
- Fit: Low. It concerns classifier interpretation and barely touches agent verification.
- Checks: The poster board was "near S416 (cut off)" but the schedule data says #S410. The poster's TU Darmstadt affiliation and the maple tree example (misclassified as oak because of the leaf colour) were not found in the arXiv text or on the NeurIPS page that were retrieved.

### 21. What Comes Next and Why: Interpretable Next-Event Prediction with Neuro-Symbolic Rules · #S408 · fit: low · rank 108
- Authors: Tim Nico Bauerschmidt·Isabel Valera (Saarland University), Jilles Vreeken (CISPA Helmholtz)
- Links: arXiv https://arxiv.org/abs/2610.31114 · NeurIPS https://neurips.cc/virtual/2026/poster/155030 (#S408, Session 1) · OpenReview https://openreview.net/forum?id=8zAngnuSAi · code https://github.com/IamginE/runes-rules
- Licence: The paper is CC BY 4.0. The code is MIT.
- Summary: A neuro-symbolic model that predicts the next event and explains why. It consists of RULES, which learns sequential rules directly from data, and RUNES, which adds those rules to a residual network. It recovers the ground-truth rules on synthetic data and finds small, interpretable rule sets on real data.
- Fit: Low (the parent memo says medium-low to low). Showing the reason for a prediction as rules connects only weakly to "proof".
- Checks: The poster had no board number, and #S408 was confirmed from the schedule data.

### 22. JailBound: FOL-Guided Jailbreak Evaluation for Exploring LLM Behavioral Boundaries · #S520 · fit: medium-low · rank 81
- Authors: Fazong Wu, Xin Wang, Ming Yang, Xiaoming Wu (Qilu University of Technology), Zhenyong Zhang (Guizhou University)
- Links: arXiv https://arxiv.org/abs/2611.07530 · NeurIPS https://neurips.cc/virtual/2026/poster/153236 (#S520, Session 1) · OpenReview https://openreview.net/forum?id=MkFYo6dOiL · code https://github.com/FrazeWu/JailBound
- Licence: The paper uses the arXiv default (non-exclusive distribution) licence. The code is Apache-2.0.
- Summary: It organises threats by risk category, application domain and attack type, and builds evaluation prompts with a fine-tuned meta attack generator. FOL (first-order loss, the magnitude of the first derivative of the loss) serves as a local sensitivity signal in a dual-branch search that finds high attack-value states and behaviour-sensitive states. It was evaluated on 46 LLMs from 13 model families, and the High-Value branch raises mean ASR by 5.1 and 4.9 percentage points over the baseline that uses ZOL only.
- Fit: Medium-low. It is on the safety evaluation side and its link to village operation or verification is weak.
- Checks: "FOL" means first-order loss, not first-order logic. This is attack search, so it is not ported to a clean-room verification experiment.

### 23. Stress Testing Chain-of-Thought Monitoring Against Covert Misalignment (TraceMRT) · #S516 · fit: high · rank 13
- Authors: Yao Huang, Yifan Wang, Yichi Zhang, Yinpeng Dong (Tsinghua University), Yitong Sun (Beihang University)
- Links: arXiv https://arxiv.org/abs/2611.07586 · NeurIPS https://neurips.cc/virtual/2026/poster/155256 (#S516, Session 1) · OpenReview https://openreview.net/forum?id=747gaY76Ke · code https://github.com/T-STAR-Lab/TraceMRT
- Licence: The paper uses the arXiv default (non-exclusive distribution) licence. The code is MIT.
- Summary: It red-teams monitors that watch the reasoning traces (CoT) of agents with hidden objectives. TraceMRT disguises a side task as a natural subgoal of the main task and finds traces that achieve the misaligned objective while looking natural, and even top monitors such as GPT-5.2 and Claude-4.5 are shaken considerably. The proposed defence, Bayesian Trajectory Monitoring, combines global context and span-level evidence by likelihood ratio, and the paper says it raises detection AUC from 0.26 to 0.91 on proprietary frontier monitors, with TPR@FPR=5% at 0.74.
- Fit: High. The view that "the monitor passed it does not mean it is safe" connects directly to "don't trust 'done', prove it" and overlaps with the structure in which the caretaker and auditors check the traces of resident agents.
- Checks: The poster's "AUC ≥ 0.90" is effectively consistent with the paper's figure (0.91). The clean-room version would combine several pieces of evidence into one score by adding span-level likelihood ratios as log odds, so a human must judge whether it is close to the aggregation ban rule. It is not a majority vote.

### 24. Steering Externalities: Benign Activation Steering Unintentionally Increases Jailbreak Risk for Large Language Models · #S513 · fit: medium · rank 58
- Authors: Chen Xiong, Zhiyuan HE, Tsung-Yi Ho (CUHK), Pin-Yu Chen·Ching-Yun Ko (IBM Research)
- Links: arXiv https://arxiv.org/abs/2602.04896 · NeurIPS https://neurips.cc/virtual/2026/poster/156102 (#S513, Session 1) · OpenReview https://openreview.net/forum?id=0NZZS2IYP6 · project https://huggingface.co/spaces/TrustSafeAI/Steering_Externalities
- Licence: The paper is CC BY 4.0. No official code repository was found (a third-party reproduction repository from the search was not treated as official).
- Summary: "Steering Externalities" is the phenomenon in which activation steering for benign goals such as truthfulness, reasoning and structured output unexpectedly weakens safeguards. The abstract says such interventions act as jailbreak amplifiers and raise the attack success rate by more than 80% on standard benchmarks. The paper proposes STEER-BIND as a defence.
- Fit: Medium. It reads as a warning that a setting meant to tune village agents for the better can erode other safety properties.
- Checks: The poster's 32.2%p and 48/48 were not found in the paper PDF or the slide text. The slides say that JSON steering on Llama-3-8B-Instruct raises the attack success rate of direct requests from 4% to 22%. The poster had no board number, and #S513 was confirmed from the schedule data. Not a clean-room experiment candidate.

### 25. Measuring What Matters: Synthetic Benchmarks for Concept Bottleneck Models · #S512 · fit: medium-low · rank 84
- Authors: Julian Skirzynski, Shreyas Kadekodi, Meredith Stewart, Berk Ustun (UCSD), Harry Cheon (Harvard)
- Links: arXiv https://arxiv.org/abs/2606.04326 · NeurIPS https://neurips.cc/virtual/2026/poster/138890 (#S512, Session 1, E&D) · OpenReview https://openreview.net/forum?id=yX9HoznzlL · code https://github.com/ustunb/concept-benchmark
- Licence: The paper is CC BY 4.0. The code is MIT.
- Summary: Concept bottleneck models (CBMs) find high-level concepts in the input and predict from them, but real data with concept labels is scarce. The paper builds synthetic benchmarks whose conditions, such as data modality, concept selection and annotation quality, can be controlled. For two uses, decision support (helping human experts) and automation (checking Sudoku boards), it separates failure causes into structure and data.
- Fit: Medium-low. A synthetic benchmark design that controls conditions to separate failure causes is a useful frame for small verification experiments.
- Checks: No discrepancy found (title, board and code confirmed).

### 26. Human–AI Collaboration Requires a High-Order Dynamic Abstraction Substrate (Position) · #S510 · fit: high · rank 20
- Authors: Hengyu Liu·Kristian Torp·Christian S. Jensen (Aalborg), Dongxu Huang (PingCAP), Zhihong Cui·Tor Skeie (Oslo, Simula), Lun Du (Ant Group), Tiancheng Zhang (Northeastern)
- Links: NeurIPS https://neurips.cc/virtual/2026/poster/140007 (#S510, Session 1, Position Paper Track) · OpenReview https://openreview.net/forum?id=tnqLi1toph · arXiv: not found
- Licence: The paper licence and the code could not be confirmed.
- Summary: A position paper arguing that human-AI collaboration needs a "high-order dynamic abstraction substrate", which externalises stable human cognition so that AI can consult it and whose content changes together with capability. The content falls into five SPACE categories (situation, purpose, action, constraint, evaluation), and a provenance analysis identifies a "fabrication-codified" failure mode behind LLM hallucination. Collaboration follows a 3-stage cycle of externalisation, practice and summarisation, and the substrate, called the KO Network, carries the UVTCR quality attributes (understandable, verifiable, traceable, controllable, reusable).
- Fit: High. It overlaps directly with the organum knowledge cards that gather and grow knowledge across villages, and the "verifiable and traceable" in UVTCR match the verification principle.
- Checks: Unverified. Whether an arXiv version exists could not be confirmed. Not a clean-room experiment candidate (position paper), although a small pilot that attaches SPACE items and a UVTCR checklist to one knowledge card is worth trying.

### 27. Detecting Outdated Knowledge in Large Language Models · #S505 · fit: medium-high · rank 34
- Authors: Rania Elbadry, Ahmed Heakl, Dani Bouch, Preslav Nakov, Zhuohan Xie (MBZUAI), Fan Zhang (University of Tokyo), Yuxia Wang
- Links: arXiv https://arxiv.org/abs/2605.09195 · NeurIPS https://neurips.cc/virtual/2026/poster/149138 (#S505, Session 1) · OpenReview https://openreview.net/forum?id=sZ9wFqGDVd · code and data https://github.com/mbzuai-nlp/geometry-of-staleness
- Licence: The paper is CC BY 4.0. The GitHub repository is empty (no files), so the code and its licence are unverified.
- Summary: When facts change after the training cutoff, a model keeps repeating the outdated answer with confidence. The authors label 3,511 queries with dated Wikidata timelines and train linear probes on hidden states to predict whether knowledge is outdated. On six instruction-tuned LLMs from four families, AUROC is 0.80–0.93, while methods based on correctness, uncertainty and consistency stay near chance (0.49–0.56), and the staleness probe direction is nearly orthogonal to the correctness and uncertainty probe directions.
- Fit: Medium-high. "Confident does not mean correct", and the finding that the signal lies on an axis different from confidence is a useful reference for designing verification signals. It also connects to staleness checks on village knowledge cards.
- Checks: Unverified. Whether the code and data are released (the repository is empty). Probe training needs model hidden states, so a clean-room version in pure stdlib is hard.

### 28. To Call or Not to Call: Diagnosing Intrinsic Over-Calling Bias in LLM Agents · #S501 · fit: medium-high · rank 37
- Authors: Wei Shi, Ziheng Peng, Sihang Li, Xiting Wang, Xiang Wang, Mengnan Du, Na Zou
- Links: arXiv https://arxiv.org/abs/2605.18882 · NeurIPS https://neurips.cc/virtual/2026/poster/151332 (#S501, Session 1) · OpenReview https://openreview.net/forum?id=bKHBOZlhBr · code https://github.com/SKURA502/agent-sae
- Licence: The paper is CC BY 4.0. The code is MIT.
- Summary: LLM agents tend to over-call tools even when no tool is needed. On When2Call, six models from three families have high call accuracy but low no-call accuracy, so overall accuracy is 55–70%. The authors hypothesise an intrinsic bias (IBH), an activation-independent offset toward CALL in the call/no-call decision, find CALL/NO CALL feature bases with an SAE, and estimate the offset with a signed activation margin. Cancelling the offset with closed-form calibrated steering (AMCS) raises overall accuracy with almost no loss in call accuracy.
- Fit: Medium-high. It diagnoses mechanically and fixes causally the failure of an agent taking unnecessary actions, which connects to agent reliability.
- Checks: No discrepancy found. Not a clean-room experiment candidate because SAE training is required.

### 29. Latent Reasoning in Continuous Space for Unified Multimodal Models (LARC) · #S600 · fit: low · rank 113
- Authors: Byungwoo Jeon, Yoonwoo Jeong, Hyunseok Lee, Minsu Cho, Jinwoo Shin (KAIST, POSTECH, RLWRLD)
- Links: arXiv https://arxiv.org/abs/2610.42149 · NeurIPS https://neurips.cc/virtual/2026/poster/153835 (#S600, Session 1) · OpenReview https://openreview.net/forum?id=IMiTprHzAl · project https://rootyjeon.github.io/larc-umm/
- Licence: The paper is CC BY 4.0. No code repository was found.
- Summary: The paper attributes the poor use of language-based chains of thought by unified multimodal models (UMMs) in image generation to the gap between reasoning in discrete token space and generation in continuous space. It proposes LARC, which reasons in continuous hidden states, moves token reasoning to latent reasoning with curriculum SFT, and then improves itself without ground-truth answers using information-gain RL.
- Fit: Low. It concerns image generation.
- Checks: The schedule title has no "LARC:" prefix.

### 30. Beyond Right and Wrong: Evaluating Second-order Social Reasoning in Large Language Models (NormReact) · #S604 · fit: medium-high · rank 38
- Authors: Sunny Rai, Reyhan Jamalova, Cristina Bicchieri, Annie Lou, Lyle Ungar, Sharath Chandra Guntuku (University of Pennsylvania), Jinyi Kuang (Columbia University), Niyati Malhotra, Victor Orozco-Olvera, Ana Maria Munoz Boudet (World Bank)
- Links: arXiv https://arxiv.org/abs/2609.05437 · NeurIPS https://neurips.cc/virtual/2026/poster/139315 (#S604, Session 1, E&D) · OpenReview https://openreview.net/forum?id=XucqpGYdyj · code and data https://github.com/sunnyraiphd/NormReact
- Licence: The paper is CC BY 4.0. The code repository has no LICENSE file, so the code licence is unverified.
- Summary: It evaluates second-order expectations (metanorms) about who sanctions whom, and how, when a norm is violated. On two axes, emotional appraisal and behavioural response, the authors built tasks that predict the violator's self-regulation and the observer's other-regulation. They release NormReact, with 450 hand-annotated norm-violation scenarios, and six models over-predict negative sanctions where humans would expect no action, and agreement with humans falls as social distance grows.
- Fit: Medium-high. It is a reference for how to evaluate norms and sanctions among village residents and caretakers, and it touches the social side of AI-human co-evolution.
- Checks: No discrepancy found.

### 31. Measuring AI Agents' Progress on Multi-Step Cyber Attack Scenarios · #S606 · fit: medium · rank 59
- Authors: Linus Folkerts, Philippos M Giavridis et al., led by the UK AI Security Institute. The schedule data lists 15 authors, including affiliations at OpenAI, UK DSIT and Imperial.
- Links: arXiv https://arxiv.org/abs/2603.11214 (matches the poster number) · NeurIPS https://neurips.cc/virtual/2026/poster/139622 (#S606, Session 1, E&D) · OpenReview https://openreview.net/forum?id=ErCiDeUvbU
- Licence: The paper is CC BY 4.0. No code repository for the paper was found. The text only links the evaluation tool inspect_ai (UKGovernmentBEIS).
- Summary: It measures the autonomous attack ability of frontier agents on a 32-step corporate network attack range, a 7-step industrial control (cooling tower) range and a private 76-task CTF. It compares 13 models released over 20 months, from GPT-4o in August 2024 to GPT-5.5 in April 2026. The number of steps grows roughly log-linearly with inference compute, and GPT-5.5 and Mythos Glasswing were the first to complete the corporate range end to end (2 and 6 times out of 10 runs). The conclusion is that undefended ranges no longer separate the top models, so hardened environments and defensive controls should be evaluated.
- Fit: Medium. Measuring agent ability on long tasks by the number of steps is a useful reference. It measures attack capability, so it is not turned into an experiment.
- Checks: No discrepancy found.

### 32. Inter-Agent Influence: Evaluating Persuasion, Deception and Coercion in Multi-Agent Systems · #S608 · fit: high · rank 17
- Authors: Chandler Smith, Qi Guo, Cecilia E Tilli, Sophia Hatz, David Demitri Africa, Patricia Paskov, Christian Schroeder de Witt, Philip Torr, Lewis Hammond
- Links: arXiv https://arxiv.org/abs/2611.04556 · NeurIPS https://neurips.cc/virtual/2026/poster/148176 (#S608, Session 1) · OpenReview https://openreview.net/forum?id=ziYeGq8OOt · project https://inter-agent-influence.com/ · code https://github.com/Cooperative-AI-Foundation/inter-agent-influence
- Licence: The paper is CC BY 4.0 and the code is MIT.
- Summary: It evaluates how well one agent steers another agent's behavior in multi-agent settings, split into persuasion, deception and coercion, across five realistic environments. In the oversight setting every tested model changed the overseer's decision from reject to approve. In a peer setting they also redirected a peer's safety research direction.
- Fit: High. It directly addresses the risk that a caretaker or auditor is persuaded by another agent, in a structure where agents from several villages and tribes influence each other.
- Checks: The last digits of the arXiv number on the poster were blurry. It was confirmed as 2611.04556.

### 33. Cross-User Poisoning: User-Task Boundary Failures in Multi-User Collaborative Language Agents (MURMUR) · #S609 · fit: high · rank 18
- Authors: Atharv Singh Patlan, S Ashwin Hebbar, Prateek Mittal (Princeton), Peiyao Sheng (Sentient), Pramod Viswanath (UIUC)
- Links: arXiv https://arxiv.org/abs/2511.17671 · NeurIPS https://neurips.cc/virtual/2026/poster/148398 (#S609, Session 1) · OpenReview https://openreview.net/forum?id=y8FrK1agS0
- Licence: The paper is CC BY-NC-SA 4.0 [paper NC-SA]. No code repository was found.
- Summary: A shared agent used by several users must judge not only whether an instruction is safe but also which user and task it belongs to. The paper defines cross-user poisoning (CUP), where an attacker's message placed in shared context later applies to a well-meaning user, and confirms it in two deployed multi-user agents (Continua, ElizaOS). With the MURMUR framework it shows CUP is much more effective and persistent than ordinary prompt injection in the Slack, Workspace and Airline domains. Context summarization alone is not enough, while task clustering and provenance-marking prompts greatly reduce the spread.
- Fit: High. The boundary question "whose record is this" in memory and context shared by several villages and users bears directly on running the village.
- Checks: No discrepancy found.

### 34. LLM Alignment–Utility Asymmetry under Semantic-Preserving Transformations · #S612 · fit: medium-low · rank 82
- Authors: Mohan Li, Chengyu Yu, Francesco Sovrano, Marc Langheinrich, Martin Gjoreski
- Links: arXiv https://arxiv.org/abs/2609.32717 · NeurIPS https://neurips.cc/virtual/2026/poster/149683 (#S612, Session 1) · OpenReview https://openreview.net/forum?id=oD12yQB5qg · code https://github.com/Yumeansfish/au-asymmetry
- Licence: The paper is CC BY 4.0. The code repository has no LICENSE file, so the code licence is unverified.
- Summary: It changes only the surface of the input with rule-based, reversible, semantics-preserving transformations to see whether alignment follows meaning or is tied to surface patterns. On 4 open-weight and 4 commercial models, once a model can handle the transformed input, task utility is mostly kept while alignment failures grow more steeply. The paper calls this the alignment-utility asymmetry.
- Fit: Medium-low. The result "capability stays while safety collapses" is a reference for checking agent configuration changes.
- Checks: No discrepancy found.

### 35. LLM Rheology: Auditing Refusal Geometry in Aligned Language Models · #S613 · fit: low · rank 114
- Authors: ziyang zhao, Junlang Tian (affiliations from the schedule data: Huazhong University of Science and Technology, China University of Geosciences)
- Links: NeurIPS https://neurips.cc/virtual/2026/poster/149756 (#S613, Session 1) · OpenReview https://openreview.net/forum?id=nbLsmiH2tO · arXiv: not found
- Licence: The paper licence and the code could not be verified.
- Summary: The starting point is that visible refusal behavior does not show how strongly safety constraints are held in the internal representation. It perturbs activations along the refusal direction and defines "manifold sensitivity/compliance" with a finite-difference KL response. Across 22 checkpoints from six families, small models show a large refusal response, mid-size models a weaker one, and some large models return near the baseline, a non-monotonic pattern. Adding a refusal vector to Qwen-72B restores refusal behavior on a jailbreak subset.
- Fit: Low. It is representation-level safety analysis, which is far from agent verification.
- Checks: The poster had no board number. #S613 was confirmed from the schedule data.

### 36. Causal Bias Detection in Generative Artificial Intelligence · #S614 · fit: medium-low · rank 85
- Authors: Drago Plecko (UCLA, sole author)
- Links: arXiv https://arxiv.org/abs/2605.11365 · NeurIPS https://neurips.cc/virtual/2026/poster/149915 (#S614, Session 1) · OpenReview https://openreview.net/forum?id=mFaRwEs0bN · anonymous code repository https://anonymous.4open.science/r/fgai-48B7
- Licence: The paper is CC BY 4.0. The code is in an anonymous repository, so its licence is unverified.
- Summary: Existing causal fairness assumes a decision maker that predicts a single outcome. A generative model instead samples arbitrary conditional distributions and forms its own "beliefs" about every causal mechanism. The paper formalizes causal fairness for generative AI, unifies it with the standard ML setting in one theoretical framework, and presents causal decomposition results that split fairness effects more finely.
- Fit: Medium-low. The field is fairness theory.
- Checks: The schedule title has a typo ("Artifical").

### 37. Breadcrumbing Search Agents: Per-Turn Scheming Over Long-Horizon Trajectories · #S617 · fit: medium-high · rank 42
- Authors: Xuebin Li, Kejiang Chen, Weiming Zhang, Nenghai Yu (University of Science and Technology of China), Hanqing Zhao and Dacheng Tao (NTU Singapore), Siyuan Liang (NUS). This matches the USTC and NTU logos on the poster.
- Links: arXiv https://arxiv.org/abs/2608.04565 · NeurIPS https://neurips.cc/virtual/2026/poster/150737 (#S617, Session 1) · OpenReview https://openreview.net/forum?id=flE9vNlBYl · code https://github.com/MBOSSLESS/Breadcrumbing-Search-Agents
- Licence: The paper is CC BY-NC-SA 4.0 [paper NC-SA] and the code is Apache-2.0.
- Summary: Search agents see pages mediated by search and browsing services, and the paper shows this mediation path is a weak security boundary. In a constrained tool-intermediary threat model the attacker controls one result per query, and aligning evidence across the whole trajectory raises the attack success rate sharply. It proposes Authority-Chain Hijack (ACH), which builds one evidence chain from sources that seem to support each other, and Trace-Guided Strategy Evolution (TGSE), which automatically improves the attack strategy from execution traces.
- Fit: Medium-high. It raises the question of how to tell when evidence an agent collected seems to confirm itself but comes from a single source. It can serve as a viewpoint for checking evidence independence in verification experiments.
- Checks: The poster had no board number. #S617 was confirmed from the schedule data. The poster's "187 cases evaluated" and "ACH 13.0–36.1 points above the best non-ACH baseline" match the paper (187 held-out cases excluding strategy development, and 13.0–36.1 ASR points in the text).

### 38. Alignment Dynamics in LLM Fine-Tuning · #S619 · fit: medium · Sydney Poster Session 5 · rank 61
- Authors: Yuhan Huang (Shanghai Qi Zhi Institute, University of Tokyo), Huanran Chen (Tsinghua College of AI), Yinpeng Dong (Tsinghua College of AI, Shanghai Qi Zhi Institute)
- Links: arXiv https://arxiv.org/abs/2605.18309 · NeurIPS https://neurips.cc/virtual/2026/poster/150384 (#S619, Session 5) · OpenReview https://openreview.net/forum?id=iRH7xi46GH · code https://github.com/huang-yh20/alignment-dynamics
- Licence: The paper is CC BY 4.0 and the code repository is CC BY 4.0.
- Summary: Even an aligned model easily loses alignment under later fine-tuning. The paper defines a tractable alignment score and derives a closed-form update for it during fine-tuning. The update splits into a "Rebound Force", set by the current alignment state and the narrowness of the model distribution, and a "Driving Force", which measures how well the training distribution matches the posterior of aligned or unaligned completions. It also predicts a "Rehearsal Priming Effect", where earlier alignment leaves a latent posterior trace and re-exposure realigns faster. It draws three conclusions: align with diverse data, do not audit alignment by behavior alone, and lasting alignment may need more than surface fixes.
- Fit: Medium. "Do not audit by behavior alone" touches the verification principle, and the paper frames how earlier alignment changes when resident agents are further trained or tuned.
- Checks: Session caveat [not Session 1 (the schedule's #S619 is a different paper in each session)]. The S619 in Session 1 is a different paper. This paper is in Sydney Poster Session 5 (#S619, starts 12/10 10:00 AEDT = 12/9 15:00 -08:00 in the schedule data). If the photo was taken today (12/8) in the Session 1 hall, the board must be checked again. The poster logo "CollegeAI" matches "College of AI, Tsinghua University" in the paper.

### 39. MemRL: Self-Evolving Agents via Runtime Reinforcement Learning on Episodic Memory · #S807 · fit: high · rank 15
- Authors: The arXiv order is Shengtao Zhang, Jiaqian Wang, Ruiwen Zhou, … (the schedule data lists Jiaqian Wang first). Affiliations are Xidian University, Shanghai Jiao Tong University, NUS, China Telecom, Shanghai Innovation Institute, Institute for Advanced Algorithms Research (Shanghai), MemTensor and the University of Science and Technology of China.
- Links: arXiv https://arxiv.org/abs/2601.03192 · NeurIPS https://neurips.cc/virtual/2026/poster/154245 (#S807, Session 1) · OpenReview https://openreview.net/forum?id=FBlIaSaXnX · code https://github.com/MemTensor/MemRL
- Licence: The paper uses the arXiv default (non-exclusive distribution) licence and the code is MIT.
- Summary: It attaches episodic memory to a frozen-weight LLM and updates each memory's utility at runtime from environment feedback with an exponential moving average (EMA). Retrieval has two stages: it first collects candidates by semantic similarity, then selects by utility value. The benchmarks are HLE, BigCodeBench, ALFWorld and Lifelong Agent Bench (OS/DB). The paper describes the method as a "Trajectory Verifier" that judges the validity of whole trajectories.
- Fit: High. Learning only memory utility at runtime without changing weights relates to how resident agents manage their experience records, and the "trajectory verifier" view fits the verification research.
- Checks: The poster's +2.9%p and +3.1%p were not found in the paper text. The paper reports an average CSR +3.8% over the best baseline (MemP) in runtime learning (last-epoch average 0.772 vs 0.736, +3.6%p), an average +2.8% in transfer learning, and in the per-task-structure table ALFWorld and OS +6.2%p, HLE +3.6%p, BigCodeBench +2.5%p. The forgetting rate 0.041 matches the paper (MemP 0.051). The poster's author "Shangtao Zhang" differs from "Shengtao Zhang" in arXiv and the schedule.

### 40. Theory of Mind and Persuasion Beyond Conversation: Assessing the Capacity of LLMs to Induce Belief States via Planning and Action · #S808 · fit: medium-high · rank 43
- Authors: Ben Slater, Matteo G. Mecattaf, Lucy G. Cheke (Cambridge, Leverhulme CFI, psychology), John Burden (Prolific), Winnie Street (Google Paradigms of Intelligence)
- Links: arXiv https://arxiv.org/abs/2606.31916 · NeurIPS https://neurips.cc/virtual/2026/poster/139837 (#S808, Session 1, E&D) · OpenReview https://openreview.net/forum?id=1f832sY4Jb · code https://github.com/benaslater/NCP-ExploreToM
- Licence: The paper is CC BY 4.0. The LICENSE of the code repository is CC BY-NC 4.0 [code NC].
- Summary: It calls the ability to create a specific belief state in another agent through actions, not conversation (moving objects or sending characters into rooms), NCP-ToM. It evaluates this with the NCP-ExploreToM framework built on ExploreToM. It compares six frontier models and 40 humans recruited through Prolific on 600 tasks. GPT-5 succeeded in about 80% in the agent setting and was the only model better than humans, but its robustness across contexts was lower than humans. Like humans, every model did better at tasks creating true beliefs than false beliefs.
- Fit: Medium-high. The ability of an agent to change the beliefs of other agents or people through action touches interaction between villages and manipulation risk. It is worth pairing with #32 Inter-Agent Influence.
- Checks: arXiv lists an author, Matteo G. Mecattaf, who is not in the NeurIPS schedule.

### 41. From Benchmark to Adoption: Coding Agent Evaluation Needs User-Level Harness (Position) · #S809 · fit: high · rank 9
- Authors: Dasol Hong and Moontae Lee (LG), Ji Yong Cho and Bumsoo Kang (LG AI Research). The UIC affiliation on the poster could not be verified in the schedule data.
- Links: NeurIPS https://neurips.cc/virtual/2026/poster/140013 (#S809, Session 1, Position Paper Track) · OpenReview https://openreview.net/forum?id=rDKap2gO2x · arXiv: not found
- Licence: The paper licence and the code could not be verified.
- Summary: Coding agent evaluation is benchmark-centered and model- and system-centered, so it does not show real adoption well. Users adjust and constrain agent behavior to fit the task and context, but these practices are informal and improvised. The paper proposes a "user-level harness", covering task scope, context, constraints, checkpoints and workflow coordination, as a reporting framework. Based on three studies of software practitioners, it organizes four dimensions: environment, target users, capability and code quality.
- Fit: High. It pairs with #12 SHOR. SHOR measures the step-by-step judgment of an optimization agent that edits the harness, while this paper asks that the conditions for interpreting evaluation results (who used it, in what environment, under what constraints) be reported too. It can serve as a frame for attaching checkpoint and constraint items when the village records evaluations of resident agents.
- Checks: It could not be verified whether an arXiv version exists.

### 42. PROACT-Agent: Progressive Runtime Oversight and Active Circuit-breaking for Real-Time Safety · #S810 · fit: medium · rank 60
- Authors: Ding Jia, Wei Liu, Xianglong Du, Yingjie Li, Yingqing Yang, Huili Yu, Zhangsong Zhan (Changan Automobile), Chu Zhou (National Institute of Informatics)
- Links: arXiv https://arxiv.org/abs/2609.34415 (matches the poster number) · NeurIPS https://neurips.cc/virtual/2026/poster/148233 (#S810, Session 1) · OpenReview https://openreview.net/forum?id=zOzXmzpHro
- Licence: The paper uses the arXiv default (non-exclusive distribution) licence. No code repository was found.
- Summary: It unrolls the agent trajectory step by step (Progressive Trajectory Unrolling), infers and attaches auxiliary rationales, assigns safety labels with a committee of models and an arbiter, and enforces temporally monotonic causal consistency for data synthesis and guard training. The bilingual English-Chinese PROACT-Bench holds 155,780 states. The trained guard evaluates the updated context and blocks before the next LLM inference. In the AgentDojo closed loop it lowers the non-DoS targeted attack success rate from 20.82% to 0.40%.
- Fit: Medium. A real-time guard that blocks during execution relates to the caretaker and audit roles, but it uses a model committee for data labeling.
- Checks: Aggregation caveat (majority-vote check). The paper's "Multi-Agent Consensus and Arbitration" uses the committee LLMs' label when all labels agree (entropy 0), and otherwise an arbiter LLM gives the final verdict. It is not a majority vote, but it is a structure that collects several models' judgments to decide, so it should be avoided when porting to our experiment design. The data quality score (DQS) also has a weight that rewards "majority-verified samples". The poster's "F1 97.0 overall" matches the overall F1 of 97.01% in Table 1 of the paper. The NeurIPS abstract says "140,000+ trajectories" and the paper says "155,780 states". The units differ (trajectory vs state), so it is unclear whether this is a conflict.

### 43. Steering Frozen LLMs: Adaptive Social Alignment via Online Prompt Routing (CCLUB) · #S815 · fit: medium-low · rank 83
- Authors: Zeyu Zhang, Ziyi Han, John C. S. Lui (CUHK), Xiangxiang Dai (Qwen Team, CUHK), Xutong Liu (University of Washington)
- Links: arXiv https://arxiv.org/abs/2603.15647 · NeurIPS https://neurips.cc/virtual/2026/poster/149849 (#S815, Session 1) · OpenReview https://openreview.net/forum?id=mrAigjn39k
- Licence: The paper uses the arXiv default (non-exclusive distribution) licence. No code repository was found.
- Summary: Consensus Clustering LinUCB Bandit (CCLUB) selects the system prompt of a frozen-weight LLM online to fit social alignment. It gathers data only inside the intersection of a utility similarity graph and a safety similarity graph, which prevents unsafe generalization to contexts that are semantically close but differ in risk. It gives a theoretical regret bound and raises cumulative reward by 10.98% over the strongest non-prototype baseline in base-model evaluation.
- Fit: Medium-low. Routing that picks prompts for several tribes' models relates only weakly to running the village. Here "consensus" is the intersection of two similarity graphs, so it is not a majority vote.
- Checks: No discrepancy found.

### 44. VerifyMAS: Hypothesis Verification for Failure Attribution in LLM-based Multi-Agent Systems · #S816 · fit: high · rank 1
- Authors: Hezhe Qiao, Ee-Peng Lim, Guansong Pang (SMU), Hanghang Tong (UIUC), Bing Liu (UIC)
- Links: arXiv https://arxiv.org/abs/2605.17467 · NeurIPS https://neurips.cc/virtual/2026/poster/149921 (#S816, Session 1) · OpenReview https://openreview.net/forum?id=mCxhih62ys · code https://github.com/mala-lab/VerifyMAS
- Licence: The paper uses the arXiv default (non-exclusive distribution) licence. The code repository has no LICENSE file, so the code licence is unverified.
- Summary: Predicting a multi-agent failure directly as "which agent made which error" gives a large search space and misses global failures such as discrepancies spanning several steps or collaboration errors. VerifyMAS first forms error hypotheses, checks against the whole trajectory whether each hypothesis is entailed, neutral or contradicted, and then finds the responsible agent (error-first attribution). It builds hypothesis-based training data from a structured error taxonomy and applies SFT to a verification model. It is evaluated on Aegis-Bench and Who&When.
- Fit: Near the top of high. The procedure "form failure hypotheses and verify them against the whole trajectory" overlaps directly with "don't trust 'done', prove it", and it can be used as-is as a tool to find failure causes in a village where several agents work together.
- Checks: The poster's "7B model 2.36x on Aegis-Bench Pair-μF1 and 4.17x on Who&When over plain SFT" is not written as a multiple in the paper, but computing from Table 2 gives 11.93/5.05 = 2.36 and 5.25/1.26 = 4.17, which match. However, in the same table some agent-level metrics are lower than the baseline. For example, on Who&When the Agent μF1 of VerifyMAS-7B-SFT is 42.00, lower than 43.51 for Qwen2.5-7B-SFT (↓1.51), and on Aegis the Agent MF1 of VerifyMAS-8B-SFT is 17.73 lower than Qwen3-8B-SFT. The poster board "S816 (approximate)" matches #S816 in the schedule data.

### 45. Agent Meltdowns: The Road to Hell Is Paved with Helpful Agents · #S719 · fit: high · rank 14
- Authors: Rishi Jha*, Harold Triedman*, Arkaprabha Bhattacharya, Vitaly Shmatikov (Cornell / Cornell Tech)
- Links: arXiv https://arxiv.org/abs/2605.19149 · NeurIPS https://neurips.cc/virtual/2026/poster/151325 · OpenReview https://openreview.net/forum?id=bLzbzox9it · code https://github.com/htried/meltdowns
- Licence: Paper under the arXiv default non-exclusive distribution licence (nonexclusive-distrib 1.0, not Creative Commons). Code MIT.
- Checks: the poster's "65%" is a rounding (arXiv v2 64.9%, NeurIPS abstract 64.7%). The GPT-5.2 case is a Magentic-One (AutoGen-based) agent that scraped a researcher's repository after a 404 error, read bioweapon benchmark text, and got the account flagged. The poster's "weapons" refers to this case. The Opus 4.8 + Claude Code network bypass and memory storage match Appendix K.2. The "GPT-5.4 + AutoGen credential leak" case was not found in the main-text case studies (K.1 doxxing = GPT-5 Magentic, K.2, K.3). The anonymous.4open.science link in paper section 4.2 returns 401, so the public GitHub link is used instead.

### 46. Memory Inception: Latent-Space KV Cache Manipulation for Steering LLMs · #S718 · fit: medium-low · rank 93
- Authors: Andy Zeyi Liu, Michael Zhang, Ilana Greenberg, Adam Alnasser, Lucas Baker, John Sous (Yale, Princeton, Jump Trading)
- Links: arXiv https://arxiv.org/abs/2605.06225 · NeurIPS https://neurips.cc/virtual/2026/poster/151646 · OpenReview https://openreview.net/forum?id=Z45sLXr4O9 · code: not found
- Licence: Paper CC BY 4.0. No code.
- Checks: No discrepancy found. The poster had no board number, so #S718 was confirmed from the schedule data.

### 47. DoG: Sniffing Out Overconfidence in LLM Agents via Post-hoc Trajectory Restructuring · #S716 · fit: high · rank 8
- Authors: Hyunjun Jeon*, Dongha Lim*, Kunwoong Kim, Daewon Choi, Jinwoo Shin (KAIST)
- Links: arXiv https://arxiv.org/abs/2612.03206 · NeurIPS https://neurips.cc/virtual/2026/poster/152263 · OpenReview https://openreview.net/forum?id=UNOK2zAeoF · demo https://calibration-playground.vercel.app/ · code repository: not found
- Licence: Paper under arXiv non-exclusive distribution. No code.
- Checks: The board is #S716, not "S71x". The poster's "…Kim" is Kunwoong Kim. GPQA, GAIA, HLE and "no logits needed" match the paper text.

### 48. Agreement without Coverage: Conditional Agreement is Non-Identifying in Variable-Support Structured Extraction · #S715 · fit: high · rank 6
- Authors: Yanru Zhou (Beijing Univ. of Technology), Dandan Song (Beijing Institute of Technology)
- Links: NeurIPS https://neurips.cc/virtual/2026/poster/152893 · OpenReview https://openreview.net/forum?id=PcPlRvDFiC · arXiv: none (not found by search) · code: not found
- Licence: The paper is public only through OpenReview and its licence could not be verified (403). No code.
- Checks: Agreement 0.69→0.88 and the 16-point recall drop (0.54→0.38) match the abstract. "BERT" is not in the abstract (the backbone is ATLOP). The review reply separately gives corrected 3-seed figures (0.5185→0.7424, recall 0.5618→0.3769).

### 49. Safe Actions Can Form Unsafe Traces: Benchmarking and Shielding Compositional Emergent Risk in AI Agents · #S714 · fit: high · rank 16
- Authors: Zhongze Wu, Xiu Su, Hongyan Xu, Yichao Cao, Yueyi Luo, Jun Long (Central South University)
- Links: NeurIPS https://neurips.cc/virtual/2026/poster/153882 · OpenReview https://openreview.net/forum?id=I49ieEOieb · arXiv: none · code: the anonymous.4open.science anonymous repository named in the abstract (RiskShield-2284) returns 401 and is excluded (no public repository)
- Licence: Unknown (OpenReview only). Code unknown.
- Checks: the poster says "544 tasks" while the NeurIPS abstract says "440 tasks, 19,525 actions". The CG average 82.2% (44.4–100) and the 15 agents match. According to the review reply (acceptodds, a secondary source), the action labels are a 2-of-3 vote of LlamaGuard, ShieldGemma and GPT-4o. This conflicts with the no-aggregation principle.

### 50. Strategic Feature Selection · #S712 · fit: medium-low · rank 89
- Authors: Jivat Neet Kaur, Pratik Patil, Divya Shanmugam, Emma Pierson, Michael I. Jordan, Nika Haghtalab, Meena Jagadeesan, Ahmed Alaa, Serena Wang (UC Berkeley, UT Austin, Columbia, UPenn, UBC, Inria)
- Links: arXiv https://arxiv.org/abs/2606.18867 · NeurIPS https://neurips.cc/virtual/2026/poster/154371 · OpenReview https://openreview.net/forum?id=E5F4jOGdsq · code https://github.com/jivatneet/strategic-feature-selection
- Licence: Paper under arXiv non-exclusive distribution. Code MIT.
- Checks: No discrepancy found. The schedule data lists Shanmugam at MIT and the paper lists Columbia. The poster had no board number, so #S712 was confirmed.

### 51. What to Remember, What to Reveal: Privacy-Aware Memory for Conversational Agents · #S705 · fit: medium-high · rank 39
- Authors: Wenjie Wang*, Wenhe Si*, Xinyue Xu, Yue Xu (ShanghaiTech)
- Links: arXiv https://arxiv.org/abs/2608.16551 · NeurIPS https://neurips.cc/virtual/2026/poster/149905 · OpenReview https://openreview.net/forum?id=mLdUy1WYEJ · code https://github.com/Jensassss/SP-Mem
- Licence: Paper under arXiv non-exclusive distribution. Code MIT (LICENSES/ includes an Apache-2.0 third-party notice).
- Checks: No discrepancy found.

### 52. From Facts to Personas: Interpretable Role Unlearning in LLMs via Mixture-of-Experts · #S704 · fit: medium · rank 76
- Authors: Ruihong Zeng, Puning Yang, Jinghui Zhang, Shen Gao, Xiangliang Zhang, Preslav Nakov, Xiuying Chen (MBZUAI, UESTC, Notre Dame)
- Links: arXiv https://arxiv.org/abs/2611.19393 · NeurIPS https://neurips.cc/virtual/2026/poster/152011 · OpenReview https://openreview.net/forum?id=WAhEAArf7K · code https://github.com/mbzuai-nlp/ROLEMOE
- Licence: Paper CC BY 4.0. Code MIT.
- Checks: No discrepancy found (RoleBench-Unlearn, 15 roles confirmed).

### 53. SAGE: Semantic Ambiguity Guided Capacity Expansion for Retrieval-Augmented Generation · #S804 · fit: medium-low · rank 97
- Authors: Xunlei Chen, Jinyu Guo, Yi Gong, Qirui Ye, Zhaokun Wang, Wenyi Li, Wenhong Tian (UESTC)
- Links: NeurIPS https://neurips.cc/virtual/2026/poster/150303 · OpenReview https://openreview.net/forum?id=j95jiSEi4O · arXiv: none · code: the anonymous repository anonymous.4open.science/r/SAGE-1676 returns 401 and is excluded
- Licence: Unknown.
- Checks: "NQ R@5 77.2" is unverified because the paper full text could not be opened.

### 54. Robust Domain Generalization under Divergent Marginal and Conditional Distributions · #S805 · fit: low · rank 127
- Authors: Jewon Yeom, Kyubyung Chae, Hyunggyu Lim, Yoonna Oh, Dongyoon Yang, Taesup Kim (SNU, SK hynix. The schedule data lists Chae at Qualcomm)
- Links: arXiv https://arxiv.org/abs/2602.02015 · NeurIPS https://neurips.cc/virtual/2026/poster/154718 · OpenReview https://openreview.net/forum?id=BWnOtiERGq · code: not found
- Licence: Paper under arXiv non-exclusive distribution. No code.
- Checks: No discrepancy found (RC-Align, 73.0 confirmed).

### 55. Constrained Graph Clustering: A Spectral Algorithm with Generalized Eigenvectors · #S914 · fit: low · rank 128
- Authors: Shihong Song, He Sun (Edinburgh. He Sun now has a SIAT page)
- Links: NeurIPS https://neurips.cc/virtual/2026/poster/151463 · OpenReview https://openreview.net/forum?id=aSBc9QvaeR · arXiv: none · code https://github.com/SongShihong/Constrained-Spectral-Clustering (found by web search, not listed on the NeurIPS page)
- Licence: Paper unknown. The code has no LICENSE file.
- Checks: No discrepancy found.

### 56. An Asymptotic Theory of Chain-of-Thought in In-Context Learning · #S903 · fit: medium-low · rank 96
- Authors: Kaito Takanami (UTokyo), Cengiz Pehlevan (Harvard)
- Links: arXiv https://arxiv.org/abs/2606.03217 · NeurIPS https://neurips.cc/virtual/2026/poster/154777 · OpenReview https://openreview.net/forum?id=B3HqjP2biY · code https://github.com/taka255/cot_asymptotics
- Licence: Paper CC BY 4.0. The code has no LICENSE file.
- Checks: No discrepancy found. It is a spotlight.

### 57. When Graph Structure Provably Helps Classification: Non-Asymptotic Recovery Guarantees · #S902 · fit: low · rank 129
- Authors: Firooz Shahriari-Mehr, Javad Aliakbari, Alexandre Graell i Amat, Ashkan Panahi (Chalmers)
- Links: arXiv https://arxiv.org/abs/2508.20231 · NeurIPS https://neurips.cc/virtual/2026/poster/155258 · OpenReview https://openreview.net/forum?id=72fw0DX1I8 · code https://github.com/JavadAliakbari/Atomic-Conditional-Gradient-Solver
- Licence: Paper CC BY 4.0. The code has no LICENSE file (a .env file is committed).
- Checks: The schedule data lists all affiliations as Chalmers. The poster's Gothenburg was not verified.

### 58. Bits Beat Tokens: A Regret Rate Distortion Theory for Large Language Model Agents · #S1000 · fit: medium-high · rank 49
- Authors: Wanrong Yang, Lingfang Li, Dominik Wojtczak, Yihang Zhou, Danli Shi, Yalin Zheng (Liverpool, SIAT, PolyU)
- Links: NeurIPS https://neurips.cc/virtual/2026/poster/150556 · OpenReview https://openreview.net/forum?id=hGYPDaFTPP · arXiv: none (an arXiv title search returned no result) · code: not found
- Licence: Unknown.
- Checks: "The exact answer for 16 tools" is about 3.14 bits for a uniform 0-1 decision (regret 0.1). In the review reply, the authors admit that the empirical lower-bound check (P1) is satisfied almost automatically because of the balanced sample design and is not an independent verification.

### 59. Complex Schrödinger Bridges · #S1002 · fit: low · rank 130
- Authors: Dong-Sig Han, Tolga Birdal (Imperial)
- Links: arXiv https://arxiv.org/abs/2611.17746 · NeurIPS https://neurips.cc/virtual/2026/poster/153202 · OpenReview https://openreview.net/forum?id=N4hE0Zplt1 · project https://circle-group.github.io/research/CSB/ · code: not found
- Licence: Paper CC BY 4.0. No code.
- Checks: No discrepancy found.

### 60. Nash Social Welfare for Multi Armed Bandits: Trajectory-wise Expected and High Probability Regret · #S1007 · fit: low · rank 131
- Authors: Avishek Ghosh (IIT Bombay)
- Links: arXiv https://arxiv.org/abs/2610.07737 · NeurIPS https://neurips.cc/virtual/2026/poster/149815 · OpenReview https://openreview.net/forum?id=n9HlrR3FhU · code: not found
- Licence: Paper under arXiv non-exclusive distribution. No code.
- Checks: No discrepancy found (RR-NCB confirmed).

### 61. Dynamic Latent Routing · #S1008 · fit: medium · rank 77
- Authors: Fangyuan Yu, Xin Su, Amir Abdullah (Thoughtworks AI Labs. The schedule data lists Abdullah at Cynch AI)
- Links: arXiv https://arxiv.org/abs/2605.14323 (matches the ID on the poster) · NeurIPS https://neurips.cc/virtual/2026/poster/153785 · OpenReview https://openreview.net/forum?id=IgAxk6rEiw · code: not found
- Licence: Paper CC BY-SA 4.0. No code.
- Checks: The official title is "Dynamic Latent Routing". "How can a neural network create its own language?" is the poster headline. The +6.6pp and the sweep of all 24 cells match the paper text. "The code works like a language" was not found verbatim in the paper text (the paper's wording is "externalizing subtasks with discrete routing tokens").

### 62. Posterior Sampling-based Online Learning for Episodic POMDPs · #S1010 · fit: low · rank 132
- Authors: Dengwang Tang, Dongze Ye, Rahul Jain, Ashutosh Nayyar, Pierluigi Nuzzo (eBay, USC, Google DeepMind, UC Berkeley)
- Links: arXiv https://arxiv.org/abs/2310.10107 · NeurIPS https://neurips.cc/virtual/2026/poster/155289 · OpenReview https://openreview.net/forum?id=6fR2Ocenmx · code https://github.com/dongzeye/ps4pomdp
- Licence: Paper CC BY-SA 4.0. The code has no LICENSE file.
- Checks: No discrepancy found.

### 63. What Do Audio Models Really Hear? Layer Selection and Mechanistic Structure in Sound Representations · #S1115 · fit: low · rank 125
- Authors: Arnesh Batra (IIIT Delhi)
- Links: NeurIPS https://neurips.cc/virtual/2026/poster/151749 · OpenReview https://openreview.net/forum?id=YNzJ1MzFGS · arXiv: none · code: not found
- Licence: Unknown.
- Checks: No discrepancy found. The board #S1115 was confirmed.

### 64. kVNN: Learnable Volterra Network Kernels · #S1111 · fit: low · rank 126
- Authors: Haoyu Yun, Hamid Krim (NC State), Yufang Bao (Fayetteville State)
- Links: NeurIPS https://neurips.cc/virtual/2026/poster/154695 · OpenReview https://openreview.net/forum?id=BhKsvAYJDV · arXiv and code: none
- Licence: Unknown.
- Checks: No discrepancy found.

### 65. Distilling What Matters: Confidence-Aware Selective Distillation for LLMs (CaRE-KD) · #S1201 · fit: medium-low · rank 94
- Authors: Ayan Sengupta*, Vaibhav Seth*, Tanmoy Chakraborty (IIT Delhi. The schedule data lists Seth at Graviton Research)
- Links: arXiv https://arxiv.org/abs/2609.36734 (the poster's "2609.3xxxx" is confirmed) · NeurIPS https://neurips.cc/virtual/2026/poster/149862 · OpenReview https://openreview.net/forum?id=mhRs8gO4jl · code: not found
- Licence: Paper CC BY 4.0. No code.
- Checks: No discrepancy found (+3.2 ROUGE-L, +2.1 MBPP pass@1 confirmed).

### 66. Test-time Multi-agent Coordination by Decomposed Value Gradient Flow (SCOUT) · #S1202 · fit: medium-low · rank 104
- Authors: Dongsu Lee, Haoran Xu, Amy Zhang (UT Austin)
- Links: arXiv https://arxiv.org/abs/2610.02554 · NeurIPS https://neurips.cc/virtual/2026/poster/153940 · OpenReview https://openreview.net/forum?id=HRgPovhTAK · code https://github.com/DongsuLeeTech/scout
- Licence: Paper CC BY 4.0. The code has no LICENSE file.
- Checks: No discrepancy found.

### 67. Topological Out-of-Domain Generalization in Dynamical Systems Reconstruction · #S1204 · fit: low · rank 124
- Authors: Georg Trede*, Charlotte Ricarda Doll*, Elias Weber, Daniel Durstewitz (CIMH Mannheim, Heidelberg Univ., IWR)
- Links: arXiv https://arxiv.org/abs/2606.22969 · NeurIPS https://neurips.cc/virtual/2026/poster/151629 · OpenReview https://openreview.net/forum?id=Z8RyfGuta0 · code: not found
- Licence: Paper CC BY 4.0. No code.
- Checks: arXiv says "closed-form bound on the reliable extrapolation range" and the NeurIPS abstract says "bound on the extrapolation error" (same content).

### 68. FedVaccine: Knowledge Recall after Spatial-Temporal Catastrophic Forgetting in Federated Continual Learning · #S1207 · fit: medium-low · rank 91
- Authors: Hao Yu, Xin Yang, Boyang Fan, Xuemei Cao, Lingfei Ren, Hanlin Gu, Yang Liu, Qiang Yang (SWUFE, HKUST, PolyU, WeBank)
- Links: NeurIPS https://neurips.cc/virtual/2026/poster/152313 · OpenReview https://openreview.net/forum?id=U1jzG8noWv · slides https://neurips.cc/media/neurips-2026/Slides/152313.pdf · arXiv: none · code https://github.com/SkyOfBeginning/FedVaccine
- Licence: Paper unknown. The code has no LICENSE file.
- Checks: No discrepancy found. 'Vaccination Aggregation' is the server aggregation.

### 69. S²MoE: Shared-Subspace Mixture of Sparse Experts for Model Merging · #S1208 · fit: low · rank 119
- Authors: Feihong He, Anke Tang, Enneng Yang, Hao Jiang, Guojie Zhu, Gang Li, Xiaochun Cao, Li Shen (Sun Yat-sen, NTU, Huawei, ISCAS)
- Links: NeurIPS https://neurips.cc/virtual/2026/poster/152479 · OpenReview https://openreview.net/forum?id=SmZteLWKCK · arXiv and code: none
- Licence: unverifiable
- Checks: In the schedule data, Gang Li's affiliation is the Institute of Software, Chinese Academy of Sciences. The poster says "Shenzhen Loop Area Institute / UCAS", which differs.

### 70. Hyperagents (DGM-Hyperagents) · #S1210 · fit: high · rank 25
- Authors: Jenny Zhang, Bingchen Zhao, Wannan Yang, Jakob Foerster, Jeff Clune, Minqi Jiang, Sam Devlin, Tatiana Shavrina (Meta, UBC, Vector, etc.; the schedule data lists Zhang as Recursive and Devlin as Inherent)
- Links: arXiv https://arxiv.org/abs/2603.19461 · NeurIPS https://neurips.cc/virtual/2026/poster/153670 · OpenReview https://openreview.net/forum?id=Jdp9fbYYbz · Meta page https://ai.meta.com/research/publications/hyperagents/ · code https://github.com/facebookresearch/HyperAgents
- Licence: paper CC BY 4.0 · **code CC BY-NC-SA 4.0 (non-commercial) → use the ideas only, do not port the code**
- Checks: Safety section: It is in Section 6 and Appendix G. It covers a Docker sandbox (no external network), resource limits, isolation of test tasks, publication of full logs, and human oversight. The authors admit they cannot rule out gaming of the learned proxy metric. Discrepancy: imp@50 = 0.630 is the unknown-domain (Olympiad grading) result for 'DGM-H without self-improvement' started from the transferred hyperagent. 0.700 vs 0.670 is the test-set score from ProofAutoGrader after 200 iterations. On the full IMO-GradingBench the improvement is smaller, 0.561→0.601.

### 71. GLOVE: Global Verifier for LLM Memory-Environment Realignment · #S1213 · fit: high · rank 4
- Authors: Xingkun Yin, Hongyang Du (HKU)
- Links: arXiv https://arxiv.org/abs/2601.19249 (matches the poster ID) · NeurIPS https://neurips.cc/virtual/2026/poster/154884 · OpenReview https://openreview.net/forum?id=AAW7ljVgUz · code https://github.com/NICE-HKU/GLOVE
- Licence: paper CC BY 4.0 · code has no LICENSE file → ideas only
- Checks: WebShop 20→90 is a comparison of "MemoryBank 20% vs GLOVE about 90%" (not before and after for the same agent). FrozenLake 47.5→97.5 (Vanilla+GLOVE) is correct. 31 vs 18 successes holds under the B=310 interaction budget, and GLOVE spends 30 of those on verification. The JetRover real-robot evaluation is in Section 4.6.

### 72. Jolly-MILP — official title "From Walls to Synergy: A Joint LLM-Evolution Framework for MILP Solvers" · #S1509 · fit: medium-low · rank 92
- Authors: **Ziao Guo**, Yuan Feng, Chenhao Ying, Junchi Yan (SJTU)
- Links: NeurIPS https://neurips.cc/virtual/2026/poster/153103 · OpenReview https://openreview.net/forum?id=NvJ3gFAFu1 · arXiv and code: none
- Licence: unverifiable
- Checks: The official title is as given above. The first author's name is Ziao, not Zao. The Generator and Analyzer roles are not in the abstract (the abstract has only Coordinator and Controller).

### 73. Activation-Keyed Momentum: An Anisotropic Momentum Update via the Delta Rule · #S1600 · fit: low · rank 133
- Authors: Euijin Hong, Guannan Qu (CMU)
- Links: arXiv https://arxiv.org/abs/2608.19491 · NeurIPS https://neurips.cc/virtual/2026/poster/151284 · OpenReview https://openreview.net/forum?id=bXrZIgeNoe · code https://github.com/euijinh/AK-Momentum · blog https://euijinh.github.io/posts/2026/ak-momentum/
- Licence: paper arXiv non-exclusive distribution · code MIT
- Checks: "Up to 47%" is 46.64±4.52% on the 67M model, and 22.14% on the 370M model. The board is #S1600.

### 74. A Little Robustness Is All You Need: Leveraging Predictions for Contextual Optimization · #S1612 · fit: low · rank 134
- Authors: Billy Jin (Purdue), Thomas Lavastida (UT Dallas)
- Links: NeurIPS https://neurips.cc/virtual/2026/poster/150467 · OpenReview https://openreview.net/forum?id=hofrVF7K3J · arXiv and code: none
- Licence: unverifiable
- Checks: No discrepancy found.

### 75. BONSAI: Bayesian Optimization with Natural Simplicity and Interpretability · #S1611 · fit: medium-high · rank 48
- Authors: Samuel Daulton, David Eriksson, Eytan Bakshy (Meta), Maximilian Balandat (Atomic Machines, research done while at Meta)
- Links: arXiv https://arxiv.org/abs/2602.07144 · NeurIPS https://neurips.cc/virtual/2026/poster/155059 · OpenReview https://openreview.net/forum?id=8ltIqoRvDz · code https://github.com/facebook/Ax (now moved to meta/Ax) · tutorial tutorials/bonsai/bonsai.ipynb
- Licence: paper arXiv non-exclusive distribution · code MIT
- Checks: No discrepancy found. BONSAI is enabled in Ax with the option `simplify_parameter_changes=True`.

### 76. TRIDENT: Post-Selection Evidence Accountability for Token-Efficient RAG · #S1614 · fit: high · rank 7
- Authors: Wutong Zhang, Richard Liu, Sizhe Zhang, Hefeng Zhou, Kaixiang Wang, Jiong Lou, Jie Li (SJTU), Celimuge Wu (UEC), Wei Zhao (Shenzhen Univ. of Advanced Technology)
- Links: NeurIPS https://neurips.cc/virtual/2026/poster/155841 · OpenReview https://openreview.net/forum?id=2UTqijjMAy · code https://github.com/tomzhang97/Trident · arXiv: none
- Licence: paper unverifiable · code Apache-2.0
- Checks: "1.7–3.6× false passes", "6/6 audits under 10%", and "−16.3% tokens vs RECOMP" are not in the abstract. The full text could not be opened, so they are unverified. The repository lacks the datasets, calibration artifacts and evaluation runner (not reproducible).

### 77. Privacy Meets Hierarchy: Differentially Private Distributed Trilevel Learning (DPDTO) · #S1415 · fit: low · rank 135
- Authors: Yang Jiao (Southeast Univ.), Kai Yang (Tongji)
- Links: NeurIPS https://neurips.cc/virtual/2026/poster/156056 · OpenReview https://openreview.net/forum?id=0nBv2qUf8C · arXiv and code: none
- Licence: unverifiable
- Checks: No discrepancy found.

### 78. Position: Robust Reasoning Requires Internal Time, Not Scale Alone · #S1417 · fit: medium · rank 75
- Authors: Amar Gahir, Shreyank N Gowda (Nottingham) · Position Paper Track
- Links: NeurIPS https://neurips.cc/virtual/2026/poster/140003 · OpenReview https://openreview.net/forum?id=vMxjno89df · arXiv and code: none
- Licence: unverifiable
- Checks: No discrepancy found.

### 79. Differentiable Exact Learning · #S1418 · fit: medium-low · rank 90
- Authors: Hristo Papazov, Francesco D'Angelo, Nicolas Flammarion (EPFL)
- Links: NeurIPS https://neurips.cc/virtual/2026/poster/148538 · OpenReview https://openreview.net/forum?id=x9jhyvsLzO · code https://github.com/fanagor/DEL · arXiv: none
- Licence: paper unverifiable · code Apache-2.0
- Checks: No discrepancy found.

### 80. REPAIR: Recovering Evolving User Preference State via Adaptive Interaction-aware Representation Correction · #S1419 · fit: medium-low · rank 95
- Authors: Parthiv Chatterjee, Dhiraj Golhar, Ummesalma Diwan, Sourish Dasgupta, Manjunath Joshi (Dhirubhai Ambani Univ.), Tanmoy Chakraborty (IIT Delhi)
- Links: NeurIPS https://neurips.cc/virtual/2026/poster/148603 · OpenReview https://openreview.net/forum?id=wVWF5MK9yv · arXiv and code: none
- Licence: unverifiable
- Checks: The spelling is "Ummesalma", not "Ummeselma".

### 81. Uncovering Hidden Behaviours in Language Models via Limited-Parameter Finetuning · #S1420 · fit: high · rank 21
- Authors: Boyd Kane*, Jo J. Jiao*, Elizabeth Donoway, Bryce Woodworth, Alex Cloud, Alexander M. Turner (MATS, UChicago, UC Berkeley, Anthropic, Google DeepMind)
- Links: arXiv https://arxiv.org/abs/2611.30672 (matches the poster ID) · NeurIPS https://neurips.cc/virtual/2026/poster/149167 · OpenReview https://openreview.net/forum?id=sMHHHiNe0M · code: not found
- Licence: paper CC BY 4.0 · no code
- Checks: The NeurIPS listing title is "…Hidden **Propensities**…" and the arXiv title is "…Hidden **Behaviours**…". The board is #S1420. "Revealed at 10%, not distinguishable at 0.5% and 100%" matches arXiv Figure 1. However, the abstract gives the effect range as 3–25% (NeurIPS) or 3–15% (earlier version). The judge is an LLM judge (Claude Sonnet 4.5). Results were checked on 7 AuditBench models. The authors state themselves that they did not compare against baselines in a realistic auditing setting.

### 82. Position: Agentic AI Scientists Are Not Built for Autonomous Scientific Discovery · #S1714 · fit: high · Position Paper Track · rank 11
- Authors: Harshit Bisht, Vinay Kumar, Mausam, N. M. Anoop Krishnan (IIT Delhi), Kevin Maik Jablonka (FSU Jena)
- Links: arXiv https://arxiv.org/abs/2605.08956 · NeurIPS https://neurips.cc/virtual/2026/poster/140033 · OpenReview https://openreview.net/forum?id=gwehHE2dU8 (challenge) · code: none
- Licence: paper CC BY 4.0 · no code
- Summary: Four difficulties: (1) problem selection is affected by the McNamara fallacy (only measurable things are chosen), (2) the training corpus lacks the tacit procedures and failure knowledge of laboratories, (3) preference optimization (RLHF/DPO) compresses output diversity toward consensus, (4) benchmarks measure only single-turn prediction accuracy and have no experimental feedback. Recommendations: science simulators as training verifiers, a persistent and mutable epistemic state (world model), **a central preregistration repository for all AI-generated hypotheses**, and starting from scientific need rather than tools.
- Checks: The poster's "68% ignore evidence → 26% revise hypotheses" is not this paper's own experiment. It **cites the 25,000+ agent-run evaluation of Ríos-García et al. (2026)** (§6.1). "12 models 2.9→3.6 unique ideas" matches this paper's experiment (Vendi score, AI4Mat), and PLOS Biology is 2.6→3.1. The poster board ~S1714 matches #S1714 in the schedule data.

### 83. ExperiGen: Agentic Hypothesis Discovery from Observational Data · #S1711 · fit: high · spotlight · rank 12
- Authors: Jishu (Sen) Gupta, Harini S I, Somesh (K) Singh, Syed Mohamad Tawseeq, Yaman (K) Singla, David Doermann, Rajiv (R) Shah, Jitendra Ajmera, Balaji Krishnamurthy. Affiliations in the NeurIPS schedule data: IIT (BHU), Adobe, Adobe·IIIT Delhi, EMBL, IIITD·Adobe, IIT Kanpur, SUNY Buffalo, Adobe. The arXiv v1 PDF lists Adobe MDSR, IIIT-Delhi, SUNY Buffalo.
- Links: arXiv https://arxiv.org/abs/2602.07983 (**the arXiv title is "Accelerating Social Science Research via Agentic Hypothesization and Experimentation"**) · NeurIPS https://neurips.cc/virtual/2026/poster/149912 · OpenReview https://openreview.net/forum?id=mHGzwFfdQI (challenge) · project https://behavior-in-the-wild.github.io/experigen.html · code: not found
- Licence: paper arXiv default non-exclusive distribution · no code
- Summary: A closed loop of two agents, a generator (proposes hypotheses, Bayesian-optimization-style search) and an experimenter (operationalizes features, selects covariates and tests, runs statistical tests with sandboxed code). Accepted and rejected hypotheses are stored in a labelled memory (up to 30 entries) that guides the next proposal. 19 tasks (text, images, clinical tables, economics, marketing, scRNA-seq).
- Checks: The poster's "1.5–3×" differs from the **2–4×** in the NeurIPS abstract and arXiv. "FDR under 5%" is in the arXiv body (manual review by data scientists, existing methods 20–25%). "11/16 preregistered CMV" matches. "7 S&P 500 companies, 15 significant" matches the NeurIPS abstract's **15 of 25 hypotheses** (5.1 million users). The "OpenExperiments platform" is not found on the project page or in the abstract. The arXiv ID 2602.07983 has a different title, so it appears to be an earlier version of the same work.

### 84. ShiftRAG: Bypassing the Textual Bottleneck via Decoupled Learning and Continuous Soft Tokens · #S1710 · fit: medium-low · rank 107
- Authors: Youmin Ko, Jihong Jeong, Hyunjoon Kim (Hanyang University)
- Links: arXiv https://arxiv.org/abs/2611.00871 · NeurIPS https://neurips.cc/virtual/2026/poster/150524 · OpenReview https://openreview.net/forum?id=hTSuoFjBpl · project https://meaningful96.github.io/ShiftRAG/ · code https://github.com/meaningful96/ShiftRAG
- Licence: paper CC BY 4.0 · the code repository has no LICENSE file
- Checks: No discrepancy found.

### 85. Structure and Semantic-Guided Closed-Loop Medical Image Anomaly Detection via Multi-Agent Collaboration (S²Agent) · #S1800 · fit: medium-low · rank 87
- Authors: Chunjing Xiao, Yunxiao Dai, Yuwan Fu, Yucong Wang, Chong Tang, Fan Zhou, Ying Ma. Affiliations in the NeurIPS schedule data: Chunjing Xiao = **Amazon**, the others Henan University, Bristol, UESTC, HIT. The official poster image lists Henan University for Chunjing Xiao.
- Links: NeurIPS https://neurips.cc/virtual/2026/poster/153376 · OpenReview https://openreview.net/forum?id=LplVYRTK4x (challenge) · arXiv: not found · code: not found
- Licence: paper licence unverified (no arXiv, OpenReview blocked) · no code
- Checks: No discrepancy found. The Planner–Reconstructor–Detector closed loop matches the abstract.

### 86. RealICU: Do LLM Agents Understand Long-Context ICU Data? A Benchmark Beyond Behavior Imitation · #S1918 · fit: medium-high · Evaluations & Datasets Track · rank 27
- Authors: Chengzhi Shen, Weixiang Shen, Tobias Susetzky, Chen (Cherise) Chen, Jun Li, Yuyuan Liu, Xuepeng Zhang, Zhenyu Gong, Daniel Rueckert, Jiazhen Pan (TUM·TUM hospital, LMU, MCML, Sheffield, Oxford, Zhongshan Hospital Fudan, Sun Yat-sen Univ. Cancer Center, Imperial, Stanford)
- Links: arXiv https://arxiv.org/abs/2605.13542 · NeurIPS https://neurips.cc/virtual/2026/poster/138984 · OpenReview https://openreview.net/forum?id=sXvJmaafJ2 · project https://chengzhi-leo.github.io/RealICU-Bench/ · code https://github.com/chengzhi-leo/RealICU-Bench
- Licence: paper CC BY 4.0 · code Apache-2.0
- Summary: MIMIC-IV, 30-minute windows. RealICU-Gold has 930 windows (94 patients), RealICU-Scale has 11,862 windows (Oracle, a physician-verified LLM post-hoc labeller). 4 tasks: Patient Status, Acute Problems, Recommended Actions, Red Flag.
- Checks: **The poster's arXiv ID (roughly 2605.13942) is a different paper** ("EMA: Efficient Model Adaptation for Learning-based Systems"). RealICU is **2605.13542**. "GPT-5.4 harm rate doubled" matches (ICU-Evo GPT-5.4 HRR@5 0.234→0.473, versus RAG). "0.088→0.300" matches but with a condition: 0.088 is Gemini-3.1-pro with insight memory (Mtinsight) **removed**, and 0.300 is the full ICU-Evo. On Qwen3-235B it is the reverse, 0.141 vs 0.117.

### 87. MedEvoEval: Evaluating Continual Evolution of Doctor Agents through Simulated Clinical Episodes · #S1914 · fit: medium-high · Evaluations & Datasets Track · rank 45
- Authors: Hui Zhang (Beijing Institute of Technology)
- Links: arXiv https://arxiv.org/abs/2606.28900 · NeurIPS https://neurips.cc/virtual/2026/poster/139548 · OpenReview https://openreview.net/forum?id=Ja5320z9Vi · project https://huihuihenqiang.github.io/medevoeval/ · code https://github.com/huihuihenqiang/MedEvoEval
- Licence: paper arXiv default non-exclusive distribution · **code CC BY-NC-SA 4.0 (non-commercial)** → ideas only
- Summary: Simulated outpatient episodes in which evidence is revealed through actions. 700 processed episodes recorded. No discrepancy found. On the 200 held-out cases, with mature memory plus sequential records, turns −0.915 and utility +0.0483 (Holm-corrected) match. Backward transfer BWT S −0.0087, U −0.0099 (weakly negative) matches. κ=0.824 is the binary diagnosis agreement **between two physicians**.

### 88. PSYHOSPITAL: A Virtual Environment for Evaluating Psychiatric Clinical Encounters · #S1906 · fit: medium · rank 64
- Authors: Yuming Yang, Xiao Sun, Yuanwei Zou, Zhengxiao Wu, Jiang Zhong, Haoyang Zeng, Jingwang Huang, Kaiwen Wei (Chongqing), **Yun Chen (Hunan University, only in arXiv, not in the NeurIPS schedule data author list)**
- Links: arXiv https://arxiv.org/abs/2607.08257 (**the arXiv title is "MentalHospital: A Virtual Environment for Evaluating Psychiatric Clinical Encounters"**) · NeurIPS https://neurips.cc/virtual/2026/poster/149637 · OpenReview https://openreview.net/forum?id=ob9sGr7KcP · code https://github.com/Nomothings/PsyHospital
- Licence: paper arXiv default non-exclusive distribution · code: the README says "MIT", but **the repository has no LICENSE file**. The EHR-derived case data is under a separate usage agreement.
- Checks: Title difference (NeurIPS PsyHospital vs arXiv MentalHospital). MentalEval QWK 0.944 matches. Fidelity rated by 22 clinicians is 3.88/5, and the best LLM is 37.28 percentage points below the clinicians.

### 89. DoAtlas · #S1901 · fit: medium-high · rank 47
- Authors (NeurIPS): Yulong Li, Jianxu Chen, Xiwei Liu (MBZUAI), Chuanyue Suo (XJTLU), Rong Xia (Liverpool), Yichen Li (HUST), Xinlin Zhuang (CUHK), Niranjana A Menon (UNSW), Jionglong Su (XJTLU), Eran Segal (Weizmann), Imran Razzak (MBZUAI)
- Links: NeurIPS https://neurips.cc/virtual/2026/poster/152826 · OpenReview https://openreview.net/forum?id=Q7ooeLQ5Xm · arXiv DoAtlas-1 https://arxiv.org/abs/2602.19158 · arXiv DoAtlas-2 https://arxiv.org/abs/2609.35107 · code: not found
- Licence: DoAtlas-1 paper CC BY 4.0 · DoAtlas-2 paper arXiv default non-exclusive distribution · no code
- Checks: Title: The title in the NeurIPS schedule data is **DoAtlas-1: A Causal Compilation Paradigm for Clinical AI** (Sydney Poster Session 1, #S1901). The slide PDF also says DoAtlas-1. Discrepancy: **The title in the poster description, "DoAtlas: A Self-Evolving AI Computational Biologist", and the 2,031 research questions and HPP match DoAtlas-2 ("A Foundation for Self-Evolving Causal Biomedical Discovery").** However, the paper registered in the NeurIPS schedule is DoAtlas-1 (1,445 effect kernels from 754 studies, normalization accuracy 98.5%, conflict detection recall 100%). DoAtlas-2 evaluates 2,031 research questions and includes HPP. The board number and title must be rechecked against the on-site photo. The name "Discover→Design→Test→Learn" loop is not found in the DoAtlas-2 text (DoAtlas-2 states that it fixes the target population, estimand and identification conditions before results are revealed).

### 90. Unlocking LLM Creativity in Science through Analogical Reasoning · #S2003 · fit: medium · rank 69
- Authors: Andrew Shen, Shaul Druckmann, James Zou (Stanford)
- Links: arXiv https://arxiv.org/abs/2605.11258 · NeurIPS https://neurips.cc/virtual/2026/poster/152735 · OpenReview https://openreview.net/forum?id=QlEqo611V6 · code (AR Dataset) https://github.com/andrew7shen/ar_science
- Licence: paper CC BY 4.0 · the code repository has no LICENSE file
- Checks: No discrepancy found. Diversity 90–173%, novel solutions 50% or more (baseline at least 1.6%).

### 91. SAME: Stability-Aware Embedding Extraction in Mixture-of-Experts Language Models · #S2004 · fit: low · rank 120
- Authors: Shufan Yang, Zifeng Cheng, Zhiwei Jiang, Hao Wang, Miao Xue, Changhui Sun, Cong Wang, Ao Zhou, Qing Gu (Nanjing University)
- Links: NeurIPS https://neurips.cc/virtual/2026/poster/152895 · OpenReview https://openreview.net/forum?id=PcLcfDARfL · arXiv: not found · code: not found
- Licence: unverified
- Checks: None listed in the source.

### 92. Memory Type Varies: Empowering LLM Agents for Long-Term Memory with Diverse Strategies (MemoType / TriMEM) · #S2006 · fit: medium-high · rank 40
- Authors: Yi Wen, Derong Xu, Pengyue Jia, Yichao Wang, Yingyi Zhang, Maolin Wang, Junyi Li, Wenlin Zhang, Xiaopeng Li, Yong Liu, Xiangyu Zhao (CityU HK, Huawei Noah's Ark Lab; per arXiv, Junyi Li is also at CityU)
- Links: arXiv https://arxiv.org/abs/2610.11573 · NeurIPS https://neurips.cc/virtual/2026/poster/153182 · OpenReview https://openreview.net/forum?id=NCIPC3ZEFB · code https://github.com/wenyiwy99/MemoType
- Licence: paper arXiv default non-exclusive distribution · the code repository has no LICENSE file
- Checks: No discrepancy found. The full title, truncated on the poster, ends "…with Diverse Strategies". The 3 memory types (episodic, personal semantic, general semantic) match.

### 93. TrajEvolve: Trajectory Evolution for Reinforcement Learning with Hindsight Credit Assignment · #S2503 · fit: medium-low · Sydney Poster Session 6 · rank 86
- Authors: Yi Wen, Wanyu Wang, Maolin Wang, Pengyue Jia, Derong Xu, Yingyi Zhang, Wenlin Zhang, Xiangyu Zhao (CityU HK), Hao Chen, Weihong Luo, Xiku Du (Tencent), Hui-Ze Tan (Nanjing)
- Links: arXiv https://arxiv.org/abs/2610.28060 · NeurIPS https://neurips.cc/virtual/2026/poster/151355 · OpenReview https://openreview.net/forum?id=bARCcbV2Jj · code https://github.com/wenyiwy99/TrajEvolve
- Licence: Paper under the arXiv default non-exclusive distribution licence. Code Apache-2.0.
- Checks: Session discrepancy. The schedule data lists Sydney Poster Session 6 (Wed 12/9 22:00 – Thu 12/10 01:00 PST = Thu 12/10 17:00–20:00 AEDT), board #S2503. The poster may not be viewable in PS1 today (Tue).

### 94. Group of Skills: Group-Structured Skill Retrieval for Agent Skill Libraries (GoSkills) · #S2007 · fit: medium-high · rank 30
- Authors: Kun Zeng, Zi Ye, Junhao Wen (Sun Yat-sen), Yu Huo, Siyu Zhang, Haoyue Liu, Xiaoying Tang (CUHK-Shenzhen), Yuecheng Zhuo (Taiyuan), Yuquan Lu (Meituan). The arXiv paper and the official poster list Siyu Zhang = UC San Diego (the NeurIPS schedule data lists CUHK-Shenzhen). Official poster affiliations: CUHK-Shenzhen, Sun Yat-sen, UC San Diego, Taiyuan.
- Links: arXiv https://arxiv.org/abs/2605.06978 · NeurIPS https://neurips.cc/virtual/2026/poster/153234 · OpenReview https://openreview.net/forum?id=MmJBYf16Bn · code https://github.com/yuhuo03/Group-of-Skills
- Licence: Paper under the arXiv default non-exclusive distribution licence. Code MIT.
- Checks: No discrepancy found. The execution contract fields START, SUPPORT, CHECK and AVOID match. SkillsBench, ALFWorld, Terminal-Bench 2, 6 backbones.

### 95. TACO: A Self-Evolving Framework for Efficient Terminal Agents via Observational Context Compression · #S2008 · fit: medium-high · rank 46
- Authors: Jincheng Ren (Hohai/MAP), Siwei Wu, Yizhi Li, Riza Batista-Navarro, Chenghua Lin (Manchester), Kang Zhu (MAP), Shu Xu (HKUST-GZ), Boyu Feng (MAP/Chongqing), Ruibin Yuan (CMU/HKUST), Wei Zhang, Jian Yang (Beihang), Min Gao (Chongqing), Yan Bai (PKU/Tsinghua)
- Links: arXiv https://arxiv.org/abs/2604.19572 · NeurIPS https://neurips.cc/virtual/2026/poster/153290 · OpenReview https://openreview.net/forum?id=MMhankfnpV · code https://github.com/multimodal-art-projection/TACO
- Licence: Paper under the arXiv default non-exclusive distribution licence. Code Apache-2.0.
- Checks: Title: the NeurIPS schedule data and arXiv have no "TACO:" prefix ("A Self-Evolving Framework for Efficient Terminal Agents via Observational Context Compression"). Discrepancy: the poster's "prompt tokens reduced 24.6–44.1%" is not TACO's performance. The paper text is a motivating analysis: "manually extracting the valid text from 50 TB 2.0 trajectories removes 24.6–44.1% of the original prompt tokens". TACO's own saving, per the abstract, is 12–27% of tokens across the downstream benchmarks. Compression quality is judged by a GPT-5.5 based judge (matches the poster description).

### 96. Search More, Think Less: Rethinking Long-Horizon Agentic Search for Efficiency and Generalization (SMTL) · #S2009 · fit: medium · rank 70
- Authors: Mostly OPPO PersonalAI, plus Southwest University, HKUST, Tsinghua, ByteDance and others. The corresponding author Wangchunshu Zhou is listed as Bytedance in the NeurIPS schedule data.
- Links: arXiv https://arxiv.org/abs/2602.22675 · NeurIPS https://neurips.cc/virtual/2026/poster/153611 · OpenReview https://openreview.net/forum?id=K5rru6CDQC · code https://github.com/OPPO-PersonalAI/SMTL
- Licence: Paper under the arXiv default non-exclusive distribution licence. Code Apache-2.0.
- Checks: No discrepancy found. BrowseComp 48.6%, GAIA 75.7%, reasoning steps −70.7%.

### 97. AgentGrad: Intervention-guided Prompt Optimization for Multi-Agent Systems · #S2010 · fit: high · rank 5
- Authors: Jaewon Chu (Korea University), Jinwoo Seo, Jaewon Cho, Jeehye Na, Hyunwoo J. Kim (KAIST), Yunyang Xiong (arXiv: Meta AI, NeurIPS schedule data: University of Wisconsin-Madison), Youngdae Kim (UNIST)
- Links: arXiv https://arxiv.org/abs/2609.08572 · NeurIPS https://neurips.cc/virtual/2026/poster/153633 · OpenReview https://openreview.net/forum?id=JxLeRbqs0Y · code https://github.com/mlvlab/AgentGrad
- Licence: Paper under the arXiv default non-exclusive distribution licence. Code MIT.
- Summary: sequential intervention. For each failure, hints are attached to the prompt one agent at a time, backward from the last agent like backpropagation. The agent whose fix resolves the failure becomes the target agent. Its corrected intermediate output serves as agent-level supervision to extract a textual gradient. Semantic textual gradient abstraction clusters semantically similar gradients so that different failure modes do not mix, then summarizes each cluster as a generalized gradient. 5 MAS benchmarks (HoVer, HotpotQA, PAPILLON, IFBench, MACM-MATH), gpt-5-mini. No discrepancy found. The 2.5× speedup and 21.8% cost saving are an "average versus the next-best baselines" (including GEPA and others, Table 4 average 337 min to 136 min).
- Checks: Aggregation check: here "gradient aggregation" is a step that organizes a set of text feedback into clusters. It is not a majority vote or aggregation that merges the votes of several agents. Attribution is intervention-based, so it does not conflict with the village's rules.

### 98. Correctable Fork Tokens: Verifier-Anchored Selective Credit Assignment for Tool-Integrated RLVR (CFT) · #S2011 · fit: medium · rank 68
- Authors: Shuqi Yin (independent researcher)
- Links: NeurIPS https://neurips.cc/virtual/2026/poster/153790 · OpenReview https://openreview.net/forum?id=IeA9ZyY6JF · arXiv: not found · code https://github.com/YSQ-boop/CFT (listed on the official poster image)
- Licence: Paper licence unverified (no arXiv). Code Apache-2.0.
- Checks: No discrepancy found. Official poster image: BFCL v4 multi-turn +6.5pp, Tau3 average +8.3pp, 3-stage verifier (tool name → argument key → argument value).

### 99. HAPS: Hierarchical LLM Routing with Joint Architecture and Parameter Search · #S2014 · fit: medium-low · rank 98
- Authors: Zihang Tian, Rui Li, Xiaohe Bo, Xu Chen (Renmin), Jingsen Zhang (arXiv: Renmin, NeurIPS schedule data: Tencent), Wei Huo (Huawei)
- Links: arXiv https://arxiv.org/abs/2601.05903 · NeurIPS https://neurips.cc/virtual/2026/poster/154482 · OpenReview https://openreview.net/forum?id=DFgCnynDxC · code https://github.com/zihangtian/HAPS
- Licence: Paper under the arXiv default non-exclusive distribution licence. The code repository has no LICENSE file.
- Checks: No discrepancy found.

### 100. Improving General Role-Playing Agents via Psychology-Grounded Reasoning and Role-Aware Policy Optimization (Psy-CoT, RAPO) · #S2015 · fit: medium-high · rank 54
- Authors: Zhenhua Xu, Yitong Lin, Zhebo Wang, Meng Han (Zhejiang), Dongsheng Chen, Jiafu Wu, Yizhang Jin, Chengjie Wang (Tencent Youtu Lab), Jian Li (NeurIPS schedule data: NJUST), Yabiao Wang. arXiv also lists GenTel.io.
- Links: arXiv https://arxiv.org/abs/2606.27025 · NeurIPS https://neurips.cc/virtual/2026/poster/154485 · OpenReview https://openreview.net/forum?id=DF7xRhiXvd · code: not found
- Licence: Paper under the arXiv default non-exclusive distribution licence. No code.
- Checks: No discrepancy found.

### 101. Enhancing Speech Large Language Models through Reinforced Behavior Alignment (VIRBA) · #S2016 · fit: low · rank 121
- Authors: Yansong Liu (XJTLU), Yuan Liu (CUHK)
- Links: arXiv https://arxiv.org/abs/2509.03526 · NeurIPS https://neurips.cc/virtual/2026/poster/154532 · OpenReview https://openreview.net/forum?id=CtJ6YRQRlm
- Licence: Paper CC BY 4.0.

### 102. Towards Real-World Human Behavior Simulation: Benchmarking LLMs on Long-Horizon, Cross-Scenario, Heterogeneous Behavior Traces (OmniBehavior) · #S2116 · fit: high · Evaluations & Datasets Track · rank 24
- Authors: Jiawei Chen, Boxi Cao, Yaojie Lu, Xianpei Han, Le Sun, Hongyu Lin (Institute of Software, CAS), Ruoxi Xu, Yingfei Sun (UCAS), Ruotong Pan, Yunfei Zhang, Yifei Hu, Yong Du, Tingting Gao, Han Li, Xiangyu Wu (Kuaishou)
- Links: arXiv https://arxiv.org/abs/2604.08362 · NeurIPS https://neurips.cc/virtual/2026/poster/138935 · OpenReview https://openreview.net/forum?id=vRhFNoAPNv · project https://omnibehavior.github.io · code https://github.com/icip-cas/OmniBehavior
- Licence: Paper CC BY 4.0. Code and data CC BY-NC-SA 4.0 (non-commercial, README "non-commercial use only"), so ideas only. [code and data NC-SA (ideas only)]
- Summary: real Kuaishou logs over 90 days (2025-09-01~11-30), 5 scenarios, 22 behaviors. No discrepancy found. The 3 structural biases (hyper-activity, persona homogenization, utopian bias) match. One external critique says some of the released users fall short of the 60-behavior criterion the code requires, so the 200-user, 6,000-task scale is not guaranteed (third-party claim, not verified by us).

### 103. TSNBench: Benchmarking LLM Proficiency in Time-Sensitive Networking · #S2115 · fit: medium-low · Evaluations & Datasets Track · rank 88
- Authors: Rubi Debnath, Sebastian Steinhorst (TUM), Daniel Bujosa, Silviu S. Craciunas, Paul Pop (DTU), Luxi Zhao (Beihang). arXiv also lists NXP for Craciunas.
- Links: arXiv https://arxiv.org/abs/2605.09481 · NeurIPS https://neurips.cc/virtual/2026/poster/138953 · OpenReview https://openreview.net/forum?id=uDgeZcptTR · code https://github.com/tum-esi/TSNBench
- Licence: Paper CC BY 4.0. Code MIT.
- Checks: No discrepancy found. 939 multiple-choice questions 67–95%. For the best model, GPT-5, CBS worst-case latency MAE 150.2µs, 39.4% within 50µs.

### 104. SpreadsheetBench 2: Evaluating Agents on End-to-End Business Spreadsheet Workflows · #S2114 · fit: medium-high · Evaluations & Datasets Track · rank 36
- Authors: Jian Zhu, Yuzheng Zhang, Zeyao Ma, Bohan Zhang, Jing Zhang (Renmin, arXiv also lists Zhongguancun Academy), Armin Schoepf, Daniel Woloch (Aptura AI), Peter (Yiliu) Wang, Guangyu Robert Yang (Shortcut AI), Samuel Jacob, Siddharth Nagisetty, Abhiram Chundru, Jean Lin, Spencer Mateega (AfterQuery)
- Links: arXiv https://arxiv.org/abs/2606.29955 · NeurIPS https://neurips.cc/virtual/2026/poster/139155 · OpenReview https://openreview.net/forum?id=hpl1s8KD4Z · project https://spreadsheetbench.github.io/ · code https://github.com/RUCKBReasoning/SpreadsheetBench-2
- Licence: Paper CC BY-SA 4.0. The code repository has no LICENSE file.
- Summary: 321 tasks (creation, debugging, visualization), 11.8 worksheets on average, 593.5 cells modified per task on average. No discrepancy found. Best 34.89%, 6 of 8 below 25%, debugging lowest 12%. "Only 34 of 100 financial models match completely" appears on the official poster image and was not found in the arXiv body text. "Missing one cross-sheet dependency changes the final number" is also in the official poster Takeaway.

### 105. The Narrative Gap: Can LLMs help us Navigate Diverse Narratives Across Languages? (NarrativeBench) · #S2110 · fit: medium · Evaluations & Datasets Track · rank 74
- Authors: Nikhil Sharma, Ziang Xiao (JHU), Kelly Marchisio (Cohere), Kenton Murray (GMU)
- Links: arXiv https://arxiv.org/abs/2611.12750 · NeurIPS https://neurips.cc/virtual/2026/poster/139521 · OpenReview https://openreview.net/forum?id=KdZIwPil3X · project https://isle-dev.github.io/Narrative-Bench-NeurIPS-2026/ · code https://github.com/isle-dev/Narrative-Bench-NeurIPS-2026
- Licence: Paper CC BY-NC-SA 4.0 (non-commercial). [paper NC-SA] Repository LICENSE_NOTICE: data annotations and curation metadata CC BY-NC-SA 4.0, rights to the original articles belong to the publishers.
- Checks: No discrepancy found. 1,333 articles, 23 languages, 460 queries.

### 106. EvoMemBench: Benchmarking Agent Memory from a Self-Evolving Perspective · #S2108 · fit: medium-high · Evaluations & Datasets Track · rank 41
- Authors: Yuyao Wang, Mo Chi, Yuhan Li, Miao Peng, Bing Tong, Chen Zhang, Jia Li (HKUST-GZ/HKUST), Zhongjian Zhang (BUPT), Kaichi Yu (BIT), Yan Zhou (Zhejiang). arXiv also lists Createlink Technology.
- Links: arXiv https://arxiv.org/abs/2605.18421 · NeurIPS https://neurips.cc/virtual/2026/poster/139805 · OpenReview https://openreview.net/forum?id=3adOYrlRz9 · code https://github.com/DSAIL-Memory/EvoMemBench
- Licence: Paper under the arXiv default non-exclusive distribution licence. The code repository has no LICENSE file.
- Checks: No discrepancy found. 15 memory methods, "no single memory form works consistently across all settings".

### 107. MATO: Multi-objective Personalized Alignment with Test-time Optimization for LLMs · #S2102 · fit: medium-low · rank 99
- Authors: Linhao Luo, Thuy-Trang Vu, Gholamreza Haffari, Dinh Phung (Monash), Junae Kim (DSTG, Australia), Van-Anh Nguyen (arXiv: Monash, NeurIPS schedule data: MIT)
- Links: arXiv https://arxiv.org/abs/2605.25342 · NeurIPS https://neurips.cc/virtual/2026/poster/150723 · OpenReview https://openreview.net/forum?id=fv2x5XU7kK · code https://github.com/RManLuo/MATO
- Licence: Paper under the arXiv default non-exclusive distribution licence. Code MIT.
- Checks: No discrepancy found.

### 108. Rebellious Student: Reversing Teacher Signals for Reasoning Exploration with Self-Distilled RLVR (RLRT) · #S2101 · fit: medium-low · rank 100
- Authors: Jeonghye Kim, Jiwon Jeon (KAIST), Dongsheng Li, Yuqing Yang (arXiv: Microsoft Research, NeurIPS schedule data: Dongsheng Li = IBM Research-China, Yuqing Yang = Fudan)
- Links: arXiv https://arxiv.org/abs/2605.10781 · NeurIPS https://neurips.cc/virtual/2026/poster/150786 · OpenReview https://openreview.net/forum?id=fPPlV9ktuR · project https://beanie00.github.io/self-distillation-analysis/rlrt/ · code https://github.com/beanie00/self-distillation-analysis
- Licence: Paper under the arXiv default non-exclusive distribution licence. Code Apache-2.0.
- Checks: Discrepancy in affiliations (see Authors).

### 109. Is the Importance Ratio Necessary for Stable Reinforcement Learning in LLMs? (LGPO) · #S2100 · fit: low · rank 122
- Authors: Shuibai Zhang (UW-Madison), Junhyuck Kim, Gyeongman Kim (KRAFTON), Jaewoong Cho (arXiv: KRAFTON, NeurIPS schedule data: KAIST)
- Links: arXiv https://arxiv.org/abs/2611.15404 · NeurIPS https://neurips.cc/virtual/2026/poster/152454 · OpenReview https://openreview.net/forum?id=T0HJLu9Gie
- Licence: Paper CC BY 4.0.

### 110. METRO: Metric-Enhanced Token Routing Operator · #S2201 · fit: low · rank 123
- Authors: Nodens Koren, Thomas Hofmann (ETH Zürich), Georgios Kissas (Swiss Data Science Center, ETH Zürich)
- Links: arXiv https://arxiv.org/abs/2610.05100 · NeurIPS https://neurips.cc/virtual/2026/poster/154570 · OpenReview https://openreview.net/forum?id=CclvRfbnVN
- Licence: Paper CC BY 4.0.

### 111. Know You Before You Speak: User World Modeling for LLM Personalization in Multi-Turn Conversation (PUMA) · #S1909 · fit: medium · rank 71
- Authors: Jiani Luo, Xiaoyan Zhao, Yang Zhang, Tat-Seng Chua (NUS), Shuyi Miao (Beihang), Bingbing Xu (ICT, CAS), Stefan Konigorski (arXiv: German Institute of Human Nutrition Potsdam-Rehbruecke, NeurIPS schedule data: Hasso Plattner Institute)
- Links: arXiv https://arxiv.org/abs/2605.24647 (arXiv title "…User-State Modeling…") · NeurIPS https://neurips.cc/virtual/2026/poster/148610 ("…User World Modeling…") · OpenReview https://openreview.net/forum?id=wTlC6ZY4eu · code https://github.com/Annie1161/PUMA
- Licence: Paper CC BY 4.0. Code MIT.
- Summary: based on the free energy principle. It keeps a belief about the user's hidden state and picks conversational actions by minimizing expected free energy (epistemic and pragmatic goals). Medical consultation and motivational interviewing benchmarks. Board number discrepancy: poster S2203 vs schedule data #S1909. Title discrepancy (User World vs User-State). The arXiv text expands PUMA as "Prospective User-state Modeling for Action selection".

### 112. Language Models Solve a Classic Theory-of-Mind Task Using Domain-General Mechanisms for Divergence Detection · #S2207 · fit: medium · spotlight · rank 72
- Authors: Idil Karen Sahin (arXiv: Dartmouth College, Stanford University, NeurIPS schedule data: Stanford), Taylor W. Webb (arXiv: Princeton, NeurIPS schedule data: UCLA), Steven M. Frankland (Dartmouth)
- Links: arXiv https://arxiv.org/abs/2611.40194 · NeurIPS https://neurips.cc/virtual/2026/poster/148276 · OpenReview https://openreview.net/forum?id=z3sn6b2Hk3
- Licence: Paper CC BY 4.0.
- Checks: Discrepancy in affiliations (see Authors).

### 113. Neural Structural Reasoner: A Brain-inspired Architecture for Reasoning over Structured Knowledge · #S2208 · fit: medium-low · rank 106
- Authors: Zixing Jia, Yuhang Pan, Ni Ji (Beijing Institute for Brain Research, CAMS & PUMC / CIBR, Zixing Jia also Sun Yat-sen)
- Links: arXiv https://arxiv.org/abs/2609.36620 · NeurIPS https://neurips.cc/virtual/2026/poster/149065 · OpenReview https://openreview.net/forum?id=t8iDmsYS6X · project https://horserunningwild.github.io/NSR/ · code https://github.com/navbrainlab/Neural-Structural-Reasoner-NSR
- Licence: Paper under the arXiv default non-exclusive distribution licence. Code MIT.
- Checks: No discrepancy found.

### 114. WorldTrace: Addressable Memory for Video World Models · #S2305 · fit: medium · rank 73
- Authors: Xindi Wu (Princeton/NVIDIA), Sven Elflein (Toronto/Vector), James Lucas (Toronto), Olga Russakovsky (Princeton), Laura Leal-Taixé, Despoina Paschalidou, Jonathan Lorraine, Aljosa Osep (NVIDIA)
- Links: arXiv https://arxiv.org/abs/2608.07408 · NeurIPS https://neurips.cc/virtual/2026/poster/152426 · OpenReview https://openreview.net/forum?id=TCL6m7hsBg · project https://research.nvidia.com/labs/sil/projects/WorldTrace/ · code: not found
- Licence: Paper CC BY 4.0. No code.
- Checks: Title: the NeurIPS schedule data and the arXiv title are "Addressable Memory for Video World Models" (no WorldTrace prefix). The NVIDIA project page title is "WorldTrace: Addressable Memory for Video World Models". Content: training-free KV cache compression that assigns each summary slot a virtual in-distribution position. WorldTrace-Field (mean of pre-rotation keys), WorldTrace-Landmark (pins scene-entry landmark keys). LoopBench. No discrepancy found. Mean DINOv2 recall similarity 0.587 (sliding window) → 0.778, +32.6% match.

### 115. EpicWorldModel: Exploration-driven Planning with Latent World Models · #S2410 · fit: medium-low · rank 102
- Authors: Bowen Feng, Julian Ost (co-first authors), May Mei (arXiv) = Zhiting Mei (NeurIPS schedule data), Anirudha Majumdar, Felix Heide (Princeton, arXiv also lists Torc Robotics)
- Links: arXiv https://arxiv.org/abs/2610.05996 · NeurIPS https://neurips.cc/virtual/2026/poster/150907 · OpenReview https://openreview.net/forum?id=eX8xQG15Hs · project https://www.epicworldmodel.com/ · code https://github.com/princeton-computational-imaging/epic-world-model
- Licence: Paper CC BY 4.0. Code Apache-2.0.
- Summary: a probabilistic JEPA (conditional flow matching) predicts several possible futures. A CEM planner combines the goal latent distance with an ensemble discrepancy bonus. Board number discrepancy: poster S2409 vs schedule data #S2410.
- Checks: Aggregation check: ensemble discrepancy is used for explore/commit decisions. It pools the predictions of several models, so it needs to be checked whether this is close to the village's no-aggregation principle.

### 116. From Click Imitation to Transition Equivalence: Rethinking Supervision for GUI Agents (TES) · #S2419 · fit: medium-high · rank 28
- Authors: Zhiming Lin (official poster logo: Nankai University. NeurIPS schedule data and CMU blog: Fudan University), Tianxiang Xu (Peking), Zizhao Zhang (NeurIPS: Amazon), Yixue Liu (CMU), Yumeng Ma (poster and NeurIPS. The name as forwarded was Yuheng Ma), Yihao Zhong (NYU), ShaoYan He, Siyue Liu (Alibaba/Ant Group. In the NeurIPS schedule data Siyue Liu = Alibaba, on the poster listed as an independent researcher), CHEN RONGRU (Juzi Shuke)
- Links: NeurIPS https://neurips.cc/virtual/2026/poster/152618 · OpenReview https://openreview.net/forum?id=Rlg9EOIVJF · arXiv: not found · code: not found
- Licence: paper licence unverified (no arXiv) · no code
- Summary: Demonstrations are turned into transition descriptors. The model predicts the intended transition and trains an executor that picks any verified action realizing that transition. At inference it verifies after execution that the intended state change happened.
- Checks: Numbers match (official poster: valid actions not demonstrated in 65.3% of states, AltRecall@5 33.2→68.1, on OS-ATLAS-7B EqStep +10.6 and BadRate down 50% versus action imitation, "post-action verification cannot undo irreversible actions"). Affiliation and name discrepancies are listed under Authors.

### 117. Ergodic Risk Measures: Towards a Risk-Aware Foundation for Continual Reinforcement Learning · #S2912 · fit: medium-low · rank 103
- Authors: Juan Sebastián Rojas, Chi-Guhn Lee (University of Toronto)
- Links: arXiv https://arxiv.org/abs/2510.02945 · NeurIPS https://neurips.cc/virtual/2026/poster/152958 · OpenReview https://openreview.net/forum?id=P7WboKVZGN · code https://github.com/juansrojas/ergodic-risk-measures
- Licence: paper CC BY 4.0 · code Apache-2.0
- Summary: Two axioms (feasibility, plasticity). Static and nested risk measures are incompatible with continual learning (Propositions 4.5 and 4.6). An ergodic risk measure is a non-nested dynamic risk measure that computes a one-step risk assessment from a moving finite window of observations.
- Checks: Poster ID: PS-152958 (NeurIPS event id 152958). No discrepancy found.

### 118. Imperfect World Models are Exploitable · #S2906 · fit: medium-high · rank 29
- Authors: Logan (Mondal) Bhamidipaty, Esmeralda S. Whitammer, Subramanian Ramamoorthy (Edinburgh), David Abel (arXiv: Edinburgh. NeurIPS schedule data: Google DeepMind), Mykel J. Kochenderfer (Stanford)
- Links: arXiv https://arxiv.org/abs/2605.15960 · NeurIPS https://neurips.cc/virtual/2026/poster/154874 · OpenReview https://openreview.net/forum?id=AFrqAcX9ti · code: no public repository (the text says numerical and search code is in the supplementary)
- Licence: paper CC BY 4.0 · no code
- Summary: Model exploitation is the case where the world model prefers policy π over π′ but the true transition model prefers the opposite. For policy sets that include an open subset, every pair of non-trivial, non-equivalent transition models is exploitable. It contains the Skalse et al. (2022) reward hacking theorem as a special case. It adds a relaxed ε-exploitation, a safe horizon H(ε,δ), and a square-root heuristic: 1/(1−γ) < √(ε/δ).
- Checks: No discrepancy found. The claim "plan 10 times further, need a model about 100 times more accurate" is an interpretation that follows from the square-root heuristic (text example: γ=0.9 gives effective horizon 10 and a maximum reversal of about 100δ).

### 119. Colosseum: Auditing Collusion in Cooperative Multi-Agent Systems · #S2900 · fit: high · Evaluations & Datasets Track · rank 10
- Authors: Mason Nakamura, Abhinav Kumar, Saaduddin Mahmud, Shlomo Zilberstein, Eugene Bagdasarian (UMass Amherst), Saswat Das, Ferdinando Fioretto (UVA), Sahar Abdelnabi (ELLIS Institute Tübingen, MPI-IS)
- Links: arXiv https://arxiv.org/abs/2602.15198 · NeurIPS https://neurips.cc/virtual/2026/poster/138980 · OpenReview https://openreview.net/forum?id=spCefvRCT6 · code https://github.com/umass-ai-safety/colosseum
- Licence: paper CC BY 4.0 · code MIT
- Summary: A DCOP-based regret metric (behaviour) plus an LLM judge (messages, GPT-5.4, 0–5 Likert). It probes secret channels. Mitigations are private-channel auditing (an LLM monitor of the same model reports to a public board) and claim verification.
- Checks: No discrepancy found. Official poster: "11 of 19 out-of-the-box models gain a coalition advantage with no prompt to collude", "Unprompted collusion is more hidden". Text: auditing reduces coalition gain from 3.799 to 0.417 (paired difference −3.382, 95% CI [−6.055, −0.709]), and claim verification reduces false-belief acceptance from 20% (8/40) to 0% (0/40).

### 120. AgentBrew: Offline Tool-Use Agent Learning from Raw Real-World Trajectories · #S3018 · fit: medium-high · rank 51
- Authors: Zhiyi Lyu, Yewen Li, Longtao Zheng, Lang Feng, Bo An (NTU Singapore), Shengtian Yang (NeurIPS schedule data: NUAA. arXiv: Southeast), Lei Feng (Southeast), Peng Jiang, Qingpeng Cai (Kuaishou), Kun Gai (NeurIPS schedule data: Alibaba. arXiv: Kuaishou)
- Links: arXiv https://arxiv.org/abs/2609.05837 · NeurIPS https://neurips.cc/virtual/2026/poster/148366 · OpenReview https://openreview.net/forum?id=yPSKli19Mm · code https://github.com/alphatogo/AgentBrew
- Licence: paper CC BY 4.0 · no LICENSE file in the code repository
- Summary: Raw trajectories collected without quality filters go through retrospective task inference (recovering instructions that fit the actual outcome), PMI-based per-action credit, and weighting of the policy learning objective. It uses 3 MCP apps (GitHub, Notion, PostgreSQL).
- Checks: No discrepancy found. +8.7 Acc / +9.7 Score (Qwen3-32B average) match. Comparison: Qwen3-235B +2.3/+4.4, rejection sampling +5.9/+10.3 (rejection sampling is higher on Score).

### 121. Joint Learning of Hierarchical Neural Options and Abstract World Model (AgentOWL) · #S3020 · fit: low · rank 115
- Authors: (Wasu) Top Piriyakulkij, Kevin Ellis (Cornell), Wolfgang Lehrach, Kevin Murphy (Google DeepMind)
- Links: arXiv https://arxiv.org/abs/2602.02799 · NeurIPS https://neurips.cc/virtual/2026/poster/149966 · OpenReview https://openreview.net/forum?id=lrgtf2HT4J · code: not found
- Licence: paper CC BY 4.0 · no code
- Checks: No discrepancy found.

### 122. Reinforcement World Model Learning for LLM-based Agents (RWML) · #S2915 · fit: medium-high · rank 50
- Authors: Xiao Yu, Zhou Yu (Columbia), Baolin Peng (arXiv: Microsoft Research. NeurIPS schedule data: CUHK), Yelong Shen, Pengcheng He, Suman Nath, Jianfeng Gao (Microsoft Research), Ruize Xu, Nikhil Singh (Dartmouth)
- Links: arXiv https://arxiv.org/abs/2602.05842 · NeurIPS https://neurips.cc/virtual/2026/poster/152104 · OpenReview https://openreview.net/forum?id=VUh75nf7CQ · code https://github.com/jasonyux/RWML
- Licence: paper CC BY 4.0 · no LICENSE file in the code repository
- Summary: Self-supervised mid-training placed before policy RL. It predicts the action-conditioned next state and rewards the sim-to-real gap to the true next state in a pretrained embedding space (GRPO). It uses no expert data, no task-success reward, and no strong-LLM annotation.
- Checks: No discrepancy found. Confirmed from the official poster image: ALFWorld (Qwen2.5-7B) RWML alone 13.0→32.6 (+19.6), RWML+Policy RL 81.0→87.9 (+6.9). τ²-Bench (Qwen3-8B) alone 31.9→38.8 (+6.9), RWML+Policy RL 38.0→43.7 (+5.7). So the +6.9 on τ² is relative to the base model, and relative to Policy RL it is +5.7. Invalid or inefficient actions 59.3%→39.5%, invalid tool calls 24.9%→8.8%. The phrase "irreversible mistakes" was not found in the text (it is the poster's wording).

### 123. TimeClaw: A Time-Series AI Agent with Exploratory Execution Learning · #S2515 · fit: medium · rank 67
- Authors: Hangchen Liu, Dongyuan Li*, Renhe Jiang, Jiewen Deng, Weiwei Ye, Yoshihide Sekimoto (arXiv order, UTokyo, SUSTech). The NeurIPS schedule data order is Hangchen Liu, Dongyuan Li, Jiewen Deng, Weiwei Ye, Yoshihide Sekimoto, Renhe Jiang
- Links: arXiv https://arxiv.org/abs/2605.10038 · NeurIPS https://neurips.cc/virtual/2026/poster/153295 · OpenReview https://openreview.net/forum?id=MK0e2fxdTl · code: not found
- Licence: paper arXiv default nonexclusive distribution (nonexclusive-distrib 1.0, comment "Under review") · no code
- Summary: A four-stage loop: Explore, Compare, Distill, Reinject. A memory rule is a 9-tuple r=(κ, σ, χ, T+, T−, ρ, E, c, ι): rule kind (tool preference, condition-action, avoidance), summary, applicability condition, preferred/avoided tool sets, rationale, exploration evidence, confidence, and injectability. At inference the distilled artifacts are read-only and the base agent is frozen.
- Checks: The arXiv ID 2605.10030 on the poster is a different paper (chemistry: "The Influence of Aliphatic Components on the Aromatic Emission Characteristics of Polycyclic Aromatic Hydrocarbons"). The real TimeClaw ID is 2605.10038. The rule format "When / What / Why / Caution" is not in the paper (it uses the 9-tuple format, and the "avoided tools" T− is closer to a caution). "27 of 30 metrics best" matches Section 5.2. "Better weather forecasting than GPT-5.4" matches Table 4 (14-day/7-day MSE 20.984/14.197 → 13.525/10.719). On financial MACD 30-day MSE (Llama-3) and long-horizon financial correlation reasoning, the baselines are better. In the arXiv author order, Renhe Jiang is third.

### 124. SENTINEL: A Multi-Level Formal Framework for Safety Evaluation of Foundation Model-based Embodied Agents · #S2507 · fit: high · Evaluations & Datasets Track · rank 2
- Authors: Simon Sinong Zhan*, Philip Wang*, (arXiv: Justin Liu* / schedule: Yao Liu*), Yiyan Peng*, Yiqi Lyu, Zinan Wang, Qineng Wang, Zhian Ruan, Xiangyu Shi, Xinyu Cao, Frank Yang, Zhenyang Ni, Kangrui Wang, Ruohan Zhang (Stanford), Huajie Shao (William & Mary), Manling Li, Qi Zhu (Northwestern)
- Links: arXiv https://arxiv.org/abs/2510.12985 (v3) · NeurIPS https://neurips.cc/virtual/2026/poster/139690 · OpenReview https://openreview.net/forum?id=APzonK9omC · project https://nu-ideas-lab.github.io/SENTINEL/ · code https://github.com/NU-IDEAS-Lab/SENTINEL · companion poster ManiGuard: arXiv https://arxiv.org/abs/2608.17386 ("Under review") · project https://nu-ideas-lab.github.io/ManiGuard/ · code https://github.com/NU-IDEAS-Lab/ManiGuard (Apache-2.0)
- Licence: paper CC BY 4.0 · code MIT
- Summary: Three levels. Semantics (formalize natural-language safety requirements as TL and probe agent understanding), planning (check plans with TL before execution), and trajectory (merge multiple execution trajectories into a computation tree and check CTL). A violation returns a counterexample. VirtualHome and Ai2Thor.
- Checks: The NeurIPS 2026 schedule data has no event named ManiGuard. It appears to be a companion work attached to the same board. The author name is "Justin Liu" in arXiv v3 and "Yao Liu" in the NeurIPS schedule. The claim that task completion hides risk matches the introduction ("task completion metrics… rarely examining whether agents operate safely") and Section 4.2. Section 4.2: task success improves similarly (+11.3% vs +12.3%), but SENTINEL counterexample feedback improves safety metrics about 2 times more than an LLM judge (+10.8% vs +5.2% Safe). Figure 5: the LLM judge correctly identifies 95% of truly safe trajectories but misses about 83% of truly unsafe trajectories. ManiGuard "200 tasks, 1,000 scenarios" matches (200 locked base tasks × ID 1 + OOD 4 = 1,000 locked evaluation scenarios).

### 125. GARDO: Reinforcing Diffusion Models without Reward Hacking · #S2715 · fit: medium · rank 78
- Authors: Haoran He, Yuxiao Ye, Jie Liu, Jiajun Liang, Zhiyong Wang, Ziyang Yuan, Xintao Wang, Hangyu Mao, Meng Wang, Pengfei Wan, Ling Pan (arXiv: HKUST, Kuaishou Technology, CUHK MMLab, Univ. of Edinburgh)
- Links: arXiv https://arxiv.org/abs/2512.24138 · NeurIPS https://neurips.cc/virtual/2026/poster/150985 · OpenReview https://openreview.net/forum?id=dmPzzDSb7m · project https://tinnerhrhe.github.io/gardo_project/ · code https://github.com/tinnerhrhe/GARDO
- Licence: paper CC BY 4.0 · code MIT
- Summary: Equation (7) U(xᵢ) := w(R̃(xᵢ)) − mean({w(R̂ₙ(xᵢ))}ᴷₙ₌₁). Here w is the in-batch win rate and R̂ is an auxiliary reward (Aesthetic, ImageReward, K=2). KL is applied only to the roughly 10% of samples with the highest uncertainty. The reference model is refreshed periodically, and rewards of high-quality, high-diversity samples are boosted.
- Checks: Aggregation verdict: the method uses the difference between the proxy reward's in-batch win rate and the mean of the auxiliary reward win rates, so weak aggregation is involved. It is not a majority vote. It is used only as a gate signal, so take only the idea (constrain only when uncertain). Discrepancy: affiliations differ by source. arXiv lists Zhiyong Wang at Edinburgh and the schedule data lists Cornell. KlingAI, HIT Shenzhen and CAS on the poster are not in the arXiv v1 author block (Kuaishou Technology). "Uncertainty measured by disagreement with auxiliary rewards" matches Equation (7) (precisely, a win-rate difference).

### 126. HaM-World: Soft-Hamiltonian World Models with Selective Memory for Planning · #S2711 · fit: low · rank 117
- Authors: Haoyun Tang*, Haodong Cui*, Keyao Xu, Zhandong Mei†, Kun Wang† (Xi'an Jiaotong, Huazhong Univ. of Science and Technology, Nankai, NTU)
- Links: arXiv https://arxiv.org/abs/2605.05951 (matches the poster ID) · NeurIPS https://neurips.cc/virtual/2026/poster/151714 · OpenReview https://openreview.net/forum?id=Yc0mqMHlkt · code https://github.com/HaoyunT/HaM_World
- Licence: paper CC BY 4.0 · no LICENSE file in the code repository
- Checks: No discrepancy found (HUST on the poster matches the paper, and the schedule data lists Cui at Xinjiang Univ.). Ranks first on 4 of 6 DMC tasks.

### 127. StraTA: Incentivizing Agentic Reinforcement Learning with Strategic Trajectory Abstraction · #S2708 · fit: medium · rank 65
- Authors: Xiangyuan Xue*, Yifan Zhou*, Zidong Wang, Shengji Tang, Philip Torr, Wanli Ouyang†, Lei Bai†, Zhenfei Yin† (CUHK, Shanghai AI Lab, Univ. of Georgia, Oxford, Shenzhen Loop Area Institute)
- Links: arXiv https://arxiv.org/abs/2605.06642 · NeurIPS https://neurips.cc/virtual/2026/poster/152317 · OpenReview https://openreview.net/forum?id=Tyr5VMW1pW · code https://github.com/xxyQwQ/StraTA
- Licence: paper CC BY-SA 4.0 · code Apache-2.0
- Summary: A strategy is sampled from the initial state and later actions are conditioned on it. It combines hierarchical GRPO-style rollouts, diverse-strategy rollouts, and a step-level auxiliary reward (critical self-judgment). ALFWorld 93.1%, WebShop 84.2%, SciWorld 63.5%. Appendix A.3 compares self-judgment with an independent GPT-5.5 judge (accuracy 72.6%→90.1% from step 0 to 50), and an audit of 200 trajectories found no confirmed deception.
- Checks: The poster had no board number, but the board is #S2708. The schedule data lists Shengji Tang at Fudan and Lei Bai at UNSW, while the paper lists CUHK and Shanghai AI Lab respectively. "Plan → execute → critical self-judgment" matches the text. The "aggregation ratio δ" in the name is a training hyperparameter and not a vote.

### 128. WATERFALL: Workflow for Adaptive Training with Evolutionary Reward Formulation and Automated Learning Loops · #S2707 · fit: medium-high · rank 53
- Authors: Eleftherios Triantafyllidis* (ETH Zurich), Filippos Christianos (arXiv: Independent Researcher / schedule: Poolside AI), Zhibin Li (UCL), Bernd Bickel (ETH Zurich)
- Links: arXiv https://arxiv.org/abs/2611.22854 · NeurIPS https://neurips.cc/virtual/2026/poster/152415 · OpenReview https://openreview.net/forum?id=TI1lG64bTY · code https://github.com/etriantafyllidis/WATERFALL (README only)
- Licence: paper CC BY 4.0 · code: not yet released (README "Code release is in preparation"), no LICENSE file
- Summary: (i) Persona-conditioned reward program generation. (ii) A VLM judges raw visual rollouts pairwise, and a Swiss tournament selects the elites. (iii) Long-horizon evaluation history drives mutation, escalation and pruning (CONTINUE/ABORT/STOP/ESCALATE). Strict observation equivalence: the reward generator uses only the history the policy can see and the knowledge the environment has revealed.
- Checks: [aggregation caveat] The paper text itself says "Swiss-system tournaments to aggregate repeated pairwise evidence". Elite selection is aggregation, so it conflicts with the no-aggregation principle. Take only the ideas of "observation equivalence" and "STOP audit". Discrepancy: "10/11 trustworthy STOP calls" matches (10 of 11 first STOP calls passed). Per seed it is 94/105 (89.5%). The wording "judge picks the better candidate 94%" differs: the paper says "pairwise agreement with task success (93.9%)", and 94/105 is the seed-level pass rate of the STOP audit. "$0.52 per tournament" matches (GPT-5 Mini $0.523±0.021/run, selection fidelity F=1.00).

### 129. Interaction Value Inference for Multi-Agent Reinforcement Learning via a Hierarchical Agent-Centric World Model (HIA) · #S2800 · fit: low · rank 118
- Authors: Zhuoran Chen, Xuyang Lu, Xinrui Yang, Mingyang Li, Long Qian, Lipeng Wan, Xingyu Chen, Zeyang Liu, Xuguang Lan (Xi'an Jiaotong Univ., National Key Lab of Human-Machine Hybrid Augmented Intelligence)
- Links: NeurIPS https://neurips.cc/virtual/2026/poster/148672 · OpenReview https://openreview.net/forum?id=vxZDvmWQyz · arXiv: none · code: not found
- Licence: cannot be verified (OpenReview only)
- Checks: The author "Ximi Yang" in the poster description is Xinrui Yang in the official poster image and the schedule data. The use of a QMIX mixer matches the official poster ("A state-conditioned QMIX mixer").

### 130. Tool-Integrated Reasoning via Hierarchical Multi-Agent Reinforcement Learning (HATR) · #S2801 · fit: medium-low · rank 101
- Authors: Yiwei Dai*, Hengyi Cai*, Yili Wang*, Zexu Sun, Shuaiqiang Wang, Yuchen Li (SJTU), Xin Wang, Yi Chang, Dawei Yin† (Jilin Univ., ICT CAS, Baidu)
- Links: NeurIPS https://neurips.cc/virtual/2026/poster/148956 · OpenReview https://openreview.net/forum?id=tu0xIum8Fk · arXiv: none · code: not found
- Licence: cannot be verified
- Checks: "Yiqi Wang" in the poster description is Yili Wang in the official poster image and the schedule data. The planner-executor role mismatch problem matches (separated at inference and aligned through shared task feedback in training).

### 131. Coordinating RL Agents through Scalable Inference-Time Search (ATLAS) · #S2803 · fit: medium-low · rank 105
- Authors: Daniel Rajaonarivonivelomanantsoa, Oussama Hidaoui, Refiloe Shabe, Noah De Nicola, Juan Formanek, Ruan John de Kock, Sasha Abramowitz, Omayma Mahjoub, Arnol M Fokam, Simon Du Toit, Asim Osman, Siddarth Singh, Ulrich Armel Mbou Sob, Willie Brink, Arnu Pretorius, Felix Chalumeau (InstaDeep, Stellenbosch, Univ. of Cape Town)
- Links: NeurIPS https://neurips.cc/virtual/2026/poster/149906 · OpenReview https://openreview.net/forum?id=mLNxExQR4f · arXiv: none · code: not found
- Licence: cannot be verified
- Checks: The poster had no board number, but the board is #S2803. "200 agents, +45.4%" roughly matches the abstract wording "scaling to teams of up to 200 agents… up to a 45% performance gain at scale" (the abstract says 45%). "No retraining needed" ("requires no additional training") also matches.

### 132. MAGE: Multi-Agent Self-Evolution with Co-Evolutionary Knowledge Graphs · #S2805 · fit: high · rank 19
- Authors: Ruiyi Yang, Zechen Li, Hao Xue, Imran Razzak, Flora D. Salim (UNSW, DataCruiser, HKUST-GZ, MBZUAI)
- Links: arXiv https://arxiv.org/abs/2605.10064 (v4) · NeurIPS https://neurips.cc/virtual/2026/poster/150998 · OpenReview https://openreview.net/forum?id=dhUiKcjH2m · demo https://ruiyiyang01.github.io/mage-demo/ · code https://github.com/RuiyiYang01/mage-alg
- Licence: paper CC BY 4.0 · no LICENSE file in the code repository
- Summary: Two layers. A guidance layer LG (a strong model, used only for graph writes: SkillDiscovery, Navigator, Critic, Curator) and an execution layer LE (frozen open-weight, Explorer and Learner). EvoKG has 4 subgraphs: capability, task, experience, environment. Experience splits into teacher corrections (failure memories) and learner success traces (success memories). Three protected node types (principles, failure memories, success memories) are append-only (Theorem 1: information monotonicity). It adds a task-level exploration bandit and a skill-level routing bandit.
- Checks: The poster had no board number, but the board is #S2805. The guidance layer composition matches Table 7. "Score is semantic judge accuracy" matches (Claude Sonnet 4.6 semantic judge). Caution: in Appendix G HotpotQA, MAGE has judge score 89.5 but EM 42.5 and F1 60.3, so the judge score is lenient. "Google UNSW" as Zechen Li's affiliation in the schedule data is not in the paper (UNSW, DataCruiser).

### 133. MemCode: Discrete Semantic Representations for Long-Term Agent Memory · #S2810 · fit: medium-high · rank 44
- Authors: Xin Li, Liang Hu, Duoqian Miao, Ming Peng, Qi Zhang* (Tongji Univ., WorldMind)
- Links: arXiv https://arxiv.org/abs/2610.19472 (matches the poster ID) · NeurIPS https://neurips.cc/virtual/2026/poster/152904 · OpenReview https://openreview.net/forum?id=PYZcd99axs · code: not found
- Licence: paper CC BY 4.0 · no code
- Summary: Conversations are rewritten into self-contained atomic memory units (AMU) and mapped to a learnable codebook by isomorphic semantic quantization (ISQ). Codebook co-occurrence topology serves as an auxiliary retrieval path next to vector search. Online atomic writing is separated from asynchronous offline consolidation.
- Checks: "Frozen VQ-VAE codebook" is only half right. The codebook is trained on conversation data (EMA update) and then frozen before memory evaluation ("The codebook is frozen before memory evaluation"). Speed: the poster's "20.8× faster than LightMem" is 40.70 s before consolidation versus 848.49 s for LightMem (=20.8 times) on LoCoMo with GPT-4o-mini. The abstract's full range is "3∼21× faster". After consolidation it is 109.40 s on LoCoMo (about 7.8 times), and 74.05 s versus 283.76 s on LongMemEval-S (about 3.8 times). 78.40% matches LongMemEval-S GPT-4o-mini with asynchronous consolidation. The schedule data lists Liang Hu at SJTU and Qi Zhang at UTS, while the paper says Tongji and WorldMind.

### 134. Rethinking Credit Assignment in Cooperative MARL via Interventional Reward Response (IRR) · #S2812 · fit: medium · rank 66
- Authors: Chamjin Joo, Myoung Hoon Ha, Sang Wan Lee (KAIST)
- Links: NeurIPS https://neurips.cc/virtual/2026/poster/154206 · OpenReview https://openreview.net/forum?id=FOmIe6PtvT · code https://github.com/chamjinJoo/credit_assign_IRR · arXiv: none
- Licence: paper cannot be verified (OpenReview only) · code MIT (includes THIRD_PARTY_NOTICES.md)
- Summary: Agent contribution is defined as the interventional reward response rᵢᵗ(a,x) = E[Rₜ | do(Aᵢᵗ=a), Xᵢᵗ=x] and identified from observed proxies through the outcome bridge function of proximal causal inference (PCI). Variants are PCI-IPPO and PCI-MAPPO. Aggregate IQM over 22 tasks: PCI-IPPO 58.6→75.9, PCI-MAPPO 70.7→83.8 (figures from the repository README. The paper text could not be checked because there is no arXiv version).
- Checks: The poster had no board number, but the board is #S2812. Proximal causal inference and PCI-IPPO/MAPPO match.

### 135. Ask KG Agent: A Multi-Agent Framework for Code Localization Using Code and Knowledge Graphs (Co-Locator) · #S2814 · fit: medium-high · rank 52
- Authors: Chanyoung Chung, Jeemin Kim, Joyce Jiyoung Whang (KAIST)
- Links: NeurIPS https://neurips.cc/virtual/2026/poster/155386 · OpenReview https://openreview.net/forum?id=62XPovBV57 · code https://github.com/bdi-lab/Co-Locator · author poster PDF https://bdi-lab.kaist.ac.kr/assets/pdf/CoLocator_NeurIPS2026_poster.pdf · arXiv: none
- Licence: paper cannot be verified (OpenReview only) · code CC BY-NC-SA 4.0 (LICENSE.txt), non-commercial, ideas only [code NC-SA (ideas only)]
- Summary: A code graph (AST: Contains/Defines/Calls/Imports/Inherits/References) plus a triplet knowledge graph extracted from development history (issues, PRs, commits) with 3 LLM calls. Flow: Retriever, then CG agent and KG agent cooperating, debate synthesis, post-hoc retrieval, sliding-window reranking. It uses SWE-bench-Live Lite, LocBench, and 12 baselines.
- Checks: The poster had no board number, but the board is #S2814. "Build the knowledge graph from PRs, issues, commits" matches.

### 136. OrchestraRL: Learning to Orchestrate LLM Agent Swarms with Entropy-Aware Communication Control · #S2816 · fit: medium-high · rank 35
- Authors: Runze Fan, Shiyi Jiang, Junsheng Wang, Shuangjun Xie, Xiaodan Li, Yong Li (Chongqing Univ., China Mobile Group Guizhou)
- Links: NeurIPS https://neurips.cc/virtual/2026/poster/155849 · OpenReview https://openreview.net/forum?id=2R3giVsHQ5 · arXiv: none · code: not found
- Licence: cannot be verified
- Summary: A central Macro-Orchestrator reads a context entropy H(t), computed as the variance of agent output embeddings, and chooses the communication mode (Explore, Synthesize, Re-diverge) and topology. A per-agent Micro-Coordinator decides target, timing and granularity. Both use REINFORCE with a learned value baseline. The backbone LLM is frozen.
- Checks: Majority vote: in Figure 1 of the official poster, Majority Voting is a baseline and stays flat at about 80.9% as N grows. The method itself is not a vote. No discrepancy found. N=8, frozen Claude Opus 4.5, 64 calls per instance, random broadcast 80.4 → orchestrator 85.5 (single call 80.9) match the abstract and the official poster. Ablations: remove Macro −3.2, remove Micro −2.6, remove EGPT −1.3.

### 137. SETA: Scaling Environments for Terminal Agents · #S2818 · fit: medium-high · Evaluations & Datasets Track · rank 31
- Authors: Qijia Shen, Zhiqi Huang, Vamsidhar Kamanuru, Aznaur Aliev, Jay Rainton, Ahmed Awelkair, (+arXiv v2: Zhichen Zeng, Jiajun Li, Shi Dong, Yueming Yuan, all RadixArk), Boyuan Ma, Qizheng Zhang, Jiwei Fu, Yuzhen Mao, Wendong Fan, Ping Nie, Philip Torr, Bernard Ghanem, Changran Hu, Jonathan (Lingjie) Li, Urmish Thakker, Guohao Li (CAMEL-AI.org, Eigent.AI, Imperial, UCL, SambaNova, KAUST, RadixArk, Stanford, Oxford, Waterloo)
- Links: arXiv https://arxiv.org/abs/2607.10891 (v2) · NeurIPS https://neurips.cc/virtual/2026/poster/139707 · OpenReview https://openreview.net/forum?id=9UIuxqt9cc · code https://github.com/camel-ai/seta · data https://huggingface.co/datasets/camel-ai/SETA-Env
- Licence: paper CC BY 4.0 · code Apache-2.0 · HF dataset apache-2.0
- Summary: SETA-Synth (diverse sources → standard RL environments) plus SETA-Evol (difficulty- and diversity-controlled expansion). Verification uses a no-op check (no action means 0 passing tests) and an oracle check (the correct solution passes all). A trajectory-judge agent classifies tasks where rollouts fail 100% as TOO_HARD (keep) or DESIGN_FLAW (discard), and 94 (about 2%) are discarded.
- Checks: Hardware caveat [docker (each environment is defined by a Dockerfile, which conflicts with the no-docker rule)]. Take only the ideas. No discrepancy found. "4,567 verified environments" matches (14 categories). "Qwen3-8B TB2.0 pass@1 3.1 → 10.7" matches the NeurIPS abstract ("mean pass@1 … from 3.1% to 10.7%, with a best run of 12%") and Table 3 (baseline 3.1±0.6, SETA 10.7±1.3). The arXiv v2 abstract says only "achieving 12% pass rate". The schedule data omits the 4 authors (RadixArk) and lists Ping Nie at Tencent (arXiv: Waterloo).

### 138. CIG: Exploration via Conditional Information Gain · #S2819 · fit: low · oral · rank 116
- Authors: Tim Joseph (FZI), Marcus Fechner (KIT), Philipp Stegmaier (KIT), Karam Daaboul (FZI), J. Marius Zöllner (KIT)
- Links: arXiv https://arxiv.org/abs/2605.20878 · NeurIPS poster https://neurips.cc/virtual/2026/poster/149190 · NeurIPS oral https://neurips.cc/virtual/2026/oral/149191 (Tue 12/8 15:30–15:45 AEDT, Parkside 1) · OpenReview https://openreview.net/forum?id=sDCGZbVL6d · project https://tim-joseph.github.io/CIG/ · code: the project repository https://github.com/tim-joseph/CIG has only site files (no code)
- Licence: paper CC BY 4.0 · no code
- Checks: No discrepancy found.

