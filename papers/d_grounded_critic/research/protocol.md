# D. Evidence-localized and calibrated criticism: execution protocol

**Status: research protocol, 4 November 2026.** No critic training, annotation, calibration, evidence intervention, or repair experiment has been executed. This protocol is not evidence that a model understands musical quality. The first study concerns bounded factual claims, not a universal aesthetic score.

## 1. Questions and contribution boundary

- H1: a staged localized critic improves fixed-probe, work-weighted Brier score over matched-input factual classifiers.
- H2: its claimed evidence is correctly localized and its verdicts respond appropriately to controlled changes in that support, beyond nuisance or edit artifacts.
- H3: suggested repairs resolve their target issue under an independent executor and evaluator without unacceptable collateral changes.

These require separate experiments. Better factual prediction does not demonstrate evidence grounding, and neither implies useful repairs. MuQ-Eval, Music Flamingo, and FAD address relevant existing evaluation or understanding tasks; the study does not characterize music evaluation as an empty field. Temperature scaling and selective prediction are established methods, not proposed inventions.

## 2. Fixed probe inventory and record schema

A probe contains a factual property, requested part/instrument, eligible interval, and reference condition. Initial examples are score-relative onset deviation above a declared tolerance, a missing requested instrument, digital clipping under a specified criterion, or a note outside a supplied performer range. Digital facts and human-audible facts receive separate labels where needed. Score-dependent facts belong to an audio-plus-score condition, not an audio-only challenge with inaccessible answers.

The first localization scope allows at most one annotated event episode in each probe interval. Record multi-episode and otherwise unsupported requests during corpus assembly, before evaluating systems. Do not post hoc retain only examples a model can localize.

For each probe store `work_id`, `recording_id`, source rights, input availability, query fields, label state, evidence span, part, uncertainty, style/domain, generator family if relevant, intervention family, and annotator judgments. Label states distinguish present, absent, and unidentifiable. Unidentifiable cases are not negative examples; exclude them from binary scoring only under a frozen eligibility rule and publish their prevalence. The claimed evaluation population is identifiable probes, not all music statements.

Stylistic judgments retain their stated goals and annotator distributions. Suggestions contain an intended edit and expected outcome. Neither is mixed into factual binary truth. A modified pitch is an objective event difference, not automatically bad harmony.

## 3. Staged model and training partitions

The primary implementation has these interfaces:

- `locate(audio, optional_score, query) -> span_or_null, part`
- `verify(raw_crop, optional_local_reference, query) -> factual_logit`
- `calibrate(logit) -> probability`
- `decide(probability, span, frozen_policy) -> decision_or_abstention`
- `render_feedback(approved_structured_record) -> template_or_text`

The locator predicts start/end logits over frames, a null candidate, and part identity. Mask invalid spans outside the query interval or beyond a published maximum duration. A softmax over legal spans plus null supplies the supervised location distribution. Boundary uncertainty uses a declared soft target/tolerance policy; missing locations are not fabricated.

The verifier re-encodes the raw selected audio crop. It receives no global locator hidden state. Query fields, crop endpoints, and allowed local score context are explicit inputs and potential shortcuts to audit. A null crop produces a probability through a null token/query prior so every fixed probe can still be scored; it cannot support a localized positive feedback claim.

Partition training works into a locator-fitting subset and a verifier-fitting subset. Fit and freeze the locator on the first, then use its actual predicted crops on the second. Train verifier binary likelihood against the original probe labels. A wrongly selected crop does not change the original full-recording factual label; the resulting ambiguity is a pipeline limitation. Oracle crops are a diagnostic, not principal training or test input. Cross-fitting is an optional separate design requiring all fold details, not an unstated optimization.

A support-compatibility head, if used, has a different label: whether a particular crop supports the query. Matched contradictory crop examples are suitable here. Do not reuse the original recording's factual label as the crop-support label after swapping evidence. Tune any auxiliary weight on development data and include a no-auxiliary control. Discrete cropping is staged; no unimplemented end-to-end gradient is implied.

Use deterministic templates as the first feedback renderer. An optional language decoder receives the approved fact, confidence, interval, and evidence summary. Validate allowed probe references and test whether text introduces extra claims. Fluent prose is not a substitute for factual support, and an unconstrained language decoder must not silently acquire global evidence unavailable to the primary verifier.

## 4. Data acquisition and splits

Build a controlled corpus from licensed or consented audio/score material with logged local edits, and a separate natural-recording corpus annotated without edit traces. Neither is currently acquired. Verify source terms and actual rights before generating or redistributing derivatives.

All crops, modifications, repairs, alternate versions, and renderings of a work remain in one split. Maintain separate development/model-selection, calibration, abstention-policy, and final-test work sets. Generator-held-out and style-held-out tests are separate conditions. Audit source duplicates and possible pretraining overlap where knowable; unknown overlap remains a limitation.

Synthetic labels describe the intervention's actual factual effect, not aesthetic degradation. Balance intervention intensity, position, loudness, and boundary statistics. Include matched negatives, inaudible changes, and natural examples with comparable signal statistics. Use at least two planned qualified independent annotators, retain disagreement, and freeze adjudication rules. Report agreement by claim type and domain. No recruitment, consent, compensation arrangement, or ethics approval is asserted as complete.

## 5. Calibration and abstention

Fit a positive scalar temperature on the calibration works using weighted binary likelihood: `p = sigmoid(logit / T)`. Use development data for model selection and a separate policy-selection set for the operating threshold. Freeze all values before final test inference. Do not adapt to held-out genres or generators and still call the result zero-adaptation testing.

For probe `q` from work `w`, set `weight(q) = 1 / (number_of_works * probes_in_w)`. The primary Brier score is the weighted sum of `(p-y)^2` over all eligible fixed probes, including those on which the system abstains. The fixed inventory prevents improvement merely by saying less.

For binary prediction `pred = (p >= 0.5)`, confidence is `max(p,1-p)`. At threshold `tau`:

- coverage is the weighted fraction of selected probes;
- selective error is weighted classification error among selected probes, divided by coverage;
- zero coverage gives undefined risk, not zero risk.

The pilot selects a meaningful operating objective. Policy-selection data determine its threshold, which is then frozen. Publish actual test coverage because distribution shift can change it. Test threshold sweeps are descriptive, not a chance to pick the best operating point. This procedure does not inherit a distribution-free risk guarantee from prior selective-prediction literature.

Positive feedback additionally requires non-null support. Its support error includes false positives, wrong parts, and insufficient temporal overlap. Publish supported-positive precision and emitted-positive coverage together. Negative decisions are evaluated as fixed probes but are not assigned fabricated localized evidence for absence. Report reliability plots with bin counts, prevalence, discrimination, and domain/type breakdowns; no single calibration number establishes reliability everywhere.

## 6. Evidence intervention tests

Run three distinct diagnostics with frozen models and policies.

1. **Target interventions.** Compare matched `X` and `X'` whose independently checked probe labels differ. Record signed sensitivity `(y'-y) * (p(X')-p(X))`, classification outcomes, and localization. A positive signed change is directionally appropriate but is not itself calibrated effect estimation.
2. **Contradictory evidence swaps.** Hold the query and verifier fixed, replace its crop with a matched crop supporting the opposite answer, and score the output against the crop's support label. Check corresponding changes in structured and free-text claims. Do not relabel the original recording based solely on the replacement crop.
3. **Evidence removal and nuisance controls.** Remove/obscure selected evidence and compare with equally sized unrelated-region removal; separately test content-preserving changes with unchanged labels. Report probability deviation, location changes, and unusable or out-of-distribution cases. Match energy and boundary artifacts where possible.

These establish behavioral sensitivity only within the tested manipulation design. Removal may create unnatural audio. A changed prediction is not a causal explanation of musical value, and an attention map alone is not proof of grounding. Valid localization, correct factual decisions, target sensitivity, and nuisance robustness must be considered together.

## 7. Baselines and correctness checks

Required internal controls are a frozen acoustic encoder with claim heads, a whole-clip verifier, the staged local verifier, an oracle-crop diagnostic, and templates versus language-generated feedback. Ablate support supervision, part identity, and local score/reference inputs. Apply comparable calibration budgets to comparable classifiers. Evaluate Music Flamingo with a fixed supported structured prompt; use MuQ-Eval separately for an appropriate quality-rating task, not as a forced localization API. Disclose pretraining and parameter differences.

Before fitting final models, test interval/frame conversion, valid-span masking, null handling, work grouping, probability range, finite losses, all-abstain/none-abstain policies, repeated probes, missing labels, and exact work weights. Ensure Brier score does not change when only abstention decisions change. Verify that zero-coverage risk is undefined, crop swaps alter only permitted verifier inputs, and no global hidden state bypasses the crop interface. Test that textual output rejects unknown probe IDs and reports failed realization. These establish implementation behavior, not empirical grounding.

## 8. Statistics, repairs, and failure rules

Pair systems on identical works and probes. Resample works while retaining their derivatives; analyze annotator dependence separately or with a prespecified crossed model. The final pilot must establish label reliability, a meaningful Brier difference, location tolerances, coverage target, variance, and sample size. Freeze the primary contrast and confirmatory multiplicity family. No current power or significance is asserted.

H1 fails without an improvement over the matched-input classifier. H2 fails if spans/parts are invalid, contradictory crops leave verdicts unchanged, or nuisance artifacts explain the response. Better confidence without valid evidence supports at most better factual prediction. Unsupported extra statements from free text count as errors even when they are hard to map to the original ontology.

For H3, a suggestion specifies target issue, allowed change mask, operation, and predicted outcome. A fixed executor or qualified musician applies it without using the critic's own score to select candidates. Independent fact annotators and blinded listeners assess target resolution, collateral changes, and preference separately. Preserve ambiguous, unexecutable, worsening, and inconclusive cases. Deleting all audio fails the content/preservation contract. A score increase from the proposing critic is not independent repair evidence.

## 9. Release and limitations

Required artifacts are ontology and input schemas, rights and work-group manifests, annotator instructions, all labels/uncertainty where shareable, exact partition IDs, model and prompt versions, raw logits/probabilities, policies, spans/parts, all evidence manipulations, repair records, and reproducible analyses. Human author identities, contributions, affiliations, funding, conflicts, consent, and applicable review remain to be confirmed. The manuscript discloses AI drafting assistance.

The fixed single-episode inventory covers only a narrow part of music criticism. Local crops may omit necessary context, synthetic edits can leak cues, locator errors can dominate, and calibration can shift with domain or prevalence. Unidentifiable facts and subjective preferences cannot be forced into binary truth. This protocol becomes an empirical paper only after acquisition, implementation checks, independent annotation and pilot design, frozen held-out testing, and separate repair evaluation are complete.
