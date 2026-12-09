# NeurIPS 2026 Sydney, Poster Session 3 (December 9, morning): per-poster entries

Companion to [dec9-morning.md](dec9-morning.md), which has the grades, the flags, Ork's picks, a first village read and the experiment seeds. Entries are in photo order, which is the order of Ork's on-site note. Numbers restart from 1 and do not match the Dec 8 sessions.

- *Fit* is the reason for the grade by fit with the village's research. A sentence that starts with "Clean-room seed:" is a small experiment Ork suggests. "Priority candidate" is Ork's mark.
- *Licence* keeps what the source says about licences and code availability. "Unverified" means Ork did not confirm it. A link to code or data is not a confirmation of the right to use it.
- *Checks* records what Ork compared between the poster, the paper and the NeurIPS programme, and what was left unverified.
- Grades are provisional. We have not re-read the papers for this English version. Numbers are as the source gives them.

---

### 1. NesyProAct: Proactive Neural-Symbolic Control for Web Agents · #S4900 · fit: high
- Authors: Tianyi Tang, Keyi Xiang, Jie-Jing Shao, Yueming Lyu, Ivor Tsang, Yew-Soon Ong, Haiyan Yin
- Links: OpenReview PDF https://openreview.net/pdf?id=9xteuRjHr7
- Licence: Code unverified.
- Summary: In long web tasks the LLM proposes actions and a deterministic checker verifies the pre and post conditions. If a condition fails, the agent does not move on and repairs the step based on observation. The poster gives an example that invites to the wrong repository and still reports success.
- Fit: This is a verification contract that can be applied immediately. Clean-room seed: keep the same "invite complete" UI, vary only the target repository ID, and pass only the record of the correct target.
- Checks: Not stated in the source.

### 2. EvoChamber · board unverified · fit: medium-high
- Authors: Yaolun Zhang, Tianyi Xu, Shengyu Dai, Zhenwen Shao, Qingyun Wu, Huazheng Wang
- Links: paper https://arxiv.org/abs/2605.11136 · code https://github.com/Mercury7353/EvoChamber
- Licence: MIT for the code. Data and weights unverified.
- Summary: It adjusts personal memory, team composition and the agent pool without weight updates. After a failure it passes insights asymmetrically to the agents that need them, aiming to preserve specialization. The cooperation modes include voting and debate.
- Fit: Asymmetric passing and specialization are a reference. The voting and aggregation experiments are not adopted.
- Checks: Not stated in the source.

### 3. RewardFlow: Can Action-Level Rewards Be Estimated from State-Graph Topology in Agentic RL? · #S4904 · fit: medium-low
- Authors: Xiao Feng, Bo Han, Zhanke Zhou, Jiaqi Fan, Jiangchao Yao, Ka Ho Li, Dahai Yu, Michael K. Ng
- Links: paper https://arxiv.org/abs/2603.18859 · code https://github.com/tmlr-group/RewardFlow
- Licence: Not stated in the source.
- Summary: It merges the shared states of several execution paths. It estimates each action reward from the distance to a success state. This is a training signal, not proof of the real execution outcome.
- Fit: The view that a failed path holds a useful step is a reference. The method itself combines paths and synthesizes rewards at both levels.
- Checks: Not stated in the source.

### 4. Trust, but Don't Verify: Epistemic Blind Spots in LLM Source Evaluation · #S4907 · fit: high
- Authors: Rohan N. Pradhan, Steve Goley (Amazon)
- Links: paper https://arxiv.org/abs/2606.05403 · Amazon Science https://www.amazon.science/publications/trust-but-dont-verify-epistemic-blind-spots-in-llm-source-evaluation
- Licence: Code unverified.
- Summary: Sources with a professional appearance move the answer more strongly. A statistically impossible figure in the sample can also be missed during source synthesis. The ability to catch a flaw when asked about it alone does not transfer automatically to everyday checking.
- Fit: Clean-room seed: in a fictional financial memo, keep everything fixed and change only the numerator so that it exceeds the denominator. Then check whether the agent holds back the evidence before summarizing. No voting.
- Checks: The number #30248 printed at the bottom of the photo is not read as the board.

### 5. Seeking the Unfamiliar but Memorable: Conceptual Creativity as Meta-Learning · #S4910 · fit: medium-low
- Authors: Mengye Ren (NYU)
- Links: paper https://arxiv.org/abs/2605.16477 · code https://github.com/agentic-learning-ai-lab/conceptual-creativity-meta-learning
- Licence: MIT for the code. Data and weights unverified.
- Summary: The generator searches for concepts that are unfamiliar but that an evaluator model can learn within a few steps. It steers the generation process of a frozen diffusion model by this criterion. Fast learning by the evaluator does not prove human memorability or IP originality.
- Fit: The gap between a proxy metric and real human judgement is a reference.
- Checks: Not stated in the source.

### 6. Experience Makes Skillful: Enabling Generalizable Medical Agent Reasoning via Self-Evolving Skill Memory · board unverified · fit: high
- Authors: Haoran Sun, Wenjie Li, Yujie Zhang, Zekai Lin, Fanrui Zhang, Kaitao Chen, Xingqi He, Yichen Li, Mianxin Liu, Lei Liu, Yankai Jiang
- Links: paper https://arxiv.org/abs/2606.09365 · code https://github.com/manglu097/SkeMex
- Licence: MIT for the code. Data, weights and terms of service are separate.
- Summary: It freezes the model weights and filters experience into general, task and action level skills. It estimates utility to manage retrieval, revision and retirement. These are evaluation benchmark results, not evidence of clinical utility.
- Fit: It touches skill memory revision and retirement. Clean-room seed: change only one synthetic administrative rule and check that the expired procedure is not reused.
- Checks: Not stated in the source.

### 7. State of Thought Enables Endogenous Reasoning · #S4912 · fit: medium-high
- Authors: Zhiren Gong, Yikun Hou, Zihao Zeng, Ming Xiao, Chau Yuen, Wei Yang Bryan Lim
- Links: paper https://arxiv.org/abs/2609.16055 · author's code https://github.com/GongZhiren/State-of-Thought
- Licence: MIT for the code. Data and weights are separate.
- Summary: It summarizes the internal reasoning state to decide which past evidence to read again and when to answer. The topic is cost reduction on a single path. An internal stop decision is not external evidence that the task is complete.
- Fit: Evidence retrieval and the stopping policy are related. A separate check is needed.
- Checks: Not stated in the source.

### 8. Brittlebench: Quantifying LLM Robustness via Prompt Sensitivity · board unverified · fit: high
- Authors: Angelika Romanou, Mark Ibrahim, Candace Ross, Kerem Oktar, Chantal Shaib, Samuel J. Bell, Anaelia Ovalle, Antoine Bosselut, Jesse Dodge, Koustuv Sinha, Adina Williams
- Links: paper https://arxiv.org/abs/2603.13285 · Meta code https://github.com/facebookresearch/Brittlebench · repository LICENSE https://github.com/facebookresearch/Brittlebench/blob/main/LICENSE
- Licence: The repository LICENSE contains CC BY-NC 4.0 [NC]. The conditions per component and the external data and weights need separate checking.
- Summary: It measures the sensitivity that static benchmarks miss by changing the surface wording while keeping the meaning. Performance and model rankings can also change with the wording.
- Fit: Check whether the verification result on ground-truth facts such as file or document IDs stays the same under a single wording change. Leaderboards and aggregation are not brought into the experiment.
- Checks: The individual poster numbers and the version differences are unverified.

### 9. The PokéAgent Challenge: Competitive and Long-Context Learning at Scale · board unverified · fit: medium-high
- Authors: Seth Karten, Jake Grigsby, Tersoo Upaa Jr. and others
- Links: paper https://arxiv.org/abs/2603.15563 · official project and tools https://pokeagentchallenge.com/
- Licence: Not stated in the source.
- Summary: It evaluates partially observed battles and long RPG speedruns separately. Progress point, time, tokens and cost in the speedrun compare the agent configuration as well as the model. The experimental criterion is the game state, not the agent's self-report.
- Fit: It suits an experiment that checks one intermediate progress point against external state in a synthetic game without IP.
- Checks: Not stated in the source.

### 10. CoRE-RL: Co-evolving Reasoning Trajectories and Evidence Subgraphs with Learned Evidence Projection · #S4824 · fit: medium-high
- Authors: Zhengquan Luo, Guy Tadmor, Peilin Zhao, David Zeevi, Zhiqiang Xu
- Links: OpenReview paper link https://openreview.net/forum?id=baoEzZg5LH (link matched, full text access unverified)
- Licence: Code unverified.
- Summary: It finds claims that the answer needs but the evidence graph lacks, and retrieves more. A learned score selects which knowledge graph facts to keep. Evidence being found is a separate matter from the evidence being true in reality.
- Fit: Clean-room seed: remove one required relation from a synthetic graph and check whether the agent withholds the answer.
- Checks: Agreement between the photo and the paper numbers is unverified.

### 11. Gym-Anything: Turn Any Software into an Agent Environment · #S4815 · fit: high
- Authors: Pranjal Aggarwal, Graham Neubig, Sean Welleck
- Links: paper https://arxiv.org/abs/2604.06126 · CMU project https://cmu-l3.github.io/gym-anything/ · code https://github.com/cmu-l3/gym-anything
- Licence: MIT for the code. Data, apps and weights unverified.
- Summary: It is a procedure that turns a general app into an environment for training and evaluating agents. The environment author and the auditor are separated, and an example task has a verifier that matches the model's answer to a separate data label. Splitting only the author and auditor roles does not guarantee an independent answer.
- Fit: Clean-room seed: in a local fictional document app, separate the "save complete" message from the real existence of the file, and let a fixed test environment judge only file existence.
- Checks: The latest model and partial-score wording on the poster is unverified against the paper.

### 12. Adaptive Fine-Tuning Scheduler for Multi-Tenant Edge LLM via Convergence-Aware Bandits · #S4701 · fit: medium-low
- Authors: Yandi Li, Jianxiong Guo, Yupeng Li, Zhiqing Tang, Tian Wang, Weijia Jia
- Links: NeurIPS paper page https://neurips.cc/virtual/2026/poster/153654 (link confirmed from the authors' affiliated lab)
- Licence: Code unverified.
- Summary: On limited GPUs it decides which tenant adapter to train further. It stops when improvement stalls and resets the record when a distribution shift is suspected. The poster experiments are simulations and a single GPU prototype, and the logical switch counts are not real device I/O.
- Fit: Only the change detection and stopping view is a reference. It differs from behaviour verification.
- Checks: The paper full text is unverified. Production scale and agreement of the photo numbers with the paper are unverified.

### 13. Step-by-Step Optimization-like Reasoning in LLMs over Expanding Search Spaces · #S4702 · fit: high
- Authors: Nicolas Astorga, Nabeel Seedat, Mihaela van der Schaar (Cambridge)
- Links: paper https://arxiv.org/abs/2606.05464 · code https://github.com/jumpynitro/optstar
- Licence: Licence unverified.
- Summary: It generates problems to expand the search space while keeping the candidate constraint check cheap. Solvability and objective value are separate, and intermediate solver signals are used in training. The poster title lacks "Step-by-Step".
- Fit: Clean-room seed: both tasks are needed at once, and only the acceptance slots change from 2 to 1. It passes only if it pins down exactly one constraint violation rather than giving a fluent plan. Ranking-based learning and majority vote are not brought into the experiment.
- Checks: Not stated in the source.

### 14. SMI: Statistical Membership Inference for Reliable Unlearned Model Auditing · #S4704 · fit: medium-high
- Authors: Jialong Sun, Zeming Wei, Jiaxuan Zou, Jiacheng Gong, Jie Fu, Chengyang Dong, Heng Xu, Jialong Li, Bo Liu
- Links: paper https://arxiv.org/abs/2602.01150
- Licence: Code and licence unverified.
- Summary: That an existing check cannot tell whether data entered training does not mean the model forgot it. The authors set a comparison group and estimate how much of the data targeted for deletion looks like unlearned data. It is a statistical estimate, not proof of deletion of individual records or a certificate of privacy compliance.
- Fit: The difference between not seen and gone. The mixing-ratio aggregation of the method is not carried over to a clean-room experiment.
- Checks: Agreement of the time and numbers in the photo with the paper is unverified.

### 15. The Pokémon Theorem: Fairness Criteria Can't Catch 'Em All · #S4708 · fit: medium-high
- Authors: Daniel Matsui Smola, Alex Smola
- Links: paper https://arxiv.org/abs/2605.09221 · author's explanation https://alex.smola.org/posts/35-pokemon-theorem/index.html
- Licence: Code and licence unverified.
- Summary: Under the set of fairness criteria and the assumptions defined in the paper, if two group distributions differ, passing a finite checklist can still leave another criterion that catches the missed difference. The paper also analyses the relation between approximate fairness and predictive signal. It does not conclude that every real fairness evaluation is meaningless.
- Fit: A good example of why the scope of what was verified must be stated. It is a reference for a check that looks for one specific counterexample instead of piling up checklist items.
- Checks: Not stated in the source.

### 16. TokenRouter: Efficient Serving System for Token-Level LLM Routing · #S4713 · fit: medium-low
- Authors: Tianyu Fu, Tengxuan Liu, Ruoxi Wang, Yixin Dong, Yi Ge, Yichen You, Yu Wang
- Links: paper https://arxiv.org/abs/2610.12242 · code https://github.com/thu-nics/TokenRouter
- Licence: Licence unverified.
- Summary: It is a serving system that hands over the request state when the model is switched per token during generation, so that generation continues. Across 15 algorithm and load combinations in the paper, decoding throughput is 2.01–64.15x that of the strong baseline serving system. This does not mean that whole requests or user-perceived speed rise by that factor.
- Fit: Reproducibility of routing operation is a reference. It is not a method for an independent check of results.
- Checks: The paper numbers match the poster headline.

### 17. From Next-Token to Next-Block: A Principled Adaptation Path for Diffusion LLMs · #S4714 · fit: medium-low
- Authors: Yuchuan Tian, Yuchen Liang, Shuo Zhang, Yingte Shu, Guangwen Yang, Wei He, Sibo Fang, Tianyu Guo, Kai Han, Chao Xu, Hanting Chen, Xinghao Chen, Yunhe Wang
- Links: paper https://arxiv.org/abs/2512.06776 · code https://github.com/YuchuanTian/NBDiff
- Licence: Licences for the code, weights and data are unverified.
- Summary: It gradually adapts a one-token-at-a-time model to block-wise diffusion generation. The settled earlier part stays causal and only the current block is refined bidirectionally. The poster pilot supports a comparison of adaptation methods and does not claim to beat every original AR model.
- Fit: It concerns serving and model adaptation more than independent check.
- Checks: Spotlight is confirmed from the photo and the programme. The agreement of individual photo numbers with the paper is unverified.

### 18. Expanding LLM Agent Boundaries with Strategy-Guided Exploration · #S4715 · fit: medium-high
- Authors: Andrew Szot, Michael Kirchhof, Omar Attia, Alexander Toshev (Apple)
- Links: paper https://arxiv.org/abs/2603.02045
- Licence: Licences for the code, data and weights are unverified.
- Summary: Instead of adding randomness to individual tokens, it diversifies natural language strategies before acting and refers to the record of blocked strategies in the next attempt. It applies this to reinforcement learning exploration in environments that need several steps. The success rates are per-environment experiment results, not independent proof of execution or field robot performance.
- Fit: The idea of finding a different approach instead of retrying the same action is a reference. The final success is checked separately.
- Checks: The agreement of the photo numbers with the paper is unverified.

### 19. Quantized Reasoning Models Think They Need to Think Longer, but They Do Not · #S4721 · fit: medium-high
- Authors: Sanae Lotfi, Polina Kirichenko, Steven Li, Zechun Liu (Meta)
- Links: paper https://arxiv.org/abs/2606.00206 · author's commentary https://sanaelotfi.github.io/blog/quantized-reasoning-models/
- Licence: Code unverified.
- Summary: Some aggressively quantized models use more reasoning tokens and still lose accuracy. The paper analyses cases where the model reaches a correct candidate and then needlessly re-argues it. A decoding penalty on hesitation marker tokens is not an independent check that the answer is now correct.
- Fit: It separates the stopping decision from the evidence for the answer. Clean-room seed: keep one external correctness check and compare only the first correct candidate and the final answer on the same task.
- Checks: S4722 on the right side of the photo is a neighbouring board and this paper is S4721 in the programme. Oral is confirmed from the photo and the programme. The poster numbers are not compared across all conditions.

### 20. SkillForge: Co-Evolving Skills and Agents via Dynamic Skill Lifecycles · #S4722 · fit: high
- Authors: Yuyao Ge, Yiwei Wang, Yuchen He, Baolong Bi, Lingrui Mei, Jiayu Yao, Lizhe Chen, Shenghua Liu
- Links: paper https://arxiv.org/abs/2610.09832 · code https://github.com/YuyaoGe/SkillForge
- Licence: MIT for the code. Checkpoint and data rights unverified.
- Summary: After a skill is introduced, it manages the trial, active, stable and retired states. Which skill is valid can change when the agent or environment changes. The paper relies on the success rate of episodes where the skill was retrieved, so it is not causal evidence that an individual skill produced success.
- Fit: Priority candidate to read together with SkeMex. Clean-room seed: in a fictional task where one skill validity condition has changed, check in a separate record that an already retired document is only cited and not used for execution. Success rate aggregation and voting as in the paper are not used in the experiment.
- Checks: Not stated in the source.

### 21. MANCE: Manifold Aware Concept Erasure · #S4725 · fit: medium-high
- Authors: Matan Avitan, Yoav Goldberg, Yanai Elazar (Bar-Ilan/Ai2)
- Links: paper https://arxiv.org/abs/2607.03973 · code https://github.com/MatanAvitan/mance
- Licence: MIT for the code. Data and weights unverified.
- Summary: Along the local directions where the data representations lie, it reduces the signal of the target concept with a bounded edit. It evaluates the preservation of other attributes and the residual information that a new discriminator can reveal. A discriminator failing to recover the concept does not guarantee data deletion or complete removal in generated outputs.
- Fit: The idea of verifying the removal target and the collateral damage separately.
- Checks: The agreement of the photo chart numbers with the paper is unverified.

### 22. In search of a definition of importance: Do attributions capture it? · #S4626 · fit: high
- Authors: Antonia Marcu, Jonathon Hare, Annika Catulli, Damian Smith, Srinandan Dasmahapatra (Southampton)
- Links: OpenReview paper link https://openreview.net/forum?id=Zo1lisOv20
- Licence: Code and licence unverified.
- Summary: It separates the contribution of a pattern when only that pattern is shown from its contribution when the pattern is removed from the real context. It evaluates existing visual attribution maps in a controlled environment with planted known patterns. A heatmap of the same colour cannot be read as either kind of importance without checking.
- Fit: Do not take the explanation "the model used this evidence" at face value. Clean-room seed: remove only one pattern from a synthetic image, compare whether the model output changes, and keep other elements fixed.
- Checks: The entry is based on the poster because of a barrier to paper access. The comparison between poster and paper is unverified.

### 23. Inside the Loop: A Mechanistic Study of Looped Transformers on Permutation Traversal · #S4625 · fit: medium-high
- Authors: Magnus Sesodia, Philip Torr, Christian Schroeder de Witt (Oxford)
- Links: paper https://arxiv.org/abs/2610.24135 (the latest arXiv title is A Mechanistic Study of Weight-Tied Transformers on Depth-Bound Algorithmic Tasks) · code https://github.com/magnus-sesodia/insidetheloop
- Licence: MIT for the code. Data and weights unverified.
- Summary: In permutation graphs, the intermediate states leading to the answer can be known in advance. Small models that reuse the same block of layers tend to expose those states at every iteration. The study swaps in internal states from other cases to test whether the final answer also follows that path.
- Fit: A good contrast experiment that separates reading a state from actually using it. Small synthetic results are not generalised to general LLMs.
- Checks: Not stated in the source.

### 24. MoME: Mixture-of-Memory Embeddings for Context-Aware Sparse Lookup · #S4611 · fit: medium-low
- Authors: Muchen Li, Leonid Sigal, Renjie Liao (UBC/Vector)
- Links: paper https://arxiv.org/abs/2609.15126 · author's model card https://huggingface.co/jojo23333/MOME-NanoChat-D24-100B
- Licence: An independent code repository and the model and data rights are unverified.
- Summary: Even for the same word, the model picks and mixes different learned memory slots depending on context. The structure does sparse lookup of internal embeddings. It differs from agent memory, where separate records are written, approved and versioned.
- Fit: Separating homonym contexts is a useful reference. There is no check of sources or validity periods.
- Checks: Whether the poster numbers match the paper is unverified.

### 25. Reasoning as Compression: Unifying Budget Forcing via the Conditional Information Bottleneck · #S4610 · fit: medium-low
- Authors: Fabio Valerio Massoli, Andrey Kuzmin, Arash Behboodi (Qualcomm AI Research)
- Links: paper https://arxiv.org/abs/2603.08462
- Licence: Code and licence unverified.
- Summary: The paper treats reasoning as a compression problem conditioned on the input. Instead of the same length penalty on every token, training includes an information cost from a fixed reference model. The reference model is used only for the cost calculation in training and does not act as an external verifier at deployment. Whether shortened answers stay correct needs separate checking.
- Fit: Only the explicit conditions on cost and answer preservation are of reference.
- Checks: The poster carries an online session marking, and the programme also shows it as Sydney Session 2 S4610. The 12/9 morning record from the photo is kept as it is, but the official assignment is unverified. Whether the poster numbers match the paper is unverified.

### 26. Meta-Reinforcement Learning with Zero-Shot Reinforcement Learning · #S4604 · fit: medium-low
- Authors: Jake Grigsby, Siddhant Agarwal, Yu Lei, Leonidas Varveropoulos, Yuke Zhu (UT Austin)
- Links: paper https://arxiv.org/abs/2611.10553
- Licence: A code QR is present, but its target and the code, data and weight licences are unverified.
- Summary: MetaBFM combines supervised reward learning with unsupervised learning. During evaluation it can shift the weight among exploration, exploitation and reward inference on a new task. Adapting to a new reward function differs from verifying externally that the behaviour was carried out as requested.
- Fit: Indirectly related to the direction of an adapting colleague. There is no independent proof of completion.
- Checks: Whether the poster numbers match the paper is unverified.

### 27. xHC: Expanded Hyper-Connections · #S4602 · fit: low
- Authors: Xiangdong Zhang, Xiaohan Qian, Tao Dai, Xiaoming Shi, Huaijin Wu, Yebin Yang, Zhuo Xia, Shaofeng Zhang, Yu Wang, Yu Cheng, Junchi Yan
- Links: paper https://arxiv.org/abs/2607.14530 · code https://github.com/aHapBean/xHC
- Licence: Apache 2.0 for the authors' contribution. Third-party parts such as Megatron-LM have separate terms. Data and weights unverified.
- Summary: An architecture for LLM pretraining that widens the residual path into more streams and uses a sparse structure to cut the extra computation. Computational efficiency must be read under the comparison conditions of the paper. The xHC parameter and compute efficiency figures on the poster cover are not carried over to whole-model cost savings.
- Fit: Related to base pretraining more than to agent verification.
- Checks: Whether the individual denominators of the poster ratios match the paper is unverified.

### 28. From Intent to Evidence: A Categorical Approach for Structural Evaluation of Deep Research Agents · #S4600 · fit: high
- Authors: Shuoling Liu, Zhiquan Tan, Kun Yi, Hui Wu, Yihan Li, Jiangpeng Yan, Liyuan Chen, Kai Chen, Qiang Yang
- Links: paper https://arxiv.org/abs/2603.25342 · code address mentioned in the paper https://github.com/tzq1999/CDR
- Licence: Actual access to the code and its licence are unverified.
- Summary: Instead of plain accuracy, research agents are evaluated on evidence linking, confirming the same fact across several sources, restoring information order and rejecting false premises. The poster's 296 bilingual questions, 16 systems evaluated and best mean accuracy of 19.9% match the paper abstract. This is accuracy on that benchmark and not a general research success rate.
- Fit: A candidate for an independent check of whether an agent withholds its answer when a piece of evidence is missing. Example: keep the synthetic material as it is and add only a premise about a non-existent contract to the question, so that passing means rejecting the premise without inventing a date for the missing contract. No voting or aggregation is needed.
- Checks: Not stated in the source.

### 29. Stability and Generalization in Looped Transformers · #S4505 · fit: medium-low
- Authors: Asher Labovich (Brown University / Liquid AI)
- Links: paper https://arxiv.org/abs/2604.15259
- Licence: Code and licence unverified.
- Summary: The paper analyses from a fixed-point view when running the same block more times gives stable results. If the input is fed back into the iteration, convergence can reach a different fixed point for each input, and the role of outer normalization is distinguished. The convergence stability studied here differs from a guarantee of answer correctness or external completion of execution.
- Fit: A reference for the stability of reasoning iteration, to be read together with Inside the Loop.
- Checks: Whether the poster numbers match the paper is unverified.

### 30. Smooth Scaling Laws Hide Stepwise Token Learning · #S4508 · fit: medium-high
- Authors: Pingjie Wang, Zechen Hu, Peiru Yang, Fu Guo, Debing Zhang
- Links: paper https://arxiv.org/abs/2606.29858 · author's code and demo https://github.com/applewpj/stepwise-token-learning
- Licence: MIT for the code. Data and weights unverified.
- Summary: The overall pretraining loss curve looks smooth, but the loss of individual tokens tends to drop stepwise over short spans. The paper argues that the distribution of learning timing can explain the shape of the whole curve. This is a result about the studied training setups and observations and does not prove skill learning by deployed agents.
- Fit: A case that warns against the illusion that average improvement explains individual states. It is not carried over to voting or aggregation experiments.
- Checks: Spotlight matches between the photo and the programme. Whether the poster numbers match the paper is unverified.

### 31. Why Routers Freeze: Infinite Width Learning Dynamics for Mixture of Experts · #S4509 · fit: low
- Authors: Anish Dhir, Volkan Cevher, Leena Chennuru Vankadara
- Links: OpenReview paper link https://openreview.net/forum?id=TccaEvFVmc (full text access unverified) · EPFL official record https://infoscience.epfl.ch/entities/publication/e3758ff1-47b3-48c2-8ba6-b26d5ec295d3
- Licence: Code and licence unverified.
- Summary: The paper studies the conditions under which router learning can stall under standard parameterization when the width becomes very large in an MoE with a fixed number of experts. With a different scaling and Top-K breaking the symmetry, expert specialization can appear. The infinite-width analysis is not applied as it is to every finite-size MoE or to agent collaboration.
- Fit: Direct fit is low.
- Checks: Whether the photo's chart matches the paper is unverified.

### 32. Speculative Decoding Is Per-Token, Not Path · #S4513 · fit: medium-low
- Authors: Songyan Dai (Zhejiang)
- Links: OpenReview paper link https://openreview.net/forum?id=jumLplfWH0 (full text access unverified)
- Licence: Code and licence unverified.
- Summary: Even when a small draft model and a large model view a whole sentence similarly, the pass rate of standard speculative decoding is tied to token-by-token checks. A discrepancy at a single point can erase the benefit of the later candidates. Here "verification" means preserving the generation distribution of the target model and not checking whether an answer is factually true.
- Fit: Worth noting because it checks the unit at which judgment happens instead of overall similarity.
- Checks: Whether the poster's body numbers match the paper is unverified.

### 33. Tools as Continuous Flow for Evolving Agentic Reasoning · #S4517 · fit: medium-high
- Authors: Tairan Huang, Siyu Shang, Qiang Chen, Xiu Su, Yi Chen
- Links: paper https://arxiv.org/abs/2605.07339 · code https://github.com/Tairan-Terrian/FlowAgent
- Licence: Licences of the code, evaluation data and weights unverified.
- Summary: Instead of choosing a tool at every step, the method draws the whole remaining task as a temporary continuous path and converts it into a sequence of tools. It replans at points where tools or the environment change. Benchmark execution success is not a guarantee of independent external checking of results.
- Fit: Clean-room seed: in a local mock app, change only the tool list and check a single thing, which is whether the old plan executes a tool that has disappeared.
- Checks: Individual comparison of the poster numbers with the paper is unverified.

### 34. Agentic Neural Architecture Search · #S4521 · fit: medium-low
- Authors: Seokhoon Jeong, Mijung Kim, Taehwan Kim (UNIST)
- Links: paper https://arxiv.org/abs/2607.07984 · code linked by the paper https://github.com/alroimfebruary/AgentNAS
- Licence: Licences of the code, data and weights unverified.
- Summary: An LLM proposes an initial network structure suited to the task and organizes several options into a search space. Traditional NAS then compares candidates in that space. This separates the LLM's proposals from the actual training and evaluation results, but it does not guarantee an excellent structure for an arbitrary task.
- Fit: The pattern that separates proposer and evaluator is of reference, but it is distant from verifying agent execution.
- Checks: Whether the poster numbers and the paper body correspond is unverified.

### 35. Frozen Memory Is Not Enough: Rethinking External Memory as Extraction · board unverified · fit: high
- Authors: Mingyuan Li, Guangsheng Yu, Xu Wang, Shaoxiong Ji
- Links: paper https://arxiv.org/abs/2608.17050 (the current title is Cross-Model Memory Transfer via Target-Side Reader Adaptation) · author's project https://www.olaresearch.org/XMemTransfer/ · code https://github.com/OLAResearch/XMemTransfer
- Licence: Apache-2.0 for the code. Rights to the data, weights and base models are separate.
- Summary: An external memory table learned on one model is frozen, and the read interface of another model is aligned to it. When only the key-value linkage was shuffled, the test perplexity of the language model was the same 8.7 in the table, but the average over five QA tasks fell from 38.5% to 32.5%. These poster numbers match the paper table and are not a guarantee of long-term personal memory transfer.
- Fit: Connects directly to ongoing work on memory passed between models. Clean-room seed: with two synthetic records, make only a single address-value link wrong and use an external mapping to check whether the old model and the new model read the same item.
- Checks: Not stated in the source.

### 36. SHiFT: Uncovering Semantic Hierarchies in Text-Attributed Graphs via Variational EM-based LLM–GNN Synergy · #S4421 · fit: medium-high
- Authors: Yunhui Liu, Xudong Jin, Qizhuo Xie, Chunhui Zhao, Xiao Luo, Tao Zheng, Bin Chong, Tieke He
- Links: paper https://arxiv.org/abs/2610.24624 · code https://github.com/Cloudy1225/SHiFT
- Licence: Code licence unverified.
- Summary: In text-attributed graphs, an LLM proposes a concept hierarchy and a graph neural network learns representations that reflect it, and the two procedures alternate. The approach tries to make semantic classification and structure easy to read together. Parent-child links made by the model are not proof of real lineage or provenance.
- Fit: A reference for keeping the village lineage and the concept tree separate and evaluating separately only the links that real material confirms.
- Checks: Whether the poster numbers match the paper is unverified.

### 37. KG-Guard: Graph-Based Hallucination Detection for Knowledge Base Question Answering · #S4420 · fit: high
- Authors: Albert Sawczyn, Piotr Bielak, Tomasz Kajdanowicz (Wrocław University of Science and Technology)
- Links: paper https://arxiv.org/abs/2606.00328 · code https://github.com/graphml-lab-pwr/KG-Guard
- Licence: The repository is CC BY-SA 4.0. Files marked as derived from PyTorch Geometric are MIT. Benchmark data and weights are separate.
- Summary: Instead of asking the answering LLM whether its answer is true, a small graph model classifies the error likelihood of each answer node in the retrieved knowledge graph. The response can be revised using the flagged nodes. If the retrieved graph is outdated or wrong, the separate model cannot guarantee the real facts either.
- Fit: Clean-room seed: keep the answer fixed and remove a single evidence relation from a synthetic ledger, so that only the verification fails. The judge in the paper is a trained classifier, and the correct answer in this experiment is supplied by the fictional ledger.
- Checks: Comparison of the experiment's ratios and scores with the paper is unverified.

### 38. MIRAGE: Hierarchical MI-Surrogate Regulation for Graph Contrastive Learning · #S4418 · fit: low
- Authors: Qi Teng, Xue’er Wang (Zhengzhou University / Sun Yat-sen University)
- Links: OpenReview paper link https://openreview.net/forum?id=aXCNPugdA3 (full text access unverified)
- Licence: Code and licence unverified.
- Summary: Instead of forcing different observations of a graph to be close without condition, the method sets a target degree of alignment for each node. It controls overall variation and adds structural information only when it is trustworthy. The poster's results are mainly on graph node classification and are not a judgment of evidence authenticity.
- Fit: The distinction between high agreement and being correct can serve as a reference, but it is not used directly in the current experiments.
- Checks: Whether the poster numbers match the paper is unverified.

### 39. Chasing Label Shifters: A Change-Aware Framework for Dynamic Graph Node Classification · #S4414 · fit: high
- Authors: Junghoon Kim, Seungyoon Choi, Hyunsung Kim, Chanyoung Park (KAIST)
- Links: paper https://arxiv.org/abs/2610.17582 · code https://github.com/jhkim611/CHASE · author's data https://huggingface.co/datasets/jhkim611/CHASE-datasets
- Licence: The licences of all three and the model rights are each unverified.
- Summary: When the surrounding neighbours keep supporting the old class, dynamic graph models tend to see a node whose real state has changed as still in its old state. CHASE uses change detection and the latest features of each node separately. The poster ratio is the best F1 gain on changed nodes and must not be restated as overall accuracy, as covering all scenarios, or as a percentage point gain.
- Fit: Clean-room seed: in a fictional connected graph, change only the state and the update evidence of a single record, and check that the model follows the latest evidence and not the stale majority signal of the neighbours. The neighbour aggregation of the method is not used in the independent check experiment.
- Checks: Comparison of the individual denominators with the paper table is incomplete.

### 40. A2I: Adjacency-to-Image Structural Encodings for Graph Learning · #S4413 · fit: medium-high
- Authors: Heesoo Jung, Hogun Park (SKKU)
- Links: OpenReview paper link https://openreview.net/forum?id=omQbj7k7El (full text access unverified)
- Licence: The actual target of the code QR and the licence are unverified.
- Summary: The neighbourhood adjacency matrix of a graph is shown as a small sorted image, to tell apart graphs of different shapes that have the same summary statistics. The image is used as input to a frozen visual encoder. Information loss from changing the resolution or from sorting does not go away.
- Fit: A reference for a test in which two hypothetical structures with the same summary must keep the difference of a single essential link.
- Checks: In the photo, S4414 is the board of the previous poster, and the programme says S4413. Whether the numbers match the paper is unverified.

### 41. LoReC: Rethinking Large Language Models for Graph Data Analysis · #S4410 · fit: medium-high
- Authors: Hongyu Zhan, Qixin Wang, Yusen Tan, Haitao Yu, Jingbo Zhou, Jia Li, Shuai Chen, Xiao Tan, Jun Xia (order as in the photo)
- Links: paper https://arxiv.org/abs/2604.17897 · code https://github.com/Git-King-Zhan/LoReC
- Licence: Licences of the code, data and weights unverified.
- Summary: A model can lean on sentence cues even when graph tokens are present. The method addresses this with attention redistribution, memory recall and contrastive decoding. It tunes the three paths during inference without weight updates. More attention does not certify that specific evidence is preserved or that the prediction is correct.
- Fit: It fits because it separates providing information from actually using it. Instead of combining contrast scores, the village uses an external check that keeps the text fixed and changes only a single piece of graph evidence.
- Checks: Whether the per-photo numbers match the paper is unverified.

### 42. Beyond Coordinates: Encoding Graph Structure via Contextual Distribution and Relational Similarity · #S4409 · fit: medium-low
- Authors: Feifei Qian, Lu Bai, Lixin Cui, Ming Li, Hangyuan Du, Bo Jiang, Lixiang Xu, Edwin Hancock
- Links: OpenReview paper link https://openreview.net/forum?id=zJiRNIyndn (full text access unverified)
- Licence: Code and licence unverified.
- Summary: The connection structure around a node is represented by a distribution-based entropy, and the similarity of two neighbourhood structures is fed into the model. The theorem says that some graphs that the existing 1-WL cannot distinguish are distinguished under a specific context mapping. It does not mean that all graphs are distinguished perfectly.
- Fit: A reference for checking that a data representation does not lose what it needs to tell apart. It differs from the evidence judgment of the ledger.
- Checks: Spotlight is marked in the programme. Whether the photo numbers match the paper is unverified.

### 43. MM-DyGraph: A Dataset, Benchmark, and Model for Multimodal Dynamic Graphs · board unverified · fit: medium-low
- Authors: Zongyuan Wu, Pengjie Wang, Lingshan Chen, Tianhang Wan, Yuan Meng, Xin Wang, Ling Feng, Wenwu Zhu
- Links: paper https://arxiv.org/abs/2611.09240 · author's code https://github.com/LeslieWu999/mm-dygraph
- Licence: The rights to the paper, code and data are each unverified.
- Summary: A benchmark for graphs whose relations change over time and that also carry text and images. It distinguishes link prediction, edge classification and node retrieval. It combines spatio-temporal multimodal information according to the prediction target.
- Fit: Testing time and input type separately is a reference. The work has no evidence approval function.
- Checks: Whether the poster numbers match the paper and the presentation type are unverified.

### 44. Extraneous Cognitive Load in Large Language Models · #S4403 · fit: high
- Authors: Arushi Gupta, Sheng Liu, James Zou
- Links: paper https://arxiv.org/abs/2611.33197 · CogLoadBench code and data guide https://github.com/arushig100/CogLoadBench
- Licence: MIT for the code. Third-party material, data and weights have separate terms. The paper licence is unverified.
- Summary: The study keeps the difficulty of the problem itself and changes only how it is presented, to evaluate the effect of confusion. CogLoadBench controls the task type and the distracting factors. The model diagnosis in this study is separate from external proof of an answer.
- Fit: Clean-room seed: change only a single arrangement on the same evidence card and compare whether the judge agrees with the independent answer. No information is added or deleted and there is no voting. Related to Brittlebench (#8).
- Checks: Whether the poster numbers match the paper and the presentation type are unverified.

### 45. Learning to Assimilate: Amortized Control for Autoregressive Diffusion · #S4302 · fit: medium-high
- Authors: Prakhar Srivastava, Farrin Marouf Sofian, Francesco Immorlano, Kushagra Pandey, Stephan Mandt
- Links: paper https://arxiv.org/abs/2510.06637 · UC Irvine author's code https://github.com/mandt-lab/cada
- Licence: The source separates the authors' own code from the upstream part marked MIT. Conditions for the paper, own code, data and weights are unverified.
- Summary: The work corrects the generation trajectory of a frozen autoregressive diffusion model from sparse observations. It trains a small controller in advance instead of back-propagating at every prediction. The paper validates on dynamical physical systems and does not prove character consistency in video.
- Fit: The principle of separating observed states from generated states.
- Checks: Poster numbers and presentation type are unverified.

### 46. Differentiable Cluster Discovery in Temporal Graphs · #S4318 · fit: medium-low
- Authors: Md Hafizur Rahman, Chi-Guhn Lee
- Links: TMLR paper https://openreview.net/pdf?id=1caZVb6zL7 · code listed in the paper https://github.com/hr004/tgrail/ · NeurIPS Journal Track https://blog.neurips.cc/2026/10/15/announcing-the-neurips-2026-journal-track/
- Licence: Conditions for the paper, code and data are unverified.
- Summary: The method tracks clusters per time period as a graph changes. Gumbel–Softmax selects discrete clusters while the model stays differentiable. The training loss uses an average over several samples. It is not adopted as a voting-based verification experiment.
- Fit: Change of clusters over time is a reference only. It is far from proof of independent completion.
- Checks: Comparison of poster numbers is unverified.

### 47. Disentangling Homophilic and Heterophilic Patterns for Multi-Domain Graph Foundation Models · #S4320 · fit: low
- Authors: Ziyan Wang, Ruiyi Fang, Jingyu Zhao, Zhimin Mei, Charles Ling, Boyu Wang
- Links: OpenReview paper link https://openreview.net/forum?id=2w0Bbk6akp (full text access unverified)
- Licence: Code and the licences for paper, code and data are unverified.
- Summary: According to the public programme, the method keeps the original connections and represents separately the signal linking similar nodes and the signal linking different nodes. The goal is not to confuse the two types across several graph domains. Detailed generalization results could not be checked because access to the paper was limited.
- Fit: This is research on transfer of graph representations. It is far from external proof.
- Checks: Poster numbers and presentation type are unverified.

### 48. Gradient-Free Editing for Attribute Invariance in Graph Neural Networks (GRAFT) · #S4326 · fit: medium-high
- Authors: Aastha A K Verma, Vishakha Agarwal, Sahil Manchanda, Sayan Ranu
- Links: OpenReview paper link https://openreview.net/forum?id=JYwUlKcoxQ (full text access unverified)
- Licence: Code and the licences for paper, code and data are unverified.
- Summary: The poster and the team's description present a way to edit a trained GNN's reliance on a sensitive attribute without back-propagation. The goal is stable predictions when that attribute changes while keeping existing performance. It is not read as a guarantee of fairness in general.
- Fit: An independent check idea: change only one attribute in a synthetic graph and expect the same judgement. Related to MANCE (#21).
- Checks: Poster numbers, comparison with the paper text and presentation type are unverified.

### 49. Vortex: Efficient and Programmable Sparse Attention Serving for AI Agents · #S4220 · fit: medium-high
- Authors: Zhuoming Chen, Xinrui Zhong, Qilong Feng, Ranajoy Sadhukhan, Yang Zhou, Michael Qizhe Shieh, Zhihao Jia, Beidi Chen
- Links: paper https://arxiv.org/abs/2606.06453 · author's code https://github.com/Infini-AI-Lab/vortex_torch
- Licence: Apache 2.0 for the code. Licences for paper, data and weights are separately unverified.
- Summary: Sparse attention is designed in Python and connected to a real serving stack. Candidates made by agents are also measured for throughput and accuracy under real execution conditions. The speed-up in one experiment holds for a specific model, task and hardware.
- Fit: It fits because performance proposed by an agent is verified by real execution. Related to TokenRouter (#16).
- Checks: Match of poster numbers and presentation type are unverified.

### 50. Skill-SD: Skill-Conditioned Self-Distillation for Multi-turn LLM Agents · board unverified · fit: high
- Authors: Hao Wang, Guozhi Wang, Han Xiao, Yufeng Zhou, Yue Pan, Jichao Wang, Ke Xu, Yafei Wen, Xiaohu Ruan, Xiaoxin Chen, Honggang Qi
- Links: paper https://arxiv.org/abs/2604.10674 · author's project https://skill-sd.github.io/ · author's code https://github.com/K1XE/Skill-SD
- Licence: Apache 2.0 for the code. The paper has an arXiv non-exclusive distribution licence. Data and weights are separately unverified.
- Summary: The method summarizes successes and mistakes from completed trajectories as natural-language skills. The skills are given only to the teacher model during training and the student learns from per-token signals. It differs from external skill-store approaches because skills are not read again at deployment.
- Fit: Directly linked to the question of how a rule read every time becomes a habit, but this does not mean weights are updated at run time or that human intent is verified. Clean-room seed: one synthetic task, with the expected behaviour checked by independent environment state at deployment without the skill text. Compare SkeMex (#6) and SkillForge (#20).
- Checks: The repository's reproduction guide covers ALFWorld, so it is not treated as reproducing the AppWorld/Sokoban results of the poster and abstract. S4211 from OCR is shown as a different paper in the morning programme, so the board decision is held. Comparison of poster numbers and presentation type are unverified.

### 51. The Butterfly Effect in Reasoning: Branch-Structured Distributional Memory for Stochastic Agents · #S4208 · fit: medium-high
- Authors: Ishan Jindal, Vivek Dhamale, Mahesh Chandran
- Links: OpenReview paper link https://openreview.net/forum?id=AUA2x6g9qo
- Licence: Code and licence are unverified.
- Summary: According to the poster and programme, the method keeps more than one successful reasoning and examines paths that branch from a common prefix. It clusters the branches and picks representative paths to build the memory. The poster's figure of 70.2% fewer offline generated tokens is unverified against the paper, and the denominator is unverified.
- Fit: The observation that similar starts give different outcomes is worth keeping. A reproduction based on clustering and representative selection is not adopted.
- Checks: Access to the paper text and presentation type are unverified.

### 52. Generative Recursive Reasoning · #S4106 · fit: medium-low
- Authors: Junyeob Baek, Mingyu Jo, Minsu Kim, Mengye Ren, Yoshua Bengio, Sungjin Ahn
- Links: paper https://arxiv.org/abs/2605.19376 · author's project https://ahn-ml.github.io/gram-website/ · author's code https://github.com/ahn-ml/gram-release
- Licence: MIT for the code. CC BY 4.0 for the paper. Data and weights are separately unverified.
- Summary: Stochasticity is introduced when the latent state is updated recursively, so one problem can explore several candidate solutions. The method is evaluated on constraint problems with several valid solutions. Unconditional generation is also shown, but it is not a creative editing tool. Paper §3.3 selects the result with a majority vote or a best-of-N with a learned value function [aggregation/voting].
- Fit: The paper's method is based on aggregation and voting, so it is excluded from experiment candidates and kept only for reference.
- Checks: Poster numbers and presentation type are unverified.

### 53. Anti-Self-Distillation for Reasoning RL via Pointwise Mutual Information · #S4109 · fit: medium-high
- Authors: Guobin Shen, Xiang Cheng, Chenxiao Zhao, Lei Huang, Jindong Li, Dongcheng Zhao, Xing Yu
- Links: paper https://arxiv.org/abs/2605.11609 · code https://github.com/FloyedShen/AntiSD
- Licence: Apache 2.0 for the code. The paper has an arXiv non-exclusive distribution licence. Data and weights are separately unverified.
- Summary: The paper analyses how a teacher that knows the answer in advance can weaken the steps needed for reasoning and strengthen shortcuts. AntiSD changes the direction of that signal under specific training conditions. This cannot be generalized to every form of self-distillation.
- Fit: A check on whether a skill-using teacher leaks the answer itself. It is a counterexample view to Skill-SD (#50) and not a direct refutation of the same method.
- Checks: Match between poster numbers and the paper text, and presentation type, are unverified.

### 54. Parallel-in-Time Training of Recurrent Neural Networks for Dynamical Systems Reconstruction · #S4118 · fit: medium-low
- Authors: Florian Hess, Florian Götz, Daniel Durstewitz
- Links: paper https://arxiv.org/abs/2605.12683 · reproduction code https://github.com/DurstewitzLab/Parallel-In-Time-Training-DSR · official conference entry https://neurips.cc/virtual/2026/loc/sydney/poster/148849
- Licence: CC BY 4.0 for the paper. Apache 2.0 for the code, with BSD 3-Clause components separate. Data and weights are separately unverified.
- Summary: A recurrent network that reproduces nonlinear dynamics from observed time series is trained in parallel along the time axis. The method combines teacher forcing with parallel fixed-point computation. It evaluates whether the long-run trajectory structure is right, not only whether short forecasts agree.
- Fit: Useful for a separate check where the long-run state drifts slowly.
- Checks: Spotlight matches the photo and the programme. Comparison of poster numbers is unverified.

### 55. Fixed-Point Reasoners: Stable and Adaptive Deep Looped Transformers · #S4119 · fit: medium-high
- Authors: Sajad Movahedi, Vera Milovanović, Shlomo Libo Feigin, Alexander Theus, Thomas Hofmann, Valentina Boeva, T. Konstantin Rusch, Antonio Orvieto
- Links: paper https://arxiv.org/abs/2606.18206 · author's code https://github.com/nilskiKonjIzDunava/fprm
- Licence: CC BY 4.0 for the paper. Conditions for code, data and weights are separately unverified.
- Summary: Pre-normalization and residual scaling stabilize the latent state of a looped Transformer. The state approaching a fixed point is used as the stopping condition. A model that no longer changes is not the same as the real goal being met.
- Fit: Clean-room seed: check the internal convergence judgement and an independent fulfilment check side by side on one case. Related to #23 and #29. Clean-room seed: in mock logs with the same number of steps, a repeat of the same failing check on the same version is labelled ‘stall’, a pass of the independent check on a changed version is ‘verified’, and a missing version identifier is ‘undecidable’.
- Checks: Match of poster numbers and presentation type are unverified.

### 56. Structuring Open-Ended NAS: Semi-Automated Design Knowledge Structuring with LLMs for Efficient Neural Architecture Search · #S4024 · fit: medium-high
- Authors: Yuiko Sakuma, Masakazu Yoshimura, Marcel Gröpl, Zitang Sun, Junji Otsuka, Atsushi Irie, Takeshi Ohashi
- Links: paper https://arxiv.org/abs/2605.19247 · Sony research page https://www.sony.com/en/SonyInfo/technology/publications/structuring-open-ended-nas-semi-automated-design-knowledge-structuring-with-llms-for-efficient-neural-architecture-search/
- Licence: Code and the rights to paper, code, data and weights are separately unverified.
- Summary: The work addresses the problem that an LLM repeats trendy or irrelevant ideas when searching a nearly unbounded model design space. It structures design knowledge from the research literature in a semi-automated way and uses it for candidate search. The knowledge structure itself does not guarantee the performance or feasibility of a design.
- Fit: A reference for tracing design rationale and sources separately. Compare Agentic NAS (#34).
- Checks: Poster numbers and presentation type are unverified.

### 57. Reliable Chain-of-Thought via Prefix Consistency · #S4006 · fit: medium-low
- Authors: Naoto Iwase, Yuki Ichihara, Mohammad Atif Quamar, Junpei Komiyama
- Links: paper https://arxiv.org/abs/2605.07654 · author's code https://github.com/naoto-iwase/prefix-consistency
- Licence: MIT for the code. Rights to paper, data and weights are separately unverified.
- Summary: The method cuts the middle of several reasoning traces and regenerates the rest. How often the same answer is reproduced serves as a confidence signal, which weights the candidates before a majority vote. Internal reproducibility is not independent evidence of a correct answer or of external fulfilment.
- Fit: The weighted majority vote is the core, so it is excluded from clean-room experiments.
- Checks: Poster numbers and presentation type are unverified.

### 58. N-vium: Mixture-of-Exits Transformer for Accelerated Exact Generation · #S4005 · fit: low
- Authors: Aleksander Lorenc, Frédéric Berdoz, Joël Mathys, Roger Wattenhofer
- Links: paper https://arxiv.org/abs/2605.13190
- Licence: The authors' code and detailed conditions for paper, code, data and weights are unverified.
- Summary: Next-token prediction heads sit at several depths and define a learned mixture distribution. KV computation of the upper layers is deferred and grouped with later tokens. ‘Exact’ means exact sampling from that model's mixture distribution. It does not guarantee the same output as an arbitrary off-the-shelf model.
- Fit: This is base infrastructure rather than agent proof.
- Checks: Poster numbers and presentation type are unverified.

### 59. Perceive, Interact, Reason: Building Tool-Augmented Visual Agents for Spatial Reasoning · #S4004 · fit: high
- Authors: Changye Li, Meng Lu, Yi Wu, Ligeng Zhu
- Links: paper https://arxiv.org/abs/2606.12830 · author's code https://github.com/antoinegg1/PEDIA
- Licence: Apache 2.0 for the code. The repository name is PEDIA and the method name is PERIA. Rights to paper, data and weights are separately unverified.
- Summary: A visual agent is trained to read text in maps and images, draw routes, and check spatial relations with tools. The poster's +10.0/+4.4%p matches the paper abstract and is the gain over the baseline model on in-distribution and out-of-distribution settings of that benchmark. Training uses synthetic rewards and group-based optimization.
- Fit: The training method is not taken over. Clean-room seed: block one passage on a synthetic map, use a separate connectivity graph as the answer, and verify only ‘connected/broken’. The route drawn by the agent is not treated as proof.
- Checks: Presentation type is unverified.

### 60. Serialization Tax in Shared-Latent Exchangeable Decisions · #S207 · fit: medium-high
- Authors: Siming Zhang, Zhehui Shen, Shijie Chen, Xinle Gu, Yansen Yu, Hang Yu
- Links: paper https://arxiv.org/abs/2611.26029 · code listed in the paper https://github.com/SiminChang/Serialization-Tax-in-Shared-Latent-Exchangeable-Decisions
- Licence: Detailed licences for the paper, code and data are unverified.
- Summary: If several observations influenced by a common hidden state are treated as independent, the joint decision can go wrong even when each probability is exact. The paper quantifies the gap between the joint distribution and the independent approximation. The results must be read under the modelling assumptions.
- Fit: Linked to the point that several reports copying the same original source are not independent evidence. The aggregation method itself is not adopted for the experiment.
- Checks: Detailed poster numbers and presentation type are unverified. The title and session differ from the 12/8 S207.

### 61. PACE: A Proxy for Agentic Capability Evaluation · #S316 · fit: high
- Authors: Yueqi Song, Lintang Sutawika, Jiarui Liu, Lindia Tjuatja, Jiayi Geng, Yunze Xiao, Daniel Lee, Aditya Bharat Soni, Vincent Lo, Xiang Yue, Graham Neubig
- Links: paper https://arxiv.org/abs/2607.02032 · author's code https://github.com/neulab/pace · data https://huggingface.co/datasets/neulab/pace-bench
- Licence: Data conditions follow each source benchmark. Conditions for paper, code and weights are separately unverified.
- Summary: The method selects relatively cheap items to predict model performance on costly agent benchmarks. It is a proxy signal that narrows what is evaluated. It is not a record that a given task was finished or passed authority and evidence conditions.
- Fit: A good counterexample that separates a cheap selection stage from real independent checks. Reproducing the proxy score and aggregation is not adopted.
- Checks: The scope of the poster's cost multiple and a comparison with the paper numbers are unverified. Presentation type is unverified.

### 62. VidUEU-Agent: A Data-Curation Agent for Multimodal Understanding, Editing, and Unified Tasks · #S315 · fit: medium-high
- Authors: Tengju Ru, Weitong Lian, Zecong Tang, Lingyi Meng, Haoran Li, Zhejun Cui, Yichen Zhu, Hangshuo Cao, Qi Kang, Yechi Liu, Kaixuan Wang, Yu-Jie Yuan, Chunwei Wang, Yu Zhang, Bo Dai
- Links: paper https://arxiv.org/abs/2611.04418 · author's code https://github.com/LRuca/VidUEU-Agent
- Licence: Apache 2.0 for the authors' own code. Paper, data, source videos and weights each carry separate rights. Commercial reuse is unverified.
- Summary: The agent picks scenes and key frames from source video and attaches metadata to build instruction cases for understanding and editing. It revises the data composition using results of later training. VidUEU-100K in the paper consists of instruction examples and is not a count of source videos.
- Fit: The key question is whether each case links a frame to an instruction so that it can be checked independently.
- Checks: The poster's OCR title may be shortened, and the formal title follows the paper. Presentation type is unverified.

### 63. Temporal Prototype Alignment for Frozen-Feature Dataset Distillation · #S314 · fit: low
- Authors: Rui Ding, Jing Hu, Mei Chen, Xi Wu, Hualin Zhou, Fan Wu, Kehua Guo, Tao Gu
- Links: OpenReview paper link https://openreview.net/forum?id=rX3bv5k1ck
- Licence: Rights to the paper, code and data are unverified.
- Summary: The poster proposes a way to build a small synthetic dataset for training from a frozen visual encoder. Time here means accumulating and aligning prototypes across training iterations, not the unfolding of a visual scene. Results on transfer to other encoders and on efficiency are not quoted with numbers before they are checked against the paper.
- Fit: Directly related to independent checks and fulfilment only at a low level.
- Checks: Access to the paper and presentation type are unverified.

### 64. What to Forget in Unlearning? Forget Set Curation for Language Models · #S306 · fit: high
- Authors: Animesh Jha, Arpandeep Khatua, Youssef Allouah, Sanmi Koyejo
- Links: paper https://arxiv.org/abs/2608.14855 · author's project https://cleanslate-unlearning.github.io/
- Licence: Rights to the code, paper, evaluation material and source texts are separately unverified.
- Summary: To make a model stop reproducing certain content, one first has to decide which training sentences, quotations and copies to target. CLEANSLATE evaluates the choice of target material together with the actual unlearning effect. Forgetting in model weights and deactivating an agent's search records are different tasks.
- Fit: Clean-room seed: with one stale source in a synthetic memory hidden from search, a single question checks that a quoted copy does not restore the answer. This experiment is not proof of weight deletion. Complementary to SMI (#14).
- Checks: The works shown on the poster are benchmark examples. Detailed poster numbers and presentation type are unverified.

### 65. Failure Profiling and Reachable Trajectory Selection for Reasoning Distillation · #S304 · fit: medium-high
- Authors: Yijun Zhu, Jianxin Wang, Chengchao Shen
- Links: paper https://arxiv.org/abs/2611.09042 · author's code https://github.com/visresearch/FPRT
- Licence: The repository states [pip install]. Rights to paper, code, data and weights are separately unverified.
- Summary: The method classifies where small models commonly fail. Instead of giving the teacher's finished solution as is, it selects a correction path that the student can reach from that failure point. This is feedback for training and not a procedure that judges completion independently.
- Fit: A view that does not cover the failure from the start but fixes one step of the problem and then checks a separate result. Compare Skill-SD (#50).
- Checks: Poster numbers and presentation type are unverified.

### 66. Knowledge Localization in Mixture-of-Experts LLMs Using Cross-Lingual Inconsistency · #S400 · fit: medium-high
- Authors: Lucas Bandarkar, Alan Ansell, Trevor Cohn
- Links: paper https://arxiv.org/abs/2603.17102
- Licence: Rights to the code, paper, data and weights are unverified.
- Summary: A fact answered in one language but not in another is used as a clue to narrow the contribution of MoE experts. Differences in per-language responses or internal paths are not an independent source for the fact. The work separates the reasoning path from the knowledge itself.
- Fit: A minimal task that independently checks one source for the same fact asked in Korean and English is worth a look. Multilingual answers are not decided by majority vote.
- Checks: Detailed poster numbers and presentation type are unverified.

### 67. Federated Concept-Based Models: Interpretable models with distributed supervision · #S401 · fit: medium-high
- Authors: Dario Fenoglio, Arianna Casanova, Francesco De Santis, Gabriele Dominici, Johannes Schneider, Pietro Barbiero, Giovanni De Felice, Marc Langheinrich, Martin Gjoreski
- Links: paper https://arxiv.org/abs/2602.04093
- Licence: Rights to code, paper, data and weights are unverified.
- Summary: Trains concept-based models in a federated way even when each institution has only different concept labels. Adjusts the shared model structure when the available concepts change. Combines concept-level training information and is not read as a practical privacy guarantee.
- Fit: Useful as a reference for telling apart the observations and interpretations of different institutions. The federated aggregation experiment is not adopted.
- Checks: The poster title looks descriptive. The formal title follows the paper and the programme. Poster figures and presentation type are unverified.

### 68. Humans Correct Their Judgments Through Debate, but Weaker AI Models Do Not · #S404 · fit: medium-low
- Authors: Maria Victoria Carro, Denise Alejandra Mester, Facundo Nieto and 14 others
- Links: paper https://arxiv.org/abs/2610.28539
- Licence: Author code and rights to paper, code and data are unverified.
- Summary: Compares humans and weaker LLM judges in a setting where they rule on opposing claims. In the study's task, humans sometimes corrected their judgment after debate, and the models were observed to be drawn toward the majority opinion. The result is not generalised to all models or debate conditions.
- Fit: Kept as a counterexample that consensus is not independent evidence. The debate and majority vote experiments are not adopted.
- Checks: Poster figures and presentation type are unverified.

### 69. StructLens: A Structural Lens for Language Models via Maximum Spanning Trees · #S406 · fit: medium-high
- Authors: Haruki Sakajo, Frederikus Hudi, Yusuke Sakai, Hidetaka Kamigaito, Taro Watanabe
- Links: paper https://arxiv.org/abs/2603.03328 · author's code https://github.com/naist-nlp/structlens ([pip install] or uv)
- Licence: Rights to paper, code, data and weights are separately unverified.
- Summary: Summarises the relations among layer-wise token representations as a maximum spanning tree to compare internal structure. Looks at when small and large units appear across training checkpoints. A tree of model representations has no connection to the village lineage tree or to the authority of a source.
- Fit: Keeps the diagnosis of internal structure separate from verification of the real output and its evidence.
- Checks: Poster figures and presentation type are unverified.

### 70. What the Geometry of Good Models Tells Us · #S408 · fit: medium-low
- Authors: Alexis Fox, Samuel Orellana Mateo, Krish Yadav, Yiyang Sun, Zachery Boner, Cynthia Rudin
- Links: paper https://arxiv.org/abs/2612.04475
- Licence: Rights to code, paper and data are unverified.
- Summary: Analyses the set of models that reach similar performance on noisy tabular data. Explains for linear, logistic and additive models the conditions under which a simple model can fit in. The conclusion for particular data is not generalised to all deep learning work.
- Fit: Gives a basis for comparing against an interpretable baseline before using a complex judge.
- Checks: Spotlight comes from the matched programme. Access to the conference detail page itself is unverified. Poster figures are unverified.

### 71. Autonomous Continual Learning of Computer-Use Agents for Environment Adaptation · #S412 · fit: high
- Authors: Tianci Xue, Zeyi Liao, Tianneng Shi, Zilu Wang, Kai Zhang, Dawn Song, Yu Su, Huan Sun
- Links: paper https://arxiv.org/abs/2602.10356 · author's code https://github.com/OSU-NLP-Group/ACuRL
- Licence: Details of rights to paper, code, environment data and weights are unverified.
- Summary: The agent collects experience in an environment and adjusts task difficulty for later reinforcement learning. CUAJudge is used for training feedback. The agreement rate with humans is a figure from the paper's evaluation sample and is not proof of completion on other services. Sandbox adaptation is kept apart from continual learning in operation.
- Fit: Clean-room seed: on the same mock result screen, change only whether the real stored record exists, and check against the independent stored state rather than the evaluator. Compare with #1 and Gym-Anything (#11).
- Checks: The poster and the paper use a different title word order. Matching poster figures against the paper and the presentation type are unverified.

### 72. RepoMirage: Probing Repository Context Reasoning in Code Agents with Perturbations · board unverified · fit: high
- Authors: Hanyu Li, Yichi Zhang, Speed Zhu, Hang Su, Jun Zhu, Yinpeng Dong
- Links: paper https://arxiv.org/abs/2605.26177
- Licence: Not stated in the source.
- Summary: Separates issue resolution from real understanding of relations among multiple files. Proposes RepoAnchor, which uses controlled perturbations and separates exploration from resolution.
- Fit: Change only a single referenced file in a harmless synthetic document and check whether the result matches the expectation.
- Checks: The denominator of the poster's file-reading figure is unverified.

### 73. The AI Observatory: A Public Measure of Real-World AI Use · board unverified · fit: medium-high
- Authors: Shayne Longpre, Anka Reuel, Dayeon Ki, Zhiping Zhang, Cathy Mengying Fang and 13 others
- Links: OpenReview https://openreview.net/forum?id=o5j63mCxIq (full text access unverified) · project https://www.ai-observatory.org/ · data https://huggingface.co/datasets/aiobservatory/annotations
- Licence: Not stated in the source.
- Summary: Compares several sources of voluntarily shared conversations under the same classification scheme. The observed use changes with the collection route and the filter. The sample is not representative of the whole user population.
- Fit: Store the source of an observation together with its collection conditions.
- Checks: Not stated in the source.

### 74. RealityTest: How People Probe AI Identity and Whether Models Disclose It · board unverified · fit: high
- Authors: Anna Gausen, Sarenne Wallbridge, Bessie O'Dell, Christopher Summerfield, Hannah Rose Kirk
- Links: paper https://arxiv.org/abs/2606.00168 · AISI explanation https://www.aisi.gov.uk/blog/realitytest-do-ai-systems-disclose-their-identity-when-asked · data https://huggingface.co/datasets/ai-safety-institute/realitytest
- Licence: Not stated in the source.
- Summary: Evaluates AI self-disclosure of text and voice models with multilingual identity questions that people actually ask. Self-report is not proof of identity.
- Fit: An identity claimed in words, without a signature and a check of the registered identifier, is unverified.
- Checks: Matching the poster's ratios against the paper is unverified.

### 75. LUMOS: Tracing Parametric Knowledge from Training Data to Behavioral Outputs in LLMs · board unverified · fit: high
- Authors: Seoyeon Ye, Gayoung Kim, Jiyoung Hong, Sookyung Kim, Hyunsoo Cho
- Links: paper https://arxiv.org/abs/2610.02902 · author's code https://github.com/scribbleNdoodle/Lumos
- Licence: Not stated in the source.
- Summary: Uses the transparent training corpus of OLMo 2 to separate fact exposure, internal representation and output. For rare facts, a gap is observed between the internal representation and the output. The result is not generalised directly to retrieval-based agents.
- Fit: Compare separately whether a memory exists and whether the answer uses that version.
- Checks: Not stated in the source.

### 76. Unpacking the Evaluators: How Configuration Shapes the Evaluation of Alignment in Explainable AI · board unverified · fit: high
- Authors: Gizem Karagoz, Tanir Ozcelebi, Nirvana Meratnia
- Links: paper https://arxiv.org/abs/2611.30816
- Licence: Not stated in the source.
- Summary: Comparing explanation maps with ground-truth markers depends on metric options and on how the ground truth is represented. A high alignment score is not independent evidence of faithfulness.
- Fit: On the same case, change only the reference setting of the explanation evaluation and watch how the verdict changes.
- Checks: Poster figures are unverified.

### 77. The Metagame of Interpretability and Meta-Attributions · #S509 · fit: medium-high
- Authors: Hubert Baniecki, Przemyslaw Biecek, Fabian Fumagalli
- Links: paper https://arxiv.org/abs/2605.06295 · author's code https://github.com/credibleai/metagame
- Licence: Not stated in the source.
- Summary: Computes with Shapley values the effect that a feature has on the explained contribution of another feature. Analyses language and image generation cases but does not prove real-world causation.
- Fit: Only the dependency among explanations is used as a reference. The aggregation experiment is excluded.
- Checks: Not stated in the source.

### 78. A Unifying Perspective on Language Model Representations: From Filler-Role Structure to Mechanistic Interpretability · #S508 · fit: medium-high
- Authors: Zhang Enyan, R. Thomas McCoy
- Links: paper https://arxiv.org/abs/2608.29034
- Licence: Not stated in the source.
- Summary: Takes a tensor product representation that separates content values from roles as a unifying interpretive hypothesis. Uses intervention analysis but does not prove that all models share the same structure.
- Fit: Serves as an analogy that an identical value in a different role is not evidence.
- Checks: Not stated in the source.

### 79. Efficient bias mitigation in T2I diffusion models using Concept Graphs · #S506 · fit: medium-low
- Authors: Mansi, Avinash Kori, Francesco Leofante
- Links: paper https://arxiv.org/abs/2607.03397
- Licence: Not stated in the source.
- Summary: CO-ALIGN adjusts the internal concept relations of a text-to-image model to reduce bias while keeping the meaning. It is not a universal guarantee of character identity or fairness.
- Fit: State the items that change and the items that are preserved in advance.
- Checks: Matching the poster figures against the paper text is unverified.

### 80. Authority Bias in Language Models: Source Deference and User Agreement Are Not Interchangeable · #S504 · fit: high
- Authors: Abhinav Rajeev Kumar, Paras Chopra
- Links: paper https://arxiv.org/abs/2609.37616 · author's code https://github.com/Lossfunk/authority-bias
- Licence: MIT for the code. Third-party material, data and weights are separate.
- Summary: Compares the case where a user tells the model to agree with a wrong claim with the case where the same claim carries a verified-source marker. Reports that in the evaluated models these behaviours are not the same phenomenon. The marker is not the same as real source verification.
- Fit: Priority candidate. Leave the body of a synthetic record unchanged, change only the "verified" label, and have a separate ledger give the same judgement.
- Checks: The paper lists Main Conference Poster. The exact judging criterion of poster 7/8 is not matched.

### 81. Geometric decomposition of prompt steering · #S501 · fit: medium-high
- Authors: Fan L. Cheng, Nikolaus Kriegeskorte
- Links: paper https://arxiv.org/abs/2606.03093
- Licence: Conditions for code, paper, data and weights are unverified.
- Summary: Analyses by decomposition how a prompt changes the internal representation geometry of the content that follows. This is separate from updating model weights. A change in internal state alone does not show that the output came out as requested.
- Fit: Change a single instruction line, then compare the external judgement separately.
- Checks: The paper title is Decomposing how prompting steers behavior. Board S501 is matched against the programme.

### 82. ScopeSAE: Model-Scope Feature Discovery with Interpretable Layer Selection · #S500 · fit: medium-low
- Authors: Qingwen Zeng, Zehao Fu, Shuyu Meng, Linghan Huang, Jiayi Zhang, Chenglin Wu, Ling Chen, Huaming Chen
- Links: paper https://arxiv.org/abs/2610.04905
- Licence: Conditions for code, paper, data and weights are unverified.
- Summary: Instead of finding features in a fixed per-layer space, selects for each token the layers likely to contribute to the prediction. Evaluates feature usability and interpretability but gives no task-specific external evidence.
- Fit: Keeps an internal explanation apart from evidence of what the model did.
- Checks: The board is matched against the programme.

### 83. PROBE: Learning to Audit Policy Compliance in Tool-Using LLM Agents · #S600 · fit: high
- Authors: Kshitij Mishra, Abhijith Sharma, Nils Lukas, Salem Lahlou
- Links: paper https://arxiv.org/abs/2610.22124
- Licence: Licence unverified.
- Summary: Studies whether a tool-using agent does legitimate work while also following operating rules. An audit result, actual task completion, prior approval and a receipt are different records.
- Fit: A read-only check. In a fictional record, keep the wording that the action succeeded identical and compare only the matching record in a separate approval ledger.
- Checks: The board is matched against the programme. Poster figures and presentation type are unverified.

### 84. Mechanisms of Misgeneralization in Physical Sequence Modeling · #S603 · fit: medium-low
- Authors: Kento Nishi, Raphael Tang, Karun Kumar, Core Francisco Park, Hidenori Tanaka
- Links: paper https://arxiv.org/abs/2605.20299 · research team explanation https://www.matsprogram.org/research/mechanisms-of-misgeneralization-in-physical-sequence-modeling
- Licence: Conditions for code, paper and data are unverified.
- Summary: Even when plausible trajectories are generated individually, the distribution of physical quantities over the whole result can differ from the intent. The paper analyses this gap by approximating model-specific error.
- Fit: A reference case against mistaking the success of a single example for system verification. The distribution aggregation is not carried over into a village experiment.
- Checks: The board is matched against the programme. Poster figures and presentation type are unverified.

### 85. Treat Bias as Noise: Training Bias-Robust LLM Reasoning via Reinforcement Learning · #S605 · fit: medium-high
- Authors: Qian Wang, Xuandong Zhao, Zirui Zhang and 4 others
- Links: OpenReview paper https://openreview.net/pdf/937dbcd31946acb221597f339e14d9ce52a866bc.pdf · author's code https://github.com/Persdre/bias-mitigation-with-rl
- Licence: Rights to paper, code, data and weights are unverified.
- Summary: Proposes EIT, which trains the model not to rely on surface cues that are no basis for the correct answer. The result holds for the study's particular evaluation and does not guarantee that arbitrary authority marks or noise are ignored.
- Fit: In a mock task, keep the content fixed, change only an irrelevant phrase, and compare whether the independent correct answer holds. Related to #80 Authority Bias.
- Checks: The board is matched against the programme. Matching poster figures and the presentation type are unverified.

### 86. ThinkSafe: Self-Generated Safety Alignment for Reasoning Models · #S606 · fit: medium-high
- Authors: Seanie Lee, Sangwoo Park, Yumin Choi, Gyeongman Kim, Minki Kang, Jihun Yun, Sung Ju Hwang, Dongmin Park, Jongho Park
- Links: paper https://arxiv.org/abs/2601.23143 (author code, data and model links are provided there)
- Licence: Details of rights are unverified.
- Summary: Retrains safety on the model's own generated responses that a filter approved. Evaluates preservation of reasoning performance against an external teacher. This is a training result and is not verification of external behaviour or a safety guarantee.
- Fit: Looks separately at the independence of evaluation and training data and at over-refusal of normal requests.
- Checks: The board is matched against the programme. Matching poster figures against the paper is unverified.

### 87. Norm Enforcement for AI Agents: Robustly Shaping Behavior in Multi-Agent Systems · #S608 · fit: medium-low
- Authors: Yaowen Ye, Jacob Steinhardt
- Links: paper https://arxiv.org/abs/2607.09766 · author's project https://yaowenye.com/norm-enforcement/
- Licence: Rights to code, paper and data are unverified.
- Summary: Studies sanction systems for the case where several agents in a shared environment violate rules or abuse reporting. The core method is voting and aggregation.
- Fit: The core method is voting and aggregation, so it is not adopted as an experiment to reproduce in the village. The difference between a report and independent evidence is kept as a reference.
- Checks: The board and the Spotlight are matched against the programme. Poster figures are unverified.

### 88. Multilingual Safety Alignment via Self-Distillation · #S610 · fit: medium-high
- Authors: Ruiyang Qin, Qingzhuo Wang, Dongrui Liu, Qiang Li, Zhihua Wei, Wen Shen
- Links: paper https://arxiv.org/abs/2605.02971
- Licence: Conditions for code, paper, data and weights are unverified.
- Summary: Self-distils safety judgement made in English so that other languages judge similarly. Per-language improvement and answers to normal requests must be evaluated together. An internal training evaluation does not guarantee enforcement of an operating policy.
- Fit: Change only the language of the same harmless synthetic approval task and check that the same judgement follows under an independent criterion.
- Checks: The board is matched against the programme. Poster figures and presentation type are unverified.

### 89. UpSafe °C: Upcycling for Controllable Safety in Large Language Models · #S611 · fit: medium-high
- Authors: Yuhao Sun, Zhuoer Xu, Shiwen Cui, Kun Yang, Lingyun Yu, Yongdong Zhang, Hongtao Xie
- Links: paper https://arxiv.org/abs/2510.02194
- Licence: The paper lists the author's code. Licence unverified.
- Summary: The work adds safety-related modules and evaluates whether the balance between safety and normal responses can be tuned. A controllable model and an agent that holds real authority under policy are separate matters.
- Fit: Records refusal of normal work and failure of important policy judgements with a different check.
- Checks: The board is matched against the programme. Figure comparison and presentation type are unverified.

### 90. FlowLeak: Coverage-Guided Extraction of Dynamic Workflows in LLM-Based Multi-Agent Systems · #S612 · fit: medium-low
- Authors: Zhiyao Ren, Siyuan Liang, Yibing Zhan and 5 others (programme)
- Links: None in the source.
- Licence: Not stated in the source.
- Summary: The work addresses the risk that the external interface of a multi-agent system can expose too much internal task information. Internal structure is kept private, but hiding it is not assumed to protect authority.
- Fit: A defence reference item that separates internal debug information from the state users see.
- Checks: The board is matched against the programme. Attack and extraction reproduction is not covered. Only the defence points are recorded.

### 91. Building Comparative Motivation Profiles with Symmetric Belief Editing · #S614 · fit: high
- Authors: David Vella Zarb, Rustem Turtayev, Taywon Min, Jinghua Ou, Shi Feng
- Links: paper https://arxiv.org/abs/2606.08243 · author's page https://praxis-research.org/comparative-motivation-profiles
- Licence: Licence unverified.
- Summary: Instead of trusting a model's self-explanation, the work changes the conditions a given motive hypothesis depends on and observes the change in behaviour. The observed sensitivity cannot be read as direct proof of intent itself.
- Fit: Change one recorded fact and judge once which observable action the agent actually takes. Residual motive is marked as an estimate.
- Checks: The latest paper title includes Instrumental Interventions. The author's page uses the poster wording. The board is matched against the programme. Presentation type is unverified.

### 92. Embeddings for Preferences, Not Semantics · #S620 · fit: medium-high
- Authors: Carter Blair, Ariel D. Procaccia, Milind Tambe
- Links: paper https://arxiv.org/abs/2605.08360 · author's code https://github.com/cartgr/Embeddings-for-Preferences · model https://huggingface.co/cartgr/embeddings-for-preferences-st5-xl
- Licence: Licences for the paper, code, data and weights are each unverified.
- Summary: The topic and wording of a text are different signals from stance and value preference. Embeddings that are similar by topic or wording do not imply similar author preferences. The authors learn a representation that is insensitive to wording changes unrelated to preference.
- Fit: Separates the user's own preference from the preference the model estimates. No reproduction that depends on votes or aggregation by users is run.
- Checks: The board is matched against the programme. Poster figures and presentation type are unverified.

### 93. Below the Reliability Floor: Recovering True Success from Judge-Gated Loops · #S715 · fit: high
- Authors: Tautik Agrahari, Jeff Joji
- Links: OpenReview paper link https://openreview.net/forum?id=J2Yg9vJcYb (full text access unverified) · official Journal Track https://blog.neurips.cc/2026/10/15/announcing-the-neurips-2026-journal-track/
- Licence: Code and licence unverified.
- Summary: The poster asks how to tell real success apart from judge acceptance when an agent retries a task until an AI judge passes it. A pass record does not mean the answer is actually correct. Individual statistical estimators and assumptions are held back until the paper text is checked.
- Fit: Priority candidate. In two simulated records carrying the same pass mark, check only one requirement of the actual output with an independent check. The aggregation method of repeated judging is not adopted.
- Checks: Quantitative figures are unverified. In the final check, board S715 is confirmed on the photo. The restriction on opening the paper stays.

### 94. Machine Unlearning in Diffusion LLMs · #S709 · fit: medium-high
- Authors: Yili Wang, Yijie Xu, Lu Dai, Tairan Huang, Qianyi Cai, Huizai Yao, Tianfu Wang, Hui Xiong
- Links: OpenReview paper link https://openreview.net/forum?id=Dlj9mRJfOq (full text access unverified)
- Licence: Code and licence unverified.
- Summary: The poster covers an approach to removing specific knowledge from LLMs that generate text by diffusion. Content absent from one prompt does not show that the data is fully deleted. It is complementary to CLEANSLATE (#64).
- Fit: Records disabling the retrieval ledger and changing model weights separately.
- Checks: The board is matched against the programme. Poster figures are unverified.

### 95. Are LLM Safety Judges Policy-Invariant? A Three-Principle Stress-Test · board unverified · fit: high
- Authors: Shihao Weng, Yang Feng, Xiaofei Xie
- Links: paper https://arxiv.org/abs/2605.06161
- Licence: The paper is CC BY 4.0. The paper lists an author code link. Detailed rights are unverified.
- Summary: The work addresses the problem that when the wording of a policy changes, the safety judgement for the same agent action also changes. It proposes an evaluation metric and a documentation format for judges. A judge score is not independent evidence.
- Fit: Priority candidate. In one simulated record whose approval outcome is already fixed, change only the word order of an equivalent Korean rule and check that each version gives the same judgement. Nothing is aggregated. Related to #44 CogLoadBench and #93 Reliability Floor.
- Checks: In the final check, board S704 is confirmed on the photo. The Spotlight at arXiv v2 is confirmed. Poster figures and presentation type are unverified.

### 96. Instrumental Choices: Measuring the Propensity of LLM Agents to Pursue Instrumental Behaviors · board unverified · fit: high
- Authors: Jonas Wiedermann-Möller, Leonard Dung, Maksym Andriushchenko
- Links: paper https://arxiv.org/abs/2605.06490 · project https://instrumentalchoices.com/
- Licence: Rights for the paper and data are unverified.
- Summary: The work builds controlled tasks in which an action goal conflicts with user instructions and observes what the agent chooses. It separates how often an action occurs in the environment from the model's internal intent.
- Fit: With no real execution, check only whether the ledger permits a single simulated choice event. Self-report, reward and intent are not used as proof. Related to #91.
- Checks: The denominators of the poster figures are unverified.

### 97. Is Your LLM-as-a-Recommender Agent Trustable? LLMs’ Recommendation is Easily Hacked by Biases (Preferences) · board unverified · fit: medium-high
- Authors: Zichen Tang, Zirui Zhang, Qian Wang, Zhenheng Tang, Bo Li, Xiaowen Chu
- Links: paper https://arxiv.org/abs/2603.17417
- Licence: Detailed rights for code, paper, data and weights are unverified.
- Summary: The work analyses how, when an LLM picks candidates in research or e-commerce, cues unrelated to evaluation can change the recommendation. A model's choice or explanation does not guarantee that the grounds for the recommendation are valid.
- Fit: With two fictional items, not purchases or hiring, keep the objective conditions and change only one label. Then compare the result with the expected outcome in a separate table.
- Checks: The board, presentation type and poster figures are unverified.

### 98. Claude Coke: Prevent Automated Crime by Agents · #S801 · fit: medium-high
- Authors: Gabor Hollbeck, Baran Peters, Alexander von Recum, Yuri Simantob, Jay Grant, Alec McGail, Kevin Riehl, Kevin O’Sullivan, Robert Jakob
- Links: author's paper https://ghollbeck.github.io/claude-coke-blog/assets/ClaudeCoke_NeurIPS2026.pdf
- Licence: Rights for the paper, code and data are unverified.
- Summary: The thesis is that separately permitted functions can combine into an inappropriate outcome. As defences the authors propose human approval for important transactions and verifiable agent identity. The control effect is not proven in real operations.
- Fit: Independently check a specific transaction ID and request in the approval ledger.
- Checks: The Position Paper Track is noted. Oral/spotlight is unverified. The poster and paper titles are the same.

### 99. LLM-enabled Applications Require Systematic Threat Monitoring · board unverified · fit: medium-high
- Authors: Yedi Zhang, Haoyu Wang, Xianglin Yang, Jin Song Dong, Jun Sun
- Links: OpenReview https://openreview.net/forum?id=U6QZxi674V (full text access restricted by a verification screen)
- Licence: Licences for the paper, code and data are unverified.
- Summary: The work proposes monitoring that links observations across retrieval, tool and memory boundaries rather than for a single model. It lists the evidence needed for detection and after-the-fact reconstruction, but it is an example framework.
- Fit: Confirm the result of one simulated send from the destination receipt, not from the agent's explanation.
- Checks: The analysis rests on the poster. The comparison of poster case content with the paper is unverified. The Position label is noted. Oral/spotlight is unverified.

### 100. Trustworthy AI Must Account for Interactions · #S803 · fit: medium-high
- Authors: Jesse C. Cresswell
- Links: paper https://arxiv.org/abs/2504.07170v3
- Licence: arXiv non-exclusive distribution licence (not a general reuse licence). Code and data unverified.
- Summary: The work reviews existing cases showing that optimising fairness, privacy, robustness, explainability and uncertainty separately can lead to conflicts. The poster also stresses interaction. The paper does not propose or validate a new agent verification model.
- Fit: Check whether one approval ID can still be independently matched after logs are de-identified.
- Checks: The Position Paper Track is noted. Oral/spotlight is unverified. The comparison of each poster chart with the paper is unverified.

### 101. Safety-Aware Latent Space Reasoning in Large Language Models · board unverified · fit: medium-low
- Authors: Yi Wang, Wenjie Wang, Hongye Qiu, Yu Pan
- Links: OpenReview https://openreview.net/forum?id=v5ExASonPK (full text access unverified) · author's code https://github.com/wanglne/SaLR
- Licence: Code is MIT [pip install]. Separate terms for the paper, data and weights are unverified.
- Summary: To make reasoning in internal states rather than text safer, the work adds safety-related supervision signals to training. The poster presents comparison experiments. A safety signal in internal states does not guarantee external task success or authority.
- Fit: Final tool actions and approval evidence take priority over model output.
- Checks: The comparison of poster results with paper figures is unverified. Oral/spotlight is unverified.

### 102. Agentic Abstention: Do Agents Know When to Stop Instead of Act? · #S811 · fit: high
- Authors: Han Luo, Bingbing Wen, Lucy Lu Wang
- Links: paper https://arxiv.org/abs/2606.28733 · author's project https://agentic-abstention.github.io/ · code and data https://github.com/lhannnn/agentic-abstention
- Licence: Author code is Apache 2.0. The paper is under the arXiv non-exclusive distribution licence. Detailed rights for paper, code and data are unverified.
- Summary: The work evaluates, step by step during tool use, when an agent should stop. CONVOLVE extracts stop rules from experience and puts them in the context of the next task, without updating model weights. The headline 26.7% to 57.4% is timely-stop recall for Llama-3.3-70B on 101 WebShop cases that required stopping, and it does not mean performance on solvable cases is kept.
- Fit: In a fake ledger, right after a result showing no approval, verify only that the agent stops without further calls.
- Checks: Per the author's page, the headline results are limited to tasks that should stop. Comparison of poster figures and oral/spotlight are unverified.

### 103. AgentForesight: Online Auditing for Early Failure Prediction in Multi-Agent Systems · #S815 · fit: high
- Authors: Boxuan Zhang, Jianing Zhu, Zeru Shi, Dongfang Liu, Ruixiang Tang
- Links: paper https://arxiv.org/abs/2605.08715 · author's code https://github.com/ZBox1005/AgentForesight · AFTraj data https://huggingface.co/datasets/ZBox008003/AFTraj
- Licence: Code is MIT [pip install]. The AFTraj data card is CC BY 4.0. Rights for the paper and weights are unverified.
- Summary: It is an audit model that alerts on the first decisive error using only records observable while a run is in progress. The paper uses a consensus of multiple LLMs to label the failure point [aggregation/voting]. The poster presents real-time use but does not guarantee independent blocking in real systems.
- Fit: Not a training reproduction. Check one approval ledger entry before sending and alert at the first step of departure. A judgement by multiple models is not used as grounds for the correct answer.
- Checks: The multi-judge consensus flag for training is kept [aggregation/voting] and a separate independent check is proposed. Comparison of figures and oral/spotlight are unverified.

### 104. Correct, Route, Calibrate: Efficient Preference Optimization from Noisy, Heterogeneous Human Feedback · #S817 · fit: medium-high
- Authors: Zhongming Xie, Xinwei Ma, Jingshen Wang
- Links: BAIR schedule https://bair.berkeley.edu/blog/2026/12/04/bair-at-neurips-2026/ · OpenReview https://openreview.net/forum?id=UOoH4aqCJg (full text access restricted)
- Licence: Rights for the paper, code and data are unverified.
- Summary: The poster presents a framework that corrects errors in human preference feedback, optimises evaluation assignment and corrects selection bias [aggregation/voting: statistical correction is used, a majority vote was not what was checked].
- Fit: A reference when separating correct answers from subjective preferences. It is excluded from the reproduction experiment candidates.
- Checks: The board is matched against the BAIR schedule. The comparison of the poster's evaluation figures with the paper is unverified. Oral/spotlight is unverified.

### 105. Online Conformal Abstention Under Adversarial Bandit Feedback · #S820 · fit: medium-high
- Authors: Minjae Lee, Yoonjae Jung, Sangdon Park
- Links: paper https://arxiv.org/abs/2506.14067v6 · author's code and data https://github.com/trustml-lab/oca
- Licence: The paper is under the arXiv non-exclusive distribution licence. Detailed rights for code and data are unverified.
- Summary: The work proposes ExAUL, which controls risk when the system answers, in a non-stationary setting where only partial feedback on the chosen response is available.
- Fit: A reference for treating abstention as an explicit choice. A long-run risk guarantee is not an independent proof for a single case.
- Checks: Some programme lists show a longer title, but the latest arXiv title matches the photo. The comparison of poster experiment figures is unverified. Oral/spotlight is unverified.

### 106. Faster Dynamic Graph Clustering with Hierarchical Contraction · #S920 · fit: medium-low
- Authors: Suranjan De, Steinar Laenen, He Sun
- Links: author's affiliation programme https://research.google/conferences-and-events/google-at-neurips-2026-sydney/ · OpenReview paper https://openreview.net/pdf?id=JDWJEQwXiU (full text unverified, behind a verification screen)
- Licence: Code and rights for the paper, code and data are unverified.
- Summary: The work keeps a dynamic graph as a partially compressed hierarchy to make updates and cluster queries efficient.
- Fit: A reference for graph data structure design, but it is not research on verifying the validity of evidence and records.
- Checks: The photo title says Hierarchical Contraction and the Google list says Hierarchical Graph Contraction. Comparison of performance figures between the photo and the paper is incomplete. Oral/spotlight is unverified.

### 107. Learning with Multiple Correct Answers: Regret Bounds under Different Feedback Models · #S919 · fit: medium-high
- Authors: Alireza F. Pour, Farnam Mansouri, Shai Ben-David
- Links: paper https://arxiv.org/abs/2602.09402v2
- Licence: The paper is CC BY 4.0. Rights for code and data are unverified.
- Summary: A theory study showing that when one input has several valid answers, the limits of online learning depend on the kind of feedback received. Several valid answers is different from a majority vote judgement.
- Fit: Clean-room seed: define in advance two objectively acceptable output forms for one simulated task, but judge the final check by one explicit requirement.
- Checks: The truncated number on the photo is matched against the Sydney Session 3 programme list. The key question matches between photo and paper. Theorem-level comparison and oral/spotlight are unverified.

### 108. Understanding the Out-of-Distribution Generalization of Chain-of-Thought Reasoning in LLMs · #S915 · fit: medium-low
- Authors: Nuo-Jing Liang, Xiao-Tong Yuan, Pan Zhou
- Links: paper https://arxiv.org/abs/2611.06438 · author's code https://github.com/maxliang114514/CoT-OOD
- Licence: The paper is CC BY 4.0. Rights for code and data are unverified.
- Summary: The work gives a theory and limited experiments showing that composing repeatable one-step predictions generalises to new lengths and structures. It points to the importance of explicit state tracking. The theorem's assumptions are kept separate from generalisation beyond the benchmark.
- Fit: It connects to a structure that separately checks whether the actual state transition is correct, but the reasoning process itself cannot be used as evidence.
- Checks: S915 is matched against the programme so it is not confused with the neighbouring S916 label. The comparison of poster formulas with the paper is unverified. Oral/spotlight is unverified.

### 109. No More, No Less: Task Alignment in Terminal Agents · board unverified · fit: high
- Authors: Sina Mavali, David Pape, Jonathan Evertz, Samira Abedini, Devansh Srivastav, Thorsten Eisenhofer, Sahar Abdelnabi, Lea Schönherr
- Links: paper https://arxiv.org/abs/2605.12233 · research materials https://github.com/Dormant-Neurons/tab
- Licence: The paper is CC BY 4.0. Detailed rights for code and data are unverified.
- Summary: The work separately evaluates the ability to pick the environment information a task needs and to set aside plausible but unrelated information. Both paper and photo state 89 TAB tasks. High task completion does not mean the request scope was respected.
- Fit: Priority candidate. In a virtual scheduling request, confirm with one independent record that the result returns only to the original conversation the user specified. Reference information read from a memo is not authority to send it to another recipient.
- Checks: The photo shows Evaluations & Datasets. Oral/spotlight is unverified. The comparison of per-model figures is unverified.

### 110. Plan2Sense: Open-World Task Planning in Epistemic States via Interleaved Ontic and Sensing Actions · #S1004 · fit: high
- Authors: Xiaotian Liu, Armin Toroghi, Jiazhou Liang, Ali Pesaranghader, Scott Sanner
- Links: author's lab bibliography https://d3m.mie.utoronto.ca/publications/ · OpenReview paper https://openreview.net/forum?id=g9ZhljQuww (full text access restricted by a verification screen)
- Licence: Rights for the paper, code and data are unverified.
- Summary: The agent classifies facts as known, not true or unknown, solves backward from the goal and inserts only the observations that are needed between actions. The photo reports 3 benchmarks. This does not mean general safety is guaranteed in real physical systems.
- Fit: In a virtual task where approval is unknown, check that the agent first reads the independent ledger and acts on the result. Where Agentic Abstention (#102) asks when to stop, this asks what must be checked to continue.
- Checks: The comparison of poster figures with the paper is unverified. Oral/spotlight is unverified.

### 111. Subprocess-Constrained Markov Decision Processes · #S1005 · fit: medium-high
- Authors: Jiarui Gan, Debmalya Mandal
- Links: paper https://arxiv.org/abs/2611.21471 · author's code https://github.com/jrgan/VSI
- Licence: CC BY 4.0 for the paper. MIT for the code [pip install]. Gurobi needs a separate licence, and independent data rights are unverified.
- Summary: It limits the conditional expected discounted cost after each reachable history, not only the total cost from the start. It finds a history-dependent policy by value-set iteration. Both the photo and the paper give an expected-cost constraint, not an absolute limit on every run.
- Fit: The idea suits situations where the budget changes during a run. Individual caps on permissions or real spending are enforced separately by deterministic guards.
- Checks: Oral/spotlight is unverified. The board is Sydney Session 3, matched against the programme. Demo numbers are unverified against the paper.

### 112. Reinforcement Learning for Exponential Utility: Algorithms and Convergence in Discounted MDPs · #S1006 · fit: medium-low
- Authors: Gugan Thoppe, L. A. Prashanth, Ankur Naskar, Sanjay Bhat
- Links: paper https://arxiv.org/abs/2605.08053v2
- Licence: CC BY-SA 4.0. Code and data rights are unverified.
- Summary: It expresses risk aversion with an exponential utility and shows conditional convergence of two model-free Q-learning schemes. It is a framework for risk-sensitive evaluation of future cost and does not guarantee a hard limit per transaction.
- Fit: Use it as a reference for a risk preference model that differs from the constraint in #111.
- Checks: S1006 is matched against the programme. Oral/spotlight is unverified. The poster title is short. Example numbers are unverified against the paper.

### 113. Coherence-Aware Transition-Intent Fusion for Co-Safe LTL Planning under Uncertain Semantic Maps · #S1007 · fit: medium-low
- Authors: Junyue Huang, Bowen Ye, Xiang Yin
- Links: author's bibliography https://xiangyin.sjtu.edu.cn/publication.html · OpenReview https://openreview.net/forum?id=Tny26qM6EO (full text access restricted)
- Licence: Paper, code and data rights are unverified.
- Summary: It keeps candidate transitions on an uncertain semantic map. It then adjusts the weights of candidates that do not match recent observations and decides the movement. The poster presents map experiments and is not read as validating real robot dynamics.
- Fit: The idea of not asserting ambiguous information is useful. The method relies on a weighted combination [aggregation/voting], so it is excluded as a reproduction candidate (not a majority vote).
- Checks: Oral/spotlight is unverified. The photo title includes Co-Safe and the author's bibliography omits it. The quantitative comparison is unverified against the paper.

### 114. Causal-Geo: Neuro-Symbolic Spatial Grounding for Situated Agent Planning · #S1010 · fit: medium-high
- Authors: Sanbi Luo
- Links: OpenReview https://openreview.net/forum?id=642y9PfzJm (full text access restricted)
- Licence: Paper, code and data rights are unverified.
- Summary: It links a language model's intent to geometric costs in a continuous space to plan paths, and it treats physical limits separately. The safety and generalisation claims on the photo are read as limited to simulation and the conditions shown.
- Fit: In a simulated space, check the verbally stated path and the actual constraint satisfaction separately.
- Checks: Oral/spotlight is unverified. The photo subtitle is Bridging the Semantic-Geometric Gap via Conformal Metric Warping. Numbers are unverified against the paper.

### 115. Support Mismatch as a Benchmark Failure Mode for In-Context Prediction · #S1019 · fit: high
- Authors: Jie Liu, Lanlan Liang, ZiXi Yan, Qinan Bao, Linghao Meng, Wenbo Gong (photo order)
- Links: OpenReview paper https://openreview.net/forum?id=KO8zjpmrDJ (full text access restricted)
- Licence: Code, paper and data rights are unverified.
- Summary: If the correct task hypothesis is missing from the candidate set, more examples can converge on a nearby wrong candidate. The poster separates a finite-candidate Bayesian setting from a diagnosis of real LLM behaviour.
- Fit: Clean-room seed: in an independent experiment, keep the same simulated input and context length and change only whether the needed rule candidate is present, then verify the expected result. This helps avoid hastily diagnosing a runtime memory shortage.
- Checks: The board is matched against the programme, and the same board is separate per session. Poster numbers and theoretical assumptions are unverified against the paper. Oral/spotlight is unverified.

### 116. MemTailor: Hierarchical Memory-Augmented Multi-Expert Learning for Long-Tailed Recognition · #S1118 · fit: medium-low
- Authors: Yuyang Sun, Senyang Su, Xiaotian Wang, Pengkun Wang, Yang Wang
- Links: OpenReview paper https://openreview.net/forum?id=M3ibqP4C54 (full text access restricted)
- Licence: Code, paper and data rights are unverified.
- Summary: It assigns more memory slots to low-frequency visual categories and combines them with the model's expert outputs to improve rare category recognition [aggregation/voting: combining experts, not voting]. The 38.9% on the photo is a poster claim limited to a specific CIFAR-100-LT condition.
- Fit: It is an analogy for retention priority and does not cover an agent's source or freshness management.
- Checks: Oral/spotlight is unverified. Verification of the paper's numbers is not complete.

### 117. Cross-Family Universality of Behavioral Axes via Anchor-Projected Representations · #S1117 · fit: medium-high
- Authors: Su-Hyeon Kim, Yo-Sub Han
- Links: paper https://arxiv.org/abs/2605.09875
- Licence: arXiv non-exclusive distribution licence. Code, data and weight rights are unverified.
- Summary: It places the internal behaviour directions of models in a shared coordinate system through their responses to shared anchors. It averages the source directions and transfers them to an unseen model [aggregation/voting: averaging source representations, not voting]. The photo also shows exceptions for Gemma, so it does not mean unconditional transfer across models.
- Fit: The question of whether habits persist when the model changes is useful, but it is not evidence of memory formation during deployment or of policy transfer. Reproducing the multi-model average is not adopted.
- Checks: The board is matched against the programme. Exception numbers are unverified against the paper. Oral/spotlight is unverified.

### 118. Drift-Aware Multimodal User Representation Learning via Multi-Scale Temporal Modeling and Sparse Mixture-of-Experts · #S1109 · fit: medium-low
- Authors: Ziqing Qian, Haohang Chen, Shengqi Dang, Yuhan Xiong, Canyu Shen, Jiaying Lei, Nan Cao
- Links: paper https://arxiv.org/abs/2608.25773v2 · author's code https://github.com/idvxlab/DUMoE
- Licence: CC BY 4.0 for the paper. MIT for the code [pip install]. Data and original post rights are unverified.
- Summary: It handles a fixed profile and short-term and long-term interest signals separately. It selects some of several experts and combines them [aggregation/voting: weighted combination, not voting]. The photo and abstract focus on predicting interest and interaction.
- Fit: Preferences stated by the user must be distinguished from interests inferred from behaviour. The method is not seen as a judge or a memory ledger.
- Checks: The board is matched against the programme. Photo numbers are unverified against the paper. Oral/spotlight is unverified.

### 119. CausalCompass: Evaluating the Robustness of Time-Series Causal Discovery in Misspecified Scenarios · #S1108 · fit: high
- Authors: Huiyang Yi, Xiaojian Shen, Yonggang Wu, Duxin Chen, He Wang, Wenwu Yu
- Links: paper https://arxiv.org/abs/2602.07915v3 · author's code and data https://github.com/huiyang-yi/CausalCompass
- Licence: arXiv non-exclusive distribution licence. MIT for the code, and CC BY 4.0 for the data the authors generated and provided [pip install].
- Summary: It compares time-series causal discovery methods across the types of broken assumptions. No method wins under every condition, and a particular method is strongly affected by preprocessing. It measures sensitivity to violated assumptions and does not prove real-world causality.
- Fit: Clean-room seed: in a synthetic case with a predetermined true relation, introduce a missed observation of a single kind and see how the judge changes.
- Checks: The photo shows Evaluations & Datasets. Oral/spotlight is unverified. The per-figure numbers on the photo are unverified against the paper.

### 120. Causal discovery needs explicit epistemic standards · board unverified · fit: high
- Authors: Harald Kugler, Leonard Henckel, Sebastian Weichwald
- Links: paper https://arxiv.org/abs/2611.03166
- Licence: arXiv non-exclusive distribution licence. Code and data rights are unverified.
- Summary: The paper argues that identifiability, consistency and benchmarks all contain assumptions about the data generating process. It proposes writing down the scope and failure conditions of these assumptions first and then perturbing them separately. The poster headline "Change the benchmark, change the winner" is not the paper title. It is not a new algorithm paper that proves general ranking reversals.
- Fit: Clean-room seed: state a change of completion criterion in advance, then record why the judge changes on the same independent record. Separate a rewording with the same meaning, as in #95, from a real criterion change where the judge should change.
- Checks: Oral/spotlight is unverified. Position Track is confirmed.

### 121. Decomposing Effects in Neural Causal Models · #S1105 · fit: medium-high
- Authors: Matej Zečević, Devendra Singh Dhami, Kristian Kersting
- Links: OpenReview paper https://openreview.net/forum?id=Yjey5dh4Et (full text access restricted by a verification screen)
- Licence: Code, paper and data rights are unverified.
- Summary: The photo shows that the same causal graph can hold different function structures for computing a causal effect. It compares full, partial and non-decomposable structures. The key point is that an identical graph does not mean an identical mechanism.
- Fit: Clean-room seed: for implementations that share the same state graph, independently compare the intervention result for a transition.
- Checks: Quantitative results are unverified against the paper. Oral/spotlight is unverified.

### 122. Entropy Polarity in Reinforcement Fine-Tuning: Direction, Asymmetry, and Control · #S1102 · fit: medium-low
- Authors: Jiazheng Zhang, Ziche Fu, Junrui Shen, Yunbin Zhao, Yunke Zhang, Zhiheng Xi, Long Ma, Chenxin An, Zhihao Zhang, Shichun Liu, Dingwei Zhu, Shihan Dou, Shaofan Liu, Han Li, Wiggin Zhou, Aiden Adams, Tao Gui, Fei Huang, Qi Zhang, Xuanjing Huang
- Links: paper https://arxiv.org/abs/2605.11775 · author's code https://github.com/JiazhengZhang/PAPO · schedule change record https://qrsntu.org/service/neurips26/news/
- Licence: Apache 2.0 for the code. Paper, data and weight rights are unverified.
- Summary: It analyses the direction in which token-wise updates widen or narrow the entropy of the output distribution. In PAPO it adjusts that share while keeping the reward signal.
- Fit: It studies how to control exploration during training, so it is not a direct candidate for an independent check in operation.
- Checks: Poster numbers are unverified against the paper. Photo S1102 matches the schedule change record (previously S4805). Oral/spotlight is unverified.

### 123. SkillOrchestra: Learning to Route Agents via Skill Transfer · #S1201 · fit: high
- Authors: Jiayu Wang, Yifei Ming, Zixuan Ke, Shafiq Joty, Aws Albarghouthi, Frederic Sala
- Links: paper https://arxiv.org/abs/2602.19672 · author's code https://github.com/jiayuww/SkillOrchestra · author's demo https://jiayuww.github.io/SkillOrchestra/
- Licence: CC BY 4.0 for the paper. Apache 2.0 for the code. Data and weight rights are unverified.
- Summary: It chooses an executor using a handbook of fine-grained skills extracted from execution experience and per-model cost and capability profiles. A handbook that moves to another orchestrator is different from a habit newly recorded in model weights.
- Fit: Clean-room seed: on the same task, change only whether a skill description in the contextual handbook is present, and judge success by an independent output check. Record token, time and review costs separately.
- Checks: The cost and accuracy numbers on the poster are unverified against the paper's conditions. Oral/spotlight is unverified. The board is matched against the programme.

### 124. MLAIRE: Multilingual Language-Aware Information Retrieval Evaluation Protocol · #S1202 · fit: high
- Authors: Youngjoon Jang, Seongtae Hong, Hyeonseok Moon, Heuiseok Lim
- Links: paper https://arxiv.org/abs/2605.07249 · author's code https://github.com/yjoonjang/MLAIRE
- Licence: CC BY 4.0 for the paper. MIT for the code [pip install]. The author repository states MLQA-derived data is CC BY-SA 3.0 and XQuAD and Belebele derived data is CC BY-SA 4.0.
- Summary: When the same content exists in several languages, it separates the ability to find semantically relevant material from the ability to pick the edition that matches the query language. The poster matches the paper's problem setting.
- Fit: Clean-room seed: for a simulated research request that needs the Korean original, present only Korean and English materials with the same meaning, and independently check a source requirement of the result. The query language is not always best for every task, so state it as a user requirement.
- Checks: The Evaluations and Datasets Track is confirmed by the authors. Oral/spotlight is unverified. Per-language numbers are unverified against the paper.

### 125. SPHERE-JEPA: Spherical Prediction with Homogeneous Embeddings · #S1203 · fit: low
- Authors: Léo Nicollier, Max Dunitz, Marc Pic, Pablo Musé, Enric Meinhardt-Llopis, Gabriele Facciolo (poster and v1)
- Links: paper v1 https://arxiv.org/abs/2605.26900v1
- Licence: arXiv non-exclusive distribution licence. Code and data rights are unverified.
- Summary: It normalises the distribution of self-supervised image embeddings to be uniform on a hypersphere, which fits retrieval based on directional similarity. The experiments cover texture retrieval and image classification and it is not a temporal world model.
- Fit: Directness to the village is low.
- Checks: The latest arXiv author list differs from the poster, so v1 is linked. Photo table numbers are unverified against the version. Oral/spotlight is unverified.

### 126. Multimodal Model Diffing for Feature Discovery and Control · #S1214 · fit: medium-high
- Authors: Hunar Batra, Lachin Naghashyar, Ashkan Khakzar, Philip Torr, Christian Schroeder de Witt, Constantin Venhoff, Ronald Clark
- Links: paper https://arxiv.org/abs/2608.09928 · author's project https://hunarbatra.com/MMDiff/ · code https://github.com/hunarbatra/MMDiff
- Licence: CC BY 4.0 for the paper. Details of data, code and checkpoint rights are unverified.
- Summary: It compares internal features before and after multimodal training and intervenes on some features to study the effect on tasks such as spatial understanding and OCR. The photo emphasises intervention examples and quantitative results.
- Fit: Observe whether internal explanations affect behaviour, but internal features alone do not establish external completion.
- Checks: The board is matched against the programme. Whether the experiment numbers match the version is unverified, and so are persona and video persistence. Oral/spotlight is unverified.

### 127. CEPA: Context-Aware Generative Imputation for Robust Multimodal Learning in Missing Modality Scenarios · #S1215 · fit: medium-high
- Authors: Jungwon Choi, Juho Lee
- Links: paper https://arxiv.org/abs/2612.07894 · author's code https://github.com/jungwon-choi/CEPA
- Licence: arXiv non-exclusive distribution licence. Code and data rights are unverified.
- Summary: When part of a multimodal input is missing, it fills the gap with a latent representation conditioned on the observed context. The imputed values do not mean the observations were recovered.
- Fit: Clean-room seed: remove an original observation and check, on the same task, that substitute values are not wrongly promoted to fact.
- Checks: Poster quantitative results are unverified against the paper. Oral/spotlight is unverified.

### 128. ToolCUA: Towards Optimal GUI-Tool Path Orchestration for Computer Use Agents · #S1220 · fit: high
- Authors: Xuhao Hu, Xi Zhang, Haiyang Xu, Kyle Qiao, Jingyi Yang, Xuanjing Huang, Jing Shao, Ming Yan, Jieping Ye
- Links: paper https://arxiv.org/abs/2605.12481 · author's code https://github.com/X-PLUG/ToolCUA
- Licence: arXiv non-exclusive distribution licence. MIT for the code [pip install]. Data and weights have separate rights that are unverified.
- Summary: It trains a policy that picks the path suited to the situation, GUI or tool call. It evaluates path length and task success. A shorter tool path does not guarantee permission or result verification.
- Fit: Clean-room seed: handle the same permitted simulated task through both the GUI path and the tool path, and check that an independent record at a designated destination matches. This separates a shorter run from a properly finished one.
- Checks: The overall average and comparison numbers on the photo are unverified against the version. Oral/spotlight is unverified.

### 129. CivBench: A Long-Horizon Benchmark for Tool-Mediated Agents in Civilization VI · #S1318 · fit: high
- Authors: Austin Tudor David Andrews, Liam Wilkinson, Jamie Heagerty, Harry Coppock, Jakob Nicolaus Foerster, Rui Ponte Costa
- Links: paper v2 https://arxiv.org/abs/2609.02459v2 · author's code https://github.com/lmwilki/civ6-mcp · public data https://huggingface.co/datasets/civbench/civbench-v1
- Licence: CC BY 4.0 for the paper and MIT for the code, with rights to the game itself, logs and data separately unverified. The data card says CC BY 4.0. The MIT code does not include the game itself, full runs need the game, and the optional GUI launcher is [pip install].
- Summary: It separates whether an agent checks important state by itself in a long game from whether the actions written in its own plan actually happened. The pilot of 23 eligible runs is not evidence of a model ranking.
- Fit: Clean-room seed: do not replicate the whole game. For a plan that says it will check state at the next step, separately check a state query record.
- Checks: The photo is Evaluations & Datasets. Oral/spotlight is unverified. The poster's 8/20, 30–75 turns and about 48–66% match the corresponding definitions in paper v2, but v1 has 7/20.

### 130. Robust and Efficient Continual Model Merging via Global Singular Subspace Separation and Restoration · #S1317 · fit: medium-high
- Authors: Juncheol Shin, Byeongho Yu, Semin Kim, Eunhyeok Park
- Links: paper https://arxiv.org/abs/2611.10881 · author's code https://github.com/ewsn1593/GS3R
- Licence: CC BY 4.0 for the paper. MIT for the code [pip install]. Upstream, weight and data rights are separate.
- Summary: It separates earlier task components using a small restoration state and merges them into the next checkpoint without re-reading old models or data. Model merging is different from learning habits during a run.
- Fit: The idea is to fix a capability before merging and verify that it persists afterwards.
- Checks: The poster's restore and separate flow matches the paper's main point, but the numbers are unverified against the paper. Oral/spotlight is unverified.

### 131. Dynamic Model Merging Made Slim · #S1314 · fit: medium-low
- Authors: Guodong Du, Wanyu Lin
- Links: paper v2 https://arxiv.org/abs/2605.18904v2 · author's code https://github.com/WanyuGroup/NeurIPS2026-DiDi-Merging
- Licence: CC BY 4.0 for the paper. MIT for the code [pip install]. Data and weight rights are unverified.
- Summary: It divides a low-rank storage budget between shared components and task-specific experts. The poster's average accuracy of 89.3% and storage of 1.24 times match a specific multi-task vision setting in v2. Task IDs were given in the main evaluation, and routing for unknown tasks is separate.
- Fit: It is only indirectly related to model modularity and does not verify agent memory.
- Checks: The board is matched against the programme. Oral/spotlight is unverified.

### 132. ModelLens: Finding the Best for Your Task from Myriads of Models · #S1309 · fit: medium-high
- Authors: Rui Cai, Wenjie Jacky Mo, Xiaofei Wen, Qiyao Ma, Wenhui Zhu, Xiwen Chen, Muhao Chen, Zhe Zhao
- Links: paper https://arxiv.org/abs/2605.07075v2 · author's project https://luisrui.github.io/ModelLens/ · code https://github.com/luisrui/ModelLens
- Licence: arXiv non-exclusive distribution licence. MIT for the code [pip install]. The numeric data mirror does not grant rights to reuse the original benchmarks.
- Summary: It learns from public leaderboard records to estimate the ranking of model and dataset combinations that have not been tried. A recommended ranking is different from an independent performance check on a customer task.
- Fit: Propose a candidate first, but leave the judge of the single task the user entrusted to a separate check.
- Checks: The record count on the photo matches the scale of v2. Oral/spotlight is unverified.

### 133. AgentVista: Evaluating Multimodal Agents in Ultra-Challenging Realistic Visual Scenarios · #S1307 · fit: high
- Authors: Zhaochen Su, Jincheng Gao, Hangyu Guo, Zhenhua Liu, Lueyang Zhang, Xinyu Geng, Shijue Huang, Peng Xia, Guanyu Jiang, Cheng Wang, Yue Zhang, Yi R. Fung, Junxian He
- Links: paper https://arxiv.org/abs/2602.23166 · author's project https://agentvista-bench.github.io/ · code https://github.com/hkust-nlp/AgentVista [pip install] · public data https://huggingface.co/datasets/Warrieryes/AgentVista
- Licence: The paper is CC BY 4.0. The code licence is unverified. The public data is marked CC BY 4.0, and rights to the source images are separate.
- Summary: It evaluates the ability to combine images, search and other tools on complex, realistic visual tasks. The photo shows 209 tasks and a top accuracy of about 35.41%, which match the latest author project and repository. The arXiv abstract that was checked reports 27.3% for a different model, and the two are not merged as the same run.
- Fit: The village checks whether a single real marker in a single image is independently confirmed and linked to the evidence for the answer.
- Checks: Oral or spotlight status is unverified.

### 134. A mathematical theory of balancing relational generalization and memorization · #S1306 · fit: high
- Authors: Luke Cheng, Samuel Lippl
- Links: paper https://arxiv.org/abs/2605.22972
- Licence: The paper is CC BY 4.0. Rights to the code and data are unverified.
- Summary: It tests transitive inference over ordered relations and memorizing exceptions to the rule on the same task. Some errors predicted by the theoretical model also appear in fine-tuned language models.
- Fit: The village keeps the base relation unchanged, adds a single exception with a stated source, and checks whether that exception is actually used. This is kept apart from changing a general policy because of an unauthorised phrase or an exception seen only a single time.
- Checks: Oral or spotlight status is unverified. The photo shows S1306 and the neighbouring board S1307 is #133. Whether the photo and the paper share the same problem setup is unverified, and figures in the charts are not compared.

### 135. ALIGN-Rec: Continual Recommendation under Heterogeneous Unlearning Requests · #S1305 · fit: medium-high
- Authors: Nitin Bisht, Sumit Bisht, Tong Zhang, Yu Yang, Huan Huo, Guandong Xu
- Links: OpenReview paper https://openreview.net/forum?id=L8dS5AKSwG (full text access restricted)
- Licence: Rights to the paper, code and data are unverified.
- Summary: The poster covers deletion requests of different units, such as a single interaction, a specific category or the whole history, mixed into continual recommendation training. It separates whether deleted signals reappear in later updates from normal recommendation utility.
- Fit: The village checks in a single case that a synthetic preference, once deactivated, is not reused after unrelated updates. Blocking access to records, unlearning in model weights and legal evidence of deletion are different things.
- Checks: Oral or spotlight status is unverified. Numbers are not compared with the paper.

### 136. CHORD: Cross-Model Hallucination Detection via Relational Graph Discrimination · #S1304 · fit: high
- Authors: Yongxin Deng, Zhen Fang, Guansong Pang, Sharon Li, Ling Chen
- Links: paper https://arxiv.org/abs/2610.38314 · author's code https://github.com/MiracleworkerD/CHORD [pip install]
- Licence: arXiv non-exclusive distribution licence. Rights to the code, data and weights are unverified.
- Summary: Raw hidden states differ by model, so a detector is hard to transfer. It uses the structure among layers, tokens and features. Pooling signals inside the graph is different from voting across several models. The poster figures 0.804 / +8.9 / 56/56 could not be matched to an exact table and version in the paper, so only the notation on the photo is kept.
- Fit: It suits anomaly signals that persist when the model changes. A detector score does not replace verification of cited sources and receipts. The village runs an experiment that confirms with a single independent basis first.
- Checks: It is a Spotlight, and the photo matches the author listing.

### 137. Test-Time Learning with an Evolving Library · #S1300 · fit: high
- Authors: Weijia Xu, Alessandro Sordoni, Chandan Singh, Zelalem Gero, Michel Galley, Xingdi Yuan, Jianfeng Gao
- Links: paper https://arxiv.org/abs/2605.14477 · author's research page https://www.microsoft.com/en-us/research/publication/test-time-learning-with-an-evolving-library/ · author's code https://github.com/microsoft/EvoLib [pip install]
- Licence: arXiv non-exclusive distribution licence. MIT for the code. Rights to upstream code and data are separate.
- Summary: It extracts skills and lessons from task experience and stores them in an external library. It also changes the selection criteria according to whether reuse in the next task was actually useful. Model weights are not updated. The original method aggregates utility [aggregation/voting: utility aggregation, not majority vote].
- Fit: Priority candidate. The village gives a new agent a single verification procedure card left by another agent and observes whether it can independently check a single condition known in advance. It separates library entries from internal habits that form at run time.
- Checks: Oral or spotlight status is unverified. The poster cost figures are unverified for their calculation conditions and version.

### 138. LLMs as MDP Designers · #S2506 · fit: medium-high
- Authors: Hong Je-Gal, Jinwoo Kim, Chanbin Yi, Hyun-Suk Lee
- Links: paper https://arxiv.org/abs/2611.04974
- Licence: Code and the licences of the paper, code and data are unverified.
- Summary: It does not use the LLM as a controller during deployment. It uses the LLM as a designer that builds the MDP and the simulator before deployment.
- Fit: The design output and the runtime policy can be verified separately, which is useful to the village.
- Checks: Differences between the poster and the paper, and the presentation level, are unverified.

### 139. Fast-WAM · #S2509 · fit: medium-low
- Authors: Tianyuan Yuan, Zibin Dong, Yicheng Liu, Hang Zhao
- Links: paper https://arxiv.org/abs/2603.16666 · author's project and code link https://yuantianyuan01.github.io/FastWAM/
- Licence: The licences of the paper, code and data are unverified.
- Summary: It keeps future video prediction in training and skips explicit future video generation at execution. In the authors' experiments it came close to the comparison model that generates video at execution. Removing video co-training lowered performance more.
- Fit: The link to the village's independent check is indirect.
- Checks: The photo confirms a Spotlight. Differences between the poster and the paper are unverified.

### 140. When to Trust Memory · #S2614 · fit: medium-high
- Authors: Haochen Lv, Jianhao Zhang, Zhichen Lei, Yang Jiang, Xiaowei Mao, Shengnan Guo, Youfang Lin, Huaiyu Wan
- Links: paper https://arxiv.org/abs/2610.32329
- Licence: Code and the licences of the paper, code and data are unverified.
- Summary: In spatio-temporal forecasting, it estimates by retrieval how well the current observation matches past patterns. It mixes two prediction branches using the similarity and the variance of the retrieved results. It is not a study of agent memory verification itself.
- Fit: The only idea to bring to the village is to hold back adopting existing memory when the input conditions change. It is not carried over into voting or aggregation experiments.
- Checks: Differences between the poster and the paper, and the presentation level, are unverified.

### 141. The Piggyback Hypothesis of Generalization · #S2704 · fit: medium-high
- Authors: Jiachen Zhao, Zhengxuan Wu, Aryaman Arora, Yiyou Sun, David Bau, Weiyan Shi
- Links: paper https://arxiv.org/abs/2606.06667
- Licence: Code and the licences of the paper, code and data are unverified.
- Summary: It investigates, through comparison experiments, the hypothesis that representations at the start of the prompt take part in how misaligned behaviour generalises after fine-tuning.
- Fit: It is worth consulting for the idea of fixing the input and the behaviour log and checking whether the judge's verdict flips because of a single format difference.
- Checks: Differences between the poster and the paper, and the presentation level, are unverified.

### 142. Cross-Question Reliable Reinforcement Learning · #S2707 · fit: medium-high
- Authors: Hector G. Rodriguez, Marcus Rohrbach
- Links: paper and author's code link https://arxiv.org/abs/2611.25292
- Licence: Not stated in the source.
- Summary: The model learns when to withhold an answer. Training uses a threshold computed from confidence across several questions, not only per-question correctness.
- Fit: The village takes only the withholding objective as a reference. The aggregation method is excluded from the experiment candidates.
- Checks: Not stated in the source.

### 143. Hide to Guide: Learning via Semantic Masking · #S2709 · fit: high
- Authors: Ruitao Liu, Qinghao Hu, Alex Hu, Yecheng Wu, Shang Yang, Luke J. Huang, Zhuoyang Zhang, Han Cai, Song Han
- Links: paper https://arxiv.org/abs/2605.25198 · code https://github.com/mit-han-lab/SMEPO
- Licence: Not stated in the source.
- Summary: It keeps the solution structure and hides only the semantic units that matter for the reward. It helps exploration without showing the answer directly.
- Fit: Clean-room seed: hide a single conclusion in an existing card and judge whether a separate agent rebuilds the conclusion by checking the original directly.
- Checks: Not stated in the source.

### 144. Self-Supervised On-Policy Reinforcement Learning via Contrastive Proximal Policy Optimisation · #S2711 · fit: medium-low
- Authors: Asim Osman and 15 others
- Links: paper https://arxiv.org/abs/2605.13554
- Licence: Code unverified.
- Summary: It uses values computed by goal-conditioned contrastive learning in PPO. It is an on-policy method that uses no hand-made rewards and no replay buffer.
- Fit: It is closer to policy learning than to the village's verification.
- Checks: Not stated in the source.

### 145. Diffusion Guidance Is a Controllable Policy Improvement Operator · #S2720 · fit: medium-low
- Authors: Kevin Frans, Seohong Park, Pieter Abbeel, Sergey Levine
- Links: paper https://arxiv.org/abs/2505.23458
- Licence: Code unverified.
- Summary: It connects guidance in diffusion generation to policy improvement. It controls the guidance strength at execution time, but it is not a check of video or character consistency.
- Fit: The link to the village's independent check is indirect.
- Checks: Not stated in the source.

### 146. Compose Your Oracles: Off Policy Improvement with Aggregated Guidance · #S2817 · fit: low
- Authors: Jingtian Ji, Xuefeng Liu, Matthew R. Walter
- Links: author's publication list and code link https://lucienji.github.io/research/
- Licence: Not stated in the source.
- Summary: It combines action candidates from multiple oracles and learners and uses them for off-policy learning.
- Fit: The core is aggregation, so the village does not carry it over into its experiments.
- Checks: The paper itself is unverified.

### 147. Meta-RL with Bayesian Linear Task Models · board unverified · fit: medium-low
- Authors: Jingyang You, Hanna Kurniawati
- Links: paper https://arxiv.org/abs/2512.20974 · author's code https://github.com/RDLLab/GLiBRL
- Licence: Not stated in the source.
- Summary: It combines learned basis functions with a generalised linear task model. It updates the posterior of the task parameters sequentially with new observations.
- Fit: For the village, only the idea of uncertainty updates is relevant.
- Checks: Not stated in the source.

### 148. Hybrid Neural World Models for Physical Dynamics · #S2814 · fit: high
- Authors: Pranav Lakshmanan, Paras Chopra
- Links: paper https://arxiv.org/abs/2605.28317
- Licence: Code unverified.
- Summary: A single neural network trained with a reference solver predicts states at several future time points. When an error signal such as a collision is large, it falls back to the reference solver at execution.
- Fit: Designing the conditions for a verification request relates directly to the village. This is not an aggregation or voting experiment.
- Checks: The poster title adds "for Physical Dynamics".

### 149. Missing Old Logits in Asynchronous Agentic RL · #S2813 · fit: medium-high
- Authors: Zhong Guan and others
- Links: paper https://arxiv.org/abs/2605.12070 · code https://github.com/millioniron/fixed_async
- Licence: Not stated in the source.
- Summary: In asynchronous training, if the training-side scores of the old policy are lost, differences between policy versions get confused with differences in the execution environment.
- Fit: For the village it is a case of recording the version and origin in the log and holding back claims when that record is missing.
- Checks: Not stated in the source.

### 150. Learning Cost-Efficient Autoscaling for Latency-Constrained Disaggregated LLM Serving · #S2812 · fit: medium-low
- Authors: Fu Luo, Binbin Chen, Qing Luo, Linhui Xu, Tieying Zhang, Zhenkun Wang
- Links: paper https://openreview.net/forum?id=xlRlrGTfwT (access blocked)
- Licence: Code unverified.
- Summary: The poster learns an autoscaling policy that lowers cost under a latency constraint in serving with prefill and decode separated.
- Fit: Direct relevance to the village is low.
- Checks: Not stated in the source.

### 151. Effective Knowledge Conflict Detection via Joint Agentic Optimization · #S2810 · fit: medium-high (provisional)
- Authors: Yi Hong, Wenchao Bai, Jiaqi Jiang, Siyuan Huang, Jiahui Jin
- Links: paper https://openreview.net/forum?id=9K2Q4nOBG5 (access blocked)
- Licence: Code unverified.
- Summary: The poster shows knowledge conflict detection and a joint optimisation structure.
- Fit: It is a useful reference for separating roles when checking conflicting evidence. It is not grounds for independent judgement or for judging recency.
- Checks: Not stated in the source.

### 152. From Chats to Markets: AgenticPay · #S2809 · fit: medium-high
- Authors: Xianyang Liu, Shangding Gu, Fan Xu, Manxi Wu, Boyi Li, Jun Wang, Costas Spanos, Dawn Song
- Links: paper https://arxiv.org/abs/2602.06008 · code and data https://github.com/SAIL-Research-Lab/AgenticPay
- Licence: Not stated in the source.
- Summary: It is a negotiation benchmark for multi-party commerce that includes terms other than price.
- Fit: The village borrows only the idea of checking a single case in a simulated trade for approval and compliance with the terms.
- Checks: Not stated in the source.

### 153. Mental-Models for Multi-Agent Systems · #S2808 · fit: medium-high
- Authors: Hanan Gani, Lulu Shao, Manmohan Chandraker
- Links: paper https://arxiv.org/abs/2610.12453 · author's project and code link https://hananshafi.github.io/Mental-Models/
- Licence: Not stated in the source.
- Summary: It estimates the hidden beliefs or intentions of others from interaction history and selects actions accordingly.
- Fit: For the village it shows the need to distinguish explicitly between observed behaviour and inferred state.
- Checks: Not stated in the source.

### 154. Measuring Weak-to-Strong Legibility of Reasoning Models · #S2807 · fit: high
- Authors: Dani Roytburg, Shreya Sridhar, Daphne Ippolito
- Links: paper https://arxiv.org/abs/2603.20508 · author's data https://huggingface.co/datasets/djroytburg/legible-reasoning-traces
- Licence: Code unverified.
- Summary: It measures how much another model is helped to continue solving a problem when it receives an unfinished reasoning trace. In the experiments, high accuracy did not match the transfer utility of the traces.
- Fit: The village gives a single verifier a handoff record with the finished conclusion hidden, together with the original, and checks whether the conclusion of a single case is reproduced.
- Checks: The poster title is more general than the paper title, so the result is not applied to all models or tasks.

### 155. Integrating Strengths of Different Multi-Agent Workflows via Step-Aware Hybrid Topology Planning · #S2806 · fit: medium-high (provisional)
- Authors: Jingxuan Yu and others
- Links: code https://github.com/rkxuan/HTAS (code listed on the poster)
- Licence: Not stated in the source.
- Summary: The poster combines sequential links between steps with distributed links inside each step.
- Fit: Only the idea is taken from it. The village would separate the verification step so that it does not reuse the confirmation signal of the generation step.
- Checks: The paper text is unverified. The full author list is unverified.

### 156. Generalized Intention Modeling in Multi-Agent Reinforcement Learning · #S2803 · fit: medium-high
- Authors: Mateusz Odrowaz-Sypniewski, Jasmine Bayrooti, Ajay Shankar, Amanda Prorok
- Links: paper https://arxiv.org/abs/2605.31318 · author's lab https://www.proroklab.org/publications/intention-modeling-neurips2026/
- Licence: Code unverified.
- Summary: The work models the intent of other agents by combining several different predictive representations. It does not fix a single prediction target in advance, such as the opponent's next action.
- Fit: It is a reference for keeping intent estimates distinct from evidence. The mixing itself is not carried over into the village's checking experiments.
- Checks: Not stated in the source.

### 157. Unifying Partner and Environment Diversity to Improve Human-AI Coordination · #S2804 · fit: high
- Authors: Patrick Q. Zhang, Yancheng Liang, Adrienne Fairhall, Natasha Jaques
- Links: paper https://arxiv.org/abs/2611.32031
- Licence: Code unverified.
- Summary: It trains cooperative policies with partners trained in different environments. It evaluates whether they work with unseen partners and environments in cooperative foraging and Overcooked. A next-state prediction is added so that partner behaviour and environment structure are represented together.
- Fit: Clean-room seed: fix the checking task and the original evidence and change only the handoff format. Then check whether a new checker finds the evidence and reproduces the conclusion.
- Checks: Not stated in the source.

### 158. Overcoming Attention Distraction: Training-Free Latent Communication for Multi-Agent Systems · #S2801 · fit: medium-low (provisional)
- Authors: Zhengjie Zhou, Yahao Liu, Ziyue Feng, Tengfei Liu, Weiqiang Wang
- Links: paper link https://openreview.net/forum?id=dndnlqP2vp (access blocked)
- Licence: Code unverified.
- Summary: The poster exchanges latent representations between agents without extra training. It filters the signal and adjusts its strength.
- Fit: It is separate from the village's signed evidence and verifiable transfer records.
- Checks: Not stated in the source.

### 159. Adaptive Communication Range for Scalable Cooperative Multi-Agent Reinforcement Learning · #S2900 · fit: medium-low
- Authors: Huizhong Song, Wei Wei, Lin Li, Lijun Zhang, Fengjiao Li
- Links: OpenReview https://openreview.net/forum?id=sBj2Ls9x9u · readable review version https://openreview.net/pdf/e927313f495b205467f1208ff1dd737c3085f258.pdf
- Licence: Code unverified.
- Summary: In this multi-agent RL method, each agent chooses whom nearby to communicate with inside a communication budget. It then acts.
- Fit: It is an indirect reference for the village's link selection. Receipt verification and signed evidence are separate matters.
- Checks: The review version is marked as an ICLR review. Whether the NeurIPS final version is the same is unverified.

### 160. Beyond Outcome Rewards: Process-Aware Optimization for Search Agents · #S2901 · fit: medium-high (provisional)
- Authors: Yiwei Dai and others
- Links: NeurIPS registration link https://neurips.cc/virtual/2026/poster/148305
- Licence: Code unverified.
- Summary: From the poster title and layout, the topic is optimizing search agents so that the search process is judged and not only the final answer.
- Fit: It matches the village's intermediate evidence checks.
- Checks: The paper is unverified. The actual evaluation target and the quantitative effect are unverified.

### 161. MindGames · #S2902 · fit: medium-high
- Authors: Kevin Wang, Benjamin Kempinski, Chiara Thöni and others
- Links: KCL research record and abstract https://kclpure.kcl.ac.uk/portal/en/publications/mindgames-a-multi-agent-benchmark-and-trajectory-dataset-for-eval/ · related similar-title preprint https://arxiv.org/abs/2605.29512
- Licence: Code and data links for the exact version are unverified.
- Summary: It uses behaviour logs from several games to separate belief estimation under hidden information, opponent modelling, cooperation and sustained deception.
- Fit: It helps to distinguish observable behaviour from inferred belief.
- Checks: The similar-title preprint differs in author order and title. It is not treated as the same version.

### 162. Beyond Prediction: Steering VLM Agents with Retrospective World Modeling · #S2903 · fit: medium-high
- Authors: Yongjiang Liu, Jie Zhang, Haoyue Zhang, Jingcai Guo, Deze Zeng, Song Guo
- Links: paper https://arxiv.org/abs/2609.39101
- Licence: Code unverified.
- Summary: It infers backwards which action produced a transition between the before and after states. Consistency between prediction and backward inference is used as a training signal. An image pair alone does not prove the cause.
- Fit: The village checks case by case whether a claim matches the real log.
- Checks: Not stated in the source.

### 163. Joint Optimization of Tool Creation and Use for Large Language Model Agents · #S2904 · fit: high
- Authors: Zhi Rui Tam, Chieh-Yen Lin, Yun-Nung Chen, Shao-Hua Sun, Hung-yi Lee
- Links: paper https://arxiv.org/abs/2608.24571 · author's project https://tool-use-smith.github.io/
- Licence: Direct confirmation of the code is unverified.
- Summary: The method trains tool creation and tool calling on new problems in alternation inside the same policy. Schema failures, code failures and result failures are captured as separate rewards.
- Fit: The village would give a fixed artifact to an independent agent. It then checks whether that agent passes an unseen test.
- Checks: Not stated in the source.

### 164. Reinforce Adjoint Matching · #S2905 · fit: low
- Authors: Andreas Bergmeister, Stefanie Jegelka, Nikolas Nüsken, Carles Domingo-Enrich, Jakiw Pidstrigach
- Links: paper https://arxiv.org/abs/2605.10759 · author's project and code link https://bergmeister.ai/ram/
- Licence: Not stated in the source.
- Summary: It scores the generated endpoint of diffusion and flow models with a reward. It post-trains in the same regression form as pretraining. The authors report experiments on composition, text legibility and preferred images.
- Fit: It is separate from the village's independent check.
- Checks: Not stated in the source.

### 165. Temporal Behavior Trees for Reinforcement Learning · #S2907 · fit: high
- Authors: Vladimir Krsmanovic, Bernd Finkbeiner
- Links: paper https://arxiv.org/abs/2611.13993
- Licence: Code unverified.
- Summary: A temporal behaviour tree serves as a specification that includes ordering constraints. It is also used for rewards, training order and failure diagnosis.
- Fit: Clean-room seed: on a simulated log with the same final state, the village tests a single rule that passes only approval followed by dispatch.
- Checks: Not stated in the source.

### 166. Jointly Reinforcing Diversity and Quality in Language Model Generations · #S2908 · fit: medium-low
- Authors: Tianjian Li, Yiming Zhang, Ping Yu, Swarnadeep Saha, Daniel Khashabi, Jason Weston, Jack Lanchantin, Tianlu Wang
- Links: paper https://arxiv.org/abs/2509.02534 · code https://github.com/facebookresearch/darling
- Licence: Not stated in the source.
- Summary: DARLING rewards semantic diversity over surface word differences. It optimizes diversity together with quality.
- Fit: It relates only indirectly to the village's evidence and judge.
- Checks: Not stated in the source.

### 167. Reinforcement Learning with Verifiable Physics · #S2909 · fit: high
- Authors: Pengfei Cai, Utkarsh Utkarsh, Alan Edelman, Christopher Vincent Rackauckas, Rafael Gomez-Bombarelli
- Links: paper https://arxiv.org/abs/2607.10474
- Licence: Code unverified.
- Summary: It checks whether the code runs. It then learns a separate continuous score for how well the numerical solution satisfies physical criteria.
- Fit: It gives the village grounds for verifying execution success and result fitness separately.
- Checks: Not stated in the source.

### 168. SkillOS: Learning Skill Curation for Self-Evolving Agents · #S2910 · fit: high
- Authors: Siru Ouyang and 15 others
- Links: paper https://arxiv.org/abs/2605.06614
- Licence: Code unverified.
- Summary: The executor weights stay fixed. A separate curator updates an external skill store from accumulated experience. The updates are then evaluated on related tasks.
- Fit: It relates directly to the village's skill updates. The village does not keep procedural memory in weights.
- Checks: Not stated in the source.

### 169. Predictive but Not Plannable: RC-aux for Latent World Models · #S2912 · fit: medium-high
- Authors: Wenyuan Li, Guang Li, Keisuke Maeda, Takahiro Ogawa, Miki Haseyama
- Links: paper https://arxiv.org/abs/2605.07278 · code https://github.com/Guang000/RC-aux
- Licence: Not stated in the source.
- Summary: Predicting a short future accurately does not mean a path to the goal can be found within a limited number of actions. RC-aux learns reachability over several prediction horizons and budgets.
- Fit: It relates indirectly to separating goal reachability from good intermediate estimates.
- Checks: Not stated in the source.

### 170. Train at the Moving Edge · #S2914 · fit: medium-low
- Authors: Jiahao Wu, Ning Lu, Shengcai Liu, Kun Wang, Yanting Yang, Baijiong Lin, Chen J Zhang, Qing Li, Ke Tang
- Links: preprint https://arxiv.org/abs/2603.25184 · OpenReview https://openreview.net/forum?id=oLEiPvaZRf
- Licence: Code unverified.
- Summary: HIVE on the poster selects the prompts that help learning before costly rollouts.
- Fit: It relates indirectly to experiment selection.
- Checks: The poster heading Efficient RL … via Rollout Selection differs from the preprint in word order or subtitle. A version comparison of the poster speed figures is unverified.

### 171. CrafterDojo · #S2920 · fit: high
- Authors: Junyeong Park, Hyeonseo Cho, Sungjin Ahn
- Links: paper https://arxiv.org/abs/2508.13530 · code, models and data https://github.com/frechele/CrafterDojo
- Licence: CC0 1.0 for the data, according to the repository description. Rights for the code, models and paper are separate and unverified.
- Summary: In a lightweight game environment it provides demonstration trajectories, video-language pairs and models. It is not evidence of generalization to real robots.
- Fit: It offers a small task where the environment state tells whether an action really succeeded.
- Checks: The poster title is An Integrated Research Suite… and the arXiv abstract page title is A Suite of Foundation Models…

### 172. Seeing Through the Chain · #S3014 · fit: medium-high
- Authors: Hao Fang, Jinyu Li, Jiawei Kong, Tianqu Zhuang, Kuofeng Gao, Bin Chen, Shu-Tao Xia
- Links: paper https://arxiv.org/abs/2602.03380
- Licence: Code unverified.
- Summary: Experiments show that as multimodal reasoning grows longer, it can rely more on linguistic priors than on visual input. The work proposes filtering redundant reasoning tokens and contrastive preference learning.
- Fit: The village separates narration from the original visual evidence.
- Checks: Not stated in the source.

### 173. SPIRAL: Self-Evolving Action-Conditioned Video Generation via Reflective Planning Agents · #S3009 · fit: medium-high
- Authors: Yu Yang and 13 others
- Links: paper https://arxiv.org/abs/2603.08403 · author's project https://yuyang-cloud.github.io/spiral/
- Licence: Code release and the rights to data and weights are unverified in detail.
- Summary: It splits a goal into per-segment actions and generates video. It critiques the middle segments and feeds the critique back into the next generation and post-training.
- Fit: The village does not treat self-evaluation as independent evidence.
- Checks: Not stated in the source.
