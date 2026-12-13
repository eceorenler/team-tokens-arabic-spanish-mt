# Arabic → Spanish Machine Translation: Direct vs English Pivot

**Team Tokens · COE025 · Project 4**

## Problem

Moroccans are the largest foreign community in Spain (968,999 people on 1 January 2025, INE). People who write Arabic need to reach Spanish-speaking public services such as hospitals, municipalities and schools. Most translation systems route Arabic → Spanish through English. This project asks whether that pivot loses information that a direct translation keeps, for example the gender of the person addressed, which Arabic and Spanish both mark and English usually does not.

## Research questions

The full problem statement, questions and hypotheses are in [`doc/research_problem.md`](doc/research_problem.md).

1. **RQ1 – Direct or pivot?** For this user, does direct translation outperform English-pivot translation for MSA → Spanish? Does the answer change in the reverse direction (Spanish → MSA)?
2. **RQ2 – What does the pivot lose?** Are the pivot's errors concentrated in information that English does not mark (gender, number, addressee), rather than spread evenly across error types?
3. **RQ3 – Does the user's variety matter?** On the same sentences and the same Spanish references, does the direct/pivot gap change when the source is Darija instead of MSA?
4. **RQ4 – Can an LLM replace the missing bilingual checker?** How well does an LLM judge agree with an independent bilingual human reviewer (Cohen's kappa)? Is it equally reliable when judging Spanish output and Arabic output?

**Hypotheses H1–H4 were committed before the results.** `doc/research_problem.md` was committed in `8bed033` (2026-12-10 22:44, UTC+3), after the translations were generated but before any BLEU score (`dc38618`, 23:06), judge decision or reviewer decision existed.

## Setup

| Part | Choice |
|---|---|
| Directions | MSA (`arb_Arab`) → Spanish (`spa_Latn`); reverse: Spanish → MSA; hard language: Darija (`ary_Arab`) → Spanish |
| Data | FLORES+ `devtest`, 200 frozen sentences (seed 20261210) |
| Model | `facebook/nllb-200-distilled-600M` (revision `f8d333a`), beam search with 4 beams |
| Routes | Direct: `source → target` · Pivot: `source → eng_Latn → target`, same checkpoint, English intermediate saved |
| Metrics | Corpus BLEU and chrF, paired bootstrap |
| LLM judge | `gemini-3.5-flash-lite`, temperature 0, 3 rounds × 200 items × 3 directions (blind, A/B swapped, reference shown) |
| Calibration | Independent bilingual reviewer, 60 items per direction, Cohen's kappa with bootstrap intervals |
| Error analysis | 10 error categories, labelled blind to the route, frozen and fingerprinted before unblinding |
| Bonus | Council of judges: `gemini-3.8-flash` and `claude-haiku-5-5` added on the reviewer's 60 items per direction · Facts graph: 88 facts in 14 sentences checked in both routes |
| Targeted test | 32 MSA sentences built for RQ2 (8 base sentences × 4 variants: you to a woman, you plural, you to a man, she), same model and routes; checked on the Spanish adjective ending |

## Results

All numbers come from the files in `results/`. Details: Phase 6 in [`contributions/TUANA_HARMANKAYA_2309111029_tia88na.md`](contributions/TUANA_HARMANKAYA_2309111029_tia88na.md), Phase 7 in [`doc/error_analysis.md`](doc/error_analysis.md).

### BLEU and chrF (`results/bleu/`)

| Direction | BLEU direct | BLEU pivot | chrF direct | chrF pivot | chrF difference significant? |
|---|---:|---:|---:|---:|---|
| MSA → Spanish | 19.81 | 20.12 | 49.32 | 49.25 | no (p = 0.90) |
| Spanish → MSA | 12.00 | 13.34 | 46.89 | 48.44 | yes, pivot ahead (p < 0.001) |
| Darija → Spanish | 15.51 | 15.32 | 43.63 | 43.10 | no (p = 0.28) |

### RQ1 – Direct or pivot: no winner

| Direction | Judge round 1 (200) direct : pivot | Reviewer (60) direct : pivot | Errors (60) direct : pivot |
|---|---|---|---|
| MSA → Spanish | 71 : 85 (p = 0.30) | 12 : 17 (p = 0.46) | 43 : 41 |
| Spanish → MSA | 85 : 88 (p = 0.88) | 14 : 14 (p = 1.00) | 71 : 71 |
| Darija → Spanish | 75 : 82 (p = 0.63) | 15 : 15 (p = 1.00) | 81 : 87 |

The two routes are statistically indistinguishable in every direction, for the judge, the reviewer and the error counts. The pivot's chrF lead in Spanish → MSA comes without fewer errors, which points to a metric effect (the references were translated from English) rather than better translations.

### RQ2 – What the pivot loses

- For an Arabic source, the pivot goes wrong in the English step: 85% of its errors in MSA → Spanish and 92% in Darija → Spanish are already in the English. In Spanish → MSA most pivot errors appear in the English → Arabic step instead.
- **On FLORES+, H2 could not be tested.** Only 10 of 600 test sentences carry gender, number or addressee information that English does not mark. Pivot-only errors in this category are 5 of 55, against 2 of 51 for direct-only errors (p = 0.25).
- **On a targeted set, H2 is supported** ([`doc/targeted_test.md`](doc/targeted_test.md)). 32 MSA sentences were built so that only the agreement changes. On the 16 items where English cannot carry the information, the direct route keeps it and the pivot does not in 8 items; the reverse happens in 0 (one-sided sign test, p = 0.004).

| Variant | English carries it | Direct kept | Pivot kept |
|---|---:|---:|---:|
| you, to a woman | 0/8 | 2/8 | 0/8 |
| you, plural | 0/8 | 6/8 | 0/8 |
| you, to a man (control) | 0/8 | 6/8 | 6/8 |
| she (control) | 7/8 | 7/8 | 6/8 |

  - **Number is lost in English.** The pivot turns plural "you" into singular *tú* in all 8 plural items; the direct route keeps the plural in 6.
  - **Gender is lost on both routes, for different reasons.** The pivot loses it in English. The direct route loses it to the model's masculine default: it writes *registrado* for a woman in 5 of 8 items.
  - **The control works.** Where English can say "she", the pivot keeps the feminine as well as the direct route.
  - The set and the hypothesis were committed before the run (`c6b0546`, `06d22ae`, 16:23–16:24 UTC+3; run 16:30). One frame (F7) had a poor Arabic word choice; without it the result is 6 vs 0, p = 0.016.

### RQ3 – Darija as the source

- Both routes are clearly worse with Darija: about twice as many major errors per sentence as with MSA, about 6 chrF points lower, and all negation errors in the study (e.g. "has not changed at all" → "keep changing").
- Within Darija the pivot does slightly better on major errors: the direct route has more of them in 13 sentences, the pivot in 4 (p = 0.049). With six tests this is an indication, not a finding.

### RQ4 – LLM judge vs bilingual reviewer

| Direction | Kappa (judge vs reviewer) | 95% CI | Raw agreement | Kappa where both pick A or B |
|---|---:|---|---:|---:|
| MSA → Spanish | 0.29 | 0.13–0.45 | 50.0% | 0.62 |
| Spanish → MSA | 0.33 | 0.17–0.48 | 51.7% | 0.69 |
| Darija → Spanish | 0.44 | 0.30–0.60 | 58.3% | 0.85 |

- Most disagreements are about whether there is a difference at all: the reviewer often calls a pair a tie, while the judge still picks a side. Where both pick a side, they mostly agree.
- The judge has a clear **position bias**: only 64.5–67% of its decisions survive swapping A and B.
- The judge is not less reliable on Arabic output, so that part of H4 is not supported.
- **Bonus, council of judges:** a stronger model is much less sensitive to order (85–92% position consistency). The majority vote of three judges agrees with the reviewer better than the main judge in every direction (kappa 0.36–0.51).

### Bonus – Facts graph ([`doc/facts_graph.md`](doc/facts_graph.md))

14 sentences (MSA and Darija → Spanish) were written as graphs of who did what to whom, with numbers and negation: 88 facts in total.

- The direct route keeps 84.1% of the facts, the pivot 80.7%. The routes differ on only 11 facts (7 vs 4, p = 0.55), so again neither route wins.
- Numbers (16 of 16) and agents are almost always kept. What is lost are participants, places and attributes.
- All 17 facts the pivot gets wrong are already wrong in its English intermediate.

### Hypotheses

| | Status |
|---|---|
| H1 – direct preferred for MSA → Spanish on meaning | Not supported |
| H2 – pivot loses gender/number/addressee that English does not mark | Not testable on FLORES+ (too few cases); **supported on the targeted set** (8 vs 0, p = 0.004) |
| H3 – both routes worse with Darija; pivot hurt less | First part supported, second part partly |
| H4 – judge weaker on Arabic output; position bias | Position bias supported, Arabic part not |

## Repository layout

```
data/
├── targeted_test_set.csv   targeted gender/number test (32 sentences, committed before the run)
├── raw/                    FLORES+ files as downloaded
├── processed/              dev and devtest aligned by sentence id
├── dataset_stats.csv
├── test_manifest.csv       frozen test set (200 sentences)
├── evaluation_subset.csv   60 items per direction for judge + reviewer
└── freeze_meta.json        seed, date, SHA-256 of the test manifest
notebooks/
├── 02_dataset_preparation.ipynb
├── 03_translation_direct_pivot.ipynb
├── 04_bleu_evaluation.ipynb
├── 05a_ab_mapping_and_reviewer_sheets.ipynb
├── 05b_llm_judge.ipynb
├── 05c_council_judges.ipynb          bonus: two extra judges
├── 05e_council_vs_reviewer.ipynb     bonus: each judge and the council vs the reviewer
├── 06_human_calibration_kappa.ipynb
├── 07_error_analysis.ipynb
├── 08_facts_graph.ipynb              bonus: facts graph
└── 09_targeted_gender_number_test.ipynb   RQ2: targeted gender/number test
results/
├── run_config.json         model, decoding, versions, run date
├── translations/           direct and pivot outputs, English intermediates, record table
├── bleu/                   BLEU, chrF, bootstrap, sentence scores, chart
├── judge/                  judge rounds, kappa, disagreements, RQ1, A/B mapping
│   └── council/            bonus: council of judges
├── human_review/           reviewer sheets and decisions
├── error_analysis/         error labels, pivot error origin, RQ2/RQ3 tables, figures
├── facts_graph/            bonus: fact annotation, summary tables, figure
└── targeted_test/          RQ2: targeted test translations, checks and results
doc/
├── research_problem.md     problem, questions and hypotheses (before the results)
├── error_analysis.md       Phase 7 write-up
├── facts_graph.md          bonus: facts graph write-up
└── targeted_test.md        RQ2: targeted test design, hypothesis and results
contributions/              one file per team member
problems_log.md             problems we hit and how we dealt with them
```

## Frozen test set

`data/test_manifest.csv` · SHA-256 `104dfeee8ae3779f59ee577cd6db8136f8472c0421f41d37e586d28a1c772ad8` · frozen 2026-12-10 18:18 UTC, before any model output was produced.

## Team

| Role | Member | Phases |
|---|---|---|
| Person A | [Ece Mina Örenler](contributions/ECE_MINA_ORENLER_220901539_eceorenler.md) | Setup and coordination; Phases 1–5a; targeted gender/number test |
| Person B | [Zehra Özcan](contributions/ZEHRA_OZCAN_2309011051_zehraoz36.md) | Phase 5b LLM judge; bonus council of judges |
| Person C | [Tuana Harmankaya](contributions/TUANA_HARMANKAYA_2309111029_tia88na.md) | Phase 6 human calibration and kappa |
| Person D | [Yunus Emre Demirel](contributions/YUNUS_EMRE_DEMIREL_210911053_iondris.md) | Phase 7 error analysis; Darija as a hard language |
| Person E | [Begüm Ziyade](contributions/BEGUM_ZIYADE_220901561_bgmzyd.md) | README and final integration; bonus facts graph; presentation |

## Progress

- [x] Phase 2 – Dataset preparation
- [x] Phase 3 – Direct and pivot translation
- [x] Phase 4 – BLEU evaluation
- [x] Phase 5 – LLM judge (5a: blind A/B mapping and reviewer sheets · 5b: 3 rounds × 3 directions × 200 items)
- [x] Phase 6 – Human calibration (Cohen's kappa)
- [x] Phase 7 – Error analysis
- [x] Phase 8 – Bonus experiments: reverse direction (Spanish → MSA), council of judges (5c, 5e), facts graph (08), Darija as a hard language (Phase 7). Not attempted: Jev as a judge (paid access only), subtitle translation, training our own model, cross-group test.
- [x] Phase 9 – Targeted gender/number test for RQ2 (09)
- [ ] Presentation
