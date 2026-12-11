# Error Analysis

**Team Tokens · COE025 · Project 4 · Arabic → Spanish** – Phase 7 (project-plan tasks 34–37), with the reverse direction and Darija as a hard language

Every number in this document comes from `results/error_analysis/`, produced by `notebooks/07_error_analysis.ipynb`. Phases 4–6 are cited from their own files.

## 1. Data and method

| Set | Items | Translations | Used for |
|---|---:|---:|---|
| `eval60`: the 60 items per direction the reviewer judged | 180 | 360 | error categories, direct vs pivot, BLEU check, examples |
| `rq3_pair`: the 60 Darija items, in their MSA version | 60 | 120 | Darija vs MSA on the same sentences |
| RQ2 scan: all 200 test sentences per direction | 600 | 1,200 | gender, number and address information |

**Annotation.**
- Each translation was annotated as A or B, without knowing which route produced it.
- The categories are the ten of task 34:

| Code | Error |
|---|---|
| `meaning_shift` | a phrase is translated with a different meaning (also garbled text) |
| `omission` | information missing |
| `addition` | information added |
| `name` | proper name corrupted, translated or replaced |
| `negation` | negation lost or added |
| `numeral` | number, date or quantity wrong |
| `fluency` | meaning kept, grammar or naturalness broken |
| `gender_number_address` | gender, number (incl. the Arabic dual) or addressee does not match the source |
| `wrong_language` | output not in the target language |
| `needs_context` | the source is ambiguous on its own |

- There is one row per error, with a severity: `major` means the meaning changes, `minor` means it is still understandable. A translation without errors gets one `none` row. The erroneous span is stored and checked automatically against the translation text.
- Where A and B are identical strings (1 item in `arb-spa`, 3 in `spa-arb`), both sides carry identical labels.

**Blinding.**
- The labels and their SHA-256 fingerprint (`labels_fingerprint.json`) were committed and pushed **before** the A/B mapping was applied: commit `6d6c9ae`, 2026-12-12 00:29 (UTC+3).
- The notebook re-checks both hashes, and the mapping's fingerprint from Phase 5a, before it unblinds anything.
- It also checks that every unblinded A/B text equals the route's output in `results/translations/`.

**After unblinding.**
- Every pivot error (249) was traced through the saved English intermediate (`pivot_error_origin.csv`):
  - `step1_english`: the error is already in the model's English;
  - `step2`: the English is correct and the English → target step introduced the error;
  - `unclear`: it cannot be told which step caused the error.
- For the RQ2 items, the English intermediate was checked for the information (`rq2_english_check.csv`).

## 2. Error categories (task 34)

Errors in the 60 evaluation items per direction (`error_counts_by_route.csv`, figure `error_categories_by_route.png`):

| Category | MSA → Spa direct | MSA → Spa pivot | Spa → MSA direct | Spa → MSA pivot | Darija → Spa direct | Darija → Spa pivot |
|---|---:|---:|---:|---:|---:|---:|
| meaning_shift | 29 | 29 | 40 | 41 | 56 | 59 |
| omission | 3 | 2 | 2 | 6 | 6 | 5 |
| addition | 0 | 0 | 1 | 2 | 0 | 0 |
| name | 4 | 3 | 9 | 3 | 7 | 8 |
| negation | 0 | 0 | 0 | 0 | 5 | 5 |
| numeral | 0 | 0 | 0 | 0 | 2 | 2 |
| fluency | 7 | 7 | 15 | 13 | 4 | 3 |
| gender_number_address | 0 | 0 | 2 | 3 | 0 | 2 |
| wrong_language | 0 | 0 | 1 | 1 | 0 | 0 |
| needs_context | 0 | 0 | 1 | 2 | 1 | 3 |
| **all errors** | **43** | **41** | **71** | **71** | **81** | **87** |
| major errors | 14 | 15 | 29 | 28 | 40 | 31 |
| error-free translations (of 60) | 27 | 33 | 20 | 21 | 13 | 13 |

- **Meaning shifts dominate:** 69% of all errors in MSA → Spanish, 57% in Spanish → MSA, 68% in Darija → Spanish. The model's typical failure is a wrong word or phrase (e.g. "carrot juice" for cabbage juice, "glaciers" for ice storms), not a dropped sentence.
- **Arabic output is less fluent.** Spanish → MSA has the most fluency errors (15 and 13): agreement, word order, misspellings.
- **Names suffer most in the direct route into Arabic** (9 vs 3). Examples: the name *Luna* rendered as "the moon"; *Deception Island* rendered as "disappointment".
- **Negation errors occur only with Darija input** (5 sentences, both routes; §5).
- **Wrong output language is rare.** Two Arabic outputs keep a transliterated Spanish word (*lirón*, *bagatelas*). No output is in the wrong language as a whole, which confirms the Phase 3 language check.

## 3. Direct vs pivot (task 35)

### 3.1 Which route makes more errors?

Per sentence, the number of errors in the two translations is compared. A sign test is run on the sentences where they differ (`route_comparison.csv`).

| Direction | Measure | Direct total | Pivot total | Pivot worse | Direct worse | Equal | p |
|---|---|---:|---:|---:|---:|---:|---:|
| MSA → Spanish | all errors | 43 | 41 | 12 | 15 | 33 | 0.70 |
| MSA → Spanish | major errors | 14 | 15 | 4 | 3 | 53 | 1.00 |
| Spanish → MSA | all errors | 71 | 71 | 13 | 12 | 35 | 1.00 |
| Spanish → MSA | major errors | 29 | 28 | 8 | 9 | 43 | 1.00 |
| Darija → Spanish | all errors | 81 | 87 | 16 | 12 | 32 | 0.57 |
| Darija → Spanish | major errors | 40 | 31 | 4 | 13 | 43 | **0.049** |

The error analysis agrees with Phase 6: for MSA → Spanish and Spanish → MSA, the two routes are indistinguishable. The only test below 0.05 is for major errors in Darija, and it favours the **pivot**: the direct route has more major errors in 13 sentences, the pivot in 4. This is an indication, not a finding. It is one of six tests, it is just under 0.05, and the pivot has slightly *more* errors in total (87 vs 81).

### 3.2 Where do the pivot's errors come from?

| Direction | Step 1 (English) | Step 2 (English → target) | Unclear | Share from step 1 | Major errors from step 1 |
|---|---:|---:|---:|---:|---:|
| MSA → Spanish | 77 | 13 | 1 | 85% | 31 of 31 |
| Darija → Spanish | 80 | 4 | 3 | 92% | 28 of 31 |
| Spanish → MSA | 24 | 37 | 10 | 34% | 14 of 28 |

(`pivot_error_steps.csv`; 249 pivot errors, all directions and both annotated sets)

- **For an Arabic source, the English step is where the pivot goes wrong.** Every major pivot error in MSA → Spanish was already in the model's English, and 28 of 31 in Darija → Spanish. The English → Spanish step adds almost nothing: 13 minor errors for MSA (mostly Spanish grammar) and 4 for Darija (one of them major: "Wild Card" rendered as "tarjeta salvaje").
- **In the reverse direction it is the other way round.** Spanish → English is a strong step (pivot step-1 chrF 60.6, Phase 4). Most pivot errors appear in English → Arabic: agreement, the dual, misspellings, and clean English words mistranslated, such as "overheating" → global warming, Giza → Gaza, snails → bats.

### 3.3 H2 – are pivot-only errors concentrated in gender, number and address?

A *pivot-only error* is an error in the pivot translation whose category does not occur in the direct translation of the same sentence. A *direct-only error* is the mirror case. The fair comparison is pivot-only against direct-only errors (`h2_route_only_errors.csv`):

| All directions | Route-only errors | of which gender/number/address |
|---|---:|---:|
| pivot-only | 55 | 5 (9.1%) |
| direct-only | 51 | 2 (3.9%) |

Fisher's exact test, one-sided: **p = 0.25**.

The pivot-only share is a little higher, but not significantly. Against *all* other errors the same five errors would look highly significant (2 of 339, p = 0.001). That comparison is biased: rare categories almost never occur in both translations of a sentence, so they are always route-only.

All seven of these errors are minor, and only one has the cause H2 describes: Darija 69, where "received him" became "welcomed **them**" in the English step. The other four pivot-only errors are agreement choices made in the target language, not information lost in English:
- *Layton* gets a feminine verb;
- plural instead of the dual for two victims;
- "las gimnastas" (feminine) for a neutral source;
- a masculine title for Sara Danius (spa-arb 3), although the English intermediate says "she".

The two label files treat spa-arb 3 differently, and both are reported as frozen. The error labels count the masculine title as a gender error. The RQ2 scan counts the same translation as `kept`, because the verb for Sara stays feminine.

### 3.4 The RQ2 scan on all 200 sentences

The scan lists every person reference whose gender, number or addressee is marked in the source and not in the English sentence. Only marked values count (feminine, dual, a marked addressee), because a system that loses the information falls back to the masculine or plural default anyway (`rq2_gender_scan_summary.csv`).

| Direction | Sentences with such information | Direct keeps | Pivot keeps | English intermediate lacks it |
|---|---:|---:|---:|---:|
| MSA → Spanish | 5 | 2 | 2 | 5 |
| Spanish → MSA | 2 | 1 | 1 | 1 |
| Darija → Spanish | 3 | 3 | 2 | 3 |

- **Only 10 of 600 sentences** carry this kind of information. Examples:
  - a woman addressed with feminine imperatives (706);
  - the dual "the two birth parents" (590), which the English step turns into "the original parents … two other couples".
- Where the information exists, the two routes behave almost the same. The pivot loses it once more than the direct route: Darija 706, "decidida" vs "firme".
- In Spanish → MSA, 16 further sentences only mark the formal *usted*. Modern Standard Arabic has no formal "you", so there is nothing to keep or lose; they are recorded as `none`. Two more (349, 895) are `none` because the English already shows "you"/"your".

**Verdict on H2: not supported.** The direction of the effect is visible, but the evidence is too thin to support the hypothesis. FLORES+ is Wikipedia-style text and contains almost none of the sentences the project is about, such as a doctor addressing a woman or a form telling "you" what to sign. Testing RQ2 properly needs a targeted set, like the addressee-gender test proposed for the cross-group exchange.

## 4. Darija vs MSA on the same sentences (RQ3, H3)

The 60 reviewer items of `ary-spa` were also annotated with their MSA source (`rq3_pair`). The comparison therefore holds the sentence, the route and the reference fixed (`rq3_paired.csv`):

| Measure | Route | MSA | Darija | Darija worse | MSA worse | p |
|---|---|---:|---:|---:|---:|---:|
| major errors per sentence (60) | direct | 0.37 | 0.67 | 18 | 3 | 0.001 |
| major errors per sentence (60) | pivot | 0.27 | 0.52 | 13 | 4 | 0.049 |
| sentence chrF (200) | direct | 48.8 | 42.8 | 142 | 51 | < 0.001 |
| sentence chrF (200) | pivot | 48.8 | 42.3 | 144 | 48 | < 0.001 |
| pivot step 1: English chrF (200) | pivot | 63.1 | 51.9 | 153 | 44 | < 0.001 |

- On the paired 60, Darija input produces about twice as many meaning shifts (56 and 59 vs 25 and 24). It also produces all the negation errors (5 and 5 vs 0 and 0), and only 13 error-free translations per route against 22.
- **H3, first part ("both routes score lower with Darija"): supported** on every measure.
- **H3, second part ("the pivot is hurt less, or even helps"): partly supported.**
  - On chrF both routes lose about six points.
  - On major errors the pivot stays ahead within Darija (§3.1). The English step degrades badly (chrF 63 → 52), and 92% of the Darija pivot errors start there, yet the direct route degrades at least as much.

## 5. Darija as a hard language

What made Darija hard (`hard_language_facts.csv`):

- **The pivot's first step breaks down.** Darija → English chrF is 52.9, against 63.8 for MSA → English. Almost every Darija pivot error is already in the English (§3.2). Example: "suits" read as "laxatives" (sentence 1009).
- **Polarity flips.** In five Darija sentences both routes turn the meaning around, and four lose the negation:
  - "has not changed at all" → "keep changing" (374);
  - "remain unconfirmed" → "are still confirmed" (186);
  - "the sun doesn't rise" → "the sun is on the horizon" (1005);
  - "to prevent infection" → "to transmit the infection" (211).

  One adds a negation: "became a common practice" → "is not a known practice" (560). With the MSA source, none of these five sentences has a negation error.
- **The language tag alone changes the output.** In four test sentences the Darija text is identical to the MSA text (641, 654, 847, 997). In three of them (641, 654, 847), the direct translation still differs when the source is tagged `ary_Arab`. In 654 the Darija-tagged output drops a verb that the MSA-tagged output keeps.
- **Our checks cannot see Darija.** The Phase 3 language check only looks at the script, so it cannot tell MSA from Darija (`notebooks/03_translation_direct_pivot.ipynb`).
- **Humans and the judge were less sure:**
  - The reviewer answered `review` on 14 of 60 Darija items, against 1 of 60 for MSA.
  - The judge did so on 22 of 200, against 8.
  - In 9 of the Darija disagreements the reviewer flagged a pair where both outputs were broken (Phase 6).
- **The test set does not cover how Darija is really written.** FLORES+ writes Darija in Arabic script. Real users often write it in Latin script with digits (3 = ع, 7 = ح), which this study does not test.

## 6. The reverse direction (Spanish → MSA)

On reference metrics, the pivot is ahead in this direction:
- BLEU 13.3 vs 12.0;
- chrF 48.4 vs 46.9, p < 0.001.

On meaning it is not. Phase 6 found the judge split 85–88 and the reviewer 14–14. Our labels agree: 71 errors in each route, 29 vs 28 major, 20 vs 21 error-free translations.

**Is the pivot's chrF lead an effect of the English-origin references?** If the pivot gains because its English lands close to the English original that the references were translated from, its per-sentence chrF advantage should grow with that closeness (`reverse_direction_reference_bias.csv`, `reverse_direction_scatter.png`):

| Direction | Mean pivot − direct chrF | Spearman ρ (advantage vs step-1 closeness) | p |
|---|---:|---:|---:|
| MSA → Spanish (control) | −0.04 | 0.17 | 0.016 |
| Spanish → MSA | **+1.28** | 0.12 | 0.087 |
| Darija → Spanish (control) | −0.55 | 0.17 | 0.015 |

**Result.**
- The pivot's lead in Spanish → MSA comes **without fewer errors**. This is consistent with a metric effect rather than a quality difference, although equal error counts on 60 items cannot rule out a small quality difference.
- The link to English closeness is **not stronger** than in the control directions: a good first step helps the pivot everywhere.
- This test therefore does not isolate the reference effect, and it does not rule it out either.
- Only a reference translated directly from Spanish into Arabic could separate the two explanations: (a) English-origin references, and (b) wording that the English → Arabic step shares with the references.

## 7. Where BLEU is misleading

Phase 4 listed sentences with a large BLEU gap, or where BLEU and chrF disagree. Of these candidates, 39 are among the reviewer's items (`bleu_misleading_review.csv`):

- In **12**, the reviewer and the judge both prefer the route BLEU ranks lower.
- In **5**, BLEU shows a gap of 20 points or more and the reviewer calls the pair a tie.
- In **3**, BLEU prefers a translation with a major meaning error while the other translation has none.

The two clearest cases:
- **Sentence 50.** Both translations are error-free; BLEU gives 49.2 vs 72.0 because of capital letters in a name.
- **Darija sentence 654.** BLEU puts the direct output 33 points ahead, although it drops one of the two verbs ("what excites or attracts people" → "what attracts people"); the reviewer and the judge both chose the complete pivot translation.

## 8. Examples for the presentation (task 36)

Full texts are in `results/error_analysis/presentation_examples.md`.

| # | Sentence | What it shows | Reviewer | Judge |
|---|---|---|---|---|
| 1 | MSA → Spa 50 | Both routes correct; BLEU 49 vs 72 for capital letters | tie | tie |
| 2 | MSA → Spa 876 | Pivot English says "glaciers" for ice storms, and Spanish copies it | direct | direct |
| 3 | MSA → Spa 115 | Pivot names the wrong disease (meningitis for encephalitis); the judge prefers it | tie | pivot |
| 4 | Darija → Spa 1009 | "Suits" become "laxatives" in the English step | direct | review |
| 5 | Darija → Spa 374 | Negation lost in both routes: "has not changed at all" → "keep changing" | review | pivot |
| 6 | Darija → Spa 654 | BLEU puts the worse translation 33 points ahead | pivot | pivot |

## 9. Hypotheses: status after Phases 4–7

| | Hypothesis (stated before the results, `doc/research_problem.md`) | Status | Evidence |
|---|---|---|---|
| H1 | Direct is preferred over the pivot for MSA → Spanish on meaning-based evaluation | **Not supported** | Reviewer 12 vs 17, judge 71 vs 85, n.s. (`results/judge/rq1_route_results.csv`); errors 43 vs 41 (§3.1) |
| H2 | Pivot-only errors over-represent gender/number/address; the English already lacks the information | **Not supported** (too few cases) | 5 of 55 pivot-only vs 2 of 51 direct-only errors, p = 0.25; only one caused by the English step; 10 of 600 sentences carry such information (§3.3–3.4) |
| H3 | Both routes score lower with Darija; the pivot is hurt less or helps | **First part supported, second part partly** | §4: Darija worse on every measure; pivot has fewer major errors within Darija, no chrF advantage |
| H4 | The judge agrees less with the reviewer on Arabic output, and shows position bias | **Bias supported, Arabic part not** | Position consistency 64.5–67% (Phase 5b); kappa 0.33 for Arabic output vs 0.29 / 0.44 (`results/judge/kappa_results.csv`) |

## 10. Limitations (task 37)

These extend the limitations stated before the results (`doc/research_problem.md`, section 7).

- **Domain.** FLORES+ is general-domain, Wikipedia-style text, not health or administrative language. The RQ2 scan makes this concrete: only 10 of 600 sentences carry the gender, number or addressee information the user scenario is about. The results say little about how the routes handle such information.
- **English-origin references.** The references were translated from English, which can favour the pivot on BLEU and chrF. The reverse direction shows a metric lead without a meaning lead, but our test cannot attribute it to the references (§6).
- **One model.** One checkpoint (NLLB-200-distilled-600M, beam 4) runs both routes. A stronger model, or a dedicated Arabic–Spanish system, may change the picture.
- **The LLM judge.**
  - One model from one company, with position consistency of only 64.5–67%.
  - Its real errors put fluency before meaning (Phase 6).
- **Human evaluation.**
  - One reviewer, 60 items per direction, no comments.
  - The sheets carry no name, so it is not recorded whether the same person judged all three directions.
  - The reviewer's Darija proficiency was not formally confirmed, although the project plan (task 42) asked for it. The 14 `review` answers on Darija may partly reflect this.
- **Error annotation.**
  - Each translation was labelled once; agreement between annotators was not measured.
  - Some boundaries are judgement calls: transliterated names, `meaning_shift` vs `name`, and `major` vs `minor`.
  - Pivot error origins depend on reading the English intermediate, and 14 of 249 were left `unclear`.
- **Small numbers and many tests.** The paired comparisons use 60 items. The two p-values just under 0.05 should be read as indications, not findings: Darija major errors direct vs pivot, and MSA vs Darija for the pivot.
- **Severity was not harmonised between label sets.** The MSA (`rq3_pair`) and Darija sets were labelled separately. The same span can carry a different severity: "tarjeta salvaje" for *Wild Card* is `minor` in the MSA set and `major` in the Darija set. Harmonising it would move the RQ3 pivot comparison from 13 vs 4 (p = 0.049) to 12 vs 4 (p = 0.077).
- **Formality.** The formal Spanish *usted* has no counterpart in Modern Standard Arabic and was left out of the RQ2 scan.
- **Darija coverage.** Darija appears in Arabic script only, and in 4 of 200 sentences the Darija text is identical to the MSA text. Latin-script Darija, as real users often write it, is not tested.
- **Spanish variety.** We did not control which variety of Spanish the references and outputs use.

## Files

| File | Content |
|---|---|
| `results/error_analysis/error_labels_blind.csv` | Error labels on A/B, frozen before unblinding |
| `results/error_analysis/rq2_scan_blind.csv` | RQ2 scan on A/B, frozen before unblinding |
| `results/error_analysis/labels_fingerprint.json` | SHA-256 of both label files |
| `results/error_analysis/error_labels_by_route.csv` | Labels after unblinding |
| `results/error_analysis/pivot_error_origin.csv` | Step 1 / step 2 origin of every pivot error |
| `results/error_analysis/rq2_english_check.csv` | Whether the pivot's English kept the RQ2 information |
| `results/error_analysis/*.csv`, `*.png` | Tables and figures cited above |
| `results/error_analysis/presentation_examples.md` | The six presentation examples in full |
| `notebooks/07_error_analysis.ipynb` | Executed notebook that produces all of the above |
