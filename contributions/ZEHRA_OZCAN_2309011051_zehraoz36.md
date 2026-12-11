# Zehra Özcan

- Student ID: 2309011051
- GitHub: [@zehraoz36](https://github.com/zehraoz36)
- Repository: [eceorenler/team-tokens-arabic-spanish-mt](https://github.com/eceorenler/team-tokens-arabic-spanish-mt)
- Role: Person B – Phase 5b, LLM judge

## Summary

I ran the LLM judge for all three directions (Arabic → Spanish, Spanish → Arabic, Darija → Spanish). For each direction the judge compared the direct and the English-pivot translation of the same 200 frozen FLORES+ sentences in three rounds, without knowing which translation came from which route: 3 directions × 3 rounds × 200 sentences = **1,800 judgments**, all with one model, no failed items. The main finding is that the judge has a **position bias**: when A and B swap places, about one third of its decisions change, and it prefers whichever translation is shown first.

## Overview of my contributions

| # | Contribution | Evidence |
|---|---|---|
| 1 | Judge notebook: prompt, three rounds, retry and resume, summary | `notebooks/05b_llm_judge.ipynb` (`4faab9c`) |
| 2 | Pilot run (5 items per direction) to check the prompt and output format | `results/judge/<direction>/round*_pilot.csv` |
| 3 | Full run: 1,800 judgments with decision, reason and listed source facts | `results/judge/<direction>/round1–3.csv` (`1c4ea83`) |
| 4 | Position consistency, round 3 conflicts and items flagged for human review | `decisions_all_rounds.csv`, `flagged_for_review.csv`, `judge_summary.csv` |
| 5 | Run record: model, temperature, start and end time, prompt hash | `results/judge/judge_config.json`, `judge_prompt.txt` |
| 6 | Problems and how they were handled | `problems_log.md`, Phase 5b rows |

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

## 4. Problems and how they were handled

| Problem | What I did |
|---|---|
| `gemini-2.5-flash` returned 404 (no longer available to new users) | Switched to `gemini-3.5-flash-lite`, the model suggested in the error message. The pilot and the full run use the same model. |
| 503 (high demand) and 429 (15 requests per minute) errors on the free tier | Retry with growing waits. Each result is saved immediately, so a stopped run continues where it left off. |
| Free tier limit of 500 requests per day stopped the run during Arabic → Spanish round 2 | Enabled the paid tier with prepaid credit (auto-reload off). Same key and model; the run resumed from the saved files and finished the same day. |
| A wrong model name would retry for minutes before failing | The notebook now stops at once on model or key errors (404, 401, 403). |
| Failed requests were first saved as done and then skipped | Fixed: failed items are tried again on the next run. Final run has 0 failed items. |
| The setup cell output still shows `model: gemini-2.5-flash` (printed before the change) | The model used is recorded in every result row and in `judge_config.json`. |

## 5. Limitations

- One judge model from one company. A second judge from a different company (council of judges) is planned as a bonus.
- `flash-lite` is a small, fast model; a larger judge might be more consistent.
- Temperature 0 does not make the API fully deterministic; running the same prompt again may give a different answer for a few items.
- The judge may share the weaknesses of the systems it judges, for example in Darija.

## Commit evidence

Repository [eceorenler/team-tokens-arabic-spanish-mt](https://github.com/eceorenler/team-tokens-arabic-spanish-mt), branch `main`:

- [`1c4ea83`](https://github.com/eceorenler/team-tokens-arabic-spanish-mt/commit/1c4ea83) (2026-12-11) – LLM judge results: 3 directions × 3 rounds (`results/judge/`)
- [`4faab9c`](https://github.com/eceorenler/team-tokens-arabic-spanish-mt/commit/4faab9c) (2026-12-11) – executed LLM judge notebook (`notebooks/05b_llm_judge.ipynb`)
