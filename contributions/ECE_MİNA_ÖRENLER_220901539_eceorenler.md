# Ece Mina Örenler

- Student ID: STUDENT_ID
- GitHub: [@eceorenler](https://github.com/eceorenler)
- Repository: [eceorenler/team-tokens-arabic-spanish-mt](https://github.com/eceorenler/team-tokens-arabic-spanish-mt)
- Role: Person A – project setup and coordination; Phases 1–5a (research problem, dataset, translation, BLEU, blind A/B mapping and reviewer sheets)

## Summary

I set up the project and built the pipeline up to the point where the judge and the reviewer could start:

- defined the research problem and hypotheses,
- prepared and froze the test set,
- ran both translation routes in all three directions,
- computed the BLEU floor,
- prepared the blind A/B material for the judge and the bilingual reviewer.

I also organised the reviewer, split the remaining work between the team, and kept the A/B mapping sealed until all judgments were recorded.

The research questions and hypotheses were committed **before** any result existed (`8bed033`, 22:44), and the test set was frozen before any model output was produced. Every later phase compares against that record.

## Overview of my contributions

| # | Contribution | Evidence |
|---|---|---|
| 1 | Language pair, sheet entry and project plan; repository structure, README and `problems_log.md` | repository, `df6feb0` |
| 2 | Research problem, four research questions, four hypotheses and limitations, written before results | `doc/research_problem.md` (`8bed033`) |
| 3 | FLORES+ download, inspection, alignment by sentence id, dataset statistics | `notebooks/02_dataset_preparation.ipynb`, `data/` (`df6feb0`) |
| 4 | Frozen test set (200 sentences) with SHA-256; non-overlapping 60-item evaluation subsets per direction | `data/test_manifest.csv`, `data/evaluation_subset.csv`, `data/freeze_meta.json` |
| 5 | Direct and English-pivot translation for three directions, English intermediate saved, output-language check, run config and record table | `notebooks/03_translation_direct_pivot.ipynb`, `results/translations/`, `results/run_config.json` (`95ecfb1`, `e587f65`) |
| 6 | Corpus BLEU and chrF, paired bootstrap, pivot step 1 scored against the English reference, sentence-level scores, "BLEU is misleading" candidates, chart | `notebooks/04_bleu_evaluation.ipynb`, `results/bleu/` (`dc38618`, `67bcf64`) |
| 7 | Blind A/B mapping for all 600 items; the mapping was kept outside the repo and only its fingerprint was committed | `notebooks/05a_ab_mapping_and_reviewer_sheets.ipynb`, `results/judge/judge_items_*.csv`, `results/judge/ab_mapping_fingerprint.json` (`20c15f6`, `f76cf77`) |
| 8 | Reviewer sheets (60 items per direction, drop-down decisions, no reference or system names), right-to-left layout for Arabic | `results/human_review/reviewer_sheet_*.xlsx` (`1112bdb`) |
| 9 | Reviewer coordination: instructions, priority order and deadline; hand-over of the sealed mapping to Person C after all judgments were recorded | messages to the reviewer; `3fdf3fd` (mapping verified by Person C) |
| 10 | Task split for Persons B–E with detailed steps and bonus descriptions | team document (`Proje4_Durum_ve_Gorev_Dagilimi.pdf`) |
| 11 | Problems in Phases 2–4 | `problems_log.md` |

## 1. Research problem (Phase 1)

The project starts from a user rather than a language pair. Moroccans are the largest foreign community in Spain (968,999 on 1 January 2025, INE), and Arabic speakers need to communicate with Spanish-speaking public services.

Arabic and Spanish both mark gender, number and addressee; English often does not. That gave the four research questions and hypotheses (H1–H4):

- direct vs pivot,
- what the pivot loses,
- MSA vs Darija,
- how reliable the LLM judge is.

The limitations were also stated up front: domain mismatch, English-origin references, one model and a small human evaluation. Phase 7 later confirmed all of them as real limits.

## 2. Dataset and frozen test set (Phase 2)

| Item | Value |
|---|---|
| Source | FLORES+ (`openlanguagedata/flores_plus`), `arb_Arab`, `ary_Arab`, `spa_Latn`, `eng_Latn` |
| Splits | dev 997, devtest 1012 sentences per language; no empty records, no duplicate ids |
| Test set | 200 devtest sentences (English length 5–60 words), seed 20261210 |
| Fingerprint | SHA-256 `104dfeee8ae3779f59ee577cd6db8136f8472c0421f41d37e586d28a1c772ad8` |
| Evaluation subsets | 60 items per direction, taken from disjoint slices so the reviewer never sees the same sentence in two directions |

The reverse direction reuses the same sentences. A reviewer who judged a sentence in one direction would already know the reference for the other, so the subsets were drawn from separate slices of the frozen set.

## 3. Translation (Phase 3)

| Part | Choice |
|---|---|
| Model | `facebook/nllb-200-distilled-600M`, one checkpoint for both routes |
| Decoding | beam search, 4 beams, forced target language token, seed fixed |
| Routes | direct: source → target; pivot: source → `eng_Latn` → target, English string saved |
| Directions | MSA → Spanish (main), Spanish → MSA (bonus), Darija → Spanish (extra) |
| Hardware | Tesla T4, about 2 minutes per direction |

- All 600 outputs per route were non-empty and none copied the source.
- The language check found no real wrong-language output. Its seven flags were all on correct English pivot strings, which I checked by hand and logged.
- A trial run on the dev split came before the test run, so the test set was never used for debugging.

## 4. BLEU floor (Phase 4)

| Direction | BLEU direct / pivot | chrF direct / pivot | Direct − pivot (paired bootstrap) |
|---|---|---|---|
| MSA → Spanish | 19.8 / 20.1 | 49.3 / 49.3 | not significant |
| Darija → Spanish | 15.5 / 15.3 | 43.6 / 43.1 | not significant |
| Spanish → MSA | 12.0 / 13.3 | 46.9 / 48.4 | pivot ahead on chrF (p < 0.001) |

**Pivot step 1.** Scoring the pivot's first step (source → English) against the FLORES+ English reference showed where information is lost: chrF 63.8 for MSA, 52.9 for Darija.

**Reverse direction.** The pivot advantage for Spanish → MSA was the open question I passed on. Phases 6 and 7 later showed that it does not survive meaning-based evaluation, which fits the English-origin reference limitation stated in Phase 1.

## 5. Blind A/B material (Phase 5a)

- Each of the 600 items (3 directions × 200) was assigned to A and B at random with a fixed seed.
- Judge input files contain only source, A, B and the reference; the reference is used in round 3 only.
- The mapping file itself was **not** committed. Only its SHA-256 (`c17c69ed…a441b`) went into the repository. I handed the mapping over after the judge's three rounds and the reviewer's decisions were recorded. Person C verified it against the fingerprint before opening it (exact match).
- The reviewer sheets were checked automatically for system names and references.

## 6. Limitations of my phases

- One model (NLLB-200-distilled-600M), so all conclusions are about this model.
- FLORES+ is general-domain text and its references come from English, which can favour the pivot on reference-based metrics.
- Darija in FLORES+ is in Arabic script; in 4 of the 200 sentences it is identical to the MSA text.
- The automatic language check cannot tell MSA from Darija.
- `model_revision` was not captured automatically (transformers 5) and has to be recorded by hand.

## Commit evidence

- `df6feb0` – dataset preparation and frozen test set
- `95ecfb1` – translations and problems log
- `e587f65` – executed translation notebook
- `20c15f6` – blind A/B judge items and reviewer sheets
- `f76cf77` – executed A/B mapping notebook
- `8bed033` – research problem, questions and hypotheses (before results)
- `dc38618` – corpus BLEU, chrF and paired bootstrap
- `67bcf64` – executed BLEU notebook
- `1112bdb` – updated reviewer sheets (right-to-left layout for Arabic)
