# Problems log

Problems we hit during the project and how we dealt with them. Add a row as soon as something happens.

| Date | Phase | Problem | What we did | Effect |
|---|---|---|---|---|
| 2026-12-10 | Planning | If both directions use the same sentences, the reviewer would already know the reference when judging the reverse direction. | Each direction gets its own 60-item slice of the frozen test set; the slices do not overlap. | Calibration is independent in each direction. |
| 2026-12-10 | Planning | FLORES+ references were translated from English, which may favour the English pivot route. | Recorded as a limitation. | To be discussed in the presentation. |
| 2026-12-10 | Phase 2 | In 4 of the 200 frozen sentences the Darija text is identical to the MSA text. | Kept them; noted for the Darija experiment. | Limitation of the Darija comparison. |
| 2026-12-10 | Phase 2 | `frozen_at` in `freeze_meta.json` is in UTC (Colab server time), not Turkish time. | Recorded the time zone in the README. | None. |
