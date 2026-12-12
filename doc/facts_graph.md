# Facts Graph (bonus)

**Team Tokens · COE025 · Project 4 · Arabic → Spanish**

Every number in this document comes from `results/facts_graph/`, produced by `notebooks/08_facts_graph.ipynb`.

## 1. Question

BLEU and the judge rate a translation as a whole. A facts graph instead asks which **facts** of the source survive:

- **who** did **what** **to whom / what**,
- the **numbers**,
- the **negation**.

It also asks whether the direct and the pivot route lose different kinds of facts.

## 2. Method

**Sample.**
- The sentences come from the reviewer's 60 items in MSA → Spanish and in Darija → Spanish.
- Candidates are the items whose FLORES English contains a number or a negation: 21 in MSA → Spanish, 24 in Darija → Spanish.
- The sample is the first seven candidates by sentence id in each direction: **14 sentences** in total.
- The rule does not look at the translations, so the sentences were not picked for their errors.

| Direction | Sentences |
|---|---|
| MSA → Spanish | 50, 115, 121, 137, 139, 281, 293 |
| Darija → Spanish | 30, 46, 186, 244, 250, 298, 312 |

**Facts.** Each source sentence was written as a small graph. Entities and events are nodes, and each fact is an edge (`head`, `relation`, `tail`). Every edge has one type:

| Type | Example (sentence) |
|---|---|
| `who` | the government → *promise* (115) |
| `did_what` | hostages → *released* (312) |
| `to_whom_what` | *hit* → the house (281) |
| `number` | presence → ten years (293) |
| `negation` | cases → *not* confirmed (186) |
| `other` | time, place and attributes, e.g. *in the valley* (293) |

Facts were taken from the source sentence. For Darija the Darija text was used, because in some items it says something different from the FLORES English (for example, sentence 186 names only Croatia).

**Checking.**
- Each fact was checked in three texts: the direct output, the pivot's English intermediate and the pivot output.
- A fact is `kept` if it is there and correct. It is `changed` if it is there but wrong, and `lost` if it is missing.
- An edge is judged on its own new element. If only the verb is wrong, the `did_what` edge is marked, not the `who` edge as well.
- The notebook checks that every annotated sentence belongs to the sample. It also checks that all 18 output words quoted in the notes occur in the saved translations.

## 3. Results

### 3.1 How many facts survive? (`facts_summary.csv`)

| Direction | Facts | Direct kept | Pivot English kept | Pivot kept |
|---|---:|---:|---:|---:|
| MSA → Spanish | 47 | 42 (89.4%) | 41 (87.2%) | 41 (87.2%) |
| Darija → Spanish | 41 | 32 (78.0%) | 30 (73.2%) | 30 (73.2%) |
| **All** | **88** | **74 (84.1%)** | **71 (80.7%)** | **71 (80.7%)** |

### 3.2 Direct vs pivot on the same fact (`facts_route_comparison.csv`)

| | MSA → Spanish | Darija → Spanish | All |
|---|---:|---:|---:|
| Both routes keep the fact | 39 | 28 | 67 |
| Both routes get it wrong | 3 | 7 | 10 |
| Only direct keeps it | 3 | 4 | 7 |
| Only pivot keeps it | 2 | 2 | 4 |

A sign test on the 11 facts where the routes differ gives **p = 0.55**. The facts graph agrees with Phases 4–7: **neither route wins.**

The facts that only one route keeps:
- **Only direct:**
  - the disease (encephalitis vs "meningitis", 115);
  - the action (engraving vs "printing", 121);
  - "portraits" vs "photographs" (121);
  - the cause in sentence 30;
  - who suspects (an impersonal "they" vs "I suspect that I am infected", 186);
  - "shut down" vs "were shutting down" (250);
  - "old people" vs "adults" (312).
- **Only pivot:**
  - "provide" vs "save" (115);
  - "continued" vs "permanent" (293);
  - the shuttle vs a "helicopter" (244);
  - the insulation foam vs a non-word (244).

### 3.3 Which facts are lost? (`facts_by_type.csv`)

| Type | Facts | Direct kept | Pivot kept |
|---|---:|---:|---:|
| who | 14 | 100% | 92.9% |
| did_what | 18 | 88.9% | 83.3% |
| to_whom_what | 18 | 72.2% | 72.2% |
| number | 16 | 100% | 100% |
| negation | 4 | 75% | 75% |
| other | 18 | 66.7% | 61.1% |

- **Numbers are always kept**: 16 of 16 in both routes, including dates, durations and reactor numbers.
- **The agent is almost always kept.** The one pivot failure is sentence 186, where the English step makes the speaker the patient ("I suspect that I am infected").
- **Errors sit in the participants and the details.** "To whom / what" and other details (places, attributes, time) lose the most. Examples:
  - the valley in 293 is dropped by both routes;
  - Croatia in 186 is dropped by both routes;
  - "the humpback chub" becomes an onion (direct) or a catfish (pivot) in 139.
- **Negation:** one of the four negations is lost, in both routes. In Darija 186 "remain unconfirmed" becomes "still confirmed". This matches the Darija polarity errors in `doc/error_analysis.md` §5.

### 3.4 Where does the pivot lose a fact?

All **17** facts the pivot gets wrong are already wrong in its English intermediate. The English → Spanish step neither loses a correct fact nor repairs a wrong one. This is the same pattern as Phase 7, which traced 85% (MSA) and 92% (Darija) of pivot errors to the English step.

### 3.5 Example: Darija 312

The figure `results/facts_graph/facts_graph.png` draws the graph of this sentence once per route.

Darija source, in English: *Six of the hostages, including small children and old people, were released early, and so were the Filipino photographers.*

- **Kept by both routes:** the number (six).
- **Kept only by direct:** "small children and old people". The pivot's English has "children and adults".
- **Wrong in both routes:**
  - "released" (direct: killed; pivot: shot);
  - "early" (both: "first");
  - the photographers. In the direct output they are also killed. In the pivot they become the shooters ("shot … by Filipino photographers"): a patient turned into an agent, which is the kind of "who did what to whom" error the project is about.

### 3.6 A note on gender (sentence 281)

The English intermediate says the car "hit **him**", which turns the house into a man. Both Spanish outputs use a masculine pronoun ("chocó con **él**", "**lo** golpeó") that cannot refer to *la casa*. The pivot's English makes the error visible, but the direct route has the same problem. In this sample the case therefore does not separate the routes, which fits the H2 verdict in `doc/error_analysis.md` §3.3.

## 4. Conclusion

- **The facts graph does not change the project's answer.**
  - The direct route keeps slightly more facts (84.1% vs 80.7%), but the difference is not significant (7 vs 4 facts, p = 0.55).
  - Numbers and agents survive in both routes.
  - What is lost are participants, places and attributes, mostly through wrong word choices.
- **Darija lowers fact survival in both routes**, by about 11–14 points against MSA. The two directions use different sentences, so this is a rough comparison; the paired comparison is in `doc/error_analysis.md` §4.
- **The pivot's fact losses all start in the English step.**

## 5. Limitations

- **Small sample:** 14 sentences and 88 facts. The type percentages rest on 4–18 facts each.
- **One annotator.** The facts were written and checked once; agreement between annotators was not measured.
- **Not blind.** Unlike the Phase 7 labels, the route of each output was known during annotation, because the facts graph needs the pivot's English intermediate.
- **Granularity is a judgement call.** How a sentence is split into facts, and whether a misspelled name still counts as `kept` (Hokurico for Hokuriku), changes the counts. The facts graph is finer than the Phase 7 labels. For example, it marks "early" and the photographers in 312 as separate facts.
- **Domain.** The sentences are general-domain FLORES+ text, so only one of them (281) touches the gender information of the user scenario.

## Files

| File | Content |
|---|---|
| `results/facts_graph/facts_annotation.csv` | 88 facts with their status in the direct output, the English intermediate and the pivot output |
| `results/facts_graph/facts_summary.csv` | Facts kept, changed and lost per direction and route |
| `results/facts_graph/facts_by_type.csv` | Facts kept per type and route |
| `results/facts_graph/facts_route_comparison.csv` | Direct vs pivot on the same fact |
| `results/facts_graph/facts_graph.png` | Graph of Darija 312 per route, and facts kept by type |
| `notebooks/08_facts_graph.ipynb` | Executed notebook: sample, checks, tables and figure |
