# Targeted Gender and Number Test (RQ2 / H2)

**Team Tokens · COE025 · Project 4**

**Status:** This file and `data/targeted_test_set.csv` were committed **before** any translation of the set was run. The *Results* section is added after the run.

## Why

H2 could not be tested on FLORES+: only 10 of 600 test sentences carry gender, number or addressee information that English does not show (`doc/error_analysis.md`, §3.4). This small set is built for exactly that information. It is written in the public-service scenario of the research problem.

## Design

- **Direction:** MSA → Spanish (the main direction), with the same model and decoding as Phase 3: `nllb-200-distilled-600M`, 4 beams, direct vs English pivot.
- **Items:** 8 base sentences × 4 variants = 32 items (`data/targeted_test_set.csv`).
  - Each variant changes only the agreement of one adjective or participle: registered, ready, tired, ill, worried, sure, vaccinated, invited.
  - The variants are minimal pairs. Gender comes from grammar only, never from a word like "mother" or "pregnant".

| Variant | Example (Arabic) | Expected Spanish | Can English carry it? |
|---|---|---|---|
| `2sg_f` – you, to a woman | هل أنت مسجلة في المركز الصحي؟ | *registrada* | No ("you") |
| `2pl` – you, plural | هل أنتم مسجلون في المركز الصحي؟ | *registrados* | No ("you") |
| `2sg_m` – you, to a man (control) | هل أنت مسجل في المركز الصحي؟ | *registrado* | No, but masculine is the default |
| `3sg_f` – she (control) | هل هي مسجلة في المركز الصحي؟ | *registrada* | Yes ("she") |

- **Check:** The output is Spanish, so gender and number show in the adjective ending (*-a / -o / -os / -as*).
  - A rule reads the ending of the concept's adjective in each output (`kept` / `lost` / `unclear`).
  - Every `unclear` row is read by hand.
  - The pivot's English is checked for whether it carries the information at all.

## Hypothesis (stated before the run)

**H2-targeted.** On the items where English cannot carry the information (`2sg_f` and `2pl`, 16 items), the direct route keeps the agreement more often than the pivot. The test is an exact one-sided sign test on the pairs where only one route keeps it.

**Controls:**
- On `3sg_f`, where English keeps "she", both routes keep the gender about equally.
- On `2sg_m`, both routes are mostly right, because masculine singular is the default. A pivot that is only "right" on `2sg_m` shows a default, not a kept feature.

## Fingerprint

`data/targeted_test_set.csv` · SHA-256 `9bd551f97ac6f8619ffdf984ab2666a4fe165ad186472a446b8c7364413fa2ab` (LF line endings)

## Limitations (stated up front)

- The Arabic sentences were written by the team, with AI assistance, and were **not checked by a native speaker**. They are short and grammatically simple on purpose, but unnatural wording is possible.
- With 32 items (16 in the test), this is a **targeted probe** of one mechanism, not an estimate of how often it happens in real use.
- The rule only reads adjective endings. An output that rephrases the adjective away is classed `unclear` and read by hand.
- Only MSA → Spanish is tested. The same design can be run for Spanish → MSA, but checking Arabic output needs an Arabic reader.

## Results

*(added after the run: `results/targeted_test/`)*
