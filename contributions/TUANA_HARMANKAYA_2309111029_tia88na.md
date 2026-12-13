# Tuana Harmankaya

- Student ID: 2309111029
- GitHub: [@tia88na](https://github.com/tia88na)
- Repository: [eceorenler/team-tokens-arabic-spanish-mt](https://github.com/eceorenler/team-tokens-arabic-spanish-mt)
- Role: Person C - Phase 6, human calibration and Cohen's kappa

## Summary

I calibrated the LLM judge against the independent bilingual reviewer. For each of the
three directions I compared the judge's round 1 decisions with the reviewer's decisions
on the same 60 items, computed Cohen's kappa with bootstrap confidence intervals, read
all 84 disagreements one by one, and then unblinded the A/B mapping to answer RQ1. The
main finding is that **neither route wins**: direct and pivot are statistically
indistinguishable in all three directions, for the judge and for the reviewer alike.

## Overview of my contributions

| # | Contribution | Evidence |
|---|---|---|
| 1 | Read the reviewer's three sheets into one table; reported completeness (180 rows, 0 blank, 0 unreadable) | `results/human_review/reviewer_decisions.csv`, `reviewer_completeness.csv` |
| 2 | Recorded the SHA-256 of each sheet as received | `results/human_review/reviewer_files_meta.csv` |
| 3 | Checked that the reviewed items are exactly the 60 planned per direction and all appear in the judge's round 1 | `notebooks/06_human_calibration_kappa.ipynb` |
| 4 | Cohen's kappa per direction with 2000-sample bootstrap intervals and two sensitivity analyses | `results/judge/kappa_results.csv` |
| 5 | Read all 84 disagreements and gave each a cause | `results/judge/disagreement_review.xlsx`, `disagreements.csv`, `disagreement_causes.csv` |
| 6 | Verified the sealed A/B mapping against the fingerprint, unblinded it and answered RQ1 | `results/judge/HIDDEN_ab_mapping.json`, `rq1_route_results.csv` |
| 7 | Added the judge and kappa runs to the record table | `results/translations/record_table.csv` |
| 8 | Phase 6 problems | `problems_log.md` |

## 1. Agreement between the judge and the reviewer

| Direction | n | Kappa | 95% CI | Raw agreement |
|---|---:|---:|---|---:|
| Arabic -> Spanish | 60 | 0.293 | 0.125 - 0.446 | 50.0% |
| Spanish -> Arabic | 60 | 0.328 | 0.172 - 0.479 | 51.7% |
| Darija -> Spanish | 60 | 0.442 | 0.295 - 0.602 | 58.3% |

All three intervals overlap, so the directions cannot be ranked. Hypothesis H4 expected
the judge to agree less on Arabic output; it does not - Spanish -> Arabic is in fact
marginally higher than Arabic -> Spanish.

**Where the disagreement comes from.** Dropping the `review` items barely changes the
kappa (0.299 / 0.363 / 0.522), but on items where both sides actually pick a side it
rises to 0.620 / 0.690 / 0.851. The judge and the reviewer do not disagree about which
translation is better; they disagree about whether there is a difference at all. The
reviewer called 30 of 60 items a tie in Arabic -> Spanish, the judge only 36 of 200.

## 2. Reading the 84 disagreements

Every disagreement was read with the source sentence, both translations and the
reference side by side, together with the judge's own stated reason, and given one
cause:

- **judge wrong** - the reviewer's verdict is the defensible one; the judge put fluency
  before meaning or missed a content error.
- **reviewer slip** - the judge's verdict is the defensible one; the reviewer missed a
  visible error such as a corrupted name.
- **reviewer looked at something else** - both translations are poor, so the reviewer
  answered `review` while the judge still chose the less bad one.
- **A and B nearly identical** - the two translations differ in wording only; the
  reviewer's `tie` is reasonable and the judge's choice is arbitrary.

| Cause | Items |
|---|---:|
| A and B nearly identical | 50 |
| Judge wrong | 15 |
| Reviewer looked at something else | 11 |
| Reviewer slip | 8 |

- **50 are not real disagreements**: the two translations differ in wording only, the
  reviewer called it a tie and the judge still picked a side.
- **The judge's real errors follow a pattern**: it puts fluency before meaning, against
  its own prompt, and misses visible content errors - "secularism" for Tibetan Buddhism,
  "meningitis" for encephalitis, "laxatives" for suits, an onion named as a fish species.
- **Darija is different**: in 9 of its disagreements both translations are broken, so the
  reviewer answered `review` while the judge still chose between them. Two of them
  (374, 1005) lose the negation in both routes - material for RQ2.
- A coding artefact: `review` against `tie` counts as a disagreement although neither
  side picks a winner.

## 3. RQ1: direct or pivot?

The mapping was verified against the fingerprint recorded in Phase 5a
(`c17c69ed...a441b`, exact match) before it was opened, so the blinding held throughout.
The assignment was balanced (101/99, 109/91, 96/104).

| Direction | Verdict by | direct | pivot | pivot share | p |
|---|---|---:|---:|---:|---:|
| arb-spa | judge round 1 | 71 | 85 | 54.5% | 0.298 |
| arb-spa | reviewer | 12 | 17 | 58.6% | 0.458 |
| spa-arb | judge round 1 | 85 | 88 | 50.9% | 0.879 |
| spa-arb | reviewer | 14 | 14 | 50.0% | 1.000 |
| ary-spa | judge round 1 | 75 | 82 | 52.2% | 0.632 |
| ary-spa | reviewer | 15 | 15 | 50.0% | 1.000 |

No significant difference anywhere. **H1 is not supported**: direct translation is not
preferred over the pivot on meaning-based evaluation.

**The reverse direction is the interesting case.** On BLEU and chrF the pivot was clearly
ahead for Spanish -> Arabic (chrF 46.89 vs 48.44, p < 0.001), but on the same sentences
the judge splits 85-88 and the reviewer 14-14. The metric advantage does not survive
meaning-based evaluation, which supports the limitation stated before the results: the
FLORES+ references were themselves translated from English, so they favour the English
pivot route on reference-based metrics.

## 4. Limitations of this phase

- 60 items per direction; the bootstrap intervals are wide and all overlap.
- One reviewer judged all three directions (confirmed with the reviewer), so the three
  kappa values are comparable, but they rest on a single person's judgement.
- The reviewer left no comments, so the reasons behind their decisions are reconstructed
  from the translations rather than stated.
- Kappa is computed against the judge's round 1 only. The judge's position inconsistency
  (64.5-67%) is not propagated into the kappa.

## Commit evidence

- `8a68c7a` - Phase 6: human calibration, Cohen's kappa and disagreement analysis
- `43a66a1` - Add executed human calibration notebook (06)
- `986f217` - Add Phase 6 problems to log
- `3fdf3fd` - Add the A/B mapping, verified against the fingerprint
- `3c60a43` - Add RQ1 route results (direct vs pivot, judge and reviewer)
- `3c42d7f` - Add judge and kappa runs to the record table
- `b99e8e5` - Update notebook 06: kappa, disagreement causes, RQ1 unblinding
- `50afb33` - Tidy notebook 06: remove helper cells, document the cause categories
