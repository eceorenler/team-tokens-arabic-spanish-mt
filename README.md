# Arabic → Spanish Machine Translation: Direct vs English Pivot

**Team Tokens · COE025 · Project 4**

## Problem

Moroccans are the largest foreign community in Spain (968,999 people on 1 January 2025, INE). People who write Arabic need to reach Spanish-speaking public services such as hospitals, municipalities and schools. Most translation systems route Arabic → Spanish through English. This project asks whether that pivot loses information that a direct translation keeps.

## Research questions

1. Does direct neural machine translation outperform English-pivot translation for Modern Standard Arabic → Spanish?
2. How reliably can an LLM judge translation quality compared with an independent bilingual human reviewer?

## Setup

| Part | Choice |
|---|---|
| Direction | Arabic (`arb_Arab`) → Spanish (`spa_Latn`); bonus: Spanish → Arabic; extra: Darija (`ary_Arab`) → Spanish |
| Data | FLORES+ `devtest`, 200 frozen sentences (seed 20261210) |
| Model | `facebook/nllb-200-distilled-600M`, beam search with 4 beams |
| Routes | Direct: `arb_Arab → spa_Latn` · Pivot: `arb_Arab → eng_Latn → spa_Latn` |
| Metric | Corpus BLEU (floor) + chrF |
| Judge | LLM judge, 3 rounds (blind, swapped A/B, reference shown) |
| Calibration | Bilingual reviewer, 60 items per direction, Cohen's kappa |

## Repository layout

```
data/
├── raw/                    FLORES+ files as downloaded
├── processed/              dev and devtest aligned by sentence id
├── dataset_stats.csv
├── test_manifest.csv       frozen test set (200 sentences)
├── evaluation_subset.csv   60 items per direction for judge + reviewer
└── freeze_meta.json        seed, date, SHA-256 of the test manifest
notebooks/
├── 02_dataset_preparation.ipynb
├── 03_translation_direct_pivot.ipynb
├── 04_bleu_evaluation.ipynb
├── 05a_ab_mapping_and_reviewer_sheets.ipynb
├── 05b_llm_judge.ipynb
├── 06_human_calibration_kappa.ipynb      (next)
└── 07_error_analysis.ipynb
results/                    outputs of phases 3–7
doc/                        research problem, questions and hypotheses
contributions/              one file per team member
problems_log.md             problems we hit and how we dealt with them
```

## Frozen test set

`data/test_manifest.csv` · SHA-256 `104dfeee8ae3779f59ee577cd6db8136f8472c0421f41d37e586d28a1c772ad8` · frozen 2026-12-10 18:18 UTC, before any model output was produced.

## Progress

- [x] Phase 2 – Dataset preparation
- [x] Phase 3 – Direct and pivot translation
- [x] Phase 4 – BLEU evaluation
- [x] Phase 5 – LLM judge (5a: blind A/B mapping and reviewer sheets · 5b: 3 rounds × 3 directions × 200 items)
- [ ] Phase 6 – Human calibration (Cohen's kappa)
- [ ] Phase 7 – Error analysis
- [ ] Phase 8 – Bonus experiments
