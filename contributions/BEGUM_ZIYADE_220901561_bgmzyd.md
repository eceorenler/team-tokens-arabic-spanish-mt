# Begüm Ziyade

- Student ID: 220901561
- GitHub: [@bgmzyd](https://github.com/bgmzyd)
- Repository: [eceorenler/team-tokens-arabic-spanish-mt](https://github.com/eceorenler/team-tokens-arabic-spanish-mt)
- Role: Person E – final integration: README, results summary and presentation

## Summary

I brought the results of Phases 2–8 together in one place, so that someone opening the repository sees the question, the answer and where each number comes from without reading every notebook. I rewrote the README after Phase 7 and the bonus experiments were committed: the four research questions, a results summary for each of them, the status of the four hypotheses, the full repository layout and the team. I also checked the remaining work against the team's "missing items" lists.

The main message of the summary is that **neither route wins**: direct and English-pivot translation are statistically indistinguishable in all three directions on BLEU, the LLM judge, the bilingual reviewer and the error counts. The pivot's only metric lead (chrF in Spanish → MSA) comes without fewer errors.

## Overview of my contributions

| # | Contribution | Evidence |
|---|---|---|
| 1 | Research questions in the README aligned with `doc/research_problem.md` (four instead of two) | `README.md` (`338e2ba`) |
| 2 | Results summary: BLEU and chrF table, RQ1–RQ4 with the key numbers, hypothesis status table | `README.md` (`338e2ba`), section *Results* |
| 3 | Note on when the hypotheses were committed, checked against the git history: after the translations, before any BLEU, judge or reviewer result | `README.md` (`338e2ba`); commits `8bed033`, `dc38618` |
| 4 | Repository layout updated with the bonus notebooks (05c, 05e), `results/error_analysis/`, `results/judge/council/`, `results/human_review/`, `doc/error_analysis.md` and `contributions/` | `README.md` (`338e2ba`), section *Repository layout* |
| 5 | Team table with roles and links to every contribution file | `README.md` (`338e2ba`), section *Team* |
| 6 | Progress list closed for Phases 6–8; open items (reviewer check of the presentation examples, presentation) listed | `README.md` (`338e2ba`), section *Progress* |
| 7 | Model commit hash added to the run record (it was null since Phase 3) | `results/run_config.json`, `results/translations/record_table.csv`, `problems_log.md` |
| 8 | Checked the request to rename the filled reviewer sheets; kept the names because notebook 06 and the SHA-256 record depend on them, and logged the decision | `problems_log.md` |
| 9 | Presentation (3 minutes): slides and speaker notes | in progress |

## 1. How the summary was built

Every number in the README was taken from the committed result files, not from memory or from the notebooks' printed output:

| README part | Source |
|---|---|
| BLEU and chrF, significance | `results/bleu/bleu_results.csv`, `results/bleu/bleu_bootstrap.csv` |
| RQ1 route counts | `results/judge/rq1_route_results.csv`, `results/error_analysis/route_comparison.csv` (via `doc/error_analysis.md` §3.1) |
| RQ2 and RQ3 | `doc/error_analysis.md` §3–4 |
| RQ4 kappa and position bias | `results/judge/kappa_results.csv`, `results/judge/judge_summary.csv` |
| Council bonus | `results/judge/council/council_summary.csv`, `council_vs_reviewer_kappa.csv` |
| Hypothesis status | `doc/error_analysis.md` §9 |

## 2. A correction made while writing

The hypotheses are sometimes described as committed "before any result existed". The git history shows that `doc/research_problem.md` (`8bed033`, 2026-12-10 22:44 UTC+3) was committed after the translations (`95ecfb1`, 22:11) but before the first BLEU score (`dc38618`, 23:06) and before any judge or reviewer decision. The README states it in this exact form.

## Commit evidence

Repository [eceorenler/team-tokens-arabic-spanish-mt](https://github.com/eceorenler/team-tokens-arabic-spanish-mt), branch `main`:

- [`338e2ba`](https://github.com/eceorenler/team-tokens-arabic-spanish-mt/commit/338e2ba) (2026-12-12) - Update README and add contribution file
