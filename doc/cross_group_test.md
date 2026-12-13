# Cross-Group Test: Does the Pivot Keep What English Cannot Say?

**Team Tokens · COE025 · Project 4** – a test any group can run on its own language pair.

## The idea

When a pivot goes through English, information that **both** endpoint languages mark but English does not can be lost in the middle. Examples:

- the gender of "you",
- plural "you",
- formality,
- dual number,
- evidentiality.

This test checks whether that happens in your pair. It follows the "Design the first test" template from the lecture.

| Template field | This test |
|---|---|
| Who needs it | A public-service officer and a user who speaks the source language; the officer's message must address the user correctly |
| What changes | The same sentences, translated by your two routes (direct vs English pivot) |
| Success | One fact to preserve: the grammatical feature. One bilingual reviewer, or a target-language rule if the feature is visible in the output. One reason to ask for context: the source does not mark the feature. |

## How to build it for your pair (about 1 hour)

1. **Pick a feature** that your source and target languages both mark and English does not. If your pair shares none, use one the target marks and the source marks too (for example Spanish *-a / -o* agreement).
2. **Write 6–8 short base sentences** in a public-service setting (registered, ready, tired, ill, sure, invited …). Gender or number must come only from grammar, never from words like "mother" or "pregnant".
3. **Make minimal pairs:** each base sentence in variants that differ only in the feature. Add two controls:
   - a default form (for example masculine singular), to catch a model that is right only by default;
   - a form English *can* carry (for example "she"), where the pivot should not lose anything.
4. **Freeze** the set and your hypothesis (commit and SHA-256) before translating.
5. **Translate** with both routes and save the English intermediate.
6. **Check** each output: is the feature kept, lost, or unclear (rephrased)? If the feature shows in the target text, a simple rule plus reading the unclear rows is enough.
7. **Report:** feature kept per route and per variant; an exact sign test on the pairs where only one route keeps it; whether the English intermediate carried the information.

## Our version

- Set: `data/targeted_test_set.csv` (MSA → Spanish, 8 base sentences × 4 variants).
- Plan and hypothesis: `doc/targeted_test.md`.
- Notebook: `notebooks/09_targeted_gender_number_test.ipynb`.
- Results: `results/targeted_test/`.

## Exchange

*(Fill in if the test is exchanged with another group: group, language pair, what they found.)*
