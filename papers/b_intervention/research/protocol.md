# B. Intervenable multitrack generation: execution protocol

**Status: research protocol, 4 November 2026.** No multitrack model, acquired dataset, intervention benchmark, or listener study is claimed. The small conditional-flow module elsewhere in the repository is a mechanism reference and is not evidence for this proposal. This English protocol accompanies `main.tex`; it is not a retrospective preregistration.

## 1. Core question and decision structure

Does explicit shared structural conditioning improve an edited part's fit to its ensemble after the competing explanations of extra information, waveform copying, and candidate selection have been controlled?

- H1: the candidate improves blinded edit-and-coherence preference relative to a baseline with the same original stems, structural information, and copying contract.
- H2: it improves over simple concatenation of the same structural features, so additional inputs alone do not explain the gain.
- H3: the effect persists on a declared held-out instrument-combination or recording condition. Synthetic-rendering success alone does not establish live-ensemble generalization.

Each claim needs its own comparison. Improved non-target preservation obtained solely by copying is an interface result, not learned musical competence. The final meaningful effect, sample size, and confirmatory analysis must be fixed after an independent pilot, before test inspection.

## 2. Task and data contracts

The first implementation accepts synchronized mono track slots `X[K,L]`, a request, a waveform change mask `W[K,L]`, permitted musical controls, and a random seed. Every slot is an observed stem or an explicitly reserved known-silent zero waveform; an unknown missing stem is a different, rejected state. Fixed capacity `K` includes reserved slots. It returns edited slots plus a machine-readable status record. Sample rate, track order, slot states, instrument vocabulary, timing units, and permitted output length are mandatory fields.

The request schema contains `target_part`, `interval`, `attribute`, `operation`, and `allowed_collateral_changes`. Keep three families separate: instrument substitution with event content retained; local note/rhythm editing; and adding/removing a part. An idiomatic new accompaniment is an open-ended task, whereas a deterministic score edit can have a unique reference rendering. Never use reference reconstruction as the quality endpoint for the open-ended task.

Addition fills one reserved known-silent slot. Pass its slot state, requested output instrument, and addition operation in the condition. Enable the target interval in that slot's waveform mask, including permitted release tails or boundary context; protected samples remain zero and existing stems remain unchanged unless explicitly included in the mask. Encode the zero waveform with the codec rather than assuming a zero latent. Reject addition when no reserved slot exists: the first interface does not grow `K`. For supervised addition examples, deliberately withhold an available source part, replace its input with the declared silent slot, and use the withheld part only as the target. Do not expose withheld notes or structure through conditioning. Removal operates on an existing slot and must include a deterministic masked-zero baseline, so silence generation is not presented as a learned advantage.

Reject missing stems, impossible instrument requests, invalid masks, mismatched time coordinates, and requests requiring changes outside the allowed scope. Preserve rejection reasons. A global tempo request cannot be silently converted into a local edit. Mixture-only input and stereo generation are outside the first experiment.

Slakh is a candidate source, not an acquired resource. Verify actual release, source terms, hashes, instruments, and official partitions before use. Record composition/arrangement groups, source MIDI hash, stem IDs, sample rate, tempo/event annotations, render engine and bank, source permissions, masks, and target-generation operation. Group all crops, renders, transpositions, and intervention pairs by composition before splitting. Audit duplicate MIDI and near-identical arrangements. Reserve instrument combinations and any later real-recording test before looking at their outcomes.

## 3. Model interface and information boundary

Freeze a documented codec before the experiment. Record encoder/decoder checkpoint hashes, latent dimension, frame hop, sample rate, context/receptive-field behavior, and reconstruction diagnostics. A suitable multitrack codec is not yet selected or implemented by this protocol.

- `encode(X) -> Zx[K,F,d]`
- `make_latent_mask(W, codec_context) -> M[K,F]`
- `structure(X, request, controls) -> z`, using inference-available inputs only
- `velocity(H, t, Zx, M, z, request, controls) -> [K,F,d]`
- `decode(H) -> waveform[K,L]`

The velocity candidate embeds latent values, original input latents, track/instrument identity, mask, flow time, and frame coordinates. Alternating temporal and cross-track attention is the proposed interaction mechanism. The baseline receives identical structural features through concatenation. Missing or uncertain score/onset features carry explicit masks. The structure extractor must not consume the edited target, future evaluation labels, or annotations unavailable at inference. Original structure may conflict with an edit; mark the fields the request permits to change. An oracle edited-score condition is a diagnostic upper bound only.

For hidden width `d_h`, a block costs `O(K*F^2*d_h + F*K^2*d_h + K*F*d_h^2)` before codec and optional structure cross-attention costs. This describes the candidate's factorization, not measured speed superiority. Direct cross-track interactions within a block occur at matching frames.

## 4. Training and inference

For an original/edited pair, encode `Zx` and `Zy`; draw Gaussian noise `eps` and uniform `t`. Broadcast `M` across latent channels and construct

`H = M * ((1-t) * eps + t * Zy) + (1-M) * Zx`.

Minimize masked squared velocity error against `Zy-eps`, divided by `d * max(1, M.sum())`. Empty masks are logged identity cases and do not contribute a flow-training loss. This is conditional flow matching, not a new training principle. Optional onset, synchrony, or pitch losses are excluded initially; each would require a specific teacher, uncertainty policy, and ablation.

At inference:

1. Initialize `H = M*eps + (1-M)*Zx` and save the sampling seed.
2. For `J` Euler steps, update only masked cells by `H += (1/J) * M * velocity(...)`.
3. Re-clamp protected latent cells to `Zx` after every step.
4. Decode once and reject nonfinite inputs, latents, or decoded outputs. In locked mode, implement the mathematical splice `W * decoded + (1-W) * X` with indexed copy or `where`, restoring protected original samples. Do not rely on `0 * NaN` becoming zero.
5. Save solver steps, gain handling, export format, crossfade support, candidate list, and failures.

`J`, duration, candidate count, and post-processing are matched between paired models. Check solver-step sensitivity before interpreting model comparisons. Crossfades must lie inside the allowed waveform mask. Lossy file export can break bit-exact sample equality, so evaluate preservation before export and under a declared lossless export convention.

Latent clamping is not waveform preservation. A protected decoded sample is invariant only when its decoder dependency set excludes every changed latent. Even then, codec reconstruction need not equal the original waveform. The manuscript gives the complete elementary proof under finite original and decoded values. Final waveform splicing guarantees equality outside `W` but can introduce seams; that guarantee is not evidence of learned coherence.

## 5. Required controls and implementation checks

Compare a copy-plus-render/generate baseline, independent-target generation with the same known stems, a joint model without structure, a same-information concatenation model, the candidate, and shuffled/corrupted-structure controls. Use MusicGen-Stem and Stemphonic only on supported interface intersections. Disclose pretraining or compute mismatches rather than claiming all models are matched.

Required checks before training include:

- an empty waveform mask returns the original samples;
- modifying an edited latent can affect protected decoded samples for a decoder with cross-boundary dependencies;
- final waveform splicing restores protected samples exactly under the specified representation;
- masks broadcast correctly for different track counts and latent dimensions;
- original and edited-target branches cannot be confused in the conditioning API;
- fixed seeds reproduce sampling and export;
- random-mask, invalid-time, and infeasible-request cases return explicit statuses.

These are correctness checks, not evidence for music quality. Ablate copying versus re-encoding versus regeneration, shared structure, cross-track interactions, track identity, and instruction specificity separately. Match parameter count where possible and publish the actual differences.

## 6. Evaluation and inference

The primary question asks blinded listeners which output better accomplishes the requested edit while fitting its ensemble. Record win/tie/loss/unable-to-assess separately. Use 1/0.5/0 for eligible preference outcomes; retain inability reasons and a predefined sensitivity analysis. Aggregate requests, seeds, and judgments within composition, then average compositions equally. Target compliance and non-target preservation are required separate constraints.

For deterministic edits, additionally measure note/onset agreement, independent instrument identity, missing/unintended parts, mask violations, seams, and solver/export failures. Do not use exact-reference error to rank open-ended arrangement. Joint regeneration uses aligned signal deviations under a declared gain convention, separately from preference. Audio presentation is blinded and randomized; level control must not conceal internal mix-balance errors.

Pair systems on the same works and requests. Account for composition and repeated listeners using a prespecified crossed model or two-way resampling. Stems, windows, and repeated edits are not independent compositions. Freeze the primary contrast and multiplicity family before confirmation. An independent pilot determines meaningful effect, uncertainty target, and numbers of compositions, raters, requests, and seeds; no current power claim is made.

## 7. Failure conditions and evidence map

H1 fails if preference does not improve, instructions are frequently ignored, or coherence gains trade away required preservation. H2 fails if equal-information controls erase the advantage. H3 fails if the effect does not transfer to the declared test condition. Improvements obtained only by copying, extra candidates, privileged target structure, or synthetic rendering are not evidence for the proposed learned mechanism.

Required release artifacts are split/rights manifests, conditioning provenance, codec/model hashes, exact request and mask schemas, training logs, all generated candidates and failures, independent predictions, consent-compatible listener records, and analysis scripts. A future empirical manuscript must map each claim to those artifacts. Author identities, affiliations, contributions, funding, competing interests, participant consent, compensation, and any applicable review remain unconfirmed. AI-assisted drafting is disclosed in the manuscript.

## 8. Limitations and completion gate

The finite instrument set, aligned-stem assumption, codec behavior, uncertain structure estimates, and synthetic data may limit the result. Some musically sensible edits require changes to protected parts; the interface must obtain an expanded scope rather than claim success under an impossible contract. No universal harmony or attack-synchrony rule is imposed.

This study becomes an empirical paper only after the corpus and codec are documented, correctness checks pass, internal and nearest-neighbor baselines run, a listener pilot fixes the final design, and all required held-out comparisons are analyzed. Until then, the output is a protocol with an implementation contract and complete preservation argument, not a demonstrated multitrack music model.
