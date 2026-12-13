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

*Added after the run (2026-12-13). Files: `results/targeted_test/`, `notebooks/09_targeted_gender_number_test.ipynb`.*

### Kept / lost per variant

The automatic rule plus a manual reading of the unclear rows (`MANUAL` in notebook 09).

| Variant | Items | English carries it | Direct kept / lost / unclear | Pivot kept / lost / unclear |
|---|---:|---:|---|---|
| `2sg_f` – you, to a woman | 8 | 0 | 2 / 5 / 1 | 0 / 5 / 3 |
| `2pl` – you, plural | 8 | 0 | 6 / 1 / 1 | 0 / 8 / 0 |
| `2sg_m` – you, to a man (control) | 8 | 0 | 6 / 0 / 2 | 6 / 0 / 2 |
| `3sg_f` – she (control) | 8 | 7 | 7 / 0 / 1 | 6 / 0 / 2 |

`unclear` means the output expresses no gender or number at all, for example *No tienes que preocuparte*.

### Pre-registered test

- On the 16 items where English cannot carry the information, **direct keeps it and pivot does not in 8 items; the reverse happens in 0**.
- Exact one-sided sign test: **p = 0.004** (`h2_test.json`).
- The pivot gets the feature wrong in 13 of these 16 items and leaves it unexpressed in the other 3. The English intermediate carries it in none of them.

**H2-targeted is supported.**

### What the numbers show

1. **Number is lost in English.**
   - The English intermediate never marks plural "you" (0/8). The pivot then produces singular *tú* in all 8 plural items: *¿Estás registrado…?*, *Te invitan…*.
   - The direct route keeps the plural in 6/8: *¿Están registrados…?*, *Están invitados…*.
2. **Gender is lost on both routes, for different reasons.**
   - Addressing a woman, the pivot never keeps the feminine (0/8), because English "you" has no gender.
   - The direct route keeps it in only 2/8 and writes the masculine elsewhere: *¿Estás registrado…?* for هل أنت مسجلة.
   - The masculine control is right on both routes (6/8). The model translates "you" as masculine by default.
   - So the pivot loses gender **in English**, and the direct route loses it **to the model's masculine default**.
3. **The control works.**
   - Where English *can* carry the information ("she"), the pivot keeps the feminine as well as the direct route (6/8 vs 7/8).
   - The loss appears exactly where English has no form for the information.

### Sensitivity check

- Frame F7 (ملقحة, "vaccinated") was a poor wording choice: the word more often means "pollinated / inseminated".
- Both routes produced nonsense for F7 (*contaminados*, *controlada*, *Es una inyección*). Where F7 keeps the feature, it does so on a wrong word.
- The set was frozen, so F7 stays in the main result. Without F7, the test is **6 vs 0, p = 0.016**, so the conclusion does not depend on it.

### Link to the main study

- On FLORES+ only 10 of 600 sentences carried this kind of information, so H2 could not be tested there (`doc/error_analysis.md`, §3.4).
- On a set built for the question, the effect is clear for number and present for gender.
- For the public-service user this means:
  - an officer's message to "you (all)" routed through English reaches the family as a message to one person;
  - neither route reliably addresses a woman as a woman.
