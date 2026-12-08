# Post-pilot temporal-group control study: frozen design

This design was written after observing the original 200-step MAESTRO pilot and its count-model diagnosis. It is a locally timestamped, versioned analysis plan, not a public preregistration. A newly selected held-out work set reduces direct reuse of previously evaluated recordings, but does not make the entire research process an independent confirmatory study. All findings, including negative results, will be reported.

## Question and hypotheses

Does the small next-pitch prediction effect of a fixed two-second attention grouping remain after longer training, and can it be distinguished from (i) another way of using observed group metadata, (ii) token locality, or (iii) a shifted arbitrary temporal grid? The experiment tests these limited mechanisms, not musical understanding, composition quality, score-bar recovery, timbre generation, or generalization beyond the selected classical piano performances.

## Data and untouched work set

Training and validation retain exactly the original pilot's selected recordings and capped windows (64/16 recordings; 989/240 windows). Source MIDI bytes and every selected window start must match the original manifest. Inputs are 128 onset-sorted MIDI pitches and targets are their next pitches. Simultaneous notes are pitch-ordered. Durations, velocities, pedals, lyrics, and audio are absent. Only observed input onsets may be used; target-note onsets and the final future group are never model inputs.

Candidate test recordings come from the original integrity-checked manifest's official test pool. Exclude every normalized composer/title work ID and exact MIDI hash used in any prior test run listed in the configuration, including the original pilot and smoke run. Also exclude overlap with training/validation work IDs or exact hashes. Rank the remaining recordings by SHA256(selection_seed:relative MIDI path), then path; select the first usable recording from each distinct normalized work until 32 recordings from 32 works have been obtained. A file must provide at least one full window and explicit constant 4/4 timing with one constant 500000-microsecond quarter-note tempo. No quality metric determines inclusion. Use the same deterministic 16-window cap as the pilot. Record all exclusions, selected IDs/hashes/window starts, actual tempo metadata, and any shortfall. Fewer than 32 distinct eligible works is an error, not a reason to relax exclusions.

Composer/title normalization and exact hashing do not detect all aliases, arrangements, or near-duplicate performances. This is not composer-disjoint evaluation and cannot establish complete novelty of the test music. Metadata alone is inspected for selection; no new test loss is evaluated during implementation or smoke testing.

## Five parameter-identical conditions

All conditions share the original 133,250-parameter two-layer, four-head, width-64 causal Transformer, learned position embeddings, 130-class output, and zero dropout. The inherited original model is not edited.

1. **flat**: causal attention without an extra bias or timing encoding.
2. **group_2s**: add +1 to attention logits for observed input notes with equal floor(t/2) IDs, using absolute onset time t in seconds. With the required MIDI metadata, IDs equal floor(tick/(4*ticks_per_beat)). This reproduces the original nominal grouping; it is not a validated score bar.
3. **group_input**: add a fixed sinusoidal vector to each input embedding, with g_i-g_0 as its position, where g_i=floor(t_i/2) and g_0 is the first observed input token's group. Even dimensions use sin(r/10000^(2k/d)), odd dimensions cos(r/10000^(2k/d)); scale is fixed at 1. No attention group bias or new learned parameters are added. It uses the same available historical group IDs in a different form; it is not claimed to be an information-equivalent sufficient encoding or an optimized best encoding. Subtracting the first visible group is causal; using the last group would not be.
4. **token_locality**: add +1 for causal key positions whose token distance from the query is less than 16 (including the query itself). This uses no timing. The 16-token window is fixed before validation/test results and is not density-matched or tuned.
5. **shifted_group**: add +1 for equal floor((t-1)/2) IDs. IDs are calculated directly from original onset ticks as floor((tick-2*ticks_per_beat)/(4*ticks_per_beat)); they are not reconstructed from already floored group IDs. Negative first-group IDs are valid. This shifts the two-second grid origin by one second without adding musical annotations.

Each finite bias is applied before a causal mask that excludes future keys. Every condition has identical initialized learned weights for a given seed. Parameter equality and shared optimizer steps do not mean exact FLOP or wall-time equality: fixed encoding and mask construction add different nonparametric work. Record observed training time rather than inventing equal FLOPs.

## Training, smoke, and freeze

Seeds are 17, 29, and 43. Each condition receives 2,000 AdamW updates, batch size 16, sequence length 128, learning rate 0.0003, weight decay 0.01, and gradient clipping at 1. Batches are sampled with replacement from the same 989-window pool, generated once per seed with NumPy seed (seed+80021), saved, and reused in all five conditions. Each model processes 4,096,000 target tokens. No seed, condition, checkpoint, or hyperparameter is selected by validation or test performance. Model order is fixed, so elapsed-time comparisons are only descriptive.

Run causal, parameter-equality, boundary, split-exclusion, and statistics tests before implementation is declared ready. A two-step CPU smoke run uses only the fixed train/validation pools, one seed, and all five conditions; it produces no test windows or test losses. It may reveal implementation defects, which must be repaired and documented before freezing executable code. Store design/config SHA256 before the smoke and executable/source/config/data-selection hashes before any full-study test evaluation. Keep all prior pilot source files/results unchanged.

Train all 15 models and complete the fixed validation evaluations before loading the newly selected test windows. Save checkpoints at steps 200, 1000, and 2000; report validation learning curves at exactly these steps. Test only the fixed final 2000-step checkpoints, once each, after all training and count-baseline selection are finished. Test outcomes never trigger retraining or a changed configuration. Limit PyTorch CPU threads to four and interop threads to one; use deterministic operations.

## Count-model diagnosis

Fit deterministic 130-class unigram and conditional bigram counts once on all 126,592 target pairs in the same 989 training windows. A bigram conditions on the observed input pitch at every evaluated prediction position. Choose each model's Dirichlet alpha independently from [0.01, 0.1, 1.0] by validation work-macro NLL, breaking exact ties with the smaller alpha. Save the choice before test evaluation. Fit each count model once; do not manufacture seed replicates. Neural training revisits the same pool 32,000 times and count fitting visits each window once; equal candidate pools and evaluation positions are not equal compute or exposure. Record the neural number of distinct sampled windows.

## Outcomes and uncertainty

The primary metric is work-macro next-pitch NLL in natural-log units per target token. Sum raw token losses within a recording, divide by its number of evaluated targets, average recordings within a normalized work, then weight works equally. For neural estimates, average the three seeds within each work before averaging works. Token accuracy is secondary and descriptive; also report per-seed results and sample standard deviations, raw track sums, and target counts. Do not treat individual tokens or seed-work combinations as independent samples.

The four prespecified exploratory NLL contrasts are group_2s minus flat, group_input, token_locality, and shifted_group. Negative differences favor group_2s. Resample held-out works with replacement 10,000 times, using the same draw matrix for all paired contrasts after seed averaging. Report unadjusted percentile 95% intervals and Bonferroni percentile 98.75% intervals for the four-contrast family (nominal familywise 95%, approximate bootstrap coverage). The intervals are conditional on these three fitted seeds and this study's fixed design; they exclude design-selection uncertainty, alias leakage, and broader training randomness. Seed variation is shown separately, not absorbed into the work bootstrap. Count comparisons are descriptive only. No new threshold-based claim of general music competence will follow from an interval excluding zero.

## Evidence and reporting

Each new output directory stores config/protocol snapshots, design and code hashes, environment, exact source and selected-work manifests, batches, initialization hashes, validation CSV/logs, checkpoints, count tables/selection/count arrays, final raw per-track CSV, and a complete summary. No existing run is overwritten. Source changes during execution fail the completed-study integrity check. Results must report all five conditions, all three seeds, all three validation time points, all four contrasts, both count models, and limitations, regardless of direction or significance.
