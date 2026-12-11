# Zehra Özcan

- Student ID: 2309011051
- GitHub: [@zehraoz36](https://github.com/zehraoz36)
- Repository: [eceorenler/team-tokens-arabic-spanish-mt](https://github.com/eceorenler/team-tokens-arabic-spanish-mt)
- Role: Person B – Phase 5b, LLM judge, and Phase 5c bonus, council of judges

## Summary

I ran the LLM judge for all three directions (Arabic → Spanish, Spanish → Arabic, Darija → Spanish). For each direction the judge compared the direct and the English-pivot translation of the same 200 frozen FLORES+ sentences in three rounds, without knowing which translation came from which route: 3 directions × 3 rounds × 200 sentences = **1,800 judgments**, all with one model, no failed items. The main finding is that the judge has a **position bias**: when A and B swap places, about one third of its decisions change, and it prefers whichever translation is shown first.

For the bonus I added two more judges, from two companies (Google and Anthropic), on the 60 items per direction that the bilingual reviewer also judges. A larger model is much less sensitive to the order of A and B (85–92% position consistency against 65–75% for the main judge), and the judges agree only moderately with each other (Cohen's kappa 0.41–0.74), least of all on Darija. The council (majority of the three) agrees with the bilingual reviewer more than the main judge in all three directions (kappa 0.36–0.51 against 0.29–0.44).

## Overview of my contributions

| # | Contribution | Evidence |
|---|---|---|
| 1 | Judge notebook: prompt, three rounds, retry and resume, summary | `notebooks/05b_llm_judge.ipynb` (`4faab9c`) |
| 2 | Pilot run (5 items per direction) to check the prompt and output format | `results/judge/<direction>/round*_pilot.csv` |
| 3 | Full run: 1,800 judgments with decision, reason and listed source facts | `results/judge/<direction>/round1–3.csv` (`1c4ea83`) |
| 4 | Position consistency, round 3 conflicts and items flagged for human review | `decisions_all_rounds.csv`, `flagged_for_review.csv`, `judge_summary.csv` |
| 5 | Run record: model, temperature, start and end time, prompt hash | `results/judge/judge_config.json`, `judge_prompt.txt` |
| 6 | Problems and how they were handled | `problems_log.md`, Phase 5b and 5c rows |
| 7 | Bonus: council of judges notebook (3 judges, 2 companies) | `notebooks/05c_council_judges.ipynb` (`f475f70`) |
| 8 | Bonus: extra judges' decisions, council decision, inter-judge kappa | `results/judge/council/` (`b2f1ee9`) |
| 9 | README: progress list and repository layout | `README.md` (`f55d5f7`) |
| 10 | Bonus: each judge and the council against the bilingual reviewer (kappa with bootstrap intervals) | `notebooks/05e_council_vs_reviewer.ipynb`, `results/judge/council/council_vs_reviewer_kappa.csv` |
| 11 | Record table rows for the council runs (P5c) | `results/translations/record_table.csv` |

## 1. Setup

| Part | Choice |
|---|---|
| Judge model | `gemini-3.5-flash-lite` (Google Gemini API), temperature 0 |
| Input | `results/judge/judge_items_<direction>.csv`: source, translation A, translation B, reference |
| Blinding | The judge sees only A and B. The A/B mapping file was not used. |
| Output format | JSON: `facts`, `decision` (A / B / tie / review), `reason` |
| Requests | Every request is separate (no shared session) |

**Prompt criteria** (from the lecture slide): list the participants, actions and details in the source (numbers, dates, names, negation, who did what to whom); check each translation against them; check the target language, gender, number and form of address; decide on meaning first, then fluency. `review` when the judge is not confident, for example when the source can mean two things.

## 2. The three rounds

| Round | The judge sees | Purpose |
|---|---|---|
| 1 | source, A, B | blind judgment |
| 2 | source, B shown as "A", A shown as "B" | position bias check; answers are mapped back to the original labels |
| 3 | source, A, B and the human reference | decisions that change from round 1 are flagged for human review |

An item is **flagged for human review** if rounds 1 and 2 disagree, if round 3 disagrees with round 1, or if the judge said `review` in any round.

## 3. Results

| Direction | Items | Position consistency (R1 = R2) | R3 differs from R1 | Flagged |
|---|---:|---:|---:|---:|
| Arabic → Spanish | 200 | 64.5% | 31.5% | 100 |
| Spanish → Arabic | 200 | 67.0% | 25.0% | 89 |
| Darija → Spanish | 200 | 67.0% | 28.0% | 101 |

**Position bias.** The judge picks the translation shown first more often in both rounds:

| Direction | Round 1: first / second shown | Round 2: first / second shown |
|---|---|---|
| Arabic → Spanish | 98 / 58 | 87 / 75 |
| Spanish → Arabic | 105 / 68 | 104 / 73 |
| Darija → Spanish | 95 / 62 | 91 / 70 |

**Darija.** The judge says `review` much more often for Darija sources (22 in round 1, against 8 for MSA and 2 for Spanish), so it is less confident when the source is a dialect.

What these results mean for the project:

- A single blind round is not reliable: about one third of the decisions depend on the order of A and B.
- Showing the reference changes 25–31% of the decisions, so the judge alone should not decide which route is better.
- About half of the items are flagged, which is why the calibration against the bilingual reviewer (Phase 6, Cohen's kappa) is necessary.

Which route (direct or pivot) wins is not known yet: the A/B mapping stays hidden until the reviewer's decisions are recorded (Phase 6).

## 4. Bonus: council of judges (Phase 5c)

| Part | Choice |
|---|---|
| Judges | `gemini-3.5-flash-lite` (main judge, results reused from 5b), `gemini-3.8-flash` (Google, larger model), `claude-haiku-5-5` (Anthropic) |
| Items | The 60 evaluation items per direction that the bilingual reviewer also judges |
| Rounds | Round 1 (blind) and round 2 (A and B swapped), same prompt as 5b (SHA-256 checked) |
| Council decision | Majority of the three round 1 decisions; no majority → `review` |
| Requests | 2 new judges × 3 directions × 2 rounds × 60 = 720 |

**Position consistency (round 1 = round 2), 60 items:**

| Direction | flash-lite (main) | gemini-3.8-flash | claude-haiku-5-5 |
|---|---:|---:|---:|
| Arabic → Spanish | 75.0% | 91.7% | 76.7% |
| Spanish → Arabic | 70.0% | 91.7% | 78.3% |
| Darija → Spanish | 65.0% | 85.0% | 75.0% |

**Agreement between judges (round 1), Cohen's kappa:**

| Direction | flash-lite vs 3.8-flash | flash-lite vs Claude | 3.8-flash vs Claude |
|---|---:|---:|---:|
| Arabic → Spanish | 0.587 | 0.487 | 0.549 |
| Spanish → Arabic | 0.740 | 0.533 | 0.508 |
| Darija → Spanish | 0.445 | 0.433 | 0.414 |

What this shows:

- The larger Gemini model is far less affected by the order of A and B. Part of the position bias in 5b comes from using a small judge.
- The judges agree only moderately (kappa 0.41–0.74), so the choice of judge changes the result. One judge alone is not enough.
- The highest agreement (0.740) is between the two Google models, on Spanish → Arabic; in the other directions the pairs are close. This fits the instructor's warning that judges from the same company can be too similar.
- Agreement is lowest on Darija in every pair: the judges disagree most when the source is a dialect.
**Agreement with the bilingual reviewer (round 1), Cohen's kappa, 60 items, 95% bootstrap interval:**

| Direction | flash-lite (main) | gemini-3.8-flash | claude-haiku-5-5 | Council |
|---|---:|---:|---:|---:|
| Arabic → Spanish | 0.293 (0.13–0.46) | 0.298 (0.12–0.47) | **0.416** (0.25–0.58) | 0.356 (0.18–0.53) |
| Spanish → Arabic | 0.328 (0.17–0.48) | 0.370 (0.22–0.53) | **0.432** (0.27–0.59) | 0.395 (0.24–0.55) |
| Darija → Spanish | 0.442 (0.29–0.60) | 0.395 (0.24–0.55) | 0.419 (0.28–0.56) | **0.509** (0.36–0.66) |

The main judge's values are the same as in Phase 6 (`results/judge/kappa_results.csv`), which checks the calculation.

- The council agrees with the reviewer more than the main judge in all three directions.
- Alone, the Anthropic judge is the closest to the reviewer on MSA; on Darija the council is.
- `gemini-3.8-flash` is the most consistent judge (position consistency 85–92%) but is not closer to the reviewer: consistent is not the same as right.
- With 60 items per direction the intervals overlap widely, so these differences are a tendency, not a proven ranking.

## 5. Problems and how they were handled

| Problem | What I did |
|---|---|
| `gemini-2.5-flash` returned 404 (no longer available to new users) | Switched to `gemini-3.5-flash-lite`, the model suggested in the error message. The pilot and the full run use the same model. |
| 503 (high demand) and 429 (15 requests per minute) errors on the free tier | Retry with growing waits. Each result is saved immediately, so a stopped run continues where it left off. |
| Free tier limit of 500 requests per day stopped the run during Arabic → Spanish round 2 | Enabled the paid tier with prepaid credit (auto-reload off). Same key and model; the run resumed from the saved files and finished the same day. |
| A wrong model name would retry for minutes before failing | The notebook now stops at once on model or key errors (404, 401, 403). |
| Failed requests were first saved as done and then skipped | Fixed: failed items are tried again on the next run. Final run has 0 failed items. |
| The setup cell output still shows `model: gemini-2.5-flash` (printed before the change) | The model used is recorded in every result row and in `judge_config.json`. |
| 5c: the current Anthropic SDK rejects the `temperature` argument | The call falls back to the default temperature for Claude; the Gemini judges use temperature 0. |
| 5c: 18 of 360 Claude answers could not be parsed (cut off or empty), because the model's internal reasoning used up the 800-token limit | Raised the limit to 4,000 tokens and re-ran only those 18 items. Final run: 0 parse errors. |

## 6. Limitations

- The main judge (`flash-lite`) is a small model; the council shows that a larger judge is much more consistent.
- The council has two companies, not three: no OpenAI judge was used.
- The council and the extra judges cover only the 60 evaluation items per direction, not all 200.
- Claude runs at its default temperature, the Gemini judges at 0.
- Temperature 0 does not make the API fully deterministic: in a test, `gemini-3.8-flash` gave two different answers to the same item.
- The judge may share the weaknesses of the systems it judges, for example in Darija.

## Commit evidence

Repository [eceorenler/team-tokens-arabic-spanish-mt](https://github.com/eceorenler/team-tokens-arabic-spanish-mt), branch `main`:

- [`1c4ea83`](https://github.com/eceorenler/team-tokens-arabic-spanish-mt/commit/1c4ea83) (2026-12-11) – LLM judge results: 3 directions × 3 rounds (`results/judge/`)
- [`4faab9c`](https://github.com/eceorenler/team-tokens-arabic-spanish-mt/commit/4faab9c) (2026-12-11) – executed LLM judge notebook (`notebooks/05b_llm_judge.ipynb`)
- [`a9d3419`](https://github.com/eceorenler/team-tokens-arabic-spanish-mt/commit/a9d3419) (2026-12-11) – Phase 5b problems added to `problems_log.md`
- [`f55d5f7`](https://github.com/eceorenler/team-tokens-arabic-spanish-mt/commit/f55d5f7) (2026-12-11) – README: progress list and repository layout
- [`b2f1ee9`](https://github.com/eceorenler/team-tokens-arabic-spanish-mt/commit/b2f1ee9) (2026-12-12) – bonus: council of judges results (`results/judge/council/`)
- [`f475f70`](https://github.com/eceorenler/team-tokens-arabic-spanish-mt/commit/f475f70) (2026-12-12) – executed council of judges notebook (`notebooks/05c_council_judges.ipynb`)
- [`42ac6b3`](https://github.com/eceorenler/team-tokens-arabic-spanish-mt/commit/42ac6b3) (2026-12-12) – Phase 5c problems added to `problems_log.md`
