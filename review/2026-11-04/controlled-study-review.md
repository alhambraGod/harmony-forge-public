# Post-pilot controlled study: completion and evidence review

The controlled study completed on 2026-11-04. It strengthens the empirical evidence while narrowing the interpretation: a two-second group bias improves next-pitch NLL relative to the flat model, but the fixed token-locality control and the one-second-shifted group grid both outperform that original grouping. This is consistent with useful generic locality and sensitivity to an arbitrary grid origin. It does not establish learned score bars or broad musical understanding.

The review below is a separate arithmetic and artifact cross-check by the implementation author, not an independent external audit. No additional test forward passes were performed during verification. The original pilot source and results were retained.

## Execution and audit trail

- Frozen design: `configs/controlled_study.json`, `research/controlled-study-protocol.md`, and `research/controlled-study-design-freeze.json` were saved before implementation and smoke testing. The design explicitly identifies its post-pilot status and does not claim public preregistration.
- Implementation: `src/controlled_models.py` and `scripts/run_controlled_study.py` reuse the original model parameters and data utilities without editing the original pilot code. Behavioral tests were written first, observed failing, and then passed. The full suite passed with 61 tests before execution.
- Smoke: `results/controlled/smoke_20261104` ran all five conditions for two updates using only training and validation. Its manifest records zero test evaluations and no loaded test windows.
- Executable freeze: `research/controlled-study-execution-freeze.json` binds the smoke-reviewed code hashes. The final run's `execution_freeze.json` precedes all training; its `pre_test_freeze.json` binds all final checkpoints, data selection, validation CSV, and count-model choices before test evaluation.
- Formal evidence: `results/controlled/temporal_controls_20261104`. All 15 models completed 2,000 updates, and all 45 checkpoints at steps 200, 1000, and 2000 were saved. Each final neural model and each count baseline was evaluated on the new test set once.
- Verification: `review/2026-11-04/controlled-study-verification.json` records 134 passing artifact hashes, current source hashes, 45 checkpoint checks, paired initial parameters and batch arrays, split exclusions, and independent recomputation of all primary CSV-derived means and confidence intervals. The checking script is saved as `review/2026-11-04/verify_controlled_study.py`.

All six flat/group-bias checkpoints at step 200 are bitwise identical, tensor by tensor, to their original pilot counterparts. The new learning curves therefore extend the original training trajectories; their first 200 updates are not independent replications.

## Data and information controls

Training and validation preserve the exact original window selection: 64/16 recordings, 58/15 normalized works, and 989/240 windows. The new test set comprises 32 recordings from 32 normalized works, 472 windows, and 60,416 target pitches per model. Test work IDs and exact MIDI hashes have no intersection with original pilot/smoke test works or with training/validation works. All selected MIDI bytes match the recorded source hashes.

The work exclusion rule is based on normalized composer/title strings and exact hashes. It can miss alternate titles, arrangements, and near duplicates. The split is not composer-disjoint. Every selected file has the constant timing metadata required to interpret the tick grids as two-second intervals; these intervals are not verified musical bars. Onset-sorted simultaneous notes are serialized by pitch. Results concern pitch prediction conditional on an observed input history, including observed historical timing for the relevant conditions; future target onsets are never supplied.

All five conditions contain 133,250 learned parameters. Within each of the three seeds (17, 29, 43), learned initial weights and all sampled batches are identical. Each model processes 4,096,000 targets over 32,000 sampled windows, and all 989 distinct training windows are encountered for every seed. Fixed input encoding adds no learned parameters and uses offsets from the first visible input group. Locality includes the query and preceding 15 input positions. The shifted grid is computed from original onset ticks, not reconstructed from already quantized groups.

Equal parameter counts and update schedules do not imply exactly equal FLOPs, equal input representations, or equally optimized control hyperparameters. The fixed input encoding uses the same available group IDs differently; it is not established as an equivalent sufficient representation. Count models use the same train pool and test positions but fit the 126,592 train pairs once, with substantially different compute and exposure repetition.

## All final results

Neural values below average works equally after averaging the three seeds. Accuracy is descriptive. Count models are fitted once, with no artificial seed replication; both select alpha 0.1 using validation work-macro NLL.

| Condition | Test NLL, nats/token | Token accuracy | NLL SD across seeds |
|---|---:|---:|---:|
| Flat | 3.463084 | 10.4006% | 0.012799 |
| Two-second group bias | 3.450073 | 10.6191% | 0.008624 |
| Fixed group input encoding | 3.457360 | 10.4524% | 0.005696 |
| Token-locality bias | 3.444175 | 10.7270% | 0.007174 |
| Shifted two-second group bias | 3.446728 | 10.6320% | 0.008315 |
| Unigram | 3.983759 | 3.0512% | Not applicable |
| Bigram | 3.763013 | 7.0387% | Not applicable |

The four planned exploratory NLL contrasts are original group bias minus each comparator. Negative values favor the original group bias. Each interval below is the 98.75% bootstrap percentile interval, using Bonferroni adjustment for a four-contrast family with nominal 95% familywise coverage. Work resampling occurs after seed averaging, using 10,000 shared draws and seed 20261104. Bootstrap familywise coverage is approximate; it does not include research-design selection or the full population of training randomness.

| Contrast | Mean difference | Adjusted interval |
|---|---:|---:|
| Group bias − flat | −0.013011 | [−0.017348, −0.008735] |
| Group bias − fixed input encoding | −0.007287 | [−0.011331, −0.002969] |
| Group bias − token locality | +0.005897 | [+0.002767, +0.008533] |
| Group bias − shifted group | +0.003345 | [+0.000817, +0.005812] |

The two negative comparisons and two positive comparisons have the same direction separately in all three fitted seeds. This consistency is reported with the actual per-seed differences; it is not a substitute for a broader random-seed study. Secondary accuracy values have no additional significance claims.

## Validation learning curves

These are fixed reported checkpoints, not selected checkpoints. Values are work-macro NLL averaged across seeds.

| Condition | 200 updates | 1000 updates | 2000 updates |
|---|---:|---:|---:|
| Flat | 4.107930 | 3.657961 | 3.592172 |
| Two-second group bias | 4.106389 | 3.639489 | 3.581026 |
| Fixed group input encoding | 4.118256 | 3.669535 | 3.586739 |
| Token-locality bias | 4.105880 | 3.631449 | 3.575292 |
| Shifted two-second group bias | 4.106446 | 3.639248 | 3.578783 |

The longer optimization changes the earlier simple-baseline diagnosis: at 2,000 updates every neural condition has lower new-test NLL than the bigram baseline. This does not invalidate the earlier 200-update result. The held-out work sets differ, so old and new absolute test NLL should not be compared as a controlled learning curve; the validation table provides the same-pool trajectory comparison.

## Compute and remaining limitations

The completed run took 274.08 seconds wall time, with 260.20 seconds summed over training-update operations. Training used CPU with four PyTorch threads and one interop thread. The whole process peak resident set was 394,477,568 bytes, about 376.2 MiB. This is a process-wide high-water measurement including data, checkpoints, evaluation, and aggregation, not a per-model memory requirement or a GPU estimate. All current frozen code hashes matched on completion, and the protected original pilot artifacts were unchanged.

This remains a small, post-pilot, three-seed experiment on a selected classical-piano pitch task. The controls provide a sharper negative result for the claim that the original nominal group grid uniquely captures musical structure. They do not identify an optimal temporal representation, prove that locality is the sole causal mechanism, or validate score understanding, composition quality, lyrics, instrument timbre, or other genres. No test-driven retraining, phase search, hyperparameter changes, condition removal, or favorable-seed selection followed these results.
