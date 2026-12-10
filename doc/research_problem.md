# Research Problem and Questions

**Team Tokens · COE025 · Project 4 · Arabic → Spanish**

Written and committed on 2026-12-10, **before** any BLEU, judge or reviewer result was produced. The test set was frozen earlier the same day (`data/freeze_meta.json`).

## 1. Who needs this translation?

Moroccans are the largest foreign community in Spain: 968,999 Moroccan nationals lived in Spain on 1 January 2025, ahead of Colombians and Romanians (INE, 2025). Together with other Arabic speakers, they need to communicate with Spanish-speaking public services such as health centres, municipalities and schools, usually across a desk from a Spanish-speaking officer.

Two directions matter in that conversation:

- **Arabic → Spanish:** the user explains their situation to the officer.
- **Spanish → Arabic:** the officer's answer, instructions or form reaches the user.

The user's input comes in two varieties:

- **Modern Standard Arabic (MSA)** for written text such as forms, letters and official documents.
- **Moroccan Arabic (Darija)** for everyday speech and messages.

## 2. What is at risk?

In these settings the costliest errors are about **who does what to whom**: whether the doctor is addressing a man or a woman, who must sign the form, which of two children takes the medicine.

Arabic and Spanish both mark this information grammatically:

- **Gender of the addressee.** Arabic تعبتَ / تعبتِ and Spanish *cansado / cansada* both mark it.
- **Gender of third persons.** Arabic هو / هي and Spanish *él / ella*, plus adjective and verb agreement.
- **Number.** Arabic has a dual. Spanish marks plural agreement on adjectives and participles.

English often does not mark this information. "You are tired" and "they arrived" carry no gender, and "they" can hide a dual. When Arabic → Spanish translation is routed through English, the information that both endpoints share can be lost in the middle.

## 3. Why is this a rare direction?

Most public Arabic–Spanish parallel text is official and institutional, for example United Nations documents. Parallel data in health and public-service language is scarce, and Darija–Spanish parallel data is almost absent. As a result, translation systems often pivot through English.

## 4. Research questions

**RQ1 – Direct or pivot?** For this user, does direct translation outperform English-pivot translation for MSA → Spanish? Does the answer change in the reverse direction (Spanish → MSA)?

**RQ2 – What does the pivot lose?** Are the pivot's errors concentrated in information that English does not mark (gender, number, addressee), rather than spread evenly across error types?

**RQ3 – Does the user's variety matter?** On the same sentences and the same Spanish references, does the direct/pivot gap change when the source is Darija instead of MSA?

**RQ4 – Can an LLM replace the missing bilingual checker?** An officer rarely has a bilingual colleague at hand to check a translation. How well does an LLM judge agree with an independent bilingual human reviewer (Cohen's kappa)? Is it equally reliable when judging Spanish output and Arabic output?

## 5. Hypotheses (stated before seeing results)

- **H1.** On meaning-based evaluation (LLM judge, bilingual reviewer), direct translation is preferred over the pivot for MSA → Spanish. On BLEU the gap may be small or even reversed, because the FLORES+ references were themselves translated from English, which can favour the pivot.
- **H2.** Among errors that appear in the pivot output but not in the direct output, gender/number/addressee errors are over-represented compared with their share among all errors. Where such an error appears, the saved English intermediate already lacks the information.
- **H3.** Both routes score lower with Darija input than with MSA input. The pivot is hurt less, or even helps, because the model has seen more Darija–English than Darija–Spanish data.
- **H4.** The LLM judge agrees with the bilingual reviewer less on Arabic output (Spanish → MSA) than on Spanish output, and shows some position bias (its choice changes when A and B are swapped).

## 6. How each question is answered

| Question | Evidence | Phase / notebook |
|---|---|---|
| RQ1 | Corpus BLEU + chrF with paired bootstrap; LLM judge win rates; reviewer decisions | 04, 05b, 06 |
| RQ2 | Error categories per sentence, including gender/number/addressee; the English intermediate shows where the information disappeared | 07 |
| RQ3 | `arb-spa` vs `ary-spa` on the same 200 sentences and references | 04, 05b, 07 |
| RQ4 | Cohen's kappa between judge round 1 and the reviewer, per direction; position consistency between rounds 1 and 2; reading the disagreements | 05b, 06 |

## 7. Known limitations (stated up front)

- **Domain mismatch.** The problem is public-service communication, but FLORES+ is general-domain text (Wikipedia-style). Results do not transfer directly to health or administrative language.
- **English-origin references.** FLORES+ references were translated from English, which can favour the pivot route on reference-based metrics.
- **Spanish variety.** We do not control which Spanish variety the references use.
- **Darija in Arabic script.** Darija in FLORES+ is written in Arabic script. Real users often write it in Latin script with digits (3 = ع, 7 = ح), which this test does not cover. In 4 of the 200 sentences the Darija text is identical to the MSA text.
- **Small human evaluation.** One bilingual reviewer and 60 items per direction, so kappa has wide uncertainty.
- **One model.** A single model (NLLB-200-distilled-600M) runs both routes, so conclusions are about this model.

## References

- INE, *Continuous Population Statistics / Census variables, 1 January 2025* (press release, 2 December 2025): https://ine.es/dyngs/Prensa/en/CensoVariables2025.htm
- FLORES+ (Open Language Data Initiative): https://huggingface.co/datasets/openlanguagedata/flores_plus
- NLLB-200-distilled-600M: https://huggingface.co/facebook/nllb-200-distilled-600M
