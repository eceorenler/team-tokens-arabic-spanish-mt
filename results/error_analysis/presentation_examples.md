# Examples for the presentation

**Team Tokens · COE025 · Project 4 · Arabic → Spanish** – Phase 7, task 36

Six examples picked from the twelve candidates in `presentation_candidates.csv` (selection rules in `notebooks/07_error_analysis.ipynb`). Each one shows the FLORES English (meaning only), both outputs, the pivot's English intermediate, the error labels, the reviewer's and the judge's (round 1) choice, and sentence BLEU.

---

## 1. Both routes are correct – BLEU still sees a 23-point gap

`arb-spa` · sentence 50 · reviewer: **tie** · judge: **tie**

| | Text | Sentence BLEU |
|---|---|---:|
| English | The Iraq Study Group presented its report at 12.00 GMT today. | |
| Reference | El Grupo de Estudio de Irak elevó hoy su informe a las 12:00 GMT. | |
| Direct | El grupo de estudio de Irak presentó su informe a las 12:00 GMT hoy. | 49.2 |
| Pivot | El Grupo de Estudio de Irak presentó su informe a las 12:00 GMT hoy. | 72.0 |
| Pivot English | The Iraq Study Group submitted its report at 12:00 GMT today. | |

Both translations are error-free. The only difference is capital letters in the name of the group. BLEU is case-sensitive, so the pivot gets 23 more points for the same meaning.

## 2. The pivot loses the meaning in its English step

`arb-spa` · sentence 876 · reviewer: **direct** · judge: **direct**

| | Text |
|---|---|
| English | Regional and seasonal severe weather phenomena include blizzards, snowstorms, ice storms, and dust storms. |
| Direct | Los fenómenos climáticos regionales y estacionales extremos incluyen tormentas de nieve, hielo y tierra. |
| Pivot English | Extreme regional and seasonal climatic phenomena include: blizzards, **glaciers** and dust storms. |
| Pivot | Los fenómenos climáticos regionales y estacionales extremos incluyen: tormentas de nieve, **glaciares** y tormentas de polvo. |

The Arabic source says "ice storms". The model's English already says "glaciers", and the Spanish step copies it. The direct route keeps "storms of snow, ice and dust". Error labels: direct none; pivot `meaning_shift`/major ("glaciares"), origin `step1_english`.

## 3. The judge misses a medical error

`arb-spa` · sentence 115 · reviewer: **tie** · judge: **pivot**

| | Text |
|---|---|
| English | Several million vials of **encephalitis** vaccine have also been promised by the government, which will help prepare health agencies for next year. |
| Direct | El gobierno prometió **ahorrar** varios millones de vacunas contra la inflamación cerebral, … |
| Pivot English | The government has pledged to provide several million doses of the **meningitis** vaccine, … |
| Pivot | El gobierno se ha comprometido a proporcionar varios millones de dosis de la vacuna contra la **meningitis**, … |

Both routes have one major error. The direct route says the government promised to "save" the vaccines. The pivot names the wrong disease (meningitis instead of encephalitis), and the error is already in its English. The reviewer called it a tie; the judge preferred the pivot, a fluent sentence about the wrong disease. In a health setting, the pivot's error is the more dangerous one.

## 4. Darija: "suits" become "laxatives" in English

`ary-spa` · sentence 1009 · reviewer: **direct** · judge: **review**

| | Text |
|---|---|
| English | **Suits** are standard business attire, and coworkers call each other by their family names or by job titles. |
| Direct | Los **sacos** son ropa de servicio oficial, y los compañeros de servicio se llaman unos a otros por sus apellidos familiares o por sus **apellidos laborales**. |
| Pivot English | **Laxatives** are official service clothes, and service colleagues call each other by their family names or occupational nicknames. |
| Pivot | Los **laxantes** son ropa oficial de servicio, … o apodos profesionales. |

The Darija word for suits (لكساوي) is misread in the English step as "laxatives". The direct route keeps the clothing ("sacos" = jackets) but garbles "job titles". The reviewer chose direct; the judge said `review`.

## 5. Darija: the negation disappears in both routes

`ary-spa` · sentence 374 · reviewer: **review** · judge: **pivot**

| | Text |
|---|---|
| English | The original population **hasn't changed at all**, they still need the same adaptations as before. |
| Direct | Los indígenas **siguen cambiando**, y necesitan las mismas modificaciones que los primeros. |
| Pivot English | The indigenous people **are still changing**, they need the same modifications as the first ones. |
| Pivot | Los pueblos indígenas **siguen cambiando**, necesitan las mismas modificaciones que los primeros. |

The Darija negation (مازال متبدلش كاع, "still has not changed at all") is lost. Both routes say "they keep changing", the opposite of the source. On the same sentence with the MSA source, neither route loses the negation. The reviewer flagged the item; the judge still picked one side.

## 6. BLEU is misleading: 33 points for the less complete translation

`ary-spa` · sentence 654 · reviewer: **pivot** · judge: **pivot**

| | Text | Sentence BLEU |
|---|---|---:|
| English | Content theories are centered on finding what makes people **tick or appeals to them**. | |
| Reference | Las teorías de contenido se centran en buscar qué es lo que atrae o gusta a la gente. | |
| Direct | Las teorías de contenido se centran en encontrar lo que atrae a la gente. | 50.4 |
| Pivot | Las teorías de contenido giran en torno a encontrar lo que **emociona o atrae** a las personas. | 17.6 |

The direct output drops one of the two verbs: "what excites or attracts people" becomes "what attracts people" (`omission`, minor). It shares more words with the reference ("se centran en"), so BLEU puts it 33 points ahead. The reviewer and the judge both prefer the complete pivot translation.

This sentence is also one of the four where the Darija text is identical to the MSA text. With the MSA language code, the direct route keeps both verbs ("lo que entusiasma o atrae a la gente"). Only the source language tag changed.
