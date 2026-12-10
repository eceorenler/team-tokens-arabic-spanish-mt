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
