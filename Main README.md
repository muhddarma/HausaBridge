# HausaBridge

### Investigating Hausa–English Neural Machine Translation and Figurative Language Understanding

## Project Overview

HausaBridge is an independent artificial intelligence and natural language processing (NLP) research project investigating the capabilities and limitations of neural machine translation systems for the Hausa language.

The project focuses particularly on Hausa proverbs, idiomatic expressions, figurative language and culturally dependent meanings that may not be adequately preserved by conventional machine translation systems.

HausaBridge combines computational experiments, native-speaker linguistic knowledge, human evaluation and automatic evaluation metrics to investigate these challenges.

## Research Motivation

As a native Hausa speaker, I recognize the importance of language in preserving cultural identity, traditional knowledge and communication.

Hausa proverbs often convey meanings that extend beyond their literal words. Although modern multilingual translation models can translate ordinary sentences, they may struggle to preserve the cultural and figurative meanings of traditional expressions.

This project is motivated by my interest in artificial intelligence, low-resource language processing and the development of more inclusive language technologies for African languages.

## Research Objectives

- Investigate the performance of pretrained Hausa–English translation models.
- Identify common errors in figurative and culturally dependent translations.
- Develop a structured Hausa figurative-language development dataset.
- Explore tokenization, embeddings and transformer attention mechanisms.
- Compare automatic translation evaluation metrics with native-speaker judgments.
- Investigate semantic similarity as a translation evaluation method.
- Explore contextual augmentation and future fine-tuning approaches.
- Investigate corpus quality, provenance and responsible dataset selection.
- Develop reproducible corpus cleaning and linguistic annotation workflows.
- Investigate group-aware dataset splitting and data leakage prevention.
- Explore parameter-efficient fine-tuning.
- Contribute to the development of inclusive African language technologies.

## Technologies and Tools

| Technology | Purpose |
|---|---|
| Python | Programming and experimental implementation |
| PyTorch | Deep learning and tensor operations |
| Hugging Face Transformers | Pretrained language models |
| Hugging Face Datasets | External corpus streaming and version tracking |
| NumPy | Numerical analysis |
| NLLB-200 | Hausa–English neural machine translation |
| SentencePiece | Subword tokenization |
| Pandas | Dataset preparation and analysis |
| Matplotlib | Research visualization |
| SacreBLEU | BLEU and chrF evaluation |
| Sentence Transformers | Semantic similarity evaluation |
| SciPy | Statistical correlation analysis |
| Scikit-learn | Dataset splitting and annotation agreement |
| Unicode normalization | Hausa text preservation |
| SequenceMatcher | Character similarity screening |
| SHA-256 | Research artifact integrity verification |
| Google Colab | Experimental computing environment |
| GitHub | Version control and research documentation |

## Research Model

The primary translation model used in HausaBridge is:

`facebook/nllb-200-distilled-600M`

The model supports multilingual translation, including Hausa and English.

| Language | Model language code |
|---|---|
| Hausa | `hau_Latn` |
| English | `eng_Latn` |

The model is used for pretrained inference and forward-pass verification in the experiments completed so far.

No fine-tuning of its parameters has yet been performed.

---

## Research Progress

### Day 1 — Baseline Translation Evaluation

**Date:** November 29, 2026

The initial experiment investigated the ability of NLLB-200 to translate ordinary Hausa sentences and figurative expressions into English.

A total of 13 expressions were evaluated using a preliminary human-rating rubric.

| Category | Result |
|---|---:|
| Total expressions | 13 |
| Correct translations | 5 |
| Partially correct translations | 4 |
| Incorrect translations | 4 |
| Overall weighted human score | 53.85% |
| Ordinary sentence weighted score | 85.71% |
| Proverb weighted score | 16.67% |

The preliminary results indicated that the model performed better on ordinary sentences than on the selected proverbs.

These initial ratings were exploratory and included AI-assisted judgments.

#### Example

- Hausa: Mahaƙurci, wadaci.
- Model translation: He is patient, he is a man of integrity.
- Intended meaning: A patient person eventually prospers.

The model preserved the concept of patience but failed to communicate the intended relationship between patience and prosperity.

**Notebook:** [Baseline Translation](notebooks/01_baseline_translation.ipynb)

---

### Day 2 — Tokenization, Embeddings and Dataset Development

**Date:** November 30, 2026

This stage investigated how Hausa and English text is represented numerically inside the translation model.

#### Tokenization Analysis

Five Hausa–English sentence pairs were compared.

| Metric | Hausa | English |
|---|---:|---:|
| Total tokens | 31 | 34 |
| Average tokens per sentence | 6.2 | 6.8 |

The selected Hausa sentences required approximately 8.82% fewer tokens than their English counterparts.

This observation applies only to the small sample and does not establish a general tokenization advantage for Hausa.

#### Embedding Analysis

The model's input embedding dimension was identified as 1,024.

Cosine similarity was used to explore relationships between selected Hausa word embeddings.

| Word pair | Cosine similarity |
|---|---:|
| karatu — ilimi | 0.3123 |
| karatu — abinci | 0.1957 |
| karatu — makaranta | 0.3356 |

The selected education-related words showed greater similarity to karatu than the unrelated comparison word abinci.

These results provide preliminary observations about the model's raw input embeddings rather than proof of linguistic understanding.

#### Dataset Development

An initial structured dataset containing eight Hausa proverbs was created.

| Human evaluation category | Count |
|---|---:|
| Correct | 0 |
| Partially correct | 4 |
| Incorrect | 4 |
| Total | 8 |
| Weighted human score | 25.00% |

**Notebook:** [Tokenization and Dataset Development](notebooks/02_tokenization_and_dataset.ipynb)

**Dataset:** [Initial Development Dataset](data/hausa_proverbs_development.csv)

---

### Day 3 — Transformer Architecture and Translation Evaluation

**Date:** December 1, 2026

This stage investigated transformer architecture, attention mechanisms and automatic translation evaluation.

#### Model Architecture

| Architectural component | Value |
|---|---:|
| Model parameters | 615,073,792 |
| Vocabulary size | 256,206 |
| Hidden dimension | 1,024 |
| Encoder layers | 12 |
| Decoder layers | 12 |
| Attention heads per attention module | 16 |
| Attention head dimension | 64 |
| Feed-forward dimension | 4,096 |

#### Attention Analysis

Encoder self-attention was examined using the Hausa sentence:

Ina son karatu.

Attention matrices were visualized and compared between the first and final encoder layers.

The end-of-sequence token received the largest average incoming attention weight in both examined layers.

| Layer | Average incoming attention to end-of-sequence token |
|---|---:|
| First encoder layer | 38.34% |
| Final encoder layer | 55.88% |

The observed increase was approximately 17.55 percentage points using unrounded values.

Attention weights were not interpreted as direct proof of linguistic understanding.

#### Automatic Translation Evaluation

BLEU and chrF were used to evaluate the initial eight-proverb development dataset.

| Evaluation metric | Score |
|---|---:|
| Corpus BLEU | 0.88 |
| Corpus chrF | 14.02 |
| Mean sentence BLEU | 3.32 |
| Mean sentence chrF | 14.63 |
| Weighted human score | 25.00% |

#### Correlation with Human Evaluation

| Metric | Pearson correlation | Spearman correlation |
|---|---:|---:|
| BLEU | 0.1302 | -0.1646 |
| chrF | 0.0002 | 0.0000 |

The results showed limited alignment between automatic evaluation metrics and human judgments within this small development sample.

A controlled example also demonstrated that lexical-overlap metrics can assign higher scores to contradictory sentences than to meaningful paraphrases.

**Notebook:** [Transformers and Evaluation](notebooks/03_transformers_and_evaluation.ipynb)

**Dataset:** [Evaluated Development Dataset](data/hausa_proverbs_evaluated.csv)

---

### Day 4 — Semantic Evaluation and Dataset Expansion

**Date:** December 2, 2026

This stage investigated sentence-level semantic similarity and expanded the HausaBridge development dataset.

#### Semantic Evaluation Model

`sentence-transformers/all-MiniLM-L6-v2`

The model generates 384-dimensional sentence embeddings and was applied to English model predictions and English reference meanings.

#### Controlled Semantic Similarity Experiment

| Sentence pair | Cosine similarity |
|---|---:|
| I love reading. — I enjoy studying. | 0.5545 |
| I love reading. — I do not love reading. | 0.7330 |
| I love reading. — The car is parked outside. | -0.0027 |

The contradictory sentence received a higher similarity score than the meaningful paraphrase.

This demonstrated that embedding-based similarity does not necessarily guarantee semantic equivalence or correct handling of negation.

#### Initial Eight-Expression Evaluation

| Metric | Pearson correlation | Spearman correlation |
|---|---:|---:|
| BLEU | 0.1302 | -0.1646 |
| chrF | 0.0002 | 0.0000 |
| MiniLM semantic similarity | -0.4793 | -0.4364 |

Semantic similarity did not demonstrate reliable agreement with human judgments in this initial sample.

#### Dataset Expansion

The development dataset was expanded from eight to 20 expressions.

| Category | Number of expressions |
|---|---:|
| Hausa proverbs | 14 |
| Contemporary figurative expressions | 6 |
| Total | 20 |

The contemporary expressions explore figurative meanings involving technology, knowledge, productivity and modern life.

They are not presented as verified traditional Hausa proverbs.

#### Human Evaluation Results

| Rating | Count |
|---|---:|
| Correct | 6 |
| Partially correct | 7 |
| Incorrect | 7 |
| Total | 20 |

**Overall weighted human score:** 47.50%

**Fully correct translation rate:** 30.00%

#### Category-Level Comparison

| Category | Weighted human score |
|---|---:|
| Hausa proverbs | 28.57% |
| Contemporary figurative expressions | 91.67% |
| Observed
