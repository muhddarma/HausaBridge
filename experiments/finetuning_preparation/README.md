# Translation Fine-Tuning Preparation

## Overview

This directory contains experimental results
from Day 7 of the HausaBridge research project.

The experiments investigate the mathematical
and practical foundations of neural machine
translation fine-tuning.

## Research Artifacts

| File | Description |
|---|---|
| nllb_tokenization_analysis.csv | Token counts for five Hausa-English demonstration pairs |
| lora_rank_comparison.csv | Parameter efficiency across five synthetic LoRA ranks |
| nllb_decoder_alignment.csv | Decoder input and target label alignment |
| day7_experiment_summary.csv | Selected quantitative experimental results |

## Key Results

### Tokenization

- Demonstration pairs: 5
- Valid Hausa tokens: 44
- Valid English tokens: 44
- Average sequence lengths: 8.8 tokens
- Hausa padding: 26.67%
- English padding: 20.00%

### Synthetic LoRA

- Original matrix parameters: 1,048,576
- LoRA rank: 8
- Trainable adapter parameters: 16,384
- Trainable parameter reduction: 98.4375%
- Initial MSE: 1.438935
- Updated MSE: 1.437612

### Actual NLLB Forward Pass

- Model parameters: 615,073,792
- GPU: Tesla T4
- Precision: FP16
- Allocated GPU memory: 1.1496 GiB
- Valid target positions: 44
- Ignored target positions: 11
- Model loss: 1.16015625
- Independent FP32 loss: 1.1604669094
- Absolute difference: 0.0003106594

Manual decoder preparation matched the
model's internal implementation.

## Reproducibility

The complete experimental implementation
is available in the
[Day 7 notebook](../../notebooks/07_translation_training_and_finetuning_preparation.ipynb).

The demonstration translation pairs are
available in the
[demonstration dataset](../../data/hausa_translation_demonstration.csv).

## Figures

- [LoRA parameter efficiency](../../figures/lora_rank_parameter_efficiency.png)
- [NLLB tokenization comparison](../../figures/nllb_tokenization_comparison.png)

## Limitations

The LoRA experiment is synthetic and does
not represent actual NLLB adaptation.

The NLLB forward pass verifies pipeline
compatibility but does not establish
translation accuracy or generalization.

No NLLB parameters were updated.

The demonstration dataset is not an
independent test set.
