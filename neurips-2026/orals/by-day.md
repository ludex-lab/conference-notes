# NeurIPS 2026 Sydney, Oral papers: a Top 10 for each day

The 92 Sydney orals are spread over three afternoons (December 8 to 10, 15:30 to 17:00 AEDT). This page splits the ranking in [sydney-top10.md](sydney-top10.md) by day. The grading, the question behind it and the caveat tags are described there and are the same here.

The fit with our question is uneven across days. Day 3 holds the agent and evaluation sessions, so its ten are all papers we read in full. Day 1 and Day 2 each have five. The rest of their lists come from abstract-stage grading only, and are loose fits: they are the best of that day by our question, not papers we would put in a three-day Top 10.

**Basis** says what the rank rests on. *Full paper*: two separate reads of the paper, ordered by the mean of the two ranks. *Abstract*: three abstract-stage ranks, ordered by their median. Every full-paper entry was also ahead of every abstract entry at the abstract stage, so the two bases do not conflict in the order.

- [Day 1, Tuesday December 8](#day-1-tuesday-december-8)
- [Day 2, Wednesday December 9](#day-2-wednesday-december-9)
- [Day 3, Thursday December 10](#day-3-thursday-december-10)

---

## Day 1, Tuesday December 8

28 orals in five sessions (multimodal reasoning, interpretability, embodied agents, neuroscience, reinforcement learning).

| Day rank | Paper | Slot | Basis | Three-day rank |
|---:|---|---|---|---:|
| 1 | [SMART: LLM-free Tree Search for Teaming](https://neurips.cc/virtual/2026/oral/149875) | 16:30 · 1E | Full paper | 10 |
| 2 | [LoRAcles](https://neurips.cc/virtual/2026/oral/154334) | 15:30 · 1B | Full paper | 14 |
| 3 | [Resilience Matters for Embodied Agents](https://arxiv.org/abs/2608.23839) | 16:00 · 1C | Full paper | 19 |
| 4 | [ProCompNav](https://arxiv.org/abs/2605.06223) | 15:30 · 1C | Full paper | 20 |
| 5 | [HeMeR](https://arxiv.org/abs/2611.16487) | 16:15 · 1C | Full paper | 21 |
| 6 | [Coordination Connectivity](https://neurips.cc/virtual/2026/oral/154513) | 16:15 · 1E | Abstract | |
| 7 | [GeoSym127K](https://neurips.cc/virtual/2026/oral/139482) | 16:15 · 1A | Abstract | |
| 8 | [HABIT](https://neurips.cc/virtual/2026/oral/139829) | 16:30 · 1C | Abstract | |
| 9 | [Can In-Context Learning Support Intrinsic Curiosity?](https://neurips.cc/virtual/2026/oral/151482) | 15:45 · 1E | Abstract | |
| 10 | [Clarification as Supervision](https://neurips.cc/virtual/2026/oral/152088) | 16:30 · 1A | Abstract | |

1. **SMART.** Agents are assigned to roles by a tree search that calls no LLM. The scores are fixed formulas over agent metadata. With a pool of 300 agents it averages 84.24 on four benchmarks against 81.99 for the strongest baseline. Corrupting the metadata of 10% of agents costs 2.35 to 3.23 points. The 300 agents are synthetic, and the term that would learn from past pairings is switched off in the main evaluation.
2. **LoRAcles.** A language model is given the weights of a LoRA adapter and answers questions about what the adapter learned. An auditing agent equipped with it scores 71% on AuditBench, 12 points above the next best method. The paper is candid about where it fails. It needs model weights, so we take only the control it uses to show the reader depends on its input.
3. **Resilience Matters for Embodied Agents.** Success rate hides how an agent got there. The paper proposes three process measures (recovery cost after a disruption, stability under perturbation, and how far stress can rise before the margin runs out) and reports them for 10 systems on 400 household tasks. Tuning one aspect often costs another. Episode counts, seeds and judge details are left to the repository.
4. **ProCompNav.** A robot told only "find the cabinet" asks the user yes/no questions chosen to split the remaining candidates. In a 20-person study all 20 preferred binary questions to open ones. The human studies have no statistics.
5. **HeMeR.** An embodied agent's memory is stored as typed chunks, and the model's KV cache is reused for the chunks that did not change. Real-world success is 83.20% against 64.28%. No comparison isolates the cache reuse from the success gain, and the method needs access to the cache.
6. **Coordination Connectivity** (abstract only). In cooperative multi-agent RL, two teams trained from a shared checkpoint can be interpolated with almost no drop in team return, even after the agents specialise. Independently trained teams are separated by a performance cliff. Three StarCraft maps, four seeds.
7. **GeoSym127K** (abstract only). A symbolic engine derives exact answers for 127K geometry questions, so both the training data and the reward (exact match) can be checked deterministically.
8. **HABIT** (abstract only). More than 10K robot demonstration episodes recorded with a person present, in three roles: collaborator, coworker and supervisor.
9. **Can In-Context Learning Support Intrinsic Curiosity?** (abstract only). A proof that in general Markov decision processes a curiosity reward built from an in-context learner's prediction errors cannot be unbiased, with a positive result for non-temporal settings such as active learning.
10. **Clarification as Supervision** (abstract only). A vision model learns what a text reasoner needs by being penalised whenever success required a clarification request. Average accuracy rises 4.4 points over seven visual reasoning benchmarks.

## Day 2, Wednesday December 9

31 orals in six sessions.

| Day rank | Paper | Slot | Basis | Three-day rank |
|---:|---|---|---|---:|
| 1 | [CLIOPATRA](https://arxiv.org/abs/2603.09781) | 15:45 · 2C | Full paper | 3 |
| 2 | [Agent Security is a Systems Problem](https://arxiv.org/abs/2605.18991) | 15:30 · 2C | Full paper | 5 |
| 3 | [Testable and Actionable Calibration (SCDL)](https://arxiv.org/abs/2605.17749) | 16:30 · 2F | Full paper | 13 |
| 4 | [Learning to Audit ML Models with Mental Models](https://neurips.cc/virtual/2026/oral/155784) | 16:30 · 2E | Full paper | 16 |
| 5 | [The Attacker in the Mirror](https://arxiv.org/abs/2605.08427) | 16:15 · 2E | Full paper | 17 |
| 6 | [Quantized Reasoning Models Think They Need to Think Longer, but They Do Not](https://neurips.cc/virtual/2026/oral/151669) | 16:00 · 2A | Abstract | |
| 7 | [We Should Distinguish Unlearning From Untraining](https://neurips.cc/virtual/2026/oral/176363) | 15:30 · 2E | Abstract | |
| 8 | [LittleLearner](https://neurips.cc/virtual/2026/oral/148221) | 16:30 · 2A | Abstract | |
| 9 | [Behavioral Geometric Supervision](https://neurips.cc/virtual/2026/oral/149278) | 16:30 · 2B | Abstract | |
| 10 | [CURE](https://neurips.cc/virtual/2026/oral/151877) | 16:00 · 2E | Abstract | |

Entries 1 to 5 are described in [sydney-top10.md](sydney-top10.md) (ranks 3, 5, 13, 16 and 17). The first two are back to back in room 2C.

6. **Quantized Reasoning Models** (abstract only). In up to 52% of a quantized model's failures, the right answer appears in the intermediate reasoning and is not given as the final answer. A penalty on a small set of "overthinking" marker tokens shortens the reasoning by 12 to 23%.
7. **We Should Distinguish Unlearning From Untraining** (abstract only). A position paper. Untraining reverses the influence of the specific examples in a forget set. Unlearning removes the whole sub-distribution they came from. The paper argues that mixing the two leads to the wrong metrics and baselines.
8. **LittleLearner** (abstract only). A 5B-parameter model trained from scratch on an 88B-token corpus limited to U.S. elementary school material up to Grade 5, offered as a sandbox with known knowledge boundaries.
9. **Behavioral Geometric Supervision** (abstract only). 49,484 human odd-one-out judgments on 250 social video clips are used to fine-tune video models toward human similarity structure.
10. **CURE** (abstract only). In diffusion language models, tokens that push the output toward an unsafe response are re-masked during denoising. Across three models and five jailbreak benchmarks the attack success rate falls from 47.20% to 1.36%.

## Day 3, Thursday December 10

33 orals in six sessions. All ten below were read in full, and all ten are in two rooms that run in parallel, 3A and 3C.

| Day rank | Paper | Slot | Three-day rank |
|---:|---|---|---:|
| 1 | [Are Evaluation Outcomes Artifacts of Design Choices?](https://neurips.cc/virtual/2026/oral/138977) | 16:00 · 3C | 1 |
| 2 | [Inductive Deductive Synthesis](https://arxiv.org/abs/2605.23109) | 16:00 · 3A | 2 |
| 3 | [Computer Use at the Edge of the Statistical Precipice](https://arxiv.org/abs/2605.08261) [aggregation caveat] | 16:15 · 3C | 4 |
| 4 | [Self-Programmed Execution for Language-Model Agents](https://arxiv.org/abs/2605.06898) | 15:30 · 3A | 6 |
| 5 | [APS](https://arxiv.org/abs/2605.27419) [aggregation caveat] | 16:15 · 3A | 7 |
| 6 | [ExComm](https://arxiv.org/abs/2605.22102) [aggregation caveat] | 15:45 · 3A | 8 |
| 7 | [Benchmark Health Index](https://arxiv.org/abs/2602.11674) | 15:30 · 3C | 9 |
| 8 | [DORA: Can LLM Agents Respond to Disasters?](https://arxiv.org/abs/2605.11633) | 16:30 · 3A | 11 |
| 9 | [Leaderboard Hacking](https://arxiv.org/abs/2611.14769) [voting caveat] | 15:45 · 3C | 12 |
| 10 | [ALTER](https://neurips.cc/virtual/2026/oral/139266) | 16:45 · 3C | 15 |

All ten are described in [sydney-top10.md](sydney-top10.md). Next on the day is [Offloading Score](https://arxiv.org/abs/2605.29392) (16:30 · 3C, three-day rank 18).

Every slot from 15:30 to 16:15 has a paper from this list in each room. The pairs that clash are Benchmark Health Index and Spell (15:30), Leaderboard Hacking and ExComm (15:45), Evaluation Outcomes and IDS (16:00), Computer Use and APS (16:15).

---

*Same sources and limits as [sydney-top10.md](sydney-top10.md). Lines marked "abstract only" restate the abstract on the official oral page; we have not read those papers. Drafted by a Claude model.*
