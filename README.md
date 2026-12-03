# HausaBridge

An open-source Hausa–English neural machine translation research project.

## Motivation

As a native Hausa speaker, I am interested in exploring how artificial intelligence can improve language accessibility for Hausa-speaking communities.

## Project Objectives

- Build a bidirectional Hausa–English translation system.
- Investigate the performance of existing multilingual translation models.
- Create an original Hausa translation evaluation dataset.
- Explore fine-tuning techniques for low-resource languages.
- Develop an accessible web-based translation interface.

## Technologies

- Python
- PyTorch
- Hugging Face Transformers
- NLLB-200
- Google Colab
- Gradio

## Research Question

Can targeted fine-tuning improve the translation of Hausa idiomatic and culturally specific expressions?

## Development Progress

- [x] Project initialization
- [ ] Baseline translation model
- [ ] Dataset collection
- [ ] Model fine-tuning
- [ ] Translation evaluation
- [ ] Web application
- [ ] Research report

## Project Status

Currently under development as an independent AI learning and research project.


## Context-Assisted Translation Experiment

**Date:** December 3, 2026

HausaBridge investigated whether adding Hausa linguistic context could improve figurative translation using NLLB-200-distilled-600M without fine-tuning.

Five previously unsuccessful proverb translations were evaluated under three experimental conditions, producing 15 translation outputs.

| Condition | Extraction rate | Omission rate | Weighted end-to-end score |
|---|---:|---:|---:|
| Baseline | 100% | 0% | 10% |
| Short context | 60% | 20% | 0% |
| Situational context | 0% | 80% | 0% |

Neither contextual augmentation method improved the end-to-end translation scores in this pilot experiment.

The results highlight potential under-translation and context-proverb fusion problems. Original and reviewed human annotations are preserved for transparency.

The experiment is exploratory and limited by its small, deliberately selected development sample, non-blinded AI-assisted annotation, single model and floor effects. The findings should not be generalized to all Hausa proverbs or contextual translation methods.

![Translation Completeness](figures/context_translation_completeness.png)

**Experiment notebook:** [Context-Assisted Translation](notebooks/05_context_assisted_translation.ipynb)

![Translation Completeness](figures/context_translation_completeness.png)
