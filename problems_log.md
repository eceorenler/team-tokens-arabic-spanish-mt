# Problems log

Problems we hit during the project and how we dealt with them. Add a row as soon as something happens.

| Date | Phase | Problem | What we did | Effect |
|---|---|---|---|---|
| 2026-12-10 | Planning | If both directions use the same sentences, the reviewer would already know the reference when judging the reverse direction. | Each direction gets its own 60-item slice of the frozen test set; the slices do not overlap. | Calibration is independent in each direction. |
| 2026-12-10 | Planning | FLORES+ references were translated from English, which may favour the English pivot route. | Recorded as a limitation. | To be discussed in the presentation. |
| 2026-12-10 | Phase 2 | In 4 of the 200 frozen sentences the Darija text is identical to the MSA text. | Kept them; noted for the Darija experiment. | Limitation of the Darija comparison. |
| 2026-12-10 | Phase 2 | `frozen_at` in `freeze_meta.json` is in UTC (Colab server time), not Turkish time. | Recorded the time zone in the README. | None. |
| 2026-12-10 | Phase 3 | The language check flagged 7 English pivot strings as non-English. | Read all 7 by hand: all are correct English; short sentences without common English function words fooled the word-list check. | Real wrong-language outputs: 0 in all directions. Limitation of the automatic check. |
| 2026-12-10 | Phase 3 | `model_revision` was saved as null in `run_config.json` (transformers 5 does not expose the commit hash this way). | Record the model commit from the Hugging Face model page by hand. | No effect on the results. |
| 2026-12-11 | Phase 5b | `gemini-2.5-flash` returned 404: no longer available to new users. | Switched to `gemini-3.5-flash-lite` (suggested in the error message). Pilot and full run both use this model. | None. |
| 2026-12-11 | Phase 5b | Frequent 503 (high demand) and 429 (15 requests/minute) errors on the free tier. | Retry with backoff; results saved after each item, so the run continues where it stopped. | Slower run, no lost items. |
| 2026-12-11 | Phase 5b | Free tier limit of 500 requests/day stopped the run after arb-spa round 1 and most of round 2. | Enabled the paid tier (prepaid credit, auto-reload off). Same key, same model; the run resumed from the saved files. | All 1,800 judgments done the same day with one model. |
| 2026-12-11 | Phase 5b | The setup cell output in the notebook still shows `model: gemini-2.5-flash` (printed before the model was changed). | The model actually used is recorded in every result row and in `judge_config.json`. | None. |
| 2026-12-11 | Phase 5b | Position consistency (round 1 vs swapped round 2) is only 64.5–67%; the judge prefers whichever translation is shown first. | Reported as a judge limitation; inconsistent items are flagged for human review. | About half of the items are flagged. |
