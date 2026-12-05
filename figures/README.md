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
