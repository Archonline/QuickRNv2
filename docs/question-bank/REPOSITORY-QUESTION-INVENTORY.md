# QuickRNv2 Repository Question Inventory

**Inventory date:** 2026-12-12 (run 13 audit update)
**Branch inspected:** `feat/3600-question-bank-expansion` at `6257cba896a5e91ae0be94e301bf17e3491ce453`
**Scope:** source files assembled into the runtime question bank, source-level replacement batches, the separate development examples, and the standalone NGN 300-project archive.

## Executive count

| Inventory | Count | Counting rule |
|---|---:|---|
| Traditional/core runtime bank | 500 | `questionBank500` in `src/questionBank.ts` |
| Standalone NGN runtime extension | 100 | `questionBank100` in `src/ngnQuestionBank.ts` |
| **Assembled runtime bank** | **600** | `questionBank600 = [...questionBank500V2, ...questionBank100]` |
| Separate development/example questions | 4 | `questions` in `src/questions.ts`; not included in `questionBank600` |
| **Distinct repository question records including examples** | **604** | 600 runtime bank records + 4 separate examples; not all are production-bank items |

The two curated JSON files are source inputs to the 500/100 banks. They must not be added again to the runtime total.

## Core-bank composition

The 500-item core bank is composed as follows:

| Core content | Count | Notes |
|---|---:|---|
| Unfolding case-study screens | 36 | Six screens for each of six cases; inserted into the first 36 core positions |
| Curated traditional items | 100 | Loaded from `src/curatedQuestionBatch2_100.json` |
| Rewritten core items | 364 | Authored replacement batches integrated by stable IDs |
| **Total** | **500** | These are mutually exclusive positions in the assembled core bank |

### Recent authored replacement batches

| Source file | Entries | ID range |
|---|---:|---|
| `src/authoredCoreRewriteBatch.ts` | 100 | qrn-0137 onward |
| `src/authoredCoreRewriteBatch2.ts` | 20 | qrn-0237–qrn-0256 |
| `src/authoredCoreRewriteBatch3.ts` | 244 | qrn-0257–qrn-0500 |
| **Total replacement entries** | **364** | Replacements, not 364 additional bank positions |

All 364 replacement entries are integrated into the 500-item core bank by stable ID. They replace prior core items; they do not increase the core-bank total from 500 to 864.

## Review and publication status

Do not equate runtime `status: published` with clinical approval.

- The 364 replacement items are authored as development drafts with `reviewStatus: generated`, `reviewMetadata.status: not-clinically-verified`, and `publicationStatus: draft`. The core assembly currently maps these items to runtime `status: published` and sets `auditRequired: true`. This is a learner-accessibility/runtime status, not evidence of clinical approval.
- The 100 curated traditional items carry `review_metadata.status: not_clinically_verified` in their source JSON. They are mapped to runtime published records, but are not clinically verified by that metadata.
- The 100 NGN extension items are mapped to runtime `status: published`, while their generated records carry `reviewStatus: generated` and `reviewMetadata.status: not-clinically-verified`.
- The 36 unfolding case-study screens have runtime `status: published`, but the current case-screen construction does not attach item-level clinical review metadata. Their clinical approval status is therefore unsubstantiated by the inspected source.

### Conservative review tally

| Review classification | Count |
|---|---:|
| Explicitly marked not clinically verified / draft | 564 |
| Missing item-level review metadata in case-study screens | 36 |
| Confirmed clinically verified in inspected source | 0 |
| **Total runtime bank** | **600** |

The 0 confirmed count means the inspected repository source does not substantiate clinical verification; it is not a claim that no human has ever reviewed any item outside the repository. A qualified reviewer must record approval in item-level metadata before these items are represented as clinically approved.

## New NGN 300-project count

The separate project archive is `src/question-batches/ngn/manifest.json`.

| NGN project measure | Count |
|---|---:|
| Question records in manifest | 0 |
| Batch JSON files currently archived | 0 |
| FINALIZED-DRAFT records | 0 |
| BLOCKED records | 0 |
| REJECTED records | 0 |
| Historical QR-NGN candidates reported in previous conversations but not archived | 30 |
| New QR-NGN items verified in the repository archive | 0 |

The 30 historical candidates (QR-NGN-001–QR-NGN-030) are not present as recoverable question records in the current GitHub NGN archive. They are not counted as available repository questions and must not be assumed to exist solely from prior conversation summaries.

## Counting rules

1. Count the exported runtime arrays, not every source file independently.
2. Count the 364 authored rewrite records as integrated replacements within the 500 core items, not additional items.
3. Count the 100 NGN extension items once, as part of the 600 runtime bank.
4. Keep the four `dev-001`–`dev-004` examples separate from the runtime bank.
5. Do not count prompts, audit reports, handoff notes, test fixtures, or unarchived historical claims as question records.
6. Report runtime publication state separately from clinical verification state.

## Next recommended work

The highest-value next task is an item-level release audit of the 364 rewritten core items, starting with the 244-entry third rewrite tranche. Source inspection already shows some entries with clinical scenario mismatches; they must be audited and corrected before being described as clinically approved. In parallel, add explicit review metadata to the 36 case-study screens and keep the NGN 300-project manifest as a separate count.


## 2026-11-25 item-level audit progress

- Audit tranche: `src/authoredCoreRewriteBatch3.ts`
- Items inspected this run: 20 (`qrn-0257`–`qrn-0276`)
- Static triage result: 20 require substantive remediation; 0 passed for clinical release in this triage pass.
- Common defects: obstetric topics paired with non-obstetric ages/contexts; unrelated laboratory and vital-sign abnormalities; missing pregnancy/postpartum/newborn context; generic stems, options, and rationales that do not test the named topic.
- Representative IDs: `qrn-0258`, `qrn-0259`, `qrn-0263`, `qrn-0269`, `qrn-0271`.
- No question content was modified, no learner-history ID was replaced, no clinical review was recorded, and no runtime inventory count changed.
- Next item-level audit ID: `qrn-0277`; 224 records remain in the 244-item tranche after this first 20-item triage.
- These flags are not clinical validation. Items remain not clinically verified and must not be represented as approved.
- The 3,600-specific Webmaster tracker is currently absent; use the interim ledger `3600-expansion-ledger.json` until a dedicated tracker is restored.


## 2026-11-26 feature-branch baseline triage checkpoint

- Runtime assembly inspection reconfirmed 500 core items, 100 NGN extension items, and a combined 600-ID uniqueness assertion in `src/ngnQuestionBank.ts`. The two curated JSON inputs are not counted again. The 364 authored rewrite entries remain replacements within the 500 core positions.
- The next 20 third-tranche records, `qrn-0277`–`qrn-0296`, were statically audited. All 20 were classified `revise` with qualified educator review required; 0 passed for clinical release.
- Defects include mismatched maternal/newborn patient context, absent topic-defining cues, unrelated physiologic findings, generic/recycled option sets (four families reused five times each), and generic rationales/CJMM mismatches. The detailed item-by-item record is in `3600-expansion-ledger.json` and `runs/2026-11-26-run-03.md`.
- Cumulative third-tranche audit: 40/244 triaged; 40 require substantive revision and educator review; 204 remain. Next ID: `qrn-0297`.
- Runtime inventory remains 600 unique IDs; core credit 600/3,000; Booster 0/600. Net-new questions authored/integrated: 0; runtime delta: 0.
- The 3,600 Webmaster tracker component remains absent. `src/QuestionGenerationTracker.tsx` is linked to the separate NGN 300-draft manifest and is not a substitute.
- No question source, answer key, learner history, runtime selection, clinical review status, or approval record was changed. These static flags do not establish clinical validation.


## 2026-11-26 — third 20-item triage batch (run 4)

- Starting branch head inspected: `9349cacd8bfb4fb746fc52a0732f4f79954c59f0`.
- Source: `src/authoredCoreRewriteBatch3.ts`; IDs `qrn-0297`–`qrn-0316`.
- Static disposition: 20 revise; all 20 require qualified educator review; 0 passed for clinical release.
- Common defects: generic reassessment stem and repeated option/rationale templates; unrelated acute findings create competing emergencies; topic-specific diagnostic cues and relevant patient history are absent; single-response format does not represent the planned NGN format breadth; boilerplate rationales do not support the named clinical decision.
- Representative problems: hypertensive emergency without elevated BP (`qrn-0297`); aortic dissection without aortic/pain/imaging context (`qrn-0298`); infective endocarditis without infection evidence (`qrn-0299`); cardiogenic shock without cardiac/perfusion evidence (`qrn-0300`); warfarin bleeding without anticoagulant/INR/bleeding evidence (`qrn-0302`); VT without rhythm evidence (`qrn-0303`); pacemaker failure without ECG/device context (`qrn-0310`); status asthmaticus without asthma/airflow context (`qrn-0316`).
- Cumulative third-tranche progress: 60/244 triaged; 184 remain; next ID `qrn-0317`.
- Runtime inventory remains 600 unique IDs (500 core + 100 NGN extension); replacement work remains non-additive; Booster remains 0 and no Booster namespace is assigned.
- No source item, answer key, ID, learner history, pool membership or clinical review metadata was changed. Static triage is not clinical verification.
- Latest available Actions evidence was successful on older head `68930635d07f7fb39a9a12e6208a195cf9e74b94`; current-head Vercel status is success. No fresh Actions run was triggered by audit-only documentation changes.


## 2026-11-26 item-level audit — run 5

- Inspected `qrn-0317`–`qrn-0336` in `src/authoredCoreRewriteBatch3.ts`.
- Static disposition: 20 revise; 20 qualified educator review required; 0 clinically cleared.
- Recurring findings: repeated generic reassessment stem and four generic answer/rationale families; all 20 single-response; respiratory/airway and endocrine topics lack defining context; newborn/device/procedure mismatches; unrelated acute laboratory/vital-sign findings create competing priorities.
- Cumulative third-tranche audit: 80/244; 164 remain; next ID `qrn-0337`.
- Runtime count unchanged: 600 unique IDs (500 core + 100 NGN). The 364 rewrite entries remain replacements, not additive inventory. Booster count remains zero; namespace unassigned.
- No clinical content, answer key, stable ID, learner history, pool membership or review record changed. Static triage is not clinical validation.
- Starting-head Vercel status was success. Latest full GitHub Actions checks passed on older head `68930635d07f7fb39a9a12e6208a195cf9e74b94`; no new workflow run was available for the inspected starting head. This audit changed documentation only.


## 2026-11-26 — third-tranche audit run 6

- Start-of-run branch head: `f964f5f0daf8cb6fd7c774daa1e5393148502db8`.
- Re-read runtime assembly: 500 unique core + 100 unique NGN extension = 600 unique runtime IDs; the 364 authored rewrites remain replacements. No Booster namespace is assigned and Booster remains 0.
- Statically audited `qrn-0337`–`qrn-0356`: 20 revise; all 20 require qualified educator review; 0 clinically cleared. Endocrine/renal topics are unsupported by defining histories, assessments, diagnostics or treatment timelines; unrelated acute findings compete with the named topics; generic reassessment stems, four rotating option/rationale families and single-response-only format recur throughout.
- Representative issues: thyroid storm without thyrotoxic findings (`qrn-0337`); myxedema coma without hypothyroid context (`qrn-0338`); SIADH without sodium/osmolality evidence (`qrn-0341`); insulin-pump interruption assigned to a newborn (`qrn-0347`); hemodialysis hypotension without a dialysis session (`qrn-0352`); hyperkalemia with ECG evidence but no renal-failure context (`qrn-0356`).
- Cumulative third-tranche audit: 100/244; 144 remain; next ID `qrn-0357`. All 100 require revision/educator review; none passed clinical release.
- No item content, answer key, ID, learner history, pool membership or clinical review metadata changed. Static triage is not clinical validation.
- 3,600 Webmaster tracker remains absent; `QuestionGenerationTracker` remains the separate NGN 300-draft archive tracker.
- Latest full Actions evidence remains green on older commit `68930635d07f7fb39a9a12e6208a195cf9e74b94`; starting-head Vercel status was success; no fresh Actions run on the docs-only starting head.


## 2026-11-27 — third-tranche audit run 7

- Start-of-run branch head: `99278d262d650c8d227bb551851ae4411f762822`.
- Re-read runtime assembly: 500 core entries with a 500-unique-ID guard + 100 NGN entries = 600 assembled runtime IDs with a combined uniqueness guard. The 364 authored rewrite records remain replacements; Booster is 0 and its namespace is unassigned.
- Statically audited `qrn-0357`–`qrn-0376`: 20 revise; all 20 require qualified educator review; 0 clinically cleared. The items use one normalized generic reassessment prompt, four repeated option/rationale families, and single-response format only. Named topics lack defining histories, focused assessment, diagnostics or treatment context; unrelated acute abnormalities and unsupported patient contexts compete with the topic.
- Representative findings: post-TURP irrigation without a TURP/irrigation record and with hyperkalemic ECG changes (`qrn-0357`); urinary retention without voiding/bladder evidence and with coagulopathic bleeding (`qrn-0358`); renal calculi assigned to a newborn without stone evidence (`qrn-0361`); status epilepticus without seizure-duration/recovery criteria (`qrn-0369`); autonomic dysreflexia without spinal cord injury/trigger cues (`qrn-0370`); myasthenic crisis assigned to a newborn without maternal/neonatal neuromuscular context (`qrn-0375`).
- Cumulative third-tranche audit: 120/244; 124 remain; next ID `qrn-0377`. All 120 require revision/educator review; none passed clinical release.
- No question content, answer key, ID, learner history, pool membership or clinical review metadata changed. Static triage is not clinical validation.
- The 3,600-specific Webmaster tracker remains absent; `QuestionGenerationTracker` is the separate NGN 300-draft archive tracker.
- CI at start: Vercel success on the starting head; latest full Actions workflows green on older commit `68930635d07f7fb39a9a12e6208a195cf9e74b94`; no newer Actions run available. Docs-only update; no code/schema tests rerun.


## 2026-11-28 — third-tranche audit run 8

- Starting feature-branch head: `e0c765620ce434dbe083f5770d04587e46ea9be8`; ledger cursor was `qrn-0377` (the older `qrn-0277` plan note is superseded by recorded runs 3–7).
- Source-level runtime reinspection: 500 core + 100 NGN = 600 unique guarded runtime IDs. Core composition: 36 case-study screens, 100 curated traditional items, 364 category-generated positions. The 364 authored rewrites replace stable IDs and add no inventory. Booster 0; namespace unassigned.
- Statically triaged `qrn-0377`–`qrn-0396`: 20 revise; all 20 require qualified educator review; 0 clinically cleared. All are single-response with four options/rationales and matching answer-index/correct-marker structure, but share one topic-substituted reassessment task, four option/rationale families reused five times each, and CJMM labels that rotate without distinct task alignment. Most lack topic-defining context; unrelated acute findings compete with the named topics. Item-level findings are in the ledger and run 8 log.
- Cumulative third-tranche audit: 140/244; 104 remain; next ID `qrn-0397`. All 140 require revision/educator review; none clinically cleared.
- No question content, answer key, stable ID, learner history, learner-pool membership or clinical review metadata changed. Static triage is not clinical validation.
- Only `src/QuestionGenerationTracker.tsx` exists; it reads the separate NGN 300-draft manifest, which has an empty question archive and unreconciled ID registry. The 3,600-specific Webmaster tracker remains absent.
- CI at start: Vercel success on the starting head; only Vercel Preview Comments appears as a current check-run. Latest full Actions checks succeeded on older commit `68930635d07f7fb39a9a12e6208a195cf9e74b94`; no fresh full Actions run was available. Documentation-only update; no code/schema suite rerun.


## 2026-11-29 — third-tranche audit run 9

- Start-of-run feature branch head: `2f3784700ea2e318b2e3334b5388b061b6c95bb6`; durable ledger cursor: `qrn-0397`.
- Re-read runtime assembly at the inspected head: 500 core entries with a 500-unique-ID guard plus 100 NGN extension entries; combined `questionBank600` guard asserts 600 unique IDs. The 364 rewrite records are replacements, not net-new inventory. Booster remains 0 and its namespace is unassigned.
- Statically audited `qrn-0397`–`qrn-0416`: 20 revise; all 20 require qualified educator review; 0 clinically cleared. Topic-specific cues/context are absent or contradicted by competing acute findings. All 20 use the same generic topic-substituted reassessment task, four option/rationale families reused five times each, single-response format and rotating CJMM labels that do not distinguish the task.
- Cumulative third-tranche audit: **160/244**; **84 remain**; next ID `qrn-0417`. All 160 audited items require revision/educator review; none clinically cleared.
- No question content, answer key, stable ID, learner-history reference, pool membership or clinical-review metadata changed. No new questions authored or integrated; runtime remains 600 unique IDs.
- The 3,600-specific Webmaster tracker remains absent; `QuestionGenerationTracker` is the separate NGN 300-draft archive tracker.
- CI at start: current-head Vercel check success; latest full Actions suite green on older commit `68930635d07f7fb39a9a12e6208a195cf9e74b94`; no Actions run associated with the inspected head. Documentation-only update; no code/schema tests rerun.


## 2026-11-30 — third-tranche audit run 10

- Starting branch head: `853864745a0e3b1883f931da1d10083251bcae55`; ledger cursor: `qrn-0417`.
- Re-read runtime source guards: 500 core unique IDs + 100 NGN extension IDs = 600 unique assembled IDs. The 244-record third-tranche source file has 244 distinct IDs. The 364 rewrites are stable-ID replacements; no additive credit. Booster remains 0 and its namespace is unassigned.
- Statically audited `qrn-0417`–`qrn-0436`: 20 revise; all 20 require qualified educator review; 0 clinically cleared. Findings include absent topic-defining history/exposure/diagnostics, demographic/context mismatches, unrelated acute competing findings, generic reused options/rationales and task/CJMM mismatch. Item-level findings are recorded in the ledger and run 10 log.
- Cumulative third-tranche progress: **180/244**; **64 remain**; next ID `qrn-0437`. All 180 audited items require revision/educator review; none clinically cleared.
- No question content, answer key, ID, learner history, pool membership or review metadata changed. No new questions authored/integrated.
- The 3,600-specific Webmaster tracker remains absent; the visible `QuestionGenerationTracker` is the separate NGN 300-draft archive only.
- CI at start: Vercel success on inspected head; no Actions run associated with it. Latest full Actions checks remain green on older commit `68930635d07f7fb39a9a12e6208a195cf9e74b94`. Documentation-only update; no code/schema tests rerun.


## 2026-12-01 — third-tranche audit run 11

- Starting feature-branch head: `abedd8a689ffc7f27d1d2a404d7190312b762b7b`; durable ledger cursor: `qrn-0437`.
- Re-read runtime source assembly: 500 core entries with a 500-unique-ID guard; 100 NGN extension entries; combined `questionBank600` guard asserts 600 unique IDs. The 244-record third-tranche file has 244 distinct IDs. The 364 rewrite records remain replacements, not net-new inventory. Booster remains 0 and its namespace is unassigned.
- Statically audited `qrn-0437`–`qrn-0456`: 20 revise; all require qualified educator review; 0 clinically cleared. Topic-specific findings include absent defining symptoms/history/diagnostics, age/procedure/medication mismatches, competing acute abnormalities, one generic reassessment task, four reused option/rationale families and single-response-only format. Detailed item-level findings are recorded in the ledger and run 11 log.
- Third-tranche progress: **200/244 audited**; **44 remain**; next ID `qrn-0457`. All 200 audited records require revision/educator review; none clinically cleared.
- Runtime remains 600 unique IDs (500 core + 100 NGN); core credit 600/3,000; Booster 0/600; replacement records 364; no net-new authoring/integration.
- No question content, answer key, ID, learner history, pool membership or clinical-review metadata changed. No new items authored/integrated.
- The 3,600-specific Webmaster tracker remains absent; `QuestionGenerationTracker` is the separate NGN 300-draft archive tracker.
- CI at start: current-head Vercel status success; no Actions run associated with this feature head; latest full Actions checks succeeded on older main commit `68930635d07f7fb39a9a12e6208a195cf9e74b94`. Documentation-only update; no code/schema suites rerun.


## 2026-12-02 — third-tranche audit run 12

- Starting feature-branch head: `6257cba896a5e91ae0be94e301bf17e3491ce453`; durable ledger cursor: `qrn-0457`.
- Re-read runtime source guards: 500 core entries with a 500-unique-ID assertion; 100 NGN extension entries; combined `questionBank600` asserts 600 unique IDs. The third-tranche file contains 244 distinct IDs. The 364 authored rewrites remain replacements, not net-new inventory. Booster remains 0 and its namespace is unassigned.
- Statically audited `qrn-0457`–`qrn-0476`: 20 revise; all require qualified educator review; 0 clinically cleared. Findings include absent topic-defining symptoms/history/medication/exposure evidence, age-context mismatches, newborn heart rate misclassified as bradycardia, competing acute electrolyte/glucose/respiratory/bleeding/organ-dysfunction findings, repeated generic stem and option/rationale families, and CJMM/task mismatch. Detailed findings are in the ledger and run 12 log.
- Third-tranche progress: **220/244 audited**; **24 remain**; next ID `qrn-0477`. All 220 audited records require revision/educator review; none clinically cleared.
- Runtime remains 600 unique IDs (500 core + 100 NGN); core credit 600/3,000; Booster 0/600; 364 replacement records; no net-new authoring/integration.
- No question content, answer key, ID, learner history, learner-pool membership or clinical-review metadata changed. No new items authored/integrated.
- The 3,600-specific Webmaster tracker remains absent; `QuestionGenerationTracker` is the separate NGN 300-draft archive tracker.
- CI at start: current-head Vercel status and Vercel Preview Comments check success; no Actions run associated with this feature head; latest full Actions checks green on older main commit `68930635d07f7fb39a9a12e6208a195cf9e74b94`. Documentation-only update; no code/schema suites rerun.


## 2026-12-03 Run 13 checkpoint

- Runtime source/guard inventory inspected at starting head `c6204723ce6be9a2094518d8ef281601c8f5cd7f`: 500 core + 100 NGN = 600 unique runtime IDs. Source inspection only, not a fresh build.
- 364 rewrite records remain replacements and add zero net-new IDs. Booster IDs remain zero; namespace unassigned.
- Third rewrite tranche: 240/244 audited; 240 require revision/educator review; 4 remain. Next cursor: `qrn-0497`.
- No new items integrated. The separate NGN archive manifest is excluded from 3,600 counts.


## 2026-12-04 — Run 14 baseline audit update
- Third rewrite tranche `qrn-0257`–`qrn-0500`: **244/244 statically triaged**; all 244 require revision/qualified educator review; 0 clinically cleared.
- Final four: `qrn-0497`–`qrn-0500`; findings are in the expansion ledger and Run 14 log.
- Phase 1 remains active for remaining core, curated traditional, NGN interaction/scoring and 36 case-study screens.
- Runtime source guards: 600 unique IDs (500 core + 100 NGN); core credit 600/3,000; Booster 0/600, namespace unassigned; 364 rewrites are replacements, not net-new.
- No content, keys, IDs, learner history, pool membership or clinical approval metadata changed; no net-new authoring/integration.
- Starting-head Vercel status succeeded; no PR workflow run on inspected head; full Actions evidence is from older main commit. Documentation-only update.


## 2026-12-06 Run 15 checkpoint
- Verified feature head: `ef129fe23e91ac614ecb0766b2e87ff4ff2c4371`.
- Curated batch 2 is imported by `src/questionBank.ts`; its 100 JSON records are source inputs and must not be added again to runtime totals.
- First 20 curated source IDs QRN-000447–QRN-000466 statically triaged: 20 revise/educator-review-required; 0 clinically cleared. QRN-000459 has conflicting potassium values and a creatinine unit defect; QRN-000465 has scenario/stem vital-sign and chronology conflicts. Remaining item findings are in the ledger and dated run log.
- Runtime source guards remain 600 unique IDs (500 core + 100 NGN); replacement records 364; Booster 0, namespace unassigned. No net-new questions.
- Current-head Vercel success; no Actions run on exact current head. PR #18 Actions success is tied to older workflow head 430e462, not ef129fe. Docs-only change; no code/schema tests rerun.



## 2026-12-07 Run 16 checkpoint
- Verified branch HEAD b477db6f7e654707b9e7b656501cce5948286c4e by comparing the branch ref; identical.
- Curated traditional source batch 2: 40/100 statically audited (QRN-000447–QRN-000486); all 40 revise/educator-review-required; 0 clinically cleared. The 100-record JSON source is imported into the existing core assembly and is not additive inventory.
- QRN-000473 has a definite multi-response answer-key/scoring mismatch; QRN-000477 has onset/glucose conflicts; QRN-000481 has FVC/SpO2 conflicts. Other per-item findings are in the ledger and Run 16 log.
- Runtime remains 600 source-guarded unique IDs (500 core + 100 NGN); core credit 600/3,000; Booster 0/600, namespace unassigned; 364 rewrites are replacements.
- Next curated source cursor QRN-000487. No net-new questions; no clinical content, keys, IDs, learner history or pool membership changed.
- CI on starting head: Vercel success; no push or pull_request Actions run on exact head. Documentation-only update; no code/schema suite rerun.


## Run 11 checkpoint — 2026-12-09

- Curated traditional source batch 2: 60/100 item-level static audits recorded; all 60 require revision/qualified educator review; none clinically cleared.
- Latest audited range: QRN-000487–QRN-000506. These source records are already included within the existing 500-item core assembly; they do not add runtime IDs.
- Runtime count remains source-guarded at 600 unique IDs (500 core + 100 NGN); 364 authored rewrites remain replacements, not net-new inventory.
- The 3,600-specific Webmaster tracker UI remains absent; the remaining tracker component belongs to the separate NGN 300-draft archive.
- Phase 1 gate remains active; no net-new authoring or Booster namespace assignment.


## 2026-12-11 — Run 12 curated traditional audit

- At starting feature head `eabe060fbb9ade7fd92cdbc096f6dfe284291f29`, re-inspected the 600-ID runtime assembly/guards, durable ledger, plan, repository inventory, Phase 1 audit, Webmaster tracker source and CI.
- Statically triaged the next 20 curated traditional records, `QRN-000507`–`QRN-000526`: all 20 classified `revise` and require qualified educator review; 0 clinically cleared.
- Findings include mismatched SpO2/creatinine/respiratory-rate/urine-output values or time intervals; burn inhalation-injury cues not acknowledged by the calculation task; missing post-naloxone treatment chronology; an unspecified TPN bridge order; lithium toxicity context underused; and task complexity not matching some hard difficulty labels. Detailed item-level findings are in `3600-expansion-ledger.json` and `runs/2026-12-11-run-12.md`.
- Curated batch 2 progress: 80/100 audited; 20 remain; next cursor `QRN-000527`. All 80 audited items require revision/educator review; none clinically cleared.
- Runtime remains source-guarded at 600 unique IDs (500 core + 100 NGN). These curated JSON records are already imported into the core assembly and are not additive. The 364 rewrite records remain replacements; Booster remains 0 and namespace unassigned.
- No clinical content, answer keys, IDs, learner history, learner-pool membership or review approvals changed. No net-new core/Booster authoring or integration.
- The 3,600-specific Webmaster UI tracker remains absent; `QuestionGenerationTracker.tsx` is scoped to the separate NGN 300-draft archive. Vercel status on the starting head succeeded; no GitHub Actions push run was associated with this exact head. Documentation-only changes; no code/schema tests rerun.


## 2026-12-12 Phase 1 update

Curated traditional source batch 2 (QRN-000447–QRN-000546) is fully statically triaged: 100/100 require revision/qualified educator review; 0 clinically cleared. The third rewrite tranche QRN-000257–QRN-000500 is 244/244 statically triaged and all 244 require revision/educator review. These source classifications do not add runtime IDs. Runtime remains 600 unique IDs (500 core + 100 NGN); replacement records remain non-additive. Next audit cursor: QRN-000547. Remaining audit scope: remaining/generated core runtime records, NGN interaction/scoring, and all 36 case-study screens. No 3,600-specific Webmaster UI tracker exists; the remaining QuestionGenerationTracker is NGN-archive-only.
