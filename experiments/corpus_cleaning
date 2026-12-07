# Corpus Cleaning and Linguistic Annotation

## HausaBridge — Day 9

**Date:** December 7, 2026

## Research Objective

To develop a reproducible, Unicode-aware, non-destructive
corpus screening and linguistic annotation workflow for
Hausa-English neural machine translation research.

## Experiments

1. Advanced text normalization.
2. Exact duplicates and conflicting translations.
3. Near-duplicate detection.
4. Linguistic error categorization.
5. Annotation consistency and Cohen's Kappa.
6. Multi-stage corpus cleaning pipeline.
7. Research artifact export and integrity verification.

## 1. Unicode-Aware Normalization

A controlled sample of 10 examples containing nine
Hausa special characters was evaluated.

| Metric | Destructive | Safe |
|---|---:|---:|
| Character preservation | 0% | 100% |
| Character loss | 100% | 0% |
| Affected examples | 60% | 0% |

Safe normalization preserved Hausa orthographic
characters while standardizing case and whitespace.

![Normalization](../../figures/hausa_normalization_comparison.png)

## 2. Duplicate and Conflict Detection

| Metric | Result |
|---|---:|
| Controlled translation pairs | 12 |
| Exact duplicates | 2 |
| Normalized duplicates | 4 |
| Additional formatting duplicates | 2 |
| Unique normalized pairs | 8 |
| Potentially conflicting sources | 3 |
| Conflict-affected records | 9 |
| Unique alternatives reviewed | 6 |

Potential conflicts do not necessarily indicate errors.
Valid alternative translations and tense or aspect
ambiguities require contextual linguistic review.

## 3. Near-Duplicate Detection

SequenceMatcher was evaluated using eight controlled
sentence comparisons.

At the exploratory threshold of 80%, six comparisons
were flagged, including two identical normalized pairs.

A negation-related comparison achieved 87.5% textual
similarity despite contradictory meanings.

Textual similarity must not be treated as semantic
equivalence.

![Threshold sensitivity](../../figures/near_duplicate_threshold_sensitivity.png)

## 4. Linguistic Error Categorization

Ten controlled translation pairs were reviewed using
a proposed linguistic error taxonomy.

Five classification disagreements were resolved
through native-speaker review of AI-assisted suggestions.

The weighted semantic score remained 35% because
the semantic ratings were unchanged.

| Error category | Original | Adjudicated |
|---|---:|---:|
| None | 2 | 2 |
| Omission | 2 | 1 |
| Addition | 1 | 2 |
| Mistranslation | 5 | 1 |
| Negation error | 0 | 2 |
| Misalignment | 0 | 1 |
| Multiple errors | 0 | 1 |
| Uncertain | 0 | 0 |

These changes represent classification refinement,
not improvements in translation quality.

![Linguistic errors](../../figures/linguistic_error_distribution.png)

## 5. Simulated Annotation Agreement

| Metric | Result |
|---|---:|
| Simulated comparisons | 10 |
| Observed agreement | 80% |
| Expected chance agreement | 35% |
| Unweighted Cohen's Kappa | 0.6923 |
| Linear weighted Kappa | 0.7727 |
| Quadratic weighted Kappa | 0.8507 |

A second educational simulation containing an extreme
disagreement produced the following coefficients:

| Method | Second simulation |
|---|---:|
| Unweighted Kappa | 0.5522 |
| Linear weighted Kappa | 0.5652 |
| Quadratic weighted Kappa | 0.5775 |

These results demonstrate statistical methodology.
They do not establish actual independent human
inter-annotator reliability.

![Annotation agreement](../../figures/annotation_agreement_comparison.png)

## 6. Integrated Corpus Cleaning Pipeline

The pipeline combines six screening stages:

- Structural validation.
- Unicode-aware normalization.
- Exact and normalized duplicate detection.
- Potential translation conflict detection.
- Near-duplicate screening.
- Review status assignment and auditing.

### Pipeline Results

| Metric | Result |
|---|---:|
| Original records | 20 |
| Retained records | 20 |
| Structurally valid records | 16 |
| Structural issues | 4 |
| Hausa character preservation | 100% |
| Exact duplicates | 1 |
| Normalized duplicates | 2 |
| Potentially conflicting sources | 3 |
| Conflict-affected records | 8 |
| Unique valid sources | 11 |
| Pairwise comparisons | 55 |
| Near-duplicate comparisons | 4 |
| Near-duplicate affected records | 7 |
| Records requiring review | 15 |
| Records passing screening | 5 |
| Records deleted | 0 |
| Training-approved records | 0 |

### Primary Review Status

| Status | Count | Percentage |
|---|---:|---:|
| Conflict review | 6 | 30% |
| Passed automated screening | 5 | 25% |
| Structural issue | 4 | 20% |
| Near-duplicate review | 3 | 15% |
| Duplicate review | 2 | 10% |

![Pipeline results](../../figures/corpus_cleaning_pipeline_results.png)

### Integrated Threshold Sensitivity

| Threshold | Flagged comparisons | Review rate |
|---:|---:|---:|
| 70% | 6 | 75% |
| 80% | 4 | 75% |
| 85% | 2 | 70% |
| 90% | 1 | 65% |
| 95% | 0 | 60% |
| 100% | 0 | 60% |

Reducing the review workload does not necessarily
improve screening quality.

## 7. Research Artifacts

This experiment produced:

- 15 research CSV tables.
- Five research figures exported at 300 DPI.
- One SHA-256 artifact integrity manifest.

All 20 primary research artifacts passed readability
and structural verification checks.

The archive also passed corruption and checksum checks.

See [artifact_integrity_manifest.csv](artifact_integrity_manifest.csv)
for recorded file fingerprints.

## Research Limitations

- Small, deliberately constructed experimental samples.
- AI-assisted controlled translation examples.
- Preliminary single-native-speaker linguistic judgments.
- No independently measured annotation reliability.
- Exploratory similarity thresholds.
- Unvalidated primary review priority.
- Quadratic pairwise comparison growth.
- No representative corpus-wide error estimates.

## Research Integrity

All original pipeline records were preserved.

Passing automated screening does not establish
semantic correctness or training eligibility.

The controlled examples remain separate from the
protected 20-expression development dataset and
the five translation demonstration pairs.

No external corpus redistribution or model
fine-tuning was performed in this experiment.

No records were approved for training.

## Reproducibility

Notebook:

[Day 9 — Corpus Cleaning and Linguistic Annotation](../../notebooks/09_corpus_cleaning_and_linguistic_annotation.ipynb)

## Conclusion

This experiment demonstrates the feasibility of a
non-destructive and auditable corpus screening workflow
for low-resource Hausa-English machine translation.

Further validation using independent native-speaker
annotations and appropriately licensed corpora is
required before training-data selection.
