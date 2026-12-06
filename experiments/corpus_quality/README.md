# Hausa-English Parallel Corpus Quality Assessment

## Overview

This experiment investigates the structural and semantic quality of an external Hausa-English parallel corpus as part of the HausaBridge research project.

The objective is to identify limitations in automated corpus screening and establish a responsible foundation for future machine translation fine-tuning.

**Experiment date:** December 6, 2026

## Dataset Provenance

- Dataset: `michsethowusu/english-hausa_sentence-pairs_mt560`
- Platform: Hugging Face
- Publisher: michsethowusu
- Reported upstream corpus: MT560
- Declared license: CC BY 4.0
- Dataset revision: `2b194e424d50a2fa2dd22efcbc2608e6307a8df5`
- Access date: December 6, 2026

[Dataset source](https://huggingface.co/datasets/michsethowusu/english-hausa_sentence-pairs_mt560)

The underlying source permissions have not yet been independently verified.

## Methodology

1. Stream the first 100 parallel sentence pairs from the specified dataset revision.
2. Examine missing values, empty records and duplicate sentence pairs.
3. Apply Unicode NFC normalization, case folding and whitespace normalization for diagnostic analysis.
4. Calculate Hausa-to-English whitespace-delimited length ratios.
5. Flag records with length ratios below 0.5 or above 2.0.
6. Review all 11 flagged records and nine randomly selected unflagged records.
7. Assign native-speaker semantic ratings.
8. Evaluate automated screening using classification metrics.
9. Apply stratified sampling weights to estimate quality within the original 100-record sample.

Random seed: 42.

## Human Annotation Rubric

| Rating | Interpretation |
|---|---|
| 2 | Correctly aligned |
| 1 | Partially aligned |
| 0 | Incorrectly aligned |
| NA | Uncertain |

Standalone citation differences were not automatically treated as semantic errors.

Ratings of 0 and 1 were classified as problematic for binary screening evaluation.

## Structural Quality Results

| Metric | Result |
|---|---:|
| Sampled records | 100 |
| Missing records | 0 |
| Empty records | 0 |
| Exact duplicate pairs | 0 |
| Normalized duplicate pairs | 0 |
| Average Hausa length | 26.93 |
| Average English length | 19.21 |
| Length-flagged records | 11 |
| Unflagged records | 89 |

Lengths represent whitespace-delimited units rather than linguistic word counts.

## Human Annotation Results

| Metric | Result |
|---|---:|
| Reviewed records | 20 |
| Correctly aligned | 15 |
| Partially aligned | 4 |
| Incorrectly aligned | 1 |
| Uncertain | 0 |
| Average rating | 1.70/2 |
| Weighted semantic score | 85.00% |
| Fully correct rate | 75.00% |
| Problematic-pair rate | 25.00% |

## Automated Screening Evaluation

### Observed Confusion Matrix

| Prediction | Human problematic | Human correct |
|---|---:|---:|
| Flagged | 2 | 9 |
| Unflagged | 3 | 6 |

### Screening Performance

| Metric | Raw | Sampling-adjusted |
|---|---:|---:|
| Precision | 18.18% | 18.18% |
| Recall | 40.00% | 6.32% |
| Specificity | 40.00% | 86.83% |
| Accuracy | 40.00% | 61.33% |
| F1-score | 25.00% | 9.375% |

## Stratified Sampling Estimates

All 11 flagged records and nine of the 89 unflagged records were reviewed.

Sampling weights were calculated as the group population size divided by the reviewed group size.

| Group | Sampling weight |
|---|---:|
| Length-flagged | 1.0000 |
| Random unflagged | 9.8889 |

Estimated results for the original 100-record sample:

- Problematic-pair rate: 31.67%
- Fully correct rate: 68.33%
- Average human rating: 1.6733/2
- Weighted semantic score: 83.67%

These values are statistical point estimates, not directly observed full-sample measurements.

## Research Findings

- Structural completeness does not necessarily guarantee semantic alignment.
- Length-ratio screening produced nine false positives and three false negatives in the reviewed sample.
- Automatic deletion of all flagged records could remove useful parallel data.
- Additional religious citations may inflate length ratios independently of the main semantic content.
- Sampling design substantially affects the interpretation of classification metrics.
- Length ratios should be treated as diagnostic signals rather than definitive semantic quality indicators.

## Research Artifacts

| File | Description |
|---|---|
| `corpus_provenance.csv` | Dataset origin, revision and permission metadata |
| `corpus_quality_summary.csv` | Consolidated quality statistics |
| `annotation_group_summary.csv` | Flagged and unflagged group comparison |
| `screening_confusion_matrix.csv` | Observed confusion matrix |
| `adjusted_confusion_matrix.csv` | Sampling-adjusted confusion matrix estimates |
| `screening_metrics_comparison.csv` | Raw and adjusted screening metrics |

## Visualizations

![Corpus length distribution](../../figures/corpus_length_distribution.png)

![Length-based screening performance](../../figures/length_screening_performance.png)

![Sampling-adjusted screening comparison](../../figures/sampling_adjusted_screening.png)

## Limitations

- The initial 100 records constitute a convenience sample.
- Only 20 records were manually reviewed.
- Flagged records were deliberately oversampled.
- Only nine unflagged records informed the corresponding weighted estimates.
- Confidence intervals have not been calculated.
- The annotations were provided by one native Hausa speaker.
- Independent reviewer agreement remains unverified.
- Some reviewer notes require more detailed linguistic explanations.
- Religious-domain concentration may limit generalizability.
- Underlying corpus permissions remain unverified.

## Data Governance

External sentence text is excluded from public research exports.

No external records have been approved for training or redistribution under the current project policy.

The existing HausaBridge development expressions and demonstration pairs remain separate from the external corpus assessment.

## Conclusion

This exploratory experiment demonstrates the importance of combining structural diagnostics, human semantic evaluation, statistical sampling methods and responsible data governance when preparing low-resource machine translation corpora.

No NLLB model fine-tuning was performed during this experiment.
