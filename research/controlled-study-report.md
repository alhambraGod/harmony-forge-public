# Temporal grouping in piano pitch prediction

The original post-pilot study fitted five conditions for 2,000 updates per model, with three paired seeds and 133,250 learned parameters. The following table uses the original 32 normalized work IDs. Lower negative log likelihood (NLL) means better next-pitch prediction.

| Condition | Work-macro NLL | Accuracy (%) | Seed NLL sample SD |
|---|---:|---:|---:|
| Flat | 3.463084 | 10.4006 | 0.012799 |
| Two-second group bias | 3.450073 | 10.6191 | 0.008624 |
| Fixed group input | 3.457360 | 10.4524 | 0.005696 |
| Token locality | 3.444175 | 10.7270 | 0.007174 |
| Shifted group bias | 3.446728 | 10.6320 | 0.008315 |
| Unigram | 3.983759 | 3.0512 | -- |
| Bigram | 3.763013 | 7.0387 | -- |

![Validation trajectories and paired NLL contrasts](figures/controlled-study.png)

The two-second group bias improved NLL over flat attention. The 16-token locality and shifted-grid controls yielded lower NLL than the original bias. Confidence intervals in the [original aggregate results](../results/controlled/temporal_controls_20261104/summary.json) are conditional on the three fitted seeds. The [frozen protocol](controlled-study-protocol.md) and [recorded configuration](../configs/controlled_study.json) describe the design. The original pilot and subsequent count diagnosis are reported in the [pilot](../results/pilot/maestro_pilot_20261104/summary.json) and [count](../results/diagnostics/count_baselines_20261104/summary.json) summaries.

## Later work-identity audit

A December 2026 recheck identified at least six compositions already present in pilot testing under different normalized identifiers. Excluding those six recordings and merging recognized Haydn and Schubert aliases left 26 recordings in 24 work groups. All four contrast directions persisted. The adjusted NLL differences (two-second group bias minus comparator) were −0.011902 versus flat, −0.006279 versus fixed group encoding, +0.005696 versus recent-token locality and +0.003687 versus the shifted grid. This was a post hoc sensitivity analysis on the same fitted models.

The [implementation author's original review](../review/2026-11-04/controlled-study-review.md) documents the recorded checks. The [access guide](../docs/REPRODUCIBILITY.md) describes the independent paper builds and the underlying materials kept with the private research records.
