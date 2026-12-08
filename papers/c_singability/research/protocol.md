# C. Contextual pronunciation and feasible alignment: execution protocol

**Status: research protocol, 4 November 2026.** No aligned corpus, dynamic-program implementation, trained generator, or listening experiment has been completed for this study. All procedures below are prospective. The manuscript and this plan are in English; the primary language being studied is Mandarin.

## 1. Hypotheses and scope

The central question is whether contextual pronunciation and variable-length syllable-to-note alignment improve recovery of fixed lyrics without an unacceptable loss of melodic naturalness.

- H1: contextual features reduce blinded transcription error relative to isolated lexical-tone features at matched budget.
- H2: variable-length alignment adds a gain beyond the contextual model with fixed alignment.
- H3: a frozen relation-based re-ranker improves independent listening outcomes over likelihood selection from exactly the same generated candidates.

Each hypothesis has a separate control. Better internal relation scores do not establish intelligibility. A naturalness loss beyond a justified non-inferiority margin defeats the combined claim even if comprehension improves. Joint lyric generation, Cantonese authoring, and English stress alignment are separate extensions; they do not silently replace the fixed-Mandarin-lyrics task.

SongComposer is a relevant Chinese/English lyric--melody predecessor. ARIA is relevant to Cantonese audio-driven tone relations, but it is not forced into an unsupported Mandarin lyrics-to-melody comparison. The proposal does not claim that Chinese support, tone conditioning, or joint song generation is new.

## 2. Inputs and annotation schema

`compose(lyrics, pronunciation_features, controls, seed)` returns note/rest events, an explicit alignment plan, and feasibility diagnostics. Controls specify phrase duration in grid units, grid resolution, performer MIDI range, style, and allowed phrase/breath positions. Contextual pronunciation includes lexical tone, alternative readings, word boundaries, phonemes, possible contextual changes, and confidence. It may use the supplied lyrics and permitted linguistic resources, never the desired target singing.

The first representation is score-grid based. Record original timing, quantization error, and conversion version. Merge genuine tied score fragments before counting articulated events; retain tie annotations separately. A true tie sustains without re-articulation. Same-pitch syllables require separate articulation events or explicit syllabic subdivisions. Rests remain explicit null-syllable events. Do not equate characters, syllables, and notes by padding or dropping events.

Each data record retains composition/lyric-work groups, source hashes, language/dialect, performance and singer IDs, notes, syllable/phoneme timing, pronunciation alternatives, annotation confidence, and rights. Candidate SongCompose/ARIA-related resources require actual access and term checks. Missing alignment or singing data requires consented annotation or a narrower study. Public lyrics are not automatically redistributable.

## 3. Exact alignment dynamic program

For a phrase with `S` syllables and duration budget `H`, syllable `s` receives a preceding rest `g`, voiced duration `ell`, and articulated-note count `r`:

- `0 <= g <= G`, with optional rests restricted to permitted positions;
- `1 <= ell <= D`;
- `1 <= r <= min(J, ell)`;
- the sum of every `g + ell` is exactly `H`.

The capacity limits `G`, `D`, and `J` will be fixed and published before the study. Trailing silence is an externally specified suffix in the initial version. There are no within-syllable rests in the first plan representation; record examples requiring them as outside scope rather than silently rewriting them. Required breaths and partial annotations restrict transitions. Infeasible lyric/budget pairs must be reported, never repaired by deleting lyrics.

A local neural score `a(s,h,g,ell,r | lyrics, features, controls)` uses fixed lyric context and used-duration coordinate `h`. It cannot depend on unrecorded plan history or generated notes. That restriction is essential to exact inference.

This is an application of established segmental-model sum-product inference, not a novel DP algorithm; see the manuscript's citation to Sarawagi and Cohen (2004). The new empirical question concerns the chosen music/lyric variables and listener outcomes.

```text
F[0,0] = 0; all other states = -infinity
for s = 1..S:
    for reachable previous duration h:
        for legal (g, ell, r):
            h_next = h + g + ell
            if h_next <= H:
                F[s,h_next] = logaddexp(
                    F[s,h_next],
                    F[s-1,h] + a(s,h,g,ell,r))
logZ = F[S,H]
```

A plan has probability `exp(sum(local_scores) - logZ)`. Store transition identities because different note counts can end at the same duration state. Replace log-sum-exp with max plus backpointers for MAP inference, or backward-sample transitions from the forward table for exact alignment samples. A negative-infinite terminal value means no feasible plan.

The transition count is `O(S*H*(G+1)*D*J)` and the DP table uses `O(S*H)` storage. Caching all neural scores adds storage. Hidden pronunciation-lattice paths or history-dependent alignment scores require extra state or approximate inference; the initial implementation makes neither claim. Pronunciation uncertainty is encoded as observed input features.

## 4. Duration-feasible note generation

Condition an autoregressive note model on the entire sampled or MAP plan and the fixed lyrics/context. For a syllable with total duration `ell` and `r` events, initialize `remaining = ell`. At event `j`, permit durations `1..remaining-(r-j)`; at the final event force the remaining duration. Restrict pitch support to the supplied range. Apply masks before normalization in both training and inference. Insert the plan's rest and accumulate onsets from durations.

The invariant is `remaining >= number_of_events_left`. Every permitted non-final choice preserves it, and the final remainder is positive. Therefore each syllable's durations sum to `ell`, and all voiced events and rests sum to `H`. This complete induction verifies a construction property; it is not a new theory of singing or proof of naturalness. Additional maximum-duration or breath constraints need additional masks and a revised feasibility check.

## 5. Training objective and partial labels

For fully annotated examples, train joint negative log likelihood:

`-log p(plan | lyrics, context, controls) - log p(melody | plan, lyrics, context, controls)`.

Both terms update generator parameters. The first uses `logZ` from the DP. The second teacher-forces annotated events with the same feasible supports as generation. Validate training examples before fitting; an out-of-range target cannot be silently forced through an invalid normalization. Any later loss weighting is an explicit ablation rather than the exact joint likelihood.

For partial plan annotations, run a constrained DP to compute the probability of the compatible plan set. This is exact marginal supervision for the alignment branch only. The first version trains melody likelihood only for fully annotated plans. Summing a history-dependent melody likelihood over all plans is not made tractable merely by the alignment recurrence, and must not be claimed without a separate derivation.

## 6. Independent relation model and re-ranking

Define `Omega` as the annotated ordered adjacent-syllable pairs `(s,u)` with `u=s+1` within a phrase. The initial diagnostic excludes nonadjacent and within-syllable melismatic relations. For each pair, binary `y_su=1` means annotators judge the pitch-contour relation between the two aligned note segments compatible with their contextual pronunciation; `0` means incompatible. It is not an absolute contour label or a whole-song quality label. Retain unresolved judgments in the manifest and mask them from the loss rather than making them negatives. Reliability weights are in `[0,1]`.

Train `q_psi(y_su | s, u, melody, plan, pronunciation, controls)` on observed and deliberately mismatched examples. The model explicitly receives the ordered indices, retrieves the corresponding note segments from the plan, and retrieves their linguistic context from the pronunciation features. Matched and mismatched examples share that context to prevent answers from lexical tone alone. The compatibility judgment is language/context specific, not a fixed mapping from tone to semitones.

This classifier has independent parameters. Its loss on observed melodies and plans has zero gradient to generator parameters and is not added to the generator objective. Optionally freeze it and re-rank a fixed candidate set with a development-selected combination of length-normalized generator likelihood and the mean `log q_psi(1 | s,u,melody,plan,pronunciation,controls)` over eligible ordered adjacent pairs. Determine that eligibility set from supplied lyrics and the fixed pronunciation-availability policy before generation, never from test compatibility labels. An empty set contributes zero relation score and a flag. Freeze candidate count, weight, normalization, and tie-breaking before test. Compare with likelihood-only selection on the identical candidates. The classifier cannot serve as the final judge of its own gain.

## 7. Tests required before corpus-scale fitting

- Enumerate every plan for tiny budgets and compare the exact partition, MAP score, and probabilities with DP outputs.
- Verify backward sampling frequencies against the enumerable distribution within a declared simulation tolerance.
- Check infeasible budgets, zero legal transitions, one syllable, maximum span, optional/required rests, and partial-label restrictions.
- Confirm that all generated durations are positive, the output sums to `H`, pitch masks hold, and final-duration normalization is valid.
- Validate ties versus repeated articulations and same-pitch multiple syllables using explicit fixtures.
- Confirm that partial-label alignment supervision excludes incompatible plans and does not invent melody targets.
- Verify generator gradients from both likelihood branches and the absence of generator gradients from independent relation training.
- Record every preprocessing exclusion and make deterministic decoding reproducible from its seed/configuration.

Passing these tests establishes implementation correctness only. Constraint satisfaction built into decoding is not an empirical singability result.

## 8. Splits, rendering, and listener design

Group covers, translated lyrics, transpositions, alternate performances, and augmentation by underlying work before phrase segmentation. Review near-duplicate lyrics and melodies across train/validation/test. Singer holdout is separately reported; work holdout does not imply unseen-singer or unseen-dialect evaluation.

The primary comparison fixes lyrics, range, duration, style request, synthesis backend, voice settings, and candidate count. The principal condition uses each system's own predicted alignment. Teacher-provided plans are a diagnostic upper bound. A fixed synthesizer controls rendering but may favor a representation, so plan a smaller consented human-singing sensitivity study. Without sung output there is no intelligibility result.

Transcription listeners do not see the lyrics and do not hear multiple systems' versions of the same lyric. Use a balanced assignment to link systems across works and listeners. A separate naturalness panel can hear randomized paired outputs. Freeze dialect competence, playback settings, compensation, exclusions, accepted orthographic alternatives, and ambiguous-transcript adjudication before test.

## 9. Endpoints and failure rules

The primary endpoint is Mandarin character transcription error with frozen normalization. Do not clip insertion errors. Report syllable/phoneme error separately to distinguish sound recovery from orthographic ambiguity. Average phrase errors within each composition before equal-work inference. A missing render is counted under a predefined policy; a null transcript has deletion error one, and failure rates remain explicit.

The combined claim needs both lower transcription error and naturalness non-inferiority. A separate pilot must justify the naturalness margin, meaningful comprehension effect, variance, sample size, and multiplicity family. Use paired systems and a prespecified crossed model or work/listener resampling. Report seed variation separately. Alignment accuracy, ambiguous pronunciation, melisma, duration compliance, range compliance, quantization error, and decoder failure are secondary outcomes.

Fail the claim if comprehension does not improve, naturalness drops beyond the fixed margin, rendering artifacts explain the result, or gains disappear at equal candidate/training budgets. A high relation score or a guaranteed duration budget cannot substitute for independent listening evidence.

## 10. Artifacts, limitations, and completion gate

Release rights/split manifests, the annotation schema, quantization and tie conversion, DP tests, exact training/decoding settings, all generated candidate IDs, synthesis settings, failures, and consent-compatible judgments. Confirm human authorship, contributions, funding, competing interests, consent, compensation, and applicable review before any submission. AI drafting assistance is disclosed in the manuscript.

The initial scope excludes much expressive timing, unmetered traditions, long-form poetry, and unbounded melisma. Local scoring trades expressiveness for exact inference. A Mandarin phrase model cannot establish all-language or all-genre competence. Corpus acquisition, executable DP and decoder verification, matched controls, a listener pilot, and the frozen held-out study are all required before this protocol supports an empirical paper.
