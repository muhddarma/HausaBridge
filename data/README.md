# HausaBridge Development Dataset

## Overview

This dataset supports research into figurative and cultural meaning preservation in Hausa-English neural machine translation.

## Dataset Statistics

- Total examples: 8
- Language pair: Hausa-English
- Category: Proverbs
- Baseline model: facebook/nllb-200-distilled-600M
- Encoding: UTF-8
- Collection date: November 30, 2026

## Dataset Schema

| Column | Description |
|---|---|
| hausa | Original Hausa proverb |
| english_reference | Intended English meaning |
| category | Expression category |
| baseline_translation | NLLB-200 generated translation |
| human_rating | Human meaning preservation score |

## Evaluation Rubric

- 2: Correct
- 1: Partially correct
- 0: Incorrect

## Preliminary Results

- Correct: 0
- Partially correct: 4
- Incorrect: 4
- Weighted meaning preservation score: 25%

## Limitations

The dataset contains a small, non-random sample of Hausa proverbs. Reference meanings and ratings were provided by a single native Hausa speaker, with AI-assisted preliminary evaluation.

Independent linguistic review and additional annotations are required.

This dataset is intended for exploratory research and development, not independent model evaluation.
