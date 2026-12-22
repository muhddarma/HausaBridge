# HausaBridge Research Figures

## Overview

This directory contains visualizations generated during HausaBridge research experiments.

The figures support the interpretation and documentation of experimental results involving Hausa natural language processing, machine translation and figurative language evaluation.

## Available Figures

### Context-Assisted Translation Completeness

**Date:** December 3, 2026

**File:** `context_translation_completeness.png`

![Context-Assisted Translation Completeness](context_translation_completeness.png)

This stacked bar chart compares proverb translation completeness across three experimental conditions:

- Baseline translation.
- Short-context translation.
- Situational-context translation.

Each condition contains five expressions.

| Extraction status | Baseline | Short context | Situational context |
|---|---:|---:|---:|
| Extractable | 5 | 3 | 0 |
| Omitted | 0 | 1 | 4 |
| Fused | 0 | 0 | 1 |
| Uncertain | 0 | 1 | 0 |

The results indicate that the tested contextual augmentation methods were associated with reduced proverb extraction success in this pilot experiment.

The findings are limited to the selected development examples and should not be generalized to all Hausa expressions.

**Source notebook:** [Context-Assisted Translation](../notebooks/05_context_assisted_translation.ipynb)

**Source data:** [Experimental Summary](../data/hausa_context_experiment_summary.csv)

## Visualization Policy

Research visualizations are generated from experimental data using Python and Matplotlib.

Figures should preserve the original experimental results, use clearly labeled axes and include appropriate explanations of limitations.

Future figures will be added to this directory as the research progresses.

---

**Last updated:** December 3, 2026

## Day 6: Neural Network Training

### Training Loss

![Training Loss](quadratic_training_loss.png)

Training MSE decreased from 17.336542
to 0.001415 over 500 epochs.

### Interpolation and Extrapolation

![Generalization](quadratic_generalization.png)

The trained neural network performed well
within its training range but demonstrated
larger errors outside that range.

Source:
[Day 6 Notebook](../notebooks/06_neural_networks_and_backpropagation.ipynb)

Experimental data:
[Quadratic Experiment](../experiments/quadratic/)

## Day 7 — Fine-Tuning Preparation Figures

### NLLB Hausa-English Tokenization Comparison

![Tokenization comparison](nllb_tokenization_comparison.png)

Compares non-padding token counts across
five reviewed Hausa-English demonstration
translation pairs.

Both languages contained 44 valid tokens
in this small batch, including language
identifiers and EOS tokens.

### LoRA Rank Parameter Efficiency

![LoRA parameter efficiency](lora_rank_parameter_efficiency.png)

Compares trainable adapter parameter counts
for ranks 4, 8, 16, 32 and 64.

The experiment uses a synthetic weight
matrix with dimensions 1024 x 1024.

The figure demonstrates parameter scaling,
not actual translation quality.

### Reproducibility

Both figures were generated in the
[Day 7 notebook](../notebooks/07_translation_training_and_finetuning_preparation.ipynb).

Supporting results are available in the
[fine-tuning preparation directory](../experiments/finetuning_preparation/).

## Day 8 — Corpus Quality Assessment

### Corpus Length Distribution

**File:** `corpus_length_distribution.png`

Compares Hausa and English whitespace-delimited sentence lengths across the first 100 streamed parallel records using shared histogram bin boundaries.

![Corpus length distribution](corpus_length_distribution.png)

### Length-Based Screening Performance

**File:** `length_screening_performance.png`

Displays precision, recall, specificity, accuracy and F1-score for length-based screening using 20 disproportionately sampled human-reviewed records.

![Length-based screening performance](length_screening_performance.png)

### Sampling-Adjusted Screening Comparison

**File:** `sampling_adjusted_screening.png`

Compares raw annotation-sample metrics with stratified point estimates for the original 100-record sample.

![Sampling-adjusted screening comparison](sampling_adjusted_screening.png)

The adjusted metrics account for different sampling proportions but do not establish full-corpus performance.

## Day 9 — Corpus Cleaning and Linguistic Annotation

### Hausa Character Preservation

![Normalization](hausa_normalization_comparison.png)

Comparison of destructive ASCII normalization and
Unicode-aware normalization on controlled Hausa text.

### Near-Duplicate Threshold Sensitivity

![Threshold sensitivity](near_duplicate_threshold_sensitivity.png)

Effect of similarity thresholds on flagged sentence
comparisons, including negation-related examples.

### Linguistic Error Distribution

![Linguistic errors](linguistic_error_distribution.png)

Comparison of preliminary and adjudicated linguistic
error classifications for ten controlled pairs.

### Simulated Annotation Agreement

![Annotation agreement](annotation_agreement_comparison.png)

Comparison of unweighted, linear weighted, and
quadratic weighted Cohen's Kappa using simulated
annotation sequences.

This figure does not represent independently
measured human annotation reliability.

### Integrated Corpus Cleaning Pipeline

![Pipeline results](corpus_cleaning_pipeline_results.png)

Primary review status distribution for 20 controlled
translation pairs processed by the six-stage pipeline.

All figures were exported at 300 DPI.

## Day 10 — Dataset Splitting and Data Leakage

### Figure 1 — Exact Cross-Split Leakage

![Exact Cross-Split Leakage](exact_cross_split_leakage.png)

Compares exact source, target and parallel-pair overlap across conventional random dataset partitions.

### Figure 2 — Normalized Cross-Split Leakage

![Normalized Cross-Split Leakage](normalized_cross_split_leakage.png)

Demonstrates the effect of Unicode-aware normalization on leakage detection. Combined evaluation pair overlap increased from 33.33% to 66.67%.

### Figure 3 — Similarity Threshold Sensitivity

![Similarity Threshold Sensitivity](similarity_threshold_sensitivity.png)

Compares precision, recall, F1 score and evaluation flag rates across character similarity thresholds.

The highest observed F1 score was 94.74% at a threshold of 75% in the controlled corpus.

### Figure 4 — Splitting Strategy Leakage Comparison

![Splitting Strategy Leakage Comparison](splitting_strategy_leakage_comparison.png)

Compares nine detected overlap metrics between conventional random splitting and group-aware splitting.

All nine audited metrics returned zero for the group-aware evaluation records.

### Figure 5 — Sentence Group Distribution Comparison

![Sentence Group Distribution Comparison](sentence_group_distribution_comparison.png)

Visualizes the distribution of ten predefined sentence groups across training, validation and test partitions.

Conventional random splitting produced five cross-partition groups, while group-aware splitting kept every predefined group within one partition.

### Research Interpretation

These figures represent exploratory experiments using 30 controlled parallel records.

The results demonstrate reduced detected overlap rather than proof of complete leakage prevention or improved translation accuracy.

All original records were preserved. No actual NLLB fine-tuning was performed.

## Day 11 — Parameter-Efficient Fine-Tuning and LoRA Configuration

### Figure 1 — LoRA Parameter Efficiency

![LoRA Parameter Efficiency](lora_parameter_efficiency.png)

Compares the trainable parameter requirements of full NLLB fine-tuning and rank-8 LoRA adaptation using a logarithmic scale.

### Figure 2 — LoRA Rank Sensitivity

![LoRA Rank Sensitivity](lora_rank_sensitivity.png)

Illustrates the analytical relationship between LoRA rank and adapter parameter count.

Only the selected rank-8 configuration was instantiated for experimental verification.

### Figure 3 — Target Module Comparison

![LoRA Target Module Comparison](lora_target_module_comparison.png)

Compares estimated adapter parameter requirements across alternative attention projection selections.

### Figure 4 — Forward-Pass Comparison

![LoRA Forward-Pass Comparison](lora_forward_pass_comparison.png)

Compares cross-entropy loss before and after standard LoRA initialization using the same demonstration batch.

### Figure 5 — Gradient Propagation

![LoRA Gradient Propagation](lora_gradient_propagation.png)

Illustrates gradient propagation across frozen pretrained parameters and LoRA A and B matrices.

The reported gradient statistic is the sum of individual parameter-tensor gradient norms.

### Research Interpretation

These figures investigate adapter configuration, parameter efficiency and computational consistency.

They do not establish translation accuracy improvement or comparative training memory savings.

No optimizer updates or corpus-based NLLB fine-tuning were performed.

## Day 12 — LoRA Fine-Tuning Pilot

### Training Loss

`pilot_lora_training_loss.png`

Displays batch-level training loss across 120 optimizer steps and a ten-step moving average.

### Validation Loss

`pilot_lora_validation_loss.png`

Displays validation loss across five epochs, the pretrained baseline and the checkpoint selected using minimum validation loss.

### Translation Metric Comparison

`pilot_translation_metric_comparison.png`

Compares pretrained and LoRA-adapted NLLB using BLEU, chrF and normalized exact-match percentage.

### Dataset Distribution

`pilot_dataset_distribution.png`

Illustrates the group-aware distribution of 48 training, six validation and six test records.

### Model Loss Comparison

`pilot_model_loss_comparison.png`

Compares pretrained and adapted cross-entropy losses across the training, validation and test partitions.

All figures are generated programmatically from experimental results and exported at 300 DPI.

The findings describe a small controlled pilot rather than a representative Hausa translation benchmark.

## Day 13 — Comparative Figurative Translation Evaluation

### Lexical Metric Comparison

`figurative_lexical_metric_comparison.png`

Compares pretrained and LoRA-adapted NLLB using corpus BLEU, corpus chrF and normalized exact-match percentage.

### Semantic Similarity Comparison

`figurative_semantic_comparison.png`

Compares mean reference-based cosine similarity for both models.

### Paired Semantic Changes

`figurative_paired_semantic_changes.png`

Displays the difference in semantic similarity for each of the 20 development examples.

### Category-Level Comparison

`figurative_category_comparison.png`

Compares mean semantic similarity across figurative-language categories.

### Metric Change Distribution

`figurative_metric_change_distribution.png`

Displays the number of improved, unchanged and declined automatic metric scores.

### Bootstrap Uncertainty

`figurative_bootstrap_uncertainty.png`

Displays 95% paired bootstrap percentile intervals for mean sentence-level metric changes using 10,000 resampling iterations.

Cosine similarity changes are multiplied by 100 for visualization and are not interpreted as accuracy percentages.

All figures are generated programmatically and exported at 300 DPI.

Automatic metric improvements do not establish human-verified semantic correctness.

## Day 15 — Research Consolidation and Improvement Strategy

### Ordinary versus Figurative Transfer

`ordinary_figurative_transfer_comparison.png`

Compares observed BLEU and chrF changes on the ordinary pilot test partition and figurative-language development dataset.

### Semantic Failure Outcomes

`semantic_failure_outcomes.png`

Displays preserved correctness, resolved failures, newly introduced semantic failures and persistent failures.

### Linguistic Improvement Priorities

`linguistic_improvement_priorities.png`

Displays exploratory severity-weighted priorities derived from previously recorded human linguistic annotations.

### Automatic Metric Improvement Reliability

`automatic_metric_improvement_reliability.png`

Compares automatic improvement signals with human-rated translation improvements.

### Annotation Consistency Sensitivity

`annotation_consistency_sensitivity.png`

Compares original human semantic score changes with a secondary analysis excluding identical-output rating disagreements.

### Future Corpus Composition

`future_corpus_composition.png`

Illustrates the proposed distribution of 200 future corpus records across ordinary, figurative, contrastive and culturally contextualized examples.

All figures are generated programmatically and exported at 300 DPI.

Proposed research interventions are not presented as experimentally verified improvements.

## Day 16 — Figurative-Language Corpus Development

### Candidate Corpus Composition

`day16_candidate_corpus_composition.png`

Displays the distribution of 200 AI-assisted candidate sentence pairs across four research categories.

### Automated Quality Screening

`day16_quality_screening.png`

Displays the number of records flagged by duplicate detection, translation conflict screening, overlap detection and other automated quality checks.

### Protected Dataset Similarity

`day16_protected_similarity_distribution.png`

Displays maximum character-similarity scores between candidate Hausa sources and the protected development dataset.

### Internal Similarity Distribution

`day16_internal_similarity_distribution.png`

Compares character-similarity distributions within and between original construction groups.

### Provisional Partition Distribution

`day16_provisional_partition_distribution.png`

Displays provisional training, validation, test, quarantine and pending partition assignments where applicable.

### Corpus Authorization Status

`day16_corpus_authorization_status.png`

## Day 17 — Corpus Validation and Training Authorization

### Human Review Progress

`day17_human_review_progress.png`

Displays actual completed and pending linguistic reviews.

### Corpus Authorization Status

`day17_authorization_status.png`

Displays the current authorization status of candidate records.

### Category-Level Readiness

`day17_category_readiness.png`

Compares candidate availability, human review completion, confirmed linguistic quality and training approval across corpus categories.

### Protected Dataset Overlap Reassessment

`day17_protected_overlap_reassessment.png`

Displays maximum character-similarity scores between candidate sources and the protected development dataset.

### Training Authorization Requirements

`day17_training_authorization_gate.png`

Displays satisfied and outstanding requirements for responsible model training.

All figures are generated programmatically and exported at 300 DPI.

Completion of automated validation does not establish linguistic correctness or training authorization.

Distinguishes candidate corpus construction from genuine linguistic review, permission verification and training approval.

All figures are generated programmatically and exported at 300 DPI.

Automated screening does not establish linguistic correctness, semantic independence or training authorization.
