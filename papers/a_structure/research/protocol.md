# Temporal grouping: research and evidence record

This English-language companion describes a working empirical draft. It is not a registration or a claim of NeurIPS acceptance.

The study distinguishes a within-group logit gate from additional timestamp information and from local-context preference. It contains two elementary analytical identities with proofs: constant group bias rescales group probability mass, and averaging a fixed-width grid over uniform phase yields a triangular temporal kernel at the logit level. Neither identity is claimed as a new general theory of music.

The preserved initial experiment has two neural variants, three paired seeds, and 200 updates. It yielded a small NLL difference while remaining weaker than a later bigram diagnostic. The new controlled study was designed after that observation. It retains the train/validation pool, selects previously unevaluated official-test works, and fixes five neural conditions and 2,000 updates before test evaluation. All controls and failures must be reported.

See [the frozen follow-up protocol](../../../research/controlled-study-protocol.md), [configuration](../../../configs/controlled_study.json), and [manuscript source](../source/main.tex). The paper records input availability, count-model exposure differences, conditional work-level uncertainty, and the limitations of pitch-only piano prediction. It does not claim score-derived bars, rhythm generation, sound synthesis, expert preference, or a completed music foundation model.

Before a submission-quality claim, the work still needs novelty review, stronger musical representations, additional datasets or domains, adequately replicated confirmation, responsible human authorship, and a public artifact-release decision. Evidence from one small model cannot establish the quality of the three separate planned research directions.
