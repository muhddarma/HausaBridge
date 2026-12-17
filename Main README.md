# HausaBridge

## Advancing Hausa–English Neural Machine Translation Through Linguistic and Semantic Research

**Researcher:** Darma  
**Research focus:** Artificial Intelligence, Natural Language Processing, Low-Resource Neural Machine Translation and Computational Linguistics  
**Current milestone:** Day 16 — Figurative-Language Corpus Development and Quality Assurance  
**Last updated:** December 17, 2026  
**Project status:** Active Research and Development  
**License:** MIT — Original Project Code Only

---

# 1. Project Overview

HausaBridge is an independent artificial intelligence research and educational project investigating the challenges of Hausa–English neural machine translation, with particular emphasis on traditional proverbs, figurative expressions, cultural context and semantic meaning preservation.

The project combines theoretical artificial intelligence education, practical computational experimentation, responsible dataset engineering, transformer architecture analysis, parameter-efficient fine-tuning, statistical evaluation and human linguistic assessment.

Rather than focusing exclusively on improving automatic translation scores, HausaBridge investigates whether multilingual neural machine translation systems can accurately preserve the intended meaning of culturally significant Hausa expressions.

The project follows a progressive research methodology emphasizing:

- Scientific integrity.
- Experimental reproducibility.
- Responsible dataset development.
- Linguistic and cultural sensitivity.
- Transparent research documentation.
- Evidence-informed model improvement.
- Honest reporting of positive, negative and inconclusive findings.

---

# 2. Research Motivation

Hausa is a widely spoken African language that remains comparatively underrepresented in modern natural language processing research.

Despite considerable advances in multilingual artificial intelligence, machine translation systems continue to encounter challenges involving:

- Traditional Hausa proverbs.
- Figurative and idiomatic expressions.
- Culturally dependent meanings.
- Semantic ambiguity.
- Context-dependent interpretation.
- Hausa orthographic characters.
- Limited high-quality parallel corpora.
- Linguistic and dialectal variation.
- Insufficient human semantic evaluation.
- Limitations of automatic translation metrics.

HausaBridge investigates these challenges through controlled computational and linguistic experiments.

As a native Hausa speaker, the researcher brings linguistic familiarity and cultural understanding to the project.

The long-term ambition is to contribute toward more inclusive, culturally sensitive and linguistically accurate artificial intelligence systems for African languages.

---

# 3. Research Objectives

The primary research objectives are to:

1. Investigate pretrained Hausa–English neural machine translation performance.
2. Understand transformer architectures and multilingual tokenization.
3. Examine word embeddings and attention mechanisms.
4. Identify weaknesses in figurative-language translation.
5. Develop structured Hausa linguistic research datasets.
6. Investigate lexical and semantic evaluation metrics.
7. Examine context-assisted translation approaches.
8. Understand neural network optimization and backpropagation.
9. Develop responsible corpus preparation methodologies.
10. Investigate duplicate detection and data leakage prevention.
11. Implement parameter-efficient fine-tuning using LoRA.
12. Conduct controlled NLLB adaptation experiments.
13. Compare pretrained and adapted translation performance.
14. Conduct structured human semantic evaluation.
15. Investigate persistent linguistic translation failures.
16. Develop evidence-informed model improvement strategies.
17. Construct new figurative-language candidate corpora.
18. Establish responsible training authorization procedures.
19. Maintain reproducible research artifacts.
20. Investigate pathways toward improved low-resource translation systems.

---

# 4. Research Questions

HausaBridge investigates the following questions:

- How effectively does pretrained NLLB translate ordinary Hausa sentences?
- Why do multilingual translation systems struggle with Hausa figurative expressions?
- Can lexical evaluation metrics accurately measure semantic correctness?
- Can sentence embeddings distinguish valid paraphrases from contradictions?
- Does additional contextual information improve figurative translation?
- How does multilingual tokenization represent Hausa linguistic features?
- How can corpus quality and dataset integrity be improved?
- Can group-aware partitioning reduce information leakage?
- Can parameter-efficient fine-tuning improve Hausa–English translation?
- Does ordinary-language adaptation transfer to figurative-language translation?
- Which linguistic errors remain after model adaptation?
- How closely do automatic metrics correspond to human semantic judgments?
- Can mixed ordinary and figurative-language adaptation improve meaning preservation?
- What corpus development and evaluation procedures are required for trustworthy conclusions?

---

# 5. Technology Stack

| Technology | Research application |
|---|---|
| Python | Research programming |
| PyTorch | Neural network computation |
| Hugging Face Transformers | Pretrained transformer models |
| NLLB-200 | Multilingual machine translation |
| PEFT | Parameter-efficient fine-tuning |
| LoRA | Low-Rank Adaptation |
| Sentence Transformers | Semantic representation |
| MiniLM | Sentence embeddings |
| SacreBLEU | Translation evaluation |
| BLEU | Lexical translation evaluation |
| chrF | Character-level translation evaluation |
| NumPy | Numerical computation |
| Pandas | Dataset engineering |
| SciPy | Statistical analysis |
| Scikit-learn | Group-aware dataset partitioning |
| Matplotlib | Research visualization |
| ipywidgets | Interactive human annotation |
| Safetensors | Model weight serialization |
| Google Colab | Experimental computing |
| Google Drive | Persistent research backups |
| GitHub | Research documentation and version control |
| SHA-256 | Research artifact integrity verification |

## Primary Translation Model

| Component | Configuration |
|---|---|
| Model | facebook/nllb-200-distilled-600M |
| Architecture | Encoder–decoder transformer |
| Base parameters | 615,073,792 |
| Encoder layers | 12 |
| Decoder layers | 12 |
| Attention heads | 16 per attention module |
| Hidden dimension | 1,024 |
| Feed-forward dimension | 4,096 |
| Source language | Hausa — hau_Latn |
| Target language | English — eng_Latn |

## Semantic Evaluation Model

- Model: `sentence-transformers/all-MiniLM-L6-v2`
- Embedding dimension: 384
- Evaluation method: Reference-based cosine similarity

---

# 6. Research Progress

| Day | Research milestone | Status |
|---|---|---|
| 01 | Baseline Hausa–English Translation | Completed |
| 02 | Tokenization, Embeddings and Dataset Development | Completed |
| 03 | Transformer Architecture and Translation Evaluation | Completed |
| 04 | Semantic Evaluation and Dataset Expansion | Completed |
| 05 | Context-Assisted Translation and Optimization | Completed |
| 06 | Neural Networks and Backpropagation | Completed |
| 07 | Translation Training and Fine-Tuning Preparation | Completed |
| 08 | Corpus Discovery and Quality Assessment | Completed |
| 09 | Corpus Cleaning and Linguistic Annotation | Completed |
| 10 | Dataset Splitting and Data Leakage Prevention | Completed |
| 11 | Parameter-Efficient Fine-Tuning and LoRA | Completed |
| 12 | Controlled NLLB LoRA Fine-Tuning Pilot | Completed |
| 13 | Pretrained versus Adapted Figurative Translation Evaluation | Completed |
| 14 | Linguistic Error Analysis and Human Semantic Evaluation | Completed |
| 15 | Research Consolidation and Model Improvement Strategy | Completed |
| 16 | Figurative-Language Corpus Development and Quality Assurance | Implementation prepared |
| 17 | Corpus Validation and Training Authorization | Planned |

Completion of Day 15, including verification checks and GitHub publication, was reported by the researcher.

Day 16 experimental completion remains subject to successful notebook execution and artifact verification.

---

# 7. Detailed Research History

## Day 1 — Baseline Hausa–English Translation

### Objectives

- Establish a working neural machine translation environment.
- Investigate pretrained translation capabilities.
- Compare ordinary sentences with figurative expressions.
- Introduce structured semantic evaluation.

### Preliminary Results

| Evaluation | Weighted semantic score |
|---|---:|
| Initial ordinary sentence evaluation | 85.71% |
| Initial proverb evaluation | 33.33% |
| Initial combined evaluation | 70.00% |
| Expanded ordinary sentence evaluation | 85.71% |
| Expanded proverb evaluation | 16.67% |
| Expanded combined evaluation | 53.85% |

These preliminary evaluations included AI-assisted judgments and do not represent independently validated benchmark results.

### Key Finding

Preliminary testing indicated that ordinary Hausa sentences were generally easier to translate than culturally dependent figurative expressions.

### Research Artifact

`notebooks/01_baseline_translation.ipynb`

---

## Day 2 — Tokenization, Embeddings and Dataset Development

### Objectives

- Investigate multilingual tokenization.
- Examine word embedding representations.
- Calculate cosine similarity.
- Expand the Hausa proverb development dataset.

### Tokenization Results

| Measurement | Result |
|---|---:|
| Sentence pairs | 5 |
| Hausa tokens | 31 |
| English tokens | 34 |
| Hausa-to-English token ratio | 0.9118 |
| Embedding dimension | 1,024 |

### Embedding Similarity

| Hausa word comparison | Cosine similarity |
|---|---:|
| Karatu — Ilimi | 0.3123 |
| Karatu — Abinci | 0.1957 |
| Karatu — Makaranta | 0.3356 |

### Proverb Evaluation

| Measurement | Result |
|---|---:|
| Proverbs evaluated | 8 |
| Correct | 0 |
| Partially correct | 4 |
| Incorrect | 4 |
| Weighted semantic score | 25.00% |

### Key Finding

Multilingual tokenization and embedding representations provide useful linguistic insights but do not independently establish accurate semantic understanding.

### Research Artifacts

- `notebooks/02_tokenization_and_dataset.ipynb`
- `data/hausa_proverbs_development.csv`

---

## Day 3 — Transformer Architecture and Translation Evaluation

### Objectives

- Investigate transformer architecture.
- Understand attention mechanisms.
- Analyze model parameters.
- Examine automatic translation evaluation limitations.

### Architecture Analysis

| Component | Result |
|---|---:|
| Base parameters | 615,073,792 |
| Encoder layers | 12 |
| Decoder layers | 12 |
| Attention heads per module | 16 |
| Hidden dimension | 1,024 |
| Attention head dimension | 64 |
| Feed-forward dimension | 4,096 |
| Attention modules | 36 |
| Attention heads across modules | 576 |

### Attention Investigation

| Measurement | Result |
|---|---:|
| Initial EOS attention | 38.34% |
| Subsequent EOS attention | 55.88% |
| Approximate increase | 17.55 percentage points |

### Automatic Metric Stress Test

Reference: I love reading.

| Candidate | BLEU | chrF |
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

### Metric Correlations

| Metric | Pearson | Spearman |
|---|---:|---:|
| BLEU | 0.1302 | -0.1646 |
| chrF | 0.0002 | 0.0000 |

### Key Finding

Lexical similarity can reward contradictory translations while assigning lower scores to semantically related paraphrases.

Automatic lexical metrics must therefore be interpreted alongside linguistic evaluation.

### Research Artifacts

- `notebooks/03_transformers_and_evaluation.ipynb`
- `data/hausa_proverbs_evaluated.csv`

---

## Day 4 — Semantic Evaluation and Dataset Expansion

### Objectives

- Investigate sentence-level semantic embeddings.
- Examine semantic similarity limitations.
- Expand the figurative-language development dataset.
- Compare automatic metrics with human semantic ratings.

### Semantic Model

`sentence-transformers/all-MiniLM-L6-v2`

Embedding dimensions: 384.

### Semantic Stress Test

| Candidate type | Cosine similarity |
|---|---:|
| Paraphrase | 0.5545 |
| Contradiction | 0.7330 |
| Unrelated sentence | -0.0027 |

### Expanded Dataset

| Category | Records | Weighted semantic score |
|---|---:|---:|
| Traditional Hausa proverbs | 14 | 28.57% |
| AI-assisted contemporary expressions | 6 | 91.67% |
| Combined development dataset | 20 | 47.50% |

### Human Rating Distribution

| Rating | Records |
|---|---:|
| Correct | 6 |
| Partially correct | 7 |
| Incorrect | 7 |

### Automatic Evaluation

| Metric | Result |
|---|---:|
| Mean sentence BLEU | 4.2053 |
| Mean sentence chrF | 15.7428 |
| Mean semantic similarity | 0.2624 |
| Fully correct translations | 30.00% |

### Correlations with Human Ratings

| Metric | Pearson | Spearman |
|---|---:|---:|
| BLEU | 0.0282 | 0.0594 |
| chrF | 0.5412 | 0.5333 |
| Semantic similarity | 0.0982 | 0.0973 |

### Key Finding

Semantic embeddings can identify related language but may fail to distinguish semantic contradictions from legitimate paraphrases.

The 20-record dataset was designated as a protected development resource.

### Research Artifacts

- `notebooks/04_semantic_evaluation_and_dataset_expansion.ipynb`
- `data/hausa_proverbs_semantic_development.csv`

---

## Day 5 — Context-Assisted Translation and Optimization

### Objectives

- Investigate whether contextual information improves figurative translation.
- Compare different context conditions.
- Introduce gradient-based optimization.

### Context Experiment

Five challenging figurative expressions were evaluated under three conditions.

| Condition | Extraction success | Omission rate | Weighted semantic score |
|---|---:|---:|---:|
| A — Expression alone | 100% | 0% | 10% |
| B — Short context | 60% | 20% | 0% |
| C — Expanded context | 0% | 80% | 0% |

### Paired Comparison

| Comparison | Improved | Unchanged | Deteriorated |
|---|---:|---:|---:|
| Condition B versus A | 0 | 4 | 1 |
| Condition C versus A | 0 | 4 | 1 |

### Optimization Demonstration

| Measurement | Result |
|---|---:|
| Target value | 10 |
| Initial parameter | 0 |
| Learning rate | 0.1 |
| Optimization steps | 20 |
| Final parameter | 9.884708 |
| Final loss | 0.013292 |
| Loss reduction | 99.9867% |

### Key Finding

Additional context did not improve the examined translations under the tested conditions.

Longer contextual inputs introduced additional extraction and omission difficulties.

### Research Artifacts

- `notebooks/05_context_assisted_translation.ipynb`
- `data/hausa_context_experiment_raw.csv`
- `data/hausa_context_experiment_annotated.csv`
- `data/hausa_context_experiment_summary.csv`
- `data/hausa_context_experiment_paired.csv`

---

## Day 6 — Neural Networks and Backpropagation

### Objectives

- Understand forward propagation.
- Investigate loss functions and gradients.
- Implement neural network optimization.
- Examine interpolation and extrapolation.

### Single-Neuron Experiment

| Measurement | Result |
|---|---:|
| Initial prediction | 3.50 |
| Target | 5.00 |
| Initial loss | 2.25 |
| Updated prediction | 3.92 |
| Updated loss | 1.1664 |
| Loss reduction | 48.16% |

### Nonlinear Neural Network

| Configuration | Value |
|---|---|
| Architecture | 1 → 16 → 16 → 1 |
| Activation | ReLU |
| Training samples | 100 |
| Trainable parameters | 321 |
| Optimizer | Adam |
| Learning rate | 0.01 |
| Training epochs | 500 |

### Training Results

| Measurement | Result |
|---|---:|
| Initial loss | 17.336542 |
| Final loss | 0.001415 |
| Loss reduction | 99.9918% |

### Generalization Experiment

| Evaluation | MSE | MAE |
|---|---:|---:|
| Interpolation | 0.000895 | 0.028023 |
| Extrapolation | 15.626312 | 3.319975 |

### Key Finding

Low training loss does not guarantee reliable performance outside the training distribution.

### Research Artifacts

- `notebooks/06_neural_networks_and_backpropagation.ipynb`
- `experiments/quadratic/`

---

## Day 7 — Translation Training and Fine-Tuning Preparation

### Objectives

- Investigate sequence-to-sequence training.
- Understand target labels and padding.
- Examine numerical precision.
- Introduce parameter-efficient adaptation.

### Model Configuration

| Component | Result |
|---|---:|
| Base parameters | 615,073,792 |
| Model vocabulary size | 256,206 |
| Tokenizer vocabulary size | 256,204 |
| Hausa language token ID | 256,066 |
| English language token ID | 256,047 |

### Training Batch Preparation

| Measurement | Result |
|---|---|
| Demonstration sentence pairs | 5 |
| Source tensor shape | 5 × 12 |
| Target tensor shape | 5 × 11 |
| Valid target tokens | 44 |
| Ignored padding tokens | 11 |

### Synthetic LoRA Demonstration

| Measurement | Result |
|---|---:|
| Original matrix parameters | 1,048,576 |
| LoRA rank | 8 |
| Adapter parameters | 16,384 |
| Trainable proportion | 1.5625% |
| Parameter reduction | 98.4375% |

### Numerical Precision Comparison

| Precision | Loss |
|---|---:|
| FP16 | 1.160156 |
| FP32 | 1.160467 |

### Key Finding

Parameter-efficient adaptation provides a computationally practical alternative to updating every parameter of a large pretrained model.

No NLLB optimizer updates were performed during this preparation stage.

### Research Artifacts

- `notebooks/07_translation_training_and_finetuning_preparation.ipynb`
- `data/hausa_translation_demonstration.csv`
- `experiments/finetuning_preparation/`

---

## Day 8 — Corpus Discovery and Quality Assessment

### Objectives

- Discover external Hausa–English parallel corpora.
- Investigate corpus provenance.
- Examine linguistic quality and domain bias.
- Evaluate automated quality-screening methods.

### Investigated Dataset

`michsethowusu/english-hausa_sentence-pairs_mt560`

Dataset revision:

`2b194e424d50a2fa2dd22efcbc2608e6307a8df5`

The dataset declared a CC BY 4.0 license. Upstream provenance and redistribution permissions require further verification.

### Corpus Audit

| Measurement | Result |
|---|---:|
| Sampled records | 100 |
| Missing records | 0 |
| Exact duplicates | 0 |
| Mean Hausa sentence length | 26.93 |
| Mean English sentence length | 19.21 |
| Mean length ratio | 1.4650 |
| Automatically flagged records | 11 |
| Unflagged records | 89 |

### Linguistic Review

| Rating | Records |
|---|---:|
| Correct | 15 |
| Partially correct | 4 |
| Incorrect | 1 |
| Total reviewed | 20 |

### Quality-Screening Performance

| Metric | Raw estimate | Adjusted estimate |
|---|---:|---:|
| Precision | 18.18% | 18.18% |
| Recall | 40.00% | 6.32% |
| Specificity | 40.00% | 86.83% |
| Accuracy | 40.00% | 61.33% |
| F1 score | 25.00% | 9.38% |
| Weighted semantic quality | 85.00% | 83.67% |
| Fully correct | 75.00% | 68.33% |
| Problematic translations | 25.00% | 31.67% |

### Key Finding

Simple automated length-based screening demonstrated limited reliability for identifying linguistic and semantic translation problems.

The examined corpus also exhibited domain concentration.

No external corpus records were used for model training during this stage.

### Research Artifacts

- `notebooks/08_corpus_discovery_and_data_collection.ipynb`
- `experiments/corpus_quality/`

---

## Day 9 — Corpus Cleaning and Linguistic Annotation

### Objectives

- Investigate Unicode normalization.
- Identify duplicate and conflicting translations.
- Develop linguistic annotation procedures.
- Introduce annotation agreement statistics.

### Unicode Preservation

| Normalization method | Preserved examined characters |
|---|---:|
| ASCII conversion | 0/9 |
| Unicode NFC normalization | 9/9 |

Six of ten examined examples were affected by the tested character-handling differences.

### Duplicate and Conflict Analysis

| Measurement | Result |
|---|---:|
| Input records | 12 |
| Exact duplicate records | 2 |
| Normalized duplicate records | 4 |
| Unique normalized records | 8 |
| Conflicting groups | 3 |
| Records in conflicting groups | 9 |

### Linguistic Annotation Exercise

| Rating | Records |
|---|---:|
| Correct | 2 |
| Partially correct | 3 |
| Incorrect | 5 |
| Weighted semantic score | 35.00% |

### Simulated Annotation Agreement

| Measurement | Result |
|---|---:|
| Observed agreement | 80.00% |
| Expected agreement | 35.00% |
| Cohen's kappa | 0.6923 |
| Linear weighted kappa | 0.7727 |
| Quadratic weighted kappa | 0.8507 |

These agreement results were generated through a simulated annotation exercise and do not represent independent human annotators.

### Corpus-Cleaning Pipeline

| Measurement | Result |
|---|---:|
| Input records | 20 |
| Invalid records | 4 |
| Valid records | 16 |
| Review flags | 15 |
| Automatic screening pass | 5 |
| Records retained | 20 |
| Records deleted | 0 |
| Training-approved records | 0 |

### Key Finding

Responsible corpus preparation must preserve Hausa orthography, identify conflicting translations and distinguish automatic screening from genuine linguistic approval.

### Research Artifacts

- `notebooks/09_corpus_cleaning_and_linguistic_annotation.ipynb`
- `experiments/corpus_cleaning/`

---

## Day 10 — Dataset Splitting and Data Leakage Prevention

### Objectives

- Compare conventional random splitting with group-aware splitting.
- Identify cross-partition leakage.
- Investigate exact and normalized overlap.
- Evaluate character-similarity screening.
- Develop reproducible partition auditing procedures.

### Controlled Dataset

| Measurement | Result |
|---|---:|
| Sentence pairs | 30 |
| Semantic groups | 10 |
| Records per group | 3 |
| Training records | 24 |
| Validation records | 3 |
| Test records | 3 |

### Splitting Strategy Comparison

| Leakage measurement | Random split | Group-aware split |
|---|---:|---:|
| Cross-partition groups | 5 | 0 |
| Affected records | 15 | 0 |
| Evaluation records sharing training groups | 6 | 0 |
| Exact source overlap | 2 | 0 |
| Exact target overlap | 6 | 0 |
| Exact parallel-pair overlap | 2 | 0 |
| Normalized source overlap | 4 | 0 |
| Normalized target overlap | 6 | 0 |
| Normalized parallel-pair overlap | 4 | 0 |
| Similarity flags at 75% | 6 | 0 |
| Similarity flags at 80% | 5 | 0 |
| Maximum character similarity | 100% | 64% |
| Record retention | 100% | 100% |
| Structural checks passed | 5/6 | 6/6 |

### Unicode Normalization Audit

| Measurement | Result |
|---|---:|
| Original unique Hausa sources | 25 |
| Normalized unique Hausa sources | 18 |
| Original unique parallel pairs | 25 |
| Normalized unique parallel pairs | 18 |
| Examined Hausa special characters | 15 |
| Preserved special characters | 15 |
| Character preservation rate | 100% |

### Similarity Threshold Analysis

| Measurement | Result |
|---|---:|
| Cross-split comparisons | 144 |
| Selected exploratory threshold | 75% |
| Precision | 100% |
| Recall | 90% |
| F1 score | 94.74% |
| Evaluation record coverage | 100% |

### Controlled Semantic Stress Test

| Measurement | Result |
|---|---:|
| Comparisons | 6 |
| Correct classifications | 4 |
| False positives | 2 |
| False negatives | 0 |
| Precision | 60% |
| Recall | 100% |
| F1 score | 75% |
| Accuracy | 66.67% |

### Key Finding

Group-aware splitting eliminated all nine examined record-level overlap metrics in the controlled corpus while preserving every original record.

Character-based similarity remained insufficient for reliably identifying semantic equivalence, particularly when negation was involved.

Zero detected leakage does not establish absolute semantic independence.

### Research Outputs

- 23 corrected research CSV artifacts.
- Five research visualizations.
- Corrected source-similarity comparison files.
- Dataset partition assignments.
- Structural integrity reports.
- Research artifact integrity manifest.

### Research Artifacts

- `notebooks/10_dataset_splitting_and_data_leakage.ipynb`
- `experiments/dataset_splitting/`

---

## Day 11 — Parameter-Efficient Fine-Tuning and LoRA

### Objectives

- Investigate parameter-efficient model adaptation.
- Configure LoRA for pretrained NLLB.
- Examine trainable parameter efficiency.
- Verify frozen parameters and gradient behavior.
- Investigate adapter serialization and restoration.

### LoRA Configuration

| Component | Configuration |
|---|---|
| Base model | NLLB-200 Distilled 600M |
| Rank | 8 |
| Alpha | 16 |
| Dropout | 0.05 |
| Target modules | q_proj, v_proj |
| Adapted modules | 72 |
| Base parameters | 615,073,792 |
| Adapter parameters | 1,179,648 |
| Combined parameters | 616,253,440 |
| Trainable parameter proportion | Approximately 0.1914% |

### Rank Comparison

| Rank | Adapter parameters |
|---:|---:|
| 1 | 147,456 |
| 2 | 294,912 |
| 4 | 589,824 |
| 8 | 1,179,648 |
| 16 | 2,359,296 |
| 32 | 4,718,592 |
| 64 | 9,437,184 |

### Verification Activities

- Frozen base parameter verification.
- Trainable adapter parameter verification.
- Initial model equivalence.
- Finite gradient analysis.
- Adapter serialization.
- Adapter restoration.
- Parameter-efficiency analysis.

No optimizer updates were performed during Day 11.

### Key Finding

LoRA enables model adaptation while requiring updates to only a small fraction of the combined model parameters.

### Research Artifacts

- `notebooks/11_parameter_efficient_finetuning_and_lora.ipynb`
- `experiments/lora_configuration/`

---

## Day 12 — Controlled NLLB LoRA Fine-Tuning Pilot

### Objectives

- Conduct actual parameter-efficient fine-tuning.
- Develop a controlled parallel corpus.
- Prevent protected dataset contamination.
- Compare pretrained and adapted translation performance.
- Verify checkpoint selection and restoration.

### Controlled Corpus

| Measurement | Records |
|---|---:|
| AI-assisted sentence pairs | 60 |
| Semantic groups | 30 |
| Training records | 48 |
| Validation records | 6 |
| Test records | 6 |
| Protected development records | 20 |
| External corpus training records | 0 |
| Protected development training records | 0 |

### Fine-Tuning Configuration

| Component | Configuration |
|---|---|
| Model | facebook/nllb-200-distilled-600M |
| Model revision | f8d333a098d19b4fd9a8b18f94170487ad3f821d |
| LoRA rank | 8 |
| LoRA alpha | 16 |
| LoRA dropout | 0.05 |
| Target modules | q_proj, v_proj |
| Adapter parameters | 1,179,648 |
| Optimizer | AdamW |
| Learning rate | 0.0001 |
| Batch size | 2 |
| Precision | FP32 |
| Training epochs | 5 |
| Optimizer steps | 120 |
| Random seed | 42 |
| Checkpoint selection | Minimum validation loss |

### Experimental Integrity

The clean-run protocol incorporated:

- Corpus provenance documentation.
- Linguistic review and permission safeguards.
- Protected dataset overlap screening.
- Group-aware partitioning.
- Frozen base parameter verification.
- Adapter weight-change analysis.
- Exact optimizer-step accounting.
- Validation-based checkpoint selection.
- Persistent epoch checkpoints.
- Adapter restoration verification.
- Research artifact integrity verification.

An earlier interrupted training attempt demonstrated inconsistent training counters and checkpoint measurements.

That attempt was excluded from the clean experimental record.

### Experimental Results

Measured translation metrics, training losses and checkpoint restoration results are maintained in the verified clean-run artifacts:

- `day12_experiment_summary.csv`
- `pilot_metric_comparison.csv`
- `pilot_loss_comparison.csv`
- `pilot_training_history.csv`
- `pilot_epoch_history.csv`
- `pilot_adapter_restoration.csv`

### Research Outputs

| Artifact | Quantity |
|---|---:|
| Research CSV files | 21 |
| Research figures | 5 |
| Verified artifact hashes | 32 |
| Complete archive files | 33 |

### Limitations

The pilot corpus is small and AI-assisted.

The six-record test partition cannot establish broad translation generalization.

Ordinary sentence adaptation does not automatically establish improved figurative-language translation.

### Research Artifacts

- `notebooks/12_lora_finetuning_pilot_clean.ipynb`
- `experiments/lora_finetuning_pilot_clean/`

---

## Day 13 — Pretrained versus Adapted Figurative Translation Evaluation

### Objectives

- Investigate whether ordinary-language adaptation transfers to figurative translation.
- Compare pretrained NLLB with the Day 12 adapted model.
- Evaluate lexical and semantic translation metrics.
- Investigate paired translation changes.
- Quantify statistical uncertainty.
- Prepare human linguistic annotation materials.

### Experimental Configuration

| Component | Configuration |
|---|---|
| Protected development expressions | 20 |
| Traditional proverbs | 14 |
| Contemporary figurative examples | 6 |
| Pretrained translations | 20 |
| Adapted translations | 20 |
| Total candidate translations | 40 |
| Additional optimizer steps | 0 |
| Precision | FP32 |
| Decoding | Greedy |
| Beam count | 1 |
| Maximum source length | 128 |
| Maximum generated tokens | 128 |
| Semantic embedding dimension | 384 |
| Bootstrap iterations | 10,000 |
| Random seed | 42 |

### Evaluation Metrics

- Corpus BLEU.
- Corpus chrF.
- Sentence-level BLEU.
- Sentence-level chrF.
- Reference-based semantic cosine similarity.
- Normalized exact match.
- Paired metric direction changes.
- Category-level performance.

### Statistical Methodology

- Paired percentile bootstrap confidence intervals.
- Wilcoxon signed-rank tests.
- Holm multiple-comparison correction.
- Spearman metric-change correlations.
- Automatic metric direction agreement.

### Research Integrity

The evaluation protocol incorporated:

- Day 12 artifact verification.
- Protected dataset fingerprint verification.
- Training overlap screening.
- Adapter weight verification.
- Model isolation verification.
- Identical generation conditions.
- Separate annotation templates and identity keys.

No additional model training was performed.

### Experimental Results

Numerical findings are preserved in:

- `day13_experiment_summary.csv`
- `overall_model_comparison.csv`
- `figurative_translation_comparison.csv`
- `paired_metric_change_summary.csv`
- `category_metric_comparison.csv`
- `paired_bootstrap_summary.csv`
- `paired_statistical_tests.csv`
- `metric_direction_agreement.csv`

### Human Annotation Preparation

Forty candidate translations were prepared for subsequent human semantic evaluation.

Historical ratings were not automatically assigned to newly generated translations.

### Research Outputs

| Artifact | Quantity |
|---|---:|
| Research CSV files | 17 |
| Research figures | 6 |
| Verified artifact hashes | 26 |
| Complete archive files | 27 |

### Limitations

The protected development dataset is small and previously examined.

Automatic metric improvements do not independently establish improved human semantic correctness.

### Research Artifacts

- `notebooks/13_pretrained_vs_finetuned_evaluation.ipynb`
- `experiments/figurative_model_comparison/`

---

## Day 14 — Linguistic Error Analysis and Human Semantic Evaluation

### Objectives

- Conduct structured human semantic evaluation.
- Compare pretrained and adapted translation quality.
- Identify linguistic translation errors.
- Investigate automatic metric and human judgment agreement.
- Conduct paired statistical analysis.

### Experimental Design

| Component | Configuration |
|---|---|
| Protected development expressions | 20 |
| Pretrained candidate translations | 20 |
| Adapted candidate translations | 20 |
| Human annotation candidates | 40 |
| Human evaluator | Project researcher |
| Independent annotators | 0 |
| Semantic rating scale | 0, 1, 2 |
| Primary error categories | 9 |
| Bootstrap iterations | 10,000 |
| Confidence level | 95% |
| Random seed | 42 |
| Additional optimizer steps | 0 |

### Semantic Rating Rubric

| Rating | Interpretation |
|---:|---|
| 0 | Incorrect or substantially distorted intended meaning |
| 1 | Partially preserved intended meaning |
| 2 | Correctly preserved intended meaning |

Weighted semantic score:

`Weighted semantic score (%) = Sum of ratings / Maximum possible rating sum × 100`

### Linguistic Error Taxonomy

| Category | Description |
|---|---|
| NONE | No substantive semantic error |
| LITERAL | Literal interpretation loses figurative meaning |
| SEMANTIC | Incorrect intended meaning |
| CULTURAL | Loss of culturally dependent meaning |
| OMISSION | Important information omitted |
| ADDITION | Unsupported information introduced |
| CONTRADICTION | Meaning reversed or contradicted |
| FLUENCY | Significant grammatical or readability problem |
| OTHER | Other identifiable linguistic error |

### Annotation Methodology

- Randomized candidate presentation.
- Structured human semantic rating.
- Primary linguistic error classification.
- Optional annotation notes.
- Persistent annotation backups.
- Annotation completeness verification.
- Annotation locking.
- Model identity association after annotation locking.
- Candidate translation identity verification.

The procedure separates model identities but does not guarantee independent blinding because the researcher previously examined model outputs.

### Statistical Analysis

- Pearson correlation.
- Spearman rank correlation.
- Paired metric direction agreement.
- Paired percentile bootstrap.
- Wilcoxon signed-rank test.
- Exact paired sign test.
- Holm multiple-comparison correction.
- Human rating transition matrices.
- Linguistic error transition matrices.

### Experimental Results

Measured human semantic results are maintained in:

- `human_semantic_summary.csv`
- `paired_human_translation_comparison.csv`
- `paired_human_change_summary.csv`
- `linguistic_error_frequency.csv`
- `automatic_human_correlations.csv`
- `metric_human_direction_agreement.csv`
- `human_paired_bootstrap.csv`
- `human_paired_statistical_tests.csv`
- `day14_experiment_summary.csv`

No unsupported numerical improvement claim is made in this overview.

### Research Outputs

| Artifact | Quantity |
|---|---:|
| Human annotation candidates | 40 |
| Paired expressions | 20 |
| Research CSV files | 21 |
| Research figures | 7 |
| Verified artifact hashes | 31 |
| Complete archive files | 32 |

### Limitations

- Small development dataset.
- Single-researcher evaluation.
- No independent annotators.
- Previous exposure to model outputs.
- Potential researcher expectation bias.
- Limited statistical power.
- No independent external replication.

### Research Artifacts

- `notebooks/14_linguistic_error_analysis_and_human_evaluation.ipynb`
- `experiments/linguistic_error_analysis/`

---

## Day 15 — Research Consolidation and Model Improvement Strategy

### Status

Completed. All verification checks and GitHub publication were reported as successful by the researcher.

### Objectives

- Consolidate experimental findings from Days 12–14.
- Investigate ordinary-to-figurative adaptation transfer.
- Identify persistent and newly introduced semantic failures.
- Examine annotation consistency.
- Evaluate automatic metric reliability.
- Establish evidence-informed linguistic improvement priorities.
- Develop a responsible future corpus expansion strategy.

### Historical Artifact Verification

| Source experiment | Artifact hashes |
|---|---:|
| Day 12 | 32 |
| Day 13 | 26 |
| Day 14 | 31 |
| Total | 89 |

### Research Consolidation

The experiment integrates:

- Ordinary-language pilot test performance.
- Automatic figurative-language evaluation.
- Human semantic evaluation.
- Paired translation outcomes.
- Linguistic error frequencies.
- Automatic metric reliability.
- Statistical uncertainty.
- Experimental continuity verification.

### Semantic Failure Classification

| Outcome | Definition |
|---|---|
| Correctness preserved | Both model outputs receive a rating of 2 |
| Failure resolved | Pretrained rating below 2 and adapted rating of 2 |
| New semantic failure | Pretrained rating of 2 and adapted rating below 2 |
| Persistent semantic failure | Both model outputs receive ratings below 2 |

### Annotation Consistency

Day 15 introduces an integrity analysis examining whether identical pretrained and adapted translations receive different human ratings.

Original annotations are preserved.

A secondary sensitivity analysis excludes identical-output rating disagreements without modifying the original evaluation records.

### Automatic Metric Reliability

The analysis examines:

- Automatic improvement signals.
- Human-rated improvement signals.
- Automatic improvements not confirmed by human ratings.
- Automatic improvement accompanied by human-rated deterioration.
- Precision and recall of improvement signals.
- Descriptive metric agreement rankings.

These rankings are restricted to the examined development dataset.

### Linguistic Improvement Prioritization

An exploratory severity-weighted priority score is defined as:

`Priority score = 2 × Incorrect records + Partially correct records`

The score provides a planning heuristic for future corpus development.

It is not an independently validated measure of linguistic importance.

### Proposed Corpus Expansion

| Corpus component | Proposed records | Proportion |
|---|---:|---:|
| Ordinary Hausa–English sentences | 80 | 40% |
| New figurative expressions | 60 | 30% |
| Semantic contrast and negation | 40 | 20% |
| Culturally contextualized expressions | 20 | 10% |
| Total | 200 | 100% |

The proposed proportions are exploratory research design decisions.

No new training records were collected or approved during Day 15.

### Proposed Future Experimental Conditions

| Condition | Model |
|---|---|
| FUTURE_A | Pretrained NLLB |
| FUTURE_B | NLLB with ordinary-language LoRA adaptation |
| FUTURE_C | NLLB with mixed ordinary and figurative-language LoRA adaptation |

Future experiments should use:

- Controlled training budgets.
- Documented model configurations.
- Multiple random seeds.
- A common independently unseen evaluation dataset.
- Genuine linguistic review.
- Independent human evaluation where feasible.

### Experimental Results

Measured findings are preserved in:

- `consolidated_model_performance.csv`
- `adaptation_transfer_analysis.csv`
- `consolidated_human_outcomes.csv`
- `semantic_failure_summary.csv`
- `severe_semantic_failure_cases.csv`
- `annotation_consistency_sensitivity.csv`
- `automatic_metric_reliability_summary.csv`
- `linguistic_improvement_priorities.csv`
- `day15_experiment_summary.csv`

### Research Outputs

| Artifact | Quantity |
|---|---:|
| Historical artifact hashes verified | 89 |
| Previous human annotations analyzed | 40 |
| Research CSV files | 22 |
| Research figures | 6 |
| New verified artifact hashes | 31 |
| Complete archive files | 32 |
| Additional optimizer steps | 0 |
| New human annotations | 0 |

### Research Significance

Day 15 establishes a structured transition from experimental evaluation to evidence-informed model improvement planning.

Observed linguistic weaknesses guide future corpus requirements without converting protected development examples into training records.

The effectiveness of the proposed interventions remains experimentally unverified.

### Research Artifacts

- `notebooks/15_research_consolidation_and_model_improvement.ipynb`
- `experiments/research_consolidation/`

---

## Day 16 — Figurative-Language Corpus Development and Quality Assurance

### Status

Implementation prepared. Experimental completion and measured screening results remain subject to verification.

### Objectives

- Implement the Day 15 corpus expansion strategy.
- Construct a controlled AI-assisted Hausa–English candidate corpus.
- Preserve protected development records.
- Investigate duplicate and conflicting translations.
- Preserve Hausa orthographic characters.
- Screen candidate overlap with previous datasets.
- Investigate internal character similarity.
- Establish conservative leakage clusters.
- Prepare provisional group-aware partitions.
- Generate structured linguistic review materials.
- Maintain responsible corpus authorization safeguards.

### Candidate Corpus Composition

| Category | Candidate records | Proportion | Original groups |
|---|---:|---:|---:|
| Ordinary sentences | 80 | 40% | 10 |
| Figurative-language candidates | 60 | 30% | 20 |
| Semantic contrast and negation | 40 | 20% | 10 |
| Cultural context | 20 | 10% | 10 |
| Total | 200 | 100% | 50 |

### Ordinary-Language Component

The ordinary-language component contains ten controlled sentence templates combined with eight subject-name variants.

The purpose is to provide candidate examples involving everyday activities and ordinary sentence structures.

These examples are AI-assisted and require linguistic review.

### Figurative-Language Component

The figurative component contains twenty idiomatic seeds, each with three controlled variants.

The candidate expressions investigate:

- Emotional states.
- Figurative interpretations.
- Idiomatic actions.
- Context-dependent meaning.
- Hope and disappointment.
- Encouragement.
- Responsibility.
- Interpersonal communication.

The 60 figurative candidates are not presented as 60 independently sourced or authenticated traditional Hausa proverbs.

### Semantic Contrast Component

The semantic contrast component contains ten construction groups.

Each group contains affirmative and negative sentence pairs with controlled temporal variants.

The purpose is to investigate future model sensitivity to:

- Negation.
- Contradiction.
- Meaning reversal.
- Semantically important grammatical differences.

### Cultural Context Component

The cultural component contains ten candidate seeds with two variants per seed.

The examples explore:

- Greetings.
- Hospitality.
- Community elders.
- Naming ceremonies.
- Traditional foods.
- Communal work.
- Reconciliation.
- Cultural responsibilities.

Cultural authenticity and translation correctness remain subject to genuine review.

### Corpus Provenance

All newly constructed records are identified as AI-assisted candidates.

The corpus does not claim:

- Independent linguistic authentication.
- Verified traditional proverb provenance.
- Independent human translation.
- Automatic legal permission.
- Automatic training authorization.

### Quality Assurance Pipeline

The Day 16 implementation incorporates:

1. Historical artifact verification.
2. Protected development dataset fingerprint verification.
3. Original corpus preservation.
4. Unicode NFC normalization.
5. Hausa special-character preservation.
6. Exact duplicate detection.
7. Normalized duplicate detection.
8. Potential translation conflict screening.
9. Protected dataset overlap screening.
10. Previous pilot corpus overlap screening.
11. Internal character-similarity analysis.
12. Length and completeness screening.
13. Conservative leakage clustering.
14. Provisional group-aware partitioning.
15. Cross-partition overlap verification.
16. Structured linguistic review preparation.
17. Final research artifact integrity verification.

### Unicode Preservation

The normalization procedure preserves Hausa orthographic characters, including:

- Ɓ / ɓ
- Ɗ / ɗ
- Ƙ / ƙ
- Ƴ / ƴ

Original text is preserved separately from normalized screening representations.

Normalization is used for auditing and does not silently replace the original linguistic records.

### Similarity Screening Configuration

| Screening component | Configuration |
|---|---:|
| Protected-source similarity threshold | 75% |
| Previous pilot similarity threshold | 85% |
| Internal cross-group similarity threshold | 85% |
| Random seed | 42 |

These thresholds are exploratory screening decisions rather than independently validated universal semantic similarity thresholds.

### Pairwise Comparison Targets

| Comparison type | Comparisons |
|---|---:|
| Candidate versus protected development sources | 4,000 |
| Candidate versus previous pilot sources | 12,000 |
| Internal candidate pairwise comparisons | 19,900 |
| Total planned comparisons | 35,900 |

The internal comparison count follows:

`200 × 199 / 2 = 19,900`

Character similarity provides a screening mechanism but cannot establish semantic equivalence or complete dataset independence.

### Conservative Leakage Clustering

Original construction groups are combined into conservative leakage clusters when screening identifies:

- Shared normalized Hausa sources.
- Shared normalized English targets.
- Cross-group character similarity above the selected threshold.

Related records remain together during provisional partitioning.

The clustering procedure reduces detected overlap risk but may combine unrelated examples because character similarity is imperfect.

### Provisional Dataset Partitioning

The implementation attempts to create group-aware partitions using eligible leakage clusters.

Possible assignments include:

- Provisional training.
- Provisional validation.
- Provisional test.
- Quarantine.
- Pending partition.

Clusters associated with protected dataset overlap, previous pilot overlap or invalid text are conservatively quarantined.

Exact partition proportions are not guaranteed because construction groups and leakage clusters may have unequal sizes.

A provisional partition is not equivalent to an approved training dataset or independently unseen benchmark.

### Linguistic Review Template

The implementation prepares a structured review template containing:

- Record ID.
- Group ID.
- Corpus category.
- Linguistic subtype.
- Original Hausa text.
- Original English text.
- Review priority.
- Provenance.
- Linguistic rating.
- Corrected Hausa text.
- Corrected English text.
- Reviewer notes.
- Source reference.
- Traditional-expression authentication status.
- Linguistic review completion status.
- Training permission status.
- Redistribution permission status.
- Training approval status.

### Corpus Authorization

| Authorization measurement | Day 16 design |
|---|---:|
| Candidate records | 200 |
| Human-reviewed records | 0 |
| Authenticated traditional expressions | 0 |
| Training-approved records | 0 |
| Additional optimizer steps | 0 |

The corpus remains unapproved for training.

Genuine linguistic validation and permission verification must occur before any subsequent model adaptation.

### Experimental Results

Measured overlap counts, review flags, leakage cluster counts and provisional partition sizes are calculated by the notebook.

The results are maintained in:

- `candidate_corpus_composition.csv`
- `unicode_preservation_audit.csv`
- `duplicate_conflict_summary.csv`
- `protected_dataset_overlap_audit.csv`
- `previous_pilot_overlap_audit.csv`
- `internal_similarity_comparisons.csv`
- `internal_cross_group_review_flags.csv`
- `consolidated_quality_screening.csv`
- `leakage_cluster_summary.csv`
- `provisional_partition_summary.csv`
- `provisional_partition_overlap_audit.csv`
- `final_corpus_integrity_audit.csv`
- `day16_experiment_summary.csv`

No unverified screening results or partition counts are reported in this overview.

### Expected Research Outputs

| Artifact | Quantity |
|---|---:|
| Candidate records | 200 |
| Original construction groups | 50 |
| Historical artifact hashes to verify | 63 |
| Internal similarity comparisons | 19,900 |
| Research CSV files | 25 |
| Research figures | 6 |
| Configuration files | 1 |
| Documentation files | 2 |
| New artifact hashes | 34 |
| Complete archive files | 35 |

### Research Visualizations

- Candidate corpus composition.
- Automated quality screening.
- Protected dataset similarity distribution.
- Internal character-similarity distribution.
- Provisional partition distribution.
- Corpus authorization status.

### Research Limitations

- AI-assisted corpus construction.
- Template-based linguistic variation.
- Limited independent linguistic diversity.
- Unverified translation correctness.
- Unverified cultural authenticity.
- Unverified training and redistribution permissions.
- Imperfect character-similarity screening.
- Potential semantic relationships across construction groups.
- Provisional rather than finalized partitions.
- No independently unseen benchmark.
- No additional model adaptation.
- No demonstrated translation improvement from the candidate corpus.

### Research Significance

Day 16 implements a controlled candidate corpus development pipeline informed by the previous research consolidation stage.

The methodology distinguishes corpus construction, automated screening, linguistic validation, permission verification and training approval as separate research processes.

This separation is essential for responsible low-resource language model development.

### Research Artifacts

- `notebooks/16_figurative_corpus_development.ipynb`
- `experiments/figurative_corpus_development/`

### Next Research Stage

Day 17 — Corpus Validation, Linguistic Quality Control and Training Authorization.

---

# 8. Major Research Findings

HausaBridge has established the following observations and methodological conclusions:

1. Pretrained translation demonstrates substantial difficulty with the examined traditional Hausa proverbs.

2. Multilingual tokenization and embedding representations provide useful linguistic insights but do not independently establish semantic correctness.

3. BLEU and chrF can assign relatively high scores to semantically contradictory translations.

4. Sentence embeddings may also assign higher similarity to contradictory sentences than to legitimate paraphrases.

5. Additional contextual information does not automatically improve translation performance.

6. Low neural network training loss does not guarantee reliable extrapolation.

7. External corpus discovery must be accompanied by provenance assessment, linguistic review and permission verification.

8. Unicode-preserving normalization is essential for Hausa orthographic integrity.

9. Group-aware partitioning reduces measured information leakage in the examined controlled corpus.

10. Character-based similarity screening cannot identify every semantic relationship.

11. LoRA enables parameter-efficient adaptation of large multilingual translation models.

12. Controlled fine-tuning requires reliable optimizer-step accounting and checkpoint verification.

13. Ordinary-language adaptation must be evaluated separately from figurative-language translation performance.

14. Automatic translation metrics do not independently establish culturally accurate meaning preservation.

15. Structured human semantic evaluation provides additional evidence about translation quality.

16. Paired linguistic error analysis enables investigation of resolved, persistent and newly introduced translation failures.

17. Identical-output rating disagreements should be investigated as potential annotation inconsistencies.

18. Observed linguistic weaknesses can guide future research priorities without establishing causal mechanisms.

19. Corpus construction and corpus authorization are separate processes.

20. Template-based candidate expansion increases record count but does not necessarily produce equivalent growth in independent linguistic diversity.

21. Automated corpus screening cannot replace genuine linguistic validation.

22. Future model improvement claims require controlled experimental comparison and stronger evaluation resources.

---

# 9. Protected Figurative-Language Development Dataset

## Dataset Composition

| Category | Records |
|---|---:|
| Traditional Hausa proverbs | 14 |
| AI-assisted contemporary figurative expressions | 6 |
| Total | 20 |

## Historical Evaluation

| Measurement | Result |
|---|---:|
| Correct translations | 6 |
| Partially correct translations | 7 |
| Incorrect translations | 7 |
| Fully correct percentage | 30.00% |
| Weighted semantic score | 47.50% |

These historical ratings correspond to earlier translation outputs and must not be automatically transferred to newly generated model predictions.

## Dataset Fingerprint

SHA-256:

`4caceff9815c4dc66e8bc06637ffa4e9abda2e7c355e4577ebb28b0f2d7f6ac3`

## Dataset Location

`data/hausa_proverbs_semantic_development.csv`

## Protection Principles

- Preserve the original dataset.
- Maintain documented dataset fingerprints.
- Exclude protected records from future training.
- Investigate exact and approximate overlap.
- Preserve historical annotation records.
- Distinguish historical ratings from new human judgments.
- Avoid presenting previously examined development examples as an independently unseen benchmark.
- Preserve a separate unseen evaluation resource for stronger future generalization assessment.

---

# 10. Research Dataset Inventory

| Dataset | Records | Research status |
|---|---:|---|
| Initial proverb development dataset | 8 | Historical development resource |
| Protected figurative development dataset | 20 | Excluded from training |
| External corpus convenience sample | 100 | Investigated, not training-approved |
| Controlled corpus-cleaning demonstration | 20 | Research demonstration |
| Controlled splitting corpus | 30 | Leakage investigation |
| Day 12 pilot corpus | 60 | Controlled adaptation experiment |
| Day 16 candidate corpus | 200 | Implementation prepared; training unapproved |

Dataset counts represent different research resources and should not be summed as unique independently sourced training examples.

---

# 11. Repository Structure

The repository is organized around reproducible notebooks, research datasets, experiment artifacts, visualizations and model documentation.

The Day 16 paths represent the intended organization following successful execution and publication.

```text
HausaBridge/
│
├── README.md
├── LICENSE
├── .gitignore
│
├── notebooks/
│   ├── 01_baseline_translation.ipynb
│   ├── 02_tokenization_and_dataset.ipynb
│   ├── 03_transformers_and_evaluation.ipynb
│   ├── 04_semantic_evaluation_and_dataset_expansion.ipynb
│   ├── 05_context_assisted_translation.ipynb
│   ├── 06_neural_networks_and_backpropagation.ipynb
│   ├── 07_translation_training_and_finetuning_preparation.ipynb
│   ├── 08_corpus_discovery_and_data_collection.ipynb
│   ├── 09_corpus_cleaning_and_linguistic_annotation.ipynb
│   ├── 10_dataset_splitting_and_data_leakage.ipynb
│   ├── 11_parameter_efficient_finetuning_and_lora.ipynb
│   ├── 12_lora_finetuning_pilot_clean.ipynb
│   ├── 13_pretrained_vs_finetuned_evaluation.ipynb
│   ├── 14_linguistic_error_analysis_and_human_evaluation.ipynb
│   ├── 15_research_consolidation_and_model_improvement.ipynb
│   └── 16_figurative_corpus_development.ipynb
│
├── data/
│   ├── README.md
│   ├── hausa_proverbs_development.csv
│   ├── hausa_proverbs_evaluated.csv
│   ├── hausa_proverbs_semantic_development.csv
│   ├── hausa_context_experiment_raw.csv
│   ├── hausa_context_experiment_annotated.csv
│   ├── hausa_context_experiment_summary.csv
│   ├── hausa_context_experiment_paired.csv
│   └── hausa_translation_demonstration.csv
│
├── experiments/
│   ├── quadratic/
│   ├── finetuning_preparation/
│   ├── corpus_quality/
│   ├── corpus_cleaning/
│   ├── dataset_splitting/
│   ├── lora_configuration/
│   ├── lora_finetuning_pilot_clean/
│   ├── figurative_model_comparison/
│   ├── linguistic_error_analysis/
│   ├── research_consolidation/
│   └── figurative_corpus_development/
│
├── figures/
│   ├── README.md
│   └── Research visualizations
│
└── models/
    └── README.md
```

Candidate corpus files requiring redistribution permission are maintained privately until publication authorization is established.

Each major experiment maintains its own documentation, configuration and supporting research artifacts.

---

# 12. Research Visualizations

Research visualizations are generated programmatically to support experimental interpretation and reproducibility.

## Day 5 — Context-Assisted Translation

![Context Translation Completeness](figures/context_translation_completeness.png)

## Day 10 — Dataset Splitting and Leakage Prevention

### Exact Cross-Split Leakage

![Exact Leakage](figures/exact_cross_split_leakage.png)

### Normalized Cross-Split Leakage

![Normalized Leakage](figures/normalized_cross_split_leakage.png)

### Splitting Strategy Comparison

![Splitting Strategy Comparison](figures/splitting_strategy_leakage_comparison.png)

### Sentence Group Distribution

![Sentence Group Distribution](figures/sentence_group_distribution_comparison.png)

### Similarity Threshold Sensitivity

![Threshold Sensitivity](figures/similarity_threshold_sensitivity.png)

## Day 12 — Controlled LoRA Fine-Tuning

### Training Loss

![LoRA Training Loss](figures/pilot_lora_training_loss.png)

### Validation Loss

![LoRA Validation Loss](figures/pilot_lora_validation_loss.png)

### Translation Metric Comparison

![Translation Metric Comparison](figures/pilot_translation_metric_comparison.png)

### Dataset Distribution

![Pilot Dataset Distribution](figures/pilot_dataset_distribution.png)

### Model Loss Comparison

![Model Loss Comparison](figures/pilot_model_loss_comparison.png)

## Day 13 — Comparative Figurative Translation Evaluation

### Lexical Metric Comparison

![Figurative Lexical Metrics](figures/figurative_lexical_metric_comparison.png)

### Semantic Similarity Comparison

![Figurative Semantic Comparison](figures/figurative_semantic_comparison.png)

### Paired Semantic Changes

![Paired Semantic Changes](figures/figurative_paired_semantic_changes.png)

### Category-Level Comparison

![Category Comparison](figures/figurative_category_comparison.png)

### Metric Change Distribution

![Metric Change Distribution](figures/figurative_metric_change_distribution.png)

### Bootstrap Uncertainty

![Bootstrap Uncertainty](figures/figurative_bootstrap_uncertainty.png)

## Day 14 — Human Linguistic Evaluation

### Human Semantic Performance

![Human Semantic Performance](figures/human_semantic_performance.png)

### Human Rating Distribution

![Human Rating Distribution](figures/human_rating_distribution.png)

### Linguistic Error Comparison

![Linguistic Error Comparison](figures/linguistic_error_comparison.png)

### Paired Human Translation Changes

![Paired Human Translation Changes](figures/paired_human_translation_changes.png)

### Human Rating Transition Matrix

![Human Rating Transition Matrix](figures/human_rating_transition_heatmap.png)

### Automatic Metric and Human Judgment Agreement

![Automatic Human Metric Agreement](figures/automatic_human_metric_agreement.png)

### Human Semantic Bootstrap Uncertainty

![Human Semantic Bootstrap Uncertainty](figures/human_semantic_bootstrap_uncertainty.png)

## Day 15 — Research Consolidation and Model Improvement

### Ordinary versus Figurative Adaptation Transfer

![Ordinary Figurative Transfer](figures/ordinary_figurative_transfer_comparison.png)

### Semantic Failure Outcomes

![Semantic Failure Outcomes](figures/semantic_failure_outcomes.png)

### Linguistic Improvement Priorities

![Linguistic Improvement Priorities](figures/linguistic_improvement_priorities.png)

### Automatic Metric Improvement Reliability

![Automatic Metric Improvement Reliability](figures/automatic_metric_improvement_reliability.png)

### Annotation Consistency Sensitivity

![Annotation Consistency Sensitivity](figures/annotation_consistency_sensitivity.png)

### Future Corpus Composition

![Future Corpus Composition](figures/future_corpus_composition.png)

## Day 16 — Figurative-Language Corpus Development

The following figures are generated by the Day 16 implementation and should be available following successful execution and publication.

### Candidate Corpus Composition

![Candidate Corpus Composition](figures/day16_candidate_corpus_composition.png)

### Automated Quality Screening

![Automated Quality Screening](figures/day16_quality_screening.png)

### Protected Dataset Similarity Distribution

![Protected Dataset Similarity](figures/day16_protected_similarity_distribution.png)

### Internal Similarity Distribution

![Internal Similarity Distribution](figures/day16_internal_similarity_distribution.png)

### Provisional Partition Distribution

![Provisional Partition Distribution](figures/day16_provisional_partition_distribution.png)

### Corpus Authorization Status

![Corpus Authorization Status](figures/day16_corpus_authorization_status.png)

The complete figure collection is documented in `figures/README.md`.

Recent research figures are configured for 300 DPI export.

---

# 13. Research Methodology

HausaBridge follows a progressive experimental methodology.

## Stage 1 — Foundational Model Investigation

- Establish pretrained translation baselines.
- Investigate multilingual tokenization.
- Examine embedding representations.
- Analyze transformer architecture.
- Investigate attention mechanisms.

## Stage 2 — Linguistic and Semantic Evaluation

- Develop figurative-language datasets.
- Investigate lexical evaluation metrics.
- Examine semantic similarity.
- Evaluate context-assisted translation.
- Identify linguistic translation limitations.

## Stage 3 — Responsible Dataset Engineering

- Discover external corpora.
- Examine provenance and licensing.
- Conduct corpus quality audits.
- Preserve Hausa orthographic characters.
- Detect duplicate and conflicting translations.
- Develop annotation procedures.
- Prevent cross-partition contamination.

## Stage 4 — Parameter-Efficient Model Adaptation

- Investigate LoRA configurations.
- Verify trainable and frozen parameters.
- Develop controlled pilot training resources.
- Conduct parameter-efficient fine-tuning.
- Select checkpoints using validation performance.
- Verify adapter restoration.

## Stage 5 — Comparative Model Evaluation

- Compare pretrained and adapted model predictions.
- Evaluate protected development expressions.
- Calculate lexical and semantic metrics.
- Investigate paired translation changes.
- Conduct statistical uncertainty analysis.

## Stage 6 — Human Linguistic Validation

- Conduct structured human semantic annotation.
- Apply consistent rating rubrics.
- Categorize primary linguistic errors.
- Compare human-rated model performance.
- Investigate automatic metric agreement.
- Analyze linguistic error transitions.

## Stage 7 — Research Consolidation

- Verify historical experimental artifacts.
- Consolidate previous research findings.
- Investigate adaptation transfer.
- Examine persistent semantic failures.
- Investigate annotation consistency.
- Establish evidence-informed improvement priorities.

## Stage 8 — Targeted Corpus Development

- Construct new candidate sentence pairs.
- Document AI-assisted provenance.
- Preserve original linguistic records.
- Investigate exact and approximate overlap.
- Establish conservative leakage clusters.
- Prepare provisional partitions.
- Generate structured review materials.

## Stage 9 — Corpus Validation and Future Adaptation

- Conduct genuine linguistic review.
- Verify provenance and permission.
- Authenticate traditional expressions where applicable.
- Resolve flagged linguistic and structural problems.
- Establish finalized training authorization.
- Develop independently unseen evaluation resources.
- Conduct controlled mixed-corpus adaptation experiments.
- Investigate generalization and external reproducibility.

---

# 14. Reproducibility and Experimental Integrity

HausaBridge emphasizes transparent and reproducible research.

## Reproducibility Practices

- Version-controlled research notebooks.
- Documented model identifiers and revisions.
- Recorded experimental configurations.
- Fixed random seeds.
- Explicit dataset partitions.
- Preserved dataset fingerprints.
- Persistent Google Drive backups.
- Documented software dependency versions.
- Training history preservation.
- Validation-based checkpoint selection.
- Adapter weight verification.
- Independent restoration procedures.
- Annotation progress preservation.
- Annotation locking.
- Model identity verification.
- Statistical methodology documentation.
- Programmatically generated visualizations.
- SHA-256 artifact integrity verification.
- Research archive verification.
- Preservation of original corpus records.

## Research Archive Inventory

| Research stage | Archive | Expected or recorded file count |
|---|---|---:|
| Day 12 | hausa_bridge_day12_exports.zip | 33 |
| Day 13 | hausa_bridge_day13_exports.zip | 27 |
| Day 14 | hausa_bridge_day14_exports.zip | 32 |
| Day 15 | hausa_bridge_day15_exports.zip | 32 |
| Day 16 | hausa_bridge_day16_exports.zip | 35 |

Complete research archives may contain private linguistic materials, model artifacts or annotation records and are not necessarily distributed publicly.

## Running Research Notebooks

1. Clone or download the repository.
2. Open the relevant notebook in Google Colab.
3. Install the specified dependencies.
4. Select the appropriate runtime configuration.
5. Supply the required datasets or verified research archives.
6. Execute notebook cells sequentially.
7. Complete genuine human review tasks where required.
8. Examine experimental outputs.
9. Verify research artifact integrity.
10. Preserve the generated research archive.

## Runtime Requirements

GPU acceleration is recommended for model training and translation generation.

CPU execution is sufficient for many dataset engineering, statistical analysis, annotation and corpus-development tasks.

Days 14–16 are designed to operate without GPU acceleration.

---

# 15. Corpus Governance and Training Authorization

HausaBridge distinguishes between corpus availability, linguistic quality, structural integrity and legal permission.

A candidate record must not automatically receive training approval simply because it passes automated screening.

## Required Governance Procedures

- Document source provenance.
- Verify training permission.
- Verify redistribution permission separately.
- Preserve Hausa Unicode characters.
- Conduct genuine linguistic review.
- Identify duplicate sentence pairs.
- Investigate conflicting translations.
- Exclude protected development examples.
- Screen semantic and approximate overlap.
- Keep related examples in the same partition.
- Establish independently unseen evaluation resources.
- Freeze evaluation data before model selection.
- Record corpus versions and fingerprints.
- Require explicit training authorization.

## Corpus Authorization Stages

| Stage | Purpose |
|---|---|
| Candidate construction | Prepare potential linguistic examples |
| Automated screening | Identify structural and similarity-related concerns |
| Linguistic review | Assess translation correctness and naturalness |
| Provenance verification | Establish the origin of the material |
| Permission verification | Establish permitted research uses |
| Final leakage audit | Investigate training and evaluation separation |
| Explicit approval | Authorize eligible records for training |

The Day 16 candidate corpus remains at the construction and automated-screening stage until genuine review and permission requirements are satisfied.

---

# 16. Research Ethics and Responsible AI

HausaBridge recognizes the importance of responsible artificial intelligence research, particularly when working with underrepresented languages and culturally significant expressions.

The project follows these principles:

- Respect Hausa language and cultural heritage.
- Preserve linguistic and orthographic integrity.
- Maintain transparent dataset provenance.
- Respect intellectual property and licensing.
- Avoid fabricated experimental findings.
- Avoid fabricated human annotations.
- Distinguish AI-assisted and independently sourced materials.
- Avoid unsupported claims of translation accuracy.
- Preserve unsuccessful and inconclusive experiments.
- Protect evaluation datasets.
- Avoid unauthorized redistribution.
- Maintain transparent research limitations.
- Distinguish research hypotheses from verified conclusions.
- Avoid presenting single-researcher evaluation as independent validation.

External datasets are not automatically approved for training or redistribution because they are publicly accessible.

Model weights, adapter artifacts and external resources remain subject to their respective licensing requirements.

---

# 17. AI-Assisted Research Disclosure

HausaBridge is an AI-assisted independent research and educational project.

Artificial intelligence tools support:

- Research planning.
- Python programming guidance.
- Mathematical explanations.
- Experimental implementation.
- Debugging.
- Statistical methodology guidance.
- Documentation preparation.
- Research visualization.
- Controlled sentence-pair construction.
- Preliminary linguistic evaluation exercises.

The researcher participates in executing experiments, examining results, managing research artifacts, reviewing linguistic examples and maintaining project documentation.

AI-assisted datasets are identified as such.

Simulated annotation exercises are distinguished from genuine independent human annotation.

Human semantic ratings must originate from actual human judgments.

The Day 16 candidate corpus is explicitly identified as AI-assisted and template-based.

The project does not present AI-generated examples as independently authenticated traditional Hausa proverbs.

AI-generated numerical illustrations are not presented as measured experimental findings.

---

# 18. Research Limitations

HausaBridge remains an ongoing exploratory research and educational project.

Current limitations include:

- Small figurative-language development dataset.
- Small controlled fine-tuning corpus.
- Limited held-out pilot test size.
- AI-assisted dataset construction.
- Template-based linguistic variation.
- Limited independent linguistic diversity.
- Limited dialect representation.
- Potential domain bias.
- Computational resource constraints.
- Dependence on pretrained multilingual architectures.
- Previously examined development examples.
- Potential pretraining exposure.
- Limited independent human annotation.
- Potential researcher expectation bias.
- Limitations of automatic translation metrics.
- Limited statistical power.
- Incomplete external corpus provenance verification.
- Lack of a large independently unseen benchmark.
- Lack of independent experimental replication.
- Unverified effectiveness of proposed mixed-corpus adaptation.

HausaBridge does not currently claim state-of-the-art Hausa translation performance, comprehensive cultural understanding or production-ready translation reliability.

---

# 19. Research Roadmap

## Phase I — AI and Translation Foundations

- [x] Establish pretrained translation baseline.
- [x] Investigate multilingual tokenization.
- [x] Examine word embeddings.
- [x] Understand transformer architecture.
- [x] Investigate attention mechanisms.
- [x] Introduce lexical evaluation metrics.
- [x] Investigate semantic similarity.
- [x] Evaluate context-assisted translation.
- [x] Implement neural network demonstrations.
- [x] Understand backpropagation and optimization.

## Phase II — Responsible Dataset Engineering

- [x] Develop initial Hausa proverb dataset.
- [x] Expand figurative-language development dataset.
- [x] Establish structured semantic rating rubric.
- [x] Discover external Hausa–English corpora.
- [x] Investigate corpus quality.
- [x] Implement Unicode-preserving normalization.
- [x] Investigate duplicate and conflicting records.
- [x] Develop linguistic annotation procedures.
- [x] Investigate annotation agreement through simulation.
- [x] Implement group-aware dataset splitting.
- [x] Investigate data leakage.
- [x] Establish protected development dataset safeguards.

## Phase III — Parameter-Efficient Adaptation

- [x] Understand LoRA mathematical foundations.
- [x] Configure LoRA for pretrained NLLB.
- [x] Investigate adapter rank configurations.
- [x] Verify frozen base parameters.
- [x] Investigate trainable adapter parameters.
- [x] Verify gradient behavior.
- [x] Develop controlled pilot corpus.
- [x] Conduct actual LoRA fine-tuning.
- [x] Preserve training history.
- [x] Implement validation-based checkpoint selection.
- [x] Verify adapter restoration.
- [ ] Independently replicate fine-tuning results.

## Phase IV — Comparative and Human Evaluation

- [x] Compare pretrained and adapted figurative translation outputs.
- [x] Conduct lexical metric evaluation.
- [x] Conduct semantic similarity evaluation.
- [x] Investigate paired automatic metric changes.
- [x] Conduct bootstrap uncertainty analysis.
- [x] Conduct paired statistical testing.
- [x] Prepare model-separated annotation materials.
- [x] Develop interactive human annotation workflow.
- [x] Develop linguistic error taxonomy.
- [x] Conduct human semantic evaluation.
- [x] Investigate linguistic error transitions.
- [x] Compare automatic metrics and human judgments.
- [ ] Conduct independent human annotation.
- [ ] Measure genuine inter-annotator agreement.

## Phase V — Research Consolidation

- [x] Verify Days 12–14 research artifacts.
- [x] Consolidate previous experimental findings.
- [x] Investigate ordinary-to-figurative adaptation transfer.
- [x] Identify persistent semantic failures.
- [x] Investigate newly introduced linguistic errors.
- [x] Examine annotation consistency.
- [x] Investigate automatic metric reliability.
- [x] Establish linguistic improvement priorities.
- [x] Develop future corpus expansion strategy.
- [x] Establish future controlled experimental conditions.

## Phase VI — Figurative-Language Corpus Development

- [x] Design 200-record candidate corpus.
- [x] Prepare ordinary sentence construction pipeline.
- [x] Prepare figurative-language candidate construction pipeline.
- [x] Prepare semantic contrast construction pipeline.
- [x] Prepare cultural context construction pipeline.
- [x] Implement Unicode preservation auditing.
- [x] Implement duplicate and conflict screening.
- [x] Implement protected dataset overlap screening.
- [x] Implement previous pilot overlap screening.
- [x] Implement internal similarity analysis.
- [x] Implement conservative leakage clustering.
- [x] Implement provisional group-aware partitioning.
- [x] Prepare linguistic review template.
- [ ] Verify completed Day 16 experimental outputs.
- [ ] Conduct genuine corpus linguistic review.
- [ ] Authenticate traditional expressions where applicable.
- [ ] Verify training and redistribution permissions.
- [ ] Resolve flagged candidate records.
- [ ] Finalize corpus authorization.

## Phase VII — Advanced Model Improvement

- [ ] Establish independently unseen evaluation benchmark.
- [ ] Prepare approved mixed-language adaptation corpus.
- [ ] Conduct controlled ordinary-language adaptation comparison.
- [ ] Conduct mixed ordinary and figurative-language adaptation.
- [ ] Evaluate negation and semantic contrast sensitivity.
- [ ] Compare pretrained and adapted models.
- [ ] Investigate broader linguistic generalization.
- [ ] Conduct independent human evaluation.
- [ ] Conduct multiple-seed experimental replication.
- [ ] Investigate alternative model architectures.
- [ ] Develop HausaBridge translation demonstration interface.
- [ ] Prepare comprehensive research report.
- [ ] Conduct responsible public research release.

---

# 20. Academic Learning Assessment

HausaBridge incorporates structured artificial intelligence education alongside practical research experimentation.

The historical cumulative assessment through Day 10 remains preserved.

| Measurement | Result |
|---|---:|
| Achieved points | 1,313 |
| Maximum possible points | 1,365 |
| Historical assessment score | 96.19% |

This assessment reflects guided educational exercises rather than an independently accredited academic examination.

Subsequent implementation-focused research milestones continue without additional formal assessment scores.

## Developed Research Competencies

- Python programming.
- Artificial intelligence fundamentals.
- Machine learning experimentation.
- Neural network architecture.
- Forward propagation.
- Backpropagation.
- Gradient-based optimization.
- Transformer architecture.
- Attention mechanisms.
- Multilingual tokenization.
- Neural machine translation.
- Semantic embeddings.
- Translation evaluation.
- Corpus engineering.
- Unicode normalization.
- Linguistic annotation.
- Dataset partitioning.
- Data leakage prevention.
- Parameter-efficient fine-tuning.
- LoRA configuration.
- Model checkpoint restoration.
- Statistical hypothesis testing.
- Bootstrap confidence intervals.
- Human semantic evaluation.
- Linguistic error analysis.
- Annotation consistency analysis.
- Evidence-informed research planning.
- Candidate corpus construction.
- Responsible corpus governance.
- Research reproducibility.
- Scientific documentation.
- GitHub version control.

---

# 21. Academic Vision

HausaBridge represents an independent research initiative developed through progressive learning and practical experimentation in artificial intelligence.

The project reflects a long-term academic interest in:

- Natural language processing.
- Multilingual artificial intelligence.
- Low-resource language technologies.
- Neural machine translation.
- Computational linguistics.
- Responsible AI development.
- Culturally aware language systems.
- Accessible artificial intelligence.

As a prospective undergraduate applicant interested in studying artificial intelligence at Mohamed bin Zayed University of Artificial Intelligence (MBZUAI), the researcher aims to develop stronger theoretical foundations, practical research skills and responsible scientific methodologies.

HausaBridge serves as a portfolio of ongoing learning, experimental research and commitment to addressing linguistic challenges affecting underrepresented languages.

The broader ambition is to contribute toward artificial intelligence systems that serve diverse linguistic communities while maintaining scientific rigor, cultural sensitivity and responsible research practices.

---

# 22. Academic References

## Transformer Architecture

Vaswani, A., et al. (2017). Attention Is All You Need.

https://arxiv.org/abs/1706.03762

## Multilingual Neural Machine Translation

NLLB Team, et al. (2022). No Language Left Behind: Scaling Human-Centered Machine Translation.

https://arxiv.org/abs/2207.04672

## Parameter-Efficient Fine-Tuning

Hu, E. J., et al. (2021). LoRA: Low-Rank Adaptation of Large Language Models.

https://arxiv.org/abs/2106.09685

## BLEU Evaluation

Papineni, K., Roukos, S., Ward, T., and Zhu, W. J. (2002). BLEU: A Method for Automatic Evaluation of Machine Translation.

https://aclanthology.org/P02-1040/

## Character-Level Evaluation

Popović, M. (2015). chrF: Character n-gram F-score for Automatic MT Evaluation.

https://aclanthology.org/W15-3049/

## Semantic Sentence Embeddings

Reimers, N., and Gurevych, I. (2019). Sentence-BERT: Sentence Embeddings Using Siamese BERT-Networks.

https://arxiv.org/abs/1908.10084

## Bootstrap Statistical Analysis

Efron, B., and Tibshirani, R. J. (1993). An Introduction to the Bootstrap.

## Paired Statistical Testing

Wilcoxon, F. (1945). Individual Comparisons by Ranking Methods. Biometrics Bulletin, 1(6), 80–83.

## Multiple-Comparison Correction

Holm, S. (1979). A Simple Sequentially Rejective Multiple Test Procedure. Scandinavian Journal of Statistics, 6(2), 65–70.

## Annotation Agreement

Cohen, J. (1960). A Coefficient of Agreement for Nominal Scales. Educational and Psychological Measurement, 20(1), 37–46.

## Technical Documentation

- NLLB Model: https://huggingface.co/facebook/nllb-200-distilled-600M
- Hugging Face Transformers: https://huggingface.co/docs/transformers/
- Hugging Face PEFT: https://huggingface.co/docs/peft/
- Sentence Transformers: https://www.sbert.net/
- SacreBLEU: https://github.com/mjpost/sacrebleu
- PyTorch: https://pytorch.org/
- SciPy: https://docs.scipy.org/
- Scikit-learn: https://scikit-learn.org/
- Matplotlib: https://matplotlib.org/
- ipywidgets: https://ipywidgets.readthedocs.io/
- Unicode Normalization: https://unicode.org/reports/tr15/

---

# 23. License

Original HausaBridge project code is intended to be distributed under the MIT License, subject to the repository's LICENSE file.

The MIT License does not automatically extend to:

- Third-party pretrained model weights.
- External datasets.
- Restricted linguistic resources.
- Third-party software dependencies.
- Derived model artifacts subject to upstream restrictions.
- Materials with unresolved redistribution permissions.

The underlying NLLB model and associated derived artifacts remain subject to applicable model licensing conditions.

Users must comply with the licenses and usage conditions of all external research resources.

---

# 24. Acknowledgments

HausaBridge acknowledges the contributions of:

- Hausa-speaking linguistic communities.
- African language technology researchers.
- The open-source artificial intelligence community.
- The NLLB research team.
- Hugging Face contributors.
- PyTorch contributors.
- Sentence Transformers contributors.
- Google Colab.
- Developers of open-source scientific computing tools.
- Researchers advancing low-resource natural language processing.
- AI-assisted educational and research support systems.

The project recognizes the importance of preserving linguistic diversity and expanding access to artificial intelligence technologies for underrepresented language communities.

---

# 25. Current Research Status

| Research measurement | Current status |
|---|---|
| Project | HausaBridge |
| Researcher | Darma |
| Completed research milestones | 15 |
| Current milestone | Day 16 |
| Research notebook implementations | 16 |
| Protected development expressions | 20 |
| Day 12 pilot corpus | 60 sentence pairs |
| Clean pilot optimizer steps | 120 |
| LoRA adapter parameters | 1,179,648 |
| Day 13 candidate translations | 40 |
| Day 14 annotation candidates | 40 |
| Day 15 historical artifact hashes | 89 |
| Day 16 candidate corpus target | 200 |
| Day 16 original construction groups | 50 |
| Day 16 internal comparison target | 19,900 |
| New Day 16 training approvals | 0 |
| Historical learning assessment | 96.19% |
| Next milestone | Day 17 — Corpus Validation and Training Authorization |
| Project status | Active Research and Development |

---

## HausaBridge — Bridging Languages Through Artificial Intelligence

*Advancing linguistically accurate, culturally sensitive and inclusive artificial intelligence for Hausa and other underrepresented languages.*

**Learn. Experiment. Evaluate. Improve.**

**Researcher: Darma**

**Research Focus:** Hausa–English Neural Machine Translation | Low-Resource NLP | Semantic Evaluation | Parameter-Efficient Fine-Tuning | Responsible Dataset Engineering

---

*HausaBridge is an ongoing independent research and educational project. Experimental findings are documented transparently, and conclusions remain subject to dataset limitations, genuine linguistic evaluation and further scientific validation.*
