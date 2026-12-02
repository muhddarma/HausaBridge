## Expanded Semantic Evaluation Dataset

**File:** `hausa_proverbs_semantic_development.csv`

**Date:** December 2, 2026

### Dataset Overview

The expanded HausaBridge development dataset contains 20 Hausa figurative expressions and 15 data columns.

- 14 proverb-labelled expressions.
- 6 contemporary technology-related figurative expressions.
- English figurative reference translations.
- Literal English translations where available.
- NLLB baseline translations.
- Human evaluation ratings and annotation history where available.
- BLEU, chrF, and MiniLM semantic similarity scores.

### Models

- Translation: `facebook/nllb-200-distilled-600M`
- Semantic evaluation: `sentence-transformers/all-MiniLM-L6-v2`

### Human Evaluation Results

| Rating | Count | Percentage |
|---|---:|---:|
| Incorrect (0) | 7 | 35% |
| Partially correct (1) | 7 | 35% |
| Fully correct (2) | 6 | 30% |

Overall weighted human evaluation score: **47.50%**

Fully correct translation rate: **30.00%**

### Automated Evaluation Results

| Metric | Mean score | Pearson | Spearman |
|---|---:|---:|---:|
| Sentence BLEU | 4.2053 | 0.0282 | 0.0594 |
| Sentence chrF | 15.7428 | 0.5412 | 0.5333 |
| MiniLM similarity | 0.2624 | 0.0982 | 0.0973 |

chrF demonstrated the strongest observed positive association with human judgments in the combined dataset and both expression categories.

### Data Quality

- Total expressions: 20
- Duplicate Hausa expressions: 0
- Missing required evaluation values: 0
- All human ratings conform to the 0–2 annotation rubric.

### Research Limitations

This is an exploratory development dataset rather than an independent test benchmark.

Expressions were non-randomly selected, and human annotations were approved by one native Hausa speaker with AI-assisted review. Initial and revised annotations are retained where available.

Some historical metadata is missing because additional annotation fields were introduced during dataset expansion. Missing historical information has not been fabricated.

The traditional provenance of proverb-labelled expressions has not been independently verified. Contemporary expressions are classified separately.

The small sample size, unequal category sizes, and use of a single figurative reference per expression limit the generalizability of the findings.

Future work will focus on larger representative datasets, independent human annotators, multiple reference translations, and improved figurative translation methods.
