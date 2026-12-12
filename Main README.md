# HausaBridge

### Advancing Hausa–English Neural Machine Translation Through Linguistic and Semantic Research

**Researcher:** Darma  
**Project status:** Active Research and Development  
**Current milestone:** Day 12 — Parameter-Efficient Fine-Tuning  
**Research area:** Artificial Intelligence, Natural Language Processing and Low-Resource Machine Translation  
**Programming language:** Python  
**Framework:** PyTorch  
**Primary model:** NLLB-200 Distilled 600M  
**Repository license:** MIT — Original project code only

---

## 1. Project Overview

HausaBridge is an independent artificial intelligence research and development project focused on improving Hausa–English neural machine translation, particularly the translation of Hausa proverbs, idiomatic expressions and culturally dependent figurative language.

Although multilingual neural machine translation systems demonstrate considerable capabilities, translating low-resource languages remains challenging when linguistic meaning extends beyond literal word correspondence.

HausaBridge investigates these challenges through controlled experiments, linguistic annotation, semantic evaluation, responsible corpus preparation and parameter-efficient model adaptation.

The project combines theoretical machine learning foundations with practical implementation and reproducible experimental research.

---

## 2. Research Motivation

Hausa is widely spoken across West Africa and contains rich cultural, linguistic and figurative expressions.

Many Hausa proverbs communicate meanings that cannot be accurately recovered through literal translation alone.

Existing translation systems may produce grammatically fluent English sentences while failing to preserve the intended cultural or semantic meaning.

As a native Hausa speaker, I am particularly interested in investigating how artificial intelligence can better represent these linguistic characteristics.

HausaBridge explores how multilingual language models can be evaluated and adapted to address these challenges responsibly.

---

## 3. Research Objectives

- Investigate pretrained Hausa–English translation performance.
- Identify weaknesses in figurative-language translation.
- Examine multilingual tokenization and contextual representation.
- Evaluate lexical and semantic translation metrics.
- Investigate disagreements between automatic metrics and human judgments.
- Develop culturally informed linguistic evaluation datasets.
- Explore context-assisted translation.
- Establish responsible corpus preparation procedures.
- Investigate dataset contamination and information leakage.
- Implement parameter-efficient fine-tuning.
- Evaluate whether model adaptation improves figurative-language understanding.
- Maintain transparent and reproducible research documentation.

---

## 4. Research Questions

1. How accurately does pretrained NLLB translate ordinary Hausa sentences compared with Hausa proverbs?
2. Can automatic translation metrics reliably identify semantic correctness?
3. Does contextual information improve figurative-language translation?
4. How does corpus quality influence the reliability of machine translation experiments?
5. How can group-aware dataset splitting reduce evaluation contamination?
6. Can Low-Rank Adaptation improve Hausa–English translation using a small controlled corpus?
7. Does adaptation on ordinary Hausa sentences transfer to figurative-language translation?
8. How can linguistic knowledge complement automatic evaluation?

---

## 5. Technology Stack

| Technology | Application |
|---|---|
| Python | Research implementation |
| PyTorch | Neural network development and training |
| Hugging Face Transformers | Multilingual model implementation |
| NLLB-200 | Hausa–English neural machine translation |
| PEFT | Parameter-efficient fine-tuning |
| LoRA | Low-Rank Adaptation |
| Sentence Transformers | Semantic similarity evaluation |
| SacreBLEU | BLEU and chrF evaluation |
| NumPy | Numerical computation |
| Pandas | Dataset processing |
| Matplotlib | Research visualization |
| Scikit-learn | Dataset partitioning and statistical analysis |
| SciPy | Statistical evaluation |
| Safetensors | Model adapter serialization |
| SHA-256 | Artifact integrity verification |
| Google Colab | GPU-based experimentation |
| Google Drive | Persistent experimental checkpoints |
| GitHub | Research documentation and version control |

---

## 6. Research Progress

| Day | Research Topic | Status |
|---|---|---|
| 1 | Baseline Hausa–English Translation | Completed |
| 2 | Tokenization and Dataset Development | Completed |
| 3 | Transformer Architecture and Evaluation Metrics | Completed |
| 4 | Semantic Evaluation and Dataset Expansion | Completed |
| 5 | Context-Assisted Translation | Completed |
| 6 | Neural Networks and Backpropagation | Completed |
| 7 | Translation Training and Fine-Tuning Preparation | Completed |
| 8 | Corpus Discovery and Data Collection | Completed |
| 9 | Corpus Cleaning and Linguistic Annotation | Completed |
| 10 | Dataset Splitting and Data Leakage | Completed |
| 11 | Parameter-Efficient Fine-Tuning and LoRA | Completed |
| 12 | Responsible Corpus Preparation and LoRA Fine-Tuning | Clean-run completion reported |
| 13 | Pretrained versus Fine-Tuned Figurative Translation Evaluation | Planned |
| 14 | Linguistic Error Analysis and Human Evaluation | Planned |

---

# 7. Detailed Research History

## Day 1 — Baseline Hausa–English Translation

### Objective

Establish the initial translation capabilities of a pretrained multilingual neural machine translation model.

### Methodology

- Initialized NLLB-200 Distilled 600M.
- Configured Hausa as the source language.
- Configured English as the target language.
- Generated translations using greedy decoding.
- Compared ordinary sentences and figurative expressions.
- Conducted preliminary semantic evaluation.

### Initial Results

| Evaluation category | Weighted semantic score |
|---|---:|
| Initial combined evaluation | 70.00% |
| Ordinary Hausa sentences | 85.71% |
| Initial proverb evaluation | 33.33% |

Following the introduction of three additional challenging proverbs:

| Evaluation category | Weighted semantic score |
|---|---:|
| Expanded combined evaluation | 53.85% |
| Ordinary sentences | 85.71% |
| Proverbs | 16.67% |

### Key Finding

Pretrained NLLB demonstrated stronger performance on ordinary Hausa sentences than on the selected figurative expressions.

These preliminary ratings were exploratory and involved AI-assisted evaluation rather than an independent linguistic annotation panel.

**Notebook:** [Day 1 — Baseline Translation](notebooks/01_baseline_translation.ipynb)

---

## Day 2 — Tokenization and Dataset Development

### Objective

Investigate how multilingual models represent Hausa text and establish a structured figurative-language development dataset.

### Experiments

- Hausa and English tokenization.
- Token identifier inspection.
- Embedding representation analysis.
- Preliminary lexical similarity evaluation.
- Structured proverb dataset construction.

### Tokenization Results

| Measurement | Result |
|---|---:|
| Sentence pairs examined | 5 |
| Total Hausa tokens | 31 |
| Total English tokens | 34 |
| Embedding dimensions | 1,024 |

### Raw Embedding Similarity

| Hausa word comparison | Cosine similarity |
|---|---:|
| karatu — ilimi | 0.3123 |
| karatu — abinci | 0.1957 |
| karatu — makaranta | 0.3356 |

These measurements represent raw model embedding similarities and should not be interpreted as comprehensive semantic judgments.

### Initial Proverb Dataset

| Rating | Records |
|---|---:|
| Correct | 0 |
| Partially correct | 4 |
| Incorrect | 4 |
| Total | 8 |

Weighted semantic accuracy: **25.00%**

### Key Finding

Multilingual tokenization provides a computational representation of Hausa text, but lexical representations alone do not establish successful figurative-language understanding.

**Notebook:** [Day 2 — Tokenization and Dataset](notebooks/02_tokenization_and_dataset.ipynb)

**Dataset:** [Hausa Proverbs Development Dataset](data/hausa_proverbs_development.csv)

---

## Day 3 — Transformer Architecture and Evaluation Metrics

### Objective

Investigate transformer architecture and evaluate the reliability of automatic translation metrics.

### Architecture Analysis

| Component | Configuration |
|---|---:|
| Encoder layers | 12 |
| Decoder layers | 12 |
| Total transformer layers | 24 |
| Attention heads per module | 16 |
| Hidden dimensions | 1,024 |
| Attention head dimensions | 64 |
| Feed-forward dimensions | 4,096 |
| Attention modules | 36 |
| Attention heads across modules | 576 |

### Attention Analysis

| Measurement | Result |
|---|---:|
| First-layer average incoming EOS attention | 38.34% |
| Final-layer average incoming EOS attention | 55.88% |
| Absolute increase | 17.55 percentage points |

Attention measurements were exploratory and do not establish causal explanations of model behavior.

### Automatic Metric Stress Test

Reference sentence: I love reading.

| Candidate translation | BLEU | chrF |
|---|---:|---:|
| I love reading. | 100.00 | 100.00 |
| I enjoy studying. | 19.00 | 18.51 |
| I do not love reading. | 32.47 | 83.45 |

### Proverb Evaluation

| Metric | Result |
|---|---:|
| Corpus BLEU | 0.88 |
| Corpus chrF | 14.02 |
| Mean sentence BLEU | 3.32 |
| Mean sentence chrF | 14.63 |
| Weighted human semantic score | 25.00% |

### Correlation Analysis

| Metric | Pearson | Spearman |
|---|---:|---:|
| BLEU | 0.1302 | -0.1646 |
| chrF | 0.0002 | 0.0000 |

### Key Finding

Lexical evaluation metrics can assign relatively high scores to semantically contradictory translations when substantial surface-level overlap exists.

**Notebook:** [Day 3 — Transformers and Evaluation](notebooks/03_transformers_and_evaluation.ipynb)

**Dataset:** [Evaluated Hausa Proverbs](data/hausa_proverbs_evaluated.csv)

---

## Day 4 — Semantic Evaluation and Dataset Expansion

### Objective

Investigate embedding-based semantic evaluation and expand the figurative-language development dataset.

### Semantic Model

`sentence-transformers/all-MiniLM-L6-v2`

Embedding dimensions: 384.

### Semantic Similarity Stress Test

Reference: I love reading.

| Candidate | Cosine similarity |
|---|---:|
| I enjoy studying. | 0.5545 |
| I do not love reading. | 0.7330 |
| The car is parked outside. | -0.0027 |

### Key Observation

BLEU
