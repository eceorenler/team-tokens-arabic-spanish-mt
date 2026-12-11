# Yunus Emre Demirel

- Student ID: 210911053
- GitHub: [@iondris](https://github.com/iondris)
- Repository: [eceorenler/team-tokens-arabic-spanish-mt](https://github.com/eceorenler/team-tokens-arabic-spanish-mt)
- Role: Person D - Phase 7, error analysis (project-plan tasks 34-37) and Darija as a hard language

## Summary

I delivered Phase 7: the error analysis of the direct and the English-pivot translations in all three directions.

**What was annotated**

| Set | Items | Translations |
|---|---:|---:|
| Reviewer's evaluation items | 180 | 360 |
| Darija items in their MSA version | 60 | 120 |
| RQ2 scan of all test sentences | 600 | — |

Every translation was labelled with the ten error categories of task 34. Labels were given on A/B only. They were frozen and pushed with a SHA-256 fingerprint before the A/B mapping was applied.

**Main findings**

- **No route wins on errors.** The direct and pivot routes make the same number of errors in MSA -> Spanish and Spanish -> MSA. In Darija the pivot makes fewer major errors.
- **For Arabic sources, the English step is the bottleneck.** 85% (MSA) and 92% (Darija) of the pivot's errors are already in its English intermediate. In the reverse direction, most pivot errors appear in the English -> Arabic step.
- **H2 is not supported.** FLORES+ hardly contains the gender and addressee information the hypothesis is about: only 10 of 600 sentences.
- **Darija is clearly harder than MSA on the same sentences.** In five Darija sentences both routes flip the polarity (four lose the negation, one adds it), against none with the MSA source.

## Overview of my contributions

| # | Contribution | Evidence |
|---|---|---|
| 1 | Blind error labels (10 categories, severity, span) for 480 translations, and the RQ2 gender/number/address scan of 600 sentence pairs, frozen with a fingerprint before unblinding | `results/error_analysis/error_labels_blind.csv`, `rq2_scan_blind.csv`, `labels_fingerprint.json` (`6d6c9ae`) |
| 2 | Origin of every pivot error: English step (1) or second step (2); English-intermediate check for the RQ2 items | `pivot_error_origin.csv`, `rq2_english_check.csv` (`a2d6639`) |
| 3 | Notebook: fingerprint checks, unblinding, error categories, direct vs pivot, H2, RQ2, RQ3, Darija facts, BLEU review, reverse direction, presentation candidates, two figures | `notebooks/07_error_analysis.ipynb` (`9607586`), `results/error_analysis/` (`a2d6639`) |
| 4 | Error analysis document: results, hypotheses status H1-H4, limitations (task 37) | `doc/error_analysis.md` (`0e0b252`) |
| 5 | Six presentation examples (task 36) | `results/error_analysis/presentation_examples.md` (`0e0b252`) |
| 6 | Phase 7 problems | `problems_log.md` (`a4de71c`) |

## 1. Error categories (task 34)

Errors in the reviewer's 60 items per direction:

| Direction | Direct errors | Pivot errors | Major (direct / pivot) | Error-free (direct / pivot) |
|---|---:|---:|---|---|
| MSA -> Spanish | 43 | 41 | 14 / 15 | 27 / 33 |
| Spanish -> MSA | 71 | 71 | 29 / 28 | 20 / 21 |
| Darija -> Spanish | 81 | 87 | 40 / 31 | 13 / 13 |

- Meaning shifts are 57-69% of all errors.
- Negation errors appear only with Darija input.

## 2. Direct vs pivot (task 35)

- **Paired sign tests:** no difference in MSA -> Spanish or Spanish -> MSA. In Darija the direct route has more major errors in 13 sentences and the pivot in 4 (p = 0.049).
- **Origin of pivot errors (step 1 / step 2 / unclear):**

  | Direction | Step 1 | Step 2 | Unclear |
  |---|---:|---:|---:|
  | MSA -> Spanish | 77 | 13 | 1 |
  | Darija -> Spanish | 80 | 4 | 3 |
  | Spanish -> MSA | 24 | 37 | 10 |

- **H2:** gender/number/address errors make up 5 of 55 pivot-only errors, against 2 of 51 direct-only errors (Fisher one-sided p = 0.25). Only one of the five is caused by the English step. The RQ2 scan finds such information in only 10 of 600 sentences, and the two routes keep it almost equally often (6 vs 5 items).

## 3. Darija vs MSA (RQ3) and Darija as a hard language

On the same 60 sentences, Darija input raises major errors per sentence:
- direct: from 0.37 to 0.67 (p = 0.001);
- pivot: from 0.27 to 0.52 (p = 0.049).

Sentence chrF drops by about six points in both routes.

The hard-language section shows:
- the pivot's English step breaking down (chrF 52.9 vs 63.8);
- polarity flipped in five Darija sentences: four lose the negation, one adds it;
- the language tag alone changing the direct output for identical MSA/Darija text;
- a language check that cannot see Darija;
- a reviewer and a judge who were much less sure (14 and 22 `review` answers).

## 4. Reverse direction and BLEU (task 36)

**Reverse direction.** In Spanish -> MSA the pivot leads on chrF (+1.28 per sentence) with exactly as many errors as the direct route (71 vs 71). This is consistent with a metric effect rather than a quality difference. A correlation test against the closeness of the pivot's English to the FLORES English does not isolate the English-reference explanation: rho 0.12, against 0.17 in the control directions.

**BLEU.** Among the 39 BLEU candidates inside the reviewer's items:
- in 12 the reviewer and the judge both prefer the route BLEU ranks lower;
- in 5 BLEU shows a gap of 20 or more points on a pair the reviewer calls a tie.

The clearest case is Darija 654: BLEU puts the direct translation, which drops one of the two verbs, 33 points ahead.

## 5. Limitations

- Each translation was labelled once; agreement between annotators was not measured.
- 60 items per direction; p-values close to 0.05 are indications only.
- FLORES+ contains almost no sentences with the gender or addressee information of the user scenario.
- Pivot error origins rely on reading the English intermediate; 14 of 249 stayed `unclear`.

## Commit evidence

Repository [eceorenler/team-tokens-arabic-spanish-mt](https://github.com/eceorenler/team-tokens-arabic-spanish-mt), branch `main`:

- [`6d6c9ae`](https://github.com/eceorenler/team-tokens-arabic-spanish-mt/commit/6d6c9ae) (2026-12-12) - blind error labels and fingerprint (before unblinding)
- [`a2d6639`](https://github.com/eceorenler/team-tokens-arabic-spanish-mt/commit/a2d6639) (2026-12-12) - pivot error origin, RQ2 English check and error analysis results
- [`9607586`](https://github.com/eceorenler/team-tokens-arabic-spanish-mt/commit/9607586) (2026-12-12) - executed error analysis notebook
- [`0e0b252`](https://github.com/eceorenler/team-tokens-arabic-spanish-mt/commit/0e0b252) (2026-12-12) - error analysis doc and presentation examples
- [`a4de71c`](https://github.com/eceorenler/team-tokens-arabic-spanish-mt/commit/a4de71c) (2026-12-12) - Phase 7 problems log
