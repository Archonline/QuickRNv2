# Phase 1 — Baseline Question Bank Audit

**Audit date:** 2026-11-23  
**Repository baseline:** main  
**Audit branch:** feat/3600-question-bank-expansion

## Runtime inventory reconciliation

The current published export is 600 unique runtime items: 500 core items plus 100 NGN extension items. The 100-item curated JSON files are inputs to the generator, not extra published items.

### Core bank: 500 items

Source inspection of src/questionBank.ts shows the 500-item export is assembled in this order:

| Segment | Count | Audit interpretation |
|---|---:|---|
| Six unfolding case studies | 36 | 6 cases × 6 sequential items; the first 36 generated positions are replaced by case-specific records and follow-up prompts |
| Curated traditional batch | 100 | Imported from curatedQuestionBatch2_100.json and inserted into positions 36–135 |
| Category-seed-generated remainder | 364 | The remaining positions are generated from 14 category seeds and topic lists |
| **Core total** | **500** | Runtime export is sliced to 500 and checks 500 unique IDs |

### NGN extension: 100 items

src/ngnQuestionBank.ts exports questionBank100 from a generated curated extension and combines it with the migrated 500-item core export as questionBank600. The existing reconciliation notes that this extension cycles a small seed set with modulo selection, causing patient-context reuse across formats/tasks. Format-specific structural guards exist, but they do not establish clinical uniqueness or clinical validity.

## Material quality findings

1. **The 364-item remainder is the highest-priority rewrite set.** It is produced by a generator that draws repeated category-level scenarios, priorities, rationales, and distractor pools for multiple topics. Numeric/demographic variation does not create a distinct clinical problem.
2. **The six existing unfolding cases require a case-by-case review.** They are six-item sequences, but the repository reconciliation states their screen prompts/findings/answers still need to be rewritten as genuinely case-specific progressions rather than generic follow-up templates.
3. **The 100-item NGN extension needs content remediation, not just renderer remediation.** Format-specific data checks and scoring tests are useful, but conversion into a valid interaction type does not make a clinical scenario original or accurate.
4. **The 100 curated traditional items are a preserve-and-review set, not an automatic pass set.** They should be audited for answer integrity, scenario alignment, rationale quality, and duplication before being retained.
5. **Clinical review is not complete.** Current source metadata marks generated items as not clinically verified. Build success and structural guards must not be presented as clinical validation.

## First remediation order

1. Preserve the stable IDs and audit all 600 items with a disposition: retain, revise, replace, or retire.
2. Rewrite the 364 category-generated core items into distinct clinical tasks; use the project topic blueprint as coverage guidance.
3. Rewrite the six unfolding cases as six-step clinical progressions with evolving records and independent scoring per step.
4. Re-author the 100 NGN extension items as distinct clinical scenarios with correct format-specific response structures and scoring.
5. Review the 100 curated traditional items; retain only those that pass the same quality gates.
6. Only then calculate the remaining gap to the 3,000-item core target and author additional items.

## Scope and limitations

This is a source-level audit of the current main branch and its documented reconciliation. It is not a complete item-by-item clinical audit, runtime browser test, or independent psychometric validation. No question is certified clinically correct by this report. The detailed item-level audit must be generated from the actual runtime exports and retained as a reproducible artifact.


## 2026-11-26 — second 20-item triage batch

- Source: `src/authoredCoreRewriteBatch3.ts`; IDs `qrn-0277`–`qrn-0296`.
- Static disposition: 20 revise; all 20 require qualified educator review; 0 passed for clinical release.
- Recurrent defects: incompatible maternal/newborn ages or absent pregnancy/birth/postpartum context; missing topic-defining cues for cardiovascular/perfusion conditions; unrelated high-risk laboratory/vital-sign findings; repeated generic reassessment stems; four generic option-family templates reused five times each; rationale and CJMM-function mismatch.
- Representative examples: `qrn-0277` placenta previa assigned to a 3-day-old newborn with hyperkalemia; `qrn-0283` neonatal sepsis assigned to a 7-year-old; `qrn-0288` inferior STEMI without ECG/troponin evidence and with unexplained hematuria; `qrn-0293` acute limb ischemia without limb perfusion findings; `qrn-0296` ICD discharge without shock/rhythm/device context.
- Cumulative third-tranche progress: 40/244 triaged; 204 remain; next ID `qrn-0297`.
- No source question was edited, quarantined, retired, or marked clinically reviewed. Learner history and IDs are preserved. This is static triage, not clinical verification.


## 2026-11-26 — third 20-item triage batch (run 4)

- Source: `src/authoredCoreRewriteBatch3.ts`; IDs `qrn-0297`–`qrn-0316`.
- Static disposition: 20 revise; all 20 require qualified educator review; 0 passed for clinical release.
- Recurrent defects: generic reassessment stem and four repeated answer/rationale families; named cardiovascular/perfusion topics lack defining diagnostic cues and focused patient history; unrelated acute findings create competing priorities; generic rationales and response choices do not support the specific topic or CJMM task.
- Representative examples: `qrn-0297` hypertensive emergency without documented hypertension; `qrn-0298` aortic dissection without aortic/pain/imaging evidence; `qrn-0302` warfarin bleeding without anticoagulant/INR/bleeding evidence; `qrn-0303` VT without ECG/rhythm evidence; `qrn-0310` pacemaker failure without device/ECG evidence; `qrn-0316` status asthmaticus without asthma/airflow findings.
- Cumulative third-tranche progress: 60/244 triaged; 184 remain; next ID `qrn-0317`.
- No content, answer key, ID, learner-history reference, pool membership, or clinical-review record was changed. All audited items remain not clinically verified. This is static triage only.


## 2026-11-28 — Phase 1 third-tranche run 8

- Starting feature-branch head: `e0c765620ce434dbe083f5770d04587e46ea9be8`; durable ledger cursor: `qrn-0377`. The older `qrn-0277` cursor note is superseded by the run 3–7 checkpoints and the current ledger.
- Statically triaged `qrn-0377`–`qrn-0396`: 20 revise, all require qualified educator review, 0 clinically cleared. Topic-specific findings and all IDs are recorded in `3600-expansion-ledger.json` and `runs/2026-11-28-run-08.md`.
- Common defect: one generic reassessment task with four reused option/rationale families and four evenly rotating CJMM labels; most named neurologic/musculoskeletal topics lack defining history, focused assessment, diagnostic evidence or injury/procedure context. Some acute cues are present (new seizure with sodium 118; new confusion) but do not support a topic-specific keyed decision.
- Third rewrite tranche progress: **140/244 audited; 104 remain; next ID `qrn-0397`**. All 140 require substantive revision/educator review; none clinically cleared.
- Runtime remains source-guarded at 600 unique IDs (500 core + 100 NGN). The 364 authored rewrite records remain replacements. Booster 0; namespace unassigned. No net-new authoring or integration.
- No content, answer key, ID, learner history, learner-pool membership or review record changed. Static triage is not clinical verification.


## 2026-11-29 — Phase 1 third-tranche run 9

- Starting feature-branch head: `2f3784700ea2e318b2e3334b5388b061b6c95bb6`; durable ledger cursor: `qrn-0397`.
- Source-level runtime verification: `src/questionBank.ts` asserts 500 unique core IDs; `src/ngnQuestionBank.ts` asserts 100 NGN extension entries and 600 unique IDs in the combined bank. This is source-guard inspection, not a runtime execution. The 364 authored core rewrites remain replacements.
- Statically triaged `qrn-0397`–`qrn-0416`: 20 revise, all require qualified educator review, 0 clinically cleared. The records repeat one generic topic-substituted reassessment task and four option/rationale families reused five times each. All are single-response; CJMM labels rotate without distinct task alignment. Topic-specific history, diagnostic cues, intervention context or task details are absent; several items contain unrelated urgent abnormalities.
- Third rewrite tranche progress: **160/244 audited; 84 remain; next ID `qrn-0417`**. Cumulative disposition: 160 revise/educator review required; 0 retained, replaced, retired or clinically cleared.
- All 20 source records remain generated/not-clinically-verified/draft with empty references. No clinical content, answer key, ID, learner history, pool membership or review metadata changed. Static triage is not clinical verification.
- The 3,600-specific Webmaster tracker remains absent; `src/QuestionGenerationTracker.tsx` is the separate NGN 300-draft archive tracker.
- CI at start: Vercel Preview Comments success on the inspected head; no Actions run for that head. Latest full authoring audit, batch validation, tests, browser regression, production build and secret scan succeeded on older commit `68930635d07f7fb39a9a12e6208a195cf9e74b94`. This documentation-only run did not rerun code/schema suites.


## 2026-11-30 — Phase 1 third-tranche run 10

- Starting branch head: `853864745a0e3b1883f931da1d10083251bcae55`; durable ledger cursor: `qrn-0417`.
- Source inspection confirms 500 core + 100 NGN = 600 guarded unique runtime IDs; 244 distinct IDs in the third-tranche source file; 364 authored rewrites remain replacements.
- Statically triaged `qrn-0417`–`qrn-0436`: 20 revise, all require qualified educator review, 0 clinically cleared. The items reuse one topic-substituted reassessment stem and four generic option/rationale families; all are single-response. Topic-defining context is absent or contradicted, and unrelated acute abnormalities compete with the named topics. The effectiveness option family lacks a stated preceding intervention/target.
- Cumulative tranche: **180/244 audited; 64 remain; next ID `qrn-0437`**. All 180 require substantive revision/educator review; none clinically cleared.
- No item content, key, ID, learner-history reference, learner-pool membership or review metadata changed. No clinical verification or educator approval was recorded.
- Webmaster 3,600 tracker remains absent; the remaining QuestionGenerationTracker is for the separate NGN 300-draft archive.
- CI at start: Vercel success on inspected head; no Actions workflow associated with it; latest full Actions checks green on older commit `68930635d07f7fb39a9a12e6208a195cf9e74b94`. Documentation-only change; no code/schema suite rerun.


## 2026-12-01 — third-tranche audit run 11

- Source: `src/authoredCoreRewriteBatch3.ts`; IDs `qrn-0437`–`qrn-0456`.
- Static disposition: 20 revise; all 20 require qualified educator review; 0 passed for clinical release.
- Recurrent defects: absent topic-defining symptoms, history, procedure/exposure/medication context and diagnostic evidence; age/context mismatches; unrelated urgent electrolyte, glucose, respiratory, bleeding and organ-dysfunction findings; repeated generic stem, four reused option/rationale families, single-response-only format and CJMM/task mismatch. Item-level details are recorded in `3600-expansion-ledger.json` and `runs/2026-12-01-run-11.md`.
- Cumulative third-tranche progress: **200/244 triaged; 44 remain; next ID `qrn-0457`**. All 200 require revision/educator review; 0 clinically cleared.
- Runtime remains 600 unique IDs (500 core + 100 NGN); the 364 rewrite entries are replacements. Booster remains 0; namespace unassigned; no net-new questions authored/integrated.
- No question content, answer key, learner-history ID, learner-pool membership or clinical review record changed. This is static triage, not clinical verification.
- The 3,600-specific Webmaster tracker remains absent; the visible NGN Generation Tracker is a separate 300-draft archive.
- CI at start: current-head Vercel success; no Actions run associated with this feature head; latest full Actions workflows green on older main commit `68930635d07f7fb39a9a12e6208a195cf9e74b94`. Docs-only change; no code/schema tests rerun.


## 2026-12-02 — Phase 1 third-tranche run 12

- Starting feature-branch head: `6257cba896a5e91ae0be94e301bf17e3491ce453`; durable cursor: `qrn-0457`.
- Source-level runtime verification: core assembly asserts 500 unique IDs; NGN extension and combined bank assert 100 and 600 unique IDs respectively. This is source inspection, not runtime execution. The 364 authored core rewrites remain replacements.
- Statically triaged `qrn-0457`–`qrn-0476`: 20 revise, all require qualified educator review, 0 clinically cleared. Topic-specific defects include missing alcohol/eating-disorder/psychiatric/behavioral context, absent medication/exposure/order/monitoring evidence, multiple newborn/adult context mismatches, a newborn heart rate of 132/min labeled bradycardia, and unrelated severe electrolyte, glucose, respiratory, bleeding and organ-dysfunction cues. All 20 reuse the generic reassessment stem and four option/rationale families; CJMM labels do not reflect distinct topic-specific tasks.
- Third rewrite tranche progress: **220/244 audited; 24 remain; next ID `qrn-0477`**. Cumulative disposition: 220 revise/educator-review-required; 0 retained, replaced, retired or clinically cleared.
- No content, answer key, ID, learner history, learner-pool membership or clinical review record changed. No net-new authoring or integration.
- The 3,600-specific Webmaster tracker remains absent; `src/QuestionGenerationTracker.tsx` is the separate NGN 300-draft archive tracker.
- CI at start: current-head Vercel status and Preview Comments check succeeded; no Actions run for the inspected feature head. Latest full Actions workflows succeeded on older main commit `68930635d07f7fb39a9a12e6208a195cf9e74b94`. Documentation-only update; no code/schema suites rerun.


## Run 13 — 2026-12-03

- Audited `qrn-0477`–`qrn-0496`: 20 revise / educator-review-required; 0 retained, replaced, retired, or clinically cleared.
- Cumulative third rewrite tranche: 240/244; 4 remaining; next ID `qrn-0497`.
- Findings: repeated generic reassessment task and four option/rationale templates; patient age/setting mismatch; absent topic-defining history, exposure, medication, assessment or diagnostic evidence; unrelated acute abnormalities compete with the intended topic; no item-specific objective/Client Needs subcategory.
- Static triage only. No content, answer keys, IDs, learner history, learner-pool membership, or clinical review records changed.
- Runtime count remains 600 unique source-guarded IDs (500 core + 100 NGN); replacements add no inventory. Booster namespace unassigned.


## 2026-12-04 — Run 14

- Final third-tranche IDs `qrn-0497`–`qrn-0500` statically inspected; all four classified revise/educator-review-required.
- Third rewrite tranche complete as a static triage: 244/244 audited, 244 require educator review, 0 clinically cleared.
- Phase 1 remains in progress for the rest of the runtime baseline: remaining core, curated traditional, NGN interaction/scoring and 36 case-study screens.
- Runtime source guards remain 600 unique IDs (500 core + 100 NGN). No new IDs added; 364 replacements remain zero net-new. Booster namespace not established.
- No question content, answer keys, IDs, learner history, pool membership or clinical review records changed.
- Starting head `a62bac8b39d8ef4f1bce2d5f2acae7f9feddf663`: Vercel status success; no PR workflow run. Full Actions suites are only confirmed on older main commit. Documentation-only update; no code/schema tests rerun.


## 2026-12-06 — Run 15

Curated traditional source batch 2 is imported into `questionBank.ts`; the source JSON is not an additional runtime segment. Audited QRN-000447–QRN-000466 (20 items): all 20 revise and require educator review; none clinically cleared. Findings include potassium/creatinine inconsistencies in QRN-000459, scenario/stem chronology and vital-sign mismatches in QRN-000465, scoring/interaction and protocol-context questions, and missing explicit learning-objective/Client Needs metadata. See the ledger and `runs/2026-12-06-run-15.md`. Next cursor QRN-000467. Runtime counts remain 600 source-guarded IDs; no net-new additions. Static audit only.



## 2026-12-07 — Run 16

- Audited curated traditional source IDs QRN-000467–QRN-000486: 20 revise/educator-review-required; 0 retained, replaced, retired or clinically cleared.
- Cumulative curated traditional audit: 40/100; 40 require revision/educator review; next source cursor QRN-000487.
- High-priority data/scoring defects: QRN-000473 multiple-response key/scoring mismatch; QRN-000477 scenario/stem onset and glucose conflict; QRN-000481 FVC/SpO2 and trend conflict; QRN-000472 oxygenation/timing mismatch; QRN-000485 scenario deterioration and stem objective mismatch.
- Shared defects: generic summary rationale, missing item-specific learning objective and Client Needs subcategory. QRN-000479 ordered-response schema/scoring needs verification.
- Static source triage only. No clinical content, answer keys, IDs, learner history, learner-pool membership or clinical approval records changed.
- Runtime remains 600 source-guarded unique IDs (500 core + 100 NGN); curated JSON is imported source input, not additive inventory. Booster namespace unassigned.


## Run 11 checkpoint — 2026-12-09

Curated traditional source batch 2 has been statically audited through QRN-000506 (60/100). The 20 records QRN-000487–QRN-000506 are classified revise and educator-review-required. Findings include answer-key/maximum-score mismatches, patient-value/timeline conflicts, task/scenario misalignment, and generic rationales/missing blueprint objectives. No clinical content or answer keys were changed; no clinical approvals were created. Next cursor: QRN-000507. The 600-ID runtime count remains source-guarded and unchanged. This audit is not clinical verification.


## 2026-12-11 — Run 12 curated traditional audit

- At starting feature head `eabe060fbb9ade7fd92cdbc096f6dfe284291f29`, re-inspected the 600-ID runtime assembly/guards, durable ledger, plan, repository inventory, Phase 1 audit, Webmaster tracker source and CI.
- Statically triaged the next 20 curated traditional records, `QRN-000507`–`QRN-000526`: all 20 classified `revise` and require qualified educator review; 0 clinically cleared.
- Findings include mismatched SpO2/creatinine/respiratory-rate/urine-output values or time intervals; burn inhalation-injury cues not acknowledged by the calculation task; missing post-naloxone treatment chronology; an unspecified TPN bridge order; lithium toxicity context underused; and task complexity not matching some hard difficulty labels. Detailed item-level findings are in `3600-expansion-ledger.json` and `runs/2026-12-11-run-12.md`.
- Curated batch 2 progress: 80/100 audited; 20 remain; next cursor `QRN-000527`. All 80 audited items require revision/educator review; none clinically cleared.
- Runtime remains source-guarded at 600 unique IDs (500 core + 100 NGN). These curated JSON records are already imported into the core assembly and are not additive. The 364 rewrite records remain replacements; Booster remains 0 and namespace unassigned.
- No clinical content, answer keys, IDs, learner history, learner-pool membership or review approvals changed. No net-new core/Booster authoring or integration.
- The 3,600-specific Webmaster UI tracker remains absent; `QuestionGenerationTracker.tsx` is scoped to the separate NGN 300-draft archive. Vercel status on the starting head succeeded; no GitHub Actions push run was associated with this exact head. Documentation-only changes; no code/schema tests rerun.


## 2026-12-12 — Run 13

- Audited curated traditional records QRN-000527–QRN-000546: 20 revise/educator-review-required; 0 retain, replace, retire or clinically cleared.
- Curated batch 2 is now 100/100 statically audited (QRN-000447–QRN-000546); all 100 require revision/educator review.
- Findings: scenario/stem value conflicts (QRN-000530, QRN-000533), ambiguity in phototherapy eye protection, protocol/guideline questions requiring source review, ordered-response schema/scoring issue (QRN-000535), pediatric BP percentile basis (QRN-000537), and matrix-grid scoring contract (QRN-000546). Generic rationales and missing objective/Client Needs metadata recur.
- Third rewrite tranche remains 244/244 statically triaged; all require revision/educator review. Runtime remains 600 unique IDs. No clinical content or learner history changed; no net-new authoring. Next cursor QRN-000547. Static triage is not clinical verification.
