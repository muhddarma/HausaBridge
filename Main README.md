# HausaBridge

## Advancing Hausa–English Neural Machine Translation Through Linguistic and Semantic Research

**Researcher:** Darma  
**Research focus:** Artificial Intelligence, Natural Language Processing, Neural Machine Translation and Low-Resource Languages  
**Current milestone:** Day 14 — Linguistic Error Analysis and Human Semantic Evaluation  
**Last updated:** December 14, 2026  
**License:** MIT — original project code only

---

# 1. Project Overview

HausaBridge is an independent artificial intelligence research and learning project investigating the challenges of Hausa–English neural machine translation, with particular emphasis on figurative language, cultural expressions, proverbs and semantic meaning preservation.

The project combines theoretical AI education, computational experimentation, dataset engineering, parameter-efficient fine-tuning, statistical analysis and human linguistic evaluation.

Rather than focusing exclusively on improving automatic translation scores, HausaBridge investigates whether multilingual neural machine translation systems can preserve the intended meaning of culturally significant Hausa expressions.

The project follows a structured, progressive research methodology supported by reproducible notebooks, documented experiments, datasets, statistical analyses and research visualizations.

---

# 2. Research Motivation

Hausa is a widely spoken African language that remains comparatively underrepresented in modern natural language processing research.

Although multilingual translation models demonstrate considerable capabilities, translating Hausa figurative expressions presents additional challenges:

- Limited availability of high-quality parallel corpora.
- Insufficient representation of African languages in training datasets.
- Cultural and contextual ambiguity.
- Literal translation of figurative expressions.
- Loss of intended semantic meaning.
- Orthographic and linguistic inconsistencies.
- Limitations of automatic translation evaluation metrics.
- Insufficient human linguistic validation.

HausaBridge investigates these challenges through controlled computational and linguistic experiments.

The long-term objective is to contribute toward more linguistically accurate, culturally sensitive and accessible AI translation systems for Hausa and other underrepresented languages.

---

# 3. Research Objectives

The primary objectives of HausaBridge are to:

1. Investigate the capabilities and limitations of pretrained multilingual translation models.
2. Understand transformer architectures, attention mechanisms and multilingual tokenization.
3. Construct and evaluate Hausa–English linguistic development datasets.
4. Investigate figurative-language translation failures.
5. Compare lexical, semantic and human evaluation methodologies.
6. Develop responsible corpus cleaning and annotation procedures.
7. Prevent dataset contamination and cross-partition leakage.
8. Investigate parameter-efficient fine-tuning using Low-Rank Adaptation.
9. Conduct controlled neural machine translation fine-tuning experiments.
10. Compare pretrained and adapted model performance.
11. Investigate whether ordinary sentence adaptation transfers to figurative-language translation.
12. Conduct structured human semantic evaluation.
13. Identify and categorize linguistic translation errors.
14. Quantify experimental uncertainty through statistical analysis.
15. Maintain transparent and reproducible research documentation.

---

# 4. Research Questions

HausaBridge investigates the following research questions:

- How effectively do pretrained multilingual translation models preserve Hausa figurative meaning?
- How does multilingual tokenization represent Hausa linguistic structures?
- Can contextual information improve proverb translation?
- Do automatic evaluation metrics accurately reflect human semantic judgments?
- How can responsible corpus engineering improve translation research reliability?
- Can parameter-efficient adaptation improve Hausa–English translation?
- Does adaptation using ordinary sentences transfer to culturally dependent figurative expressions?
- Which linguistic errors remain after model adaptation?
- How closely do automatic metric improvements correspond to human-rated improvements?
- What limitations must be addressed before developing a more reliable Hausa translation system?

---

# 5. Technology Stack

| Technology | Application |
|---|---|
| Python | Research programming |
| PyTorch | Neural network computation |
| Hugging Face Transformers | Pretrained translation models |
| NLLB-200 | Multilingual neural machine translation |
| PEFT | Parameter-efficient fine-tuning |
| LoRA | Low-Rank Adaptation |
| Sentence Transformers | Semantic similarity evaluation |
| SacreBLEU | BLEU and chrF evaluation |
| NumPy | Numerical computation |
| Pandas | Dataset engineering and analysis |
| SciPy | Statistical analysis |
| Scikit-learn | Dataset splitting and evaluation |
| Matplotlib | Research visualizations |
| ipywidgets | Interactive human annotation |
| Google Colab | Experimental computing environment |
| Google Drive | Persistent research backups |
| GitHub | Research documentation and version control |
| SHA-256 | Artifact integrity verification |

## Primary Translation Model

- Model: `facebook/nllb-200-distilled-600M`
- Architecture: Encoder–decoder transformer
- Base parameters: 615,073,792
- Source language: Hausa (`hau_Latn`)
- Target language: English (`eng_Latn`)
- Encoder layers: 12
- Decoder layers: 12
- Attention heads: 16 per attention module
- Hidden dimension: 1,024
- Feed-forward dimension: 4,096

## Semantic Evaluation Model

- Model: `sentence-transformers/all-MiniLM-L6-v2`
- Embedding dimension: 384
- Application: Sentence-level semantic similarity analysis

---

# 6. Research Progress

| Day | Research milestone | Status |
|---|---|---|
| 1 | Baseline Hausa–English translation | Completed |
| 2 | Tokenization, embeddings and dataset development | Completed |
| 3 | Transformer architecture and translation evaluation | Completed |
| 4 | Semantic evaluation and dataset expansion | Completed |
| 5 | Context-assisted translation and optimization | Completed |
| 6 | Neural networks and backpropagation | Completed |
| 7 | Translation training and fine-tuning preparation | Completed |
| 8 | Corpus discovery and quality assessment | Completed |
| 9 | Corpus cleaning and linguistic annotation | Completed |
| 10 | Dataset splitting and data leakage prevention | Completed |
| 11 | Parameter-efficient fine-tuning and LoRA | Completed |
| 12 | Controlled NLLB LoRA fine-tuning pilot | Completed |
| 13 | Pretrained versus adapted figurative translation evaluation | Completed |
| 14 | Linguistic error analysis and human semantic evaluation | Completion reported |
| 15 | Next research stage | Planned |

Day 13 verification and GitHub publication were reported as successfully completed by the researcher.

Day 14 workflow completion is indicated by the research completion checklist. Exact numerical results are maintained in the generated experiment artifacts and are not reproduced here without verification.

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
| Initial combined evaluation | 70.00% |
| Initial ordinary sentences | 85.71% |
| Initial proverb evaluation | 33.33% |
| Expanded combined evaluation | 53.85% |
| Expanded ordinary sentences | 85.71% |
| Expanded proverb evaluation | 16.67% |

These preliminary evaluations included AI-assisted judgments and should not be interpreted as independently validated benchmark results.

### Key Finding

Preliminary testing indicated that ordinary Hausa sentences were generally easier to translate than figurative expressions.

### Notebook

`notebooks/01_baseline_translation.ipynb`

---

## Day 2 — Tokenization, Embeddings and Dataset Development

### Objectives

- Understand multilingual tokenization.
- Investigate word representations.
- Calculate embedding similarity.
- Develop a structured Hausa proverb dataset.

### Tokenization Results

| Measurement | Result |
|---|---:|
| Sentence pairs examined | 5 |
| Hausa tokens | 31 |
| English tokens | 34 |
| Hausa-to-English token ratio | 0.9118 |
| Embedding dimension | 1,024 |

### Embedding Similarity

| Hausa word pair | Cosine similarity |
|---|---:|
| karatu — ilimi | 0.3123 |
| karatu — abinci | 0.1957 |
| karatu — makaranta | 0.3356 |

### Proverb Evaluation

| Measurement | Result |
|---|---:|
| Proverbs evaluated | 8 |
| Correct | 0 |
| Partially correct | 4 |
| Incorrect | 4 |
| Weighted semantic score | 25.00% |

### Key Finding

The preliminary proverb evaluation demonstrated substantial difficulty in preserving figurative meaning.

### Research Artifacts

- `notebooks/02_tokenization_and_dataset.ipynb`
- `data/hausa_proverbs_development.csv`

---

## Day 3 — Transformer Architecture and Translation Evaluation

### Objectives

- Investigate transformer architecture.
- Understand attention mechanisms.
- Analyze model parameters.
- Compare lexical evaluation metrics with semantic judgments.

### Architecture Analysis

| Component | Result |
|---|---:|
| Base model parameters | 615,073,792 |
| Encoder layers | 12 |
| Decoder layers | 12 |
| Attention heads per module | 16 |
| Hidden dimension | 1,024 |
| Attention head dimension | 64 |
| Feed-forward dimension | 4,096 |
| Attention modules | 36 |
| Attention heads across modules | 576 |

### Attention Analysis

The examined attention experiment recorded an increase in end-of-sequence attention from approximately 38.34% to 55.88%.

This represented a change of approximately 17.55 percentage points.

### Automatic Metric Stress Test

| Candidate type | BLEU | chrF |
|---|---:|---:|
| Exact translation | 100.00 | 100.00 |
| Semantic paraphrase | 19.00 | 18.51 |
| Contradictory translation | 32.47 | 83.45 |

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

Lexical similarity can remain relatively high even when a translation contradicts the intended meaning.

### Research Artifacts

- `notebooks/03_transformers_and_evaluation.ipynb`
- `data/hausa_proverbs_evaluated.csv`

---

## Day 4 — Semantic Evaluation and Dataset Expansion

### Objectives

- Introduce sentence-level semantic embeddings.
- Investigate semantic similarity limitations.
- Expand the Hausa figurative-language development dataset.
- Compare automatic metrics with semantic ratings.

### Semantic Model

`sentence-transformers/all-MiniLM-L6-v2`

Embedding dimension: 384.

### Semantic Similarity Stress Test

| Candidate type | Cosine similarity |
|---|---:|
| Semantic paraphrase | 0.5545 |
| Contradictory sentence | 0.7330 |
| Unrelated sentence | -0.0027 |

### Expanded Dataset

| Dataset category | Records | Weighted semantic score |
|---|---:|---:|
| Traditional proverbs | 14 | 28.57% |
| AI-assisted contemporary expressions | 6 | 91.67% |
| Combined development dataset | 20 | 47.50% |

### Rating Distribution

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

### Metric Correlations

| Metric | Pearson | Spearman |
|---|---:|---:|
| BLEU | 0.0282 | 0.0594 |
| chrF | 0.5412 | 0.5333 |
| Semantic similarity | 0.0982 | 0.0973 |

### Key Finding

Embedding-based semantic similarity is useful but does not independently guarantee logical or linguistic correctness.

The 20-record dataset was subsequently designated as a protected development resource.

### Research Artifacts

- `notebooks/04_semantic_evaluation_and_dataset_expansion.ipynb`
- `data/hausa_proverbs_semantic_development.csv`

---

## Day 5 — Context-Assisted Translation and Optimization

### Objectives

- Investigate whether contextual information improves figurative translation.
- Compare isolated, short-context and situational-context conditions.
- Introduce gradient-based optimization.

### Context Experiment

Five challenging figurative expressions were evaluated under three conditions.

| Condition | Extraction completeness | Omission rate | Weighted semantic score |
|---|---:|---:|---:|
| A — Expression alone | 100% | 0% | 10% |
| B — Short context | 60% | 20% | 0% |
| C — Situational context | 0% | 80% | 0% |

### Paired Comparison

Both contextual conditions produced the following changes relative to Condition A:

- Improved: 0
- Unchanged: 4
- Deteriorated: 1

### Optimization Experiment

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

Adding context did not improve the examined translations under the tested extraction and evaluation procedure.

The findings highlight the importance of context formulation and reliable output extraction.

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
- Compare interpolation and extrapolation.

### Single-Neuron Experiment

| Measurement | Result |
|---|---:|
| Initial prediction | 3.50 |
| Target | 5.00 |
| Initial loss | 2.2500 |
| Updated prediction | 3.92 |
| Updated loss | 1.1664 |
| Loss reduction | 48.16% |

### Quadratic Neural Network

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

### Generalization Analysis

| Evaluation | MSE | MAE |
|---|---:|---:|
| Interpolation | 0.000895 | 0.028023 |
| Extrapolation | 15.626312 | 3.319975 |

### Key Finding

Successful optimization within a training distribution does not guarantee reliable extrapolation beyond that distribution.

### Research Artifacts

- `notebooks/06_neural_networks_and_backpropagation.ipynb`
- `experiments/quadratic/`

---

## Day 7 — Translation Training and Fine-Tuning Preparation

### Objectives

- Investigate sequence-to-sequence training.
- Understand target labels and padding.
- Examine numerical precision.
- Introduce Low-Rank Adaptation.

### Model and Tokenizer Analysis

| Measurement | Result |
|---|---:|
| Base parameters | 615,073,792 |
| Model vocabulary size | 256,206 |
| Tokenizer vocabulary size | 256,204 |
| Hausa language token ID | 256,066 |
| English language token ID | 256,047 |

### Training Demonstration

| Measurement | Result |
|---|---:|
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
| Trainable parameter proportion | 1.5625% |
| Parameter reduction | 98.4375% |

### Numerical Precision Comparison

| Precision | Loss |
|---|---:|
| FP16 | 1.160156 |
| FP32 | 1.160467 |

No NLLB optimizer updates were performed during this stage.

### Research Artifacts

- `notebooks/07_translation_training_and_finetuning_preparation.ipynb`
- `data/hausa_translation_demonstration.csv`
- `experiments/finetuning_preparation/`

---

## Day 8 — Corpus Discovery and Quality Assessment

### Objectives

- Discover external Hausa–English parallel corpora.
- Investigate dataset provenance.
- Examine corpus quality and potential domain bias.
- Evaluate automated quality-screening limitations.

### External Dataset

`michsethowusu/english-hausa_sentence-pairs_mt560`

Dataset revision:

`2b194e424d50a2fa2dd22efcbc2608e6307a8df5`

The dataset declared a CC BY 4.0 license. Upstream provenance and redistribution permissions were not independently established.

### Corpus Audit

| Measurement | Result |
|---|---:|
| Convenience sample | 100 |
| Missing records | 0 |
| Duplicate records | 0 |
| Mean Hausa length | 26.93 |
| Mean English length | 19.21 |
| Mean length ratio | 1.4650 |
| Automatically flagged records | 11 |
| Unflagged records | 89 |

### Reviewed Sample

| Rating | Records |
|---|---:|
| Correct | 15 |
| Partially correct | 4 |
| Incorrect | 1 |
| Total reviewed | 20 |

### Quality-Screening Performance

| Measurement | Raw estimate | Adjusted estimate |
|---|---:|---:|
| Precision | 18.18% | 18.18% |
| Recall | 40.00% | 6.32% |
| Specificity | 40.00% | 86.83% |
| Accuracy | 40.00% | 61.33% |
| F1 score | 25.00% | 9.38% |
| Weighted semantic quality | 85.00% | 83.67% |
| Fully correct | 75.00% | 68.33% |
| Problematic | 25.00% | 31.67% |

### Key Finding

Simple automated screening rules demonstrated limited reliability for identifying semantic translation errors.

The sampled corpus also exhibited religious-domain concentration.

No external corpus records were used for model training or redistributed during this stage.

### Research Artifacts

- `notebooks/08_corpus_discovery_and_data_collection.ipynb`
- `experiments/corpus_quality/`

---

## Day 9 — Corpus Cleaning and Linguistic Annotation

### Objectives

- Investigate Unicode normalization.
- Identify duplicate and conflicting translations.
- Develop structured annotation procedures.
- Introduce annotation agreement statistics.

### Unicode Normalization

| Method | Preserved examined characters |
|---|---:|
| ASCII conversion | 0/9 |
| Unicode NFC | 9/9 |

Six of ten examined records were affected by the tested character-handling differences.

### Duplicate and Conflict Analysis

| Measurement | Result |
|---|---:|
| Demonstration records | 12 |
| Exact duplicates | 2 |
| Normalized duplicates | 4 |
| Unique normalized records | 8 |
| Conflicting translation groups | 3 |
| Records involved in conflicts | 9 |

### Linguistic Evaluation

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

These agreement measurements were produced through a simulated annotation exercise, not independent human annotators.

### Cleaning Pipeline

| Measurement | Result |
|---|---:|
| Input records | 20 |
| Invalid records | 4 |
| Valid records | 16 |
| Records requiring review | 15 |
| Records passing screening | 5 |
| Records retained for audit | 20 |
| Records deleted | 0 |
| Records approved for training | 0 |

### Key Finding

Responsible dataset engineering requires preservation of linguistic characters, provenance and unresolved annotation decisions.

### Research Artifacts

- `notebooks/09_corpus_cleaning_and_linguistic_annotation.ipynb`
- `experiments/corpus_cleaning/`

---

## Day 10 — Dataset Splitting and Data Leakage Prevention

### Objectives

- Investigate random versus group-aware dataset splitting.
- Identify cross-partition contamination.
- Evaluate near-duplicate detection.
- Develop reproducible leakage-prevention procedures.

### Dataset Configuration

| Measurement | Result |
|---|---:|
| Sentence pairs | 30 |
| Semantic groups | 10 |
| Records per group | 3 |
| Training records | 24 |
| Validation records | 3 |
| Test records | 3 |

### Leakage Comparison

| Measurement | Random split | Group-aware split |
|---|---:|---:|
| Cross-partition groups | 5 | 0 |
| Records affected | 15 | 0 |
| Evaluation records sharing training groups | 6 | 0 |
| Source overlap | 4 | 0 |
| Target overlap | 6 | 0 |
| Exact pair overlap | 4 | 0 |
| Maximum character similarity | 100% | 64% |
| Audit checks passed | 5/6 | 6/6 |

### Near-Duplicate Detection

| Measurement | Result |
|---|---:|
| Similarity threshold | 75% |
| Pairwise comparisons | 144 |
| Precision | 100% |
| Recall | 90% |
| F1 score | 94.74% |

### Semantic Stress Test

| Measurement | Result |
|---|---:|
| Stress-test pairs | 6 |
| Precision | 60% |
| Recall | 100% |
| F1 score | 75% |

### Key Finding

Group-aware splitting eliminated the examined cross-partition group leakage, while character-based similarity remained insufficient for detecting every form of semantic contamination.

### Research Artifacts

- `notebooks/10_dataset_splitting_and_data_leakage.ipynb`
- `experiments/dataset_splitting/`

---

## Day 11 — Parameter-Efficient Fine-Tuning and LoRA

### Objectives

- Understand parameter-efficient model adaptation.
- Configure LoRA for NLLB.
- Investigate trainable parameter efficiency.
- Verify frozen parameters and gradient behavior.
- Examine adapter serialization and restoration.

### LoRA Configuration

| Configuration | Value |
|---|---|
| Base model | NLLB-200 distilled 600M |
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

| LoRA rank | Adapter parameters |
|---:|---:|
| 1 | 147,456 |
| 2 | 294,912 |
| 4 | 589,824 |
| 8 | 1,179,648 |
| 16 | 2,359,296 |
| 32 | 4,718,592 |
| 64 | 9,437,184 |

### Verification Procedures

- Frozen base parameter verification.
- Trainable adapter parameter verification.
- Initial model equivalence.
- Finite gradient analysis.
- Adapter serialization.
- Adapter restoration.

No optimizer updates were performed during Day 11.

### Key Finding

LoRA enables model adaptation while requiring updates to only a small proportion of the combined model parameters.

### Research Artifacts

- `notebooks/11_parameter_efficient_finetuning_and_lora.ipynb`
- `experiments/lora_configuration/`

---

## Day 12 — Controlled NLLB LoRA Fine-Tuning Pilot

### Objectives

- Conduct actual parameter-efficient model training.
- Develop a controlled Hausa–English pilot corpus.
- Prevent protected dataset contamination.
- Compare pretrained and adapted model performance.
- Verify checkpoint selection and restoration.
- Preserve reproducible training artifacts.

### Model Configuration

| Configuration | Value |
|---|---|
| Model | facebook/nllb-200-distilled-600M |
| Model revision | f8d333a098d19b4fd9a8b18f94170487ad3f821d |
| Source language | hau_Latn |
| Target language | eng_Latn |
| LoRA rank | 8 |
| LoRA alpha | 16 |
| LoRA dropout | 0.05 |
| Target modules | q_proj, v_proj |
| Adapter parameters | 1,179,648 |
| Optimizer | AdamW |
| Learning rate | 0.0001 |
| Batch size | 2 |
| Training epochs | 5 |
| Optimizer steps | 120 |
| Precision | FP32 |
| Random seed | 42 |
| Checkpoint selection | Minimum validation loss |

### Controlled Corpus

| Dataset component | Records |
|---|---:|
| AI-assisted pilot sentence pairs | 60 |
| Semantic groups | 30 |
| Training records | 48 |
| Validation records | 6 |
| Test records | 6 |
| Protected development records | 20 |
| External corpus training records | 0 |
| Protected development training records | 0 |

The pilot corpus was designed for controlled technical experimentation. Its limited size and AI-assisted provenance restrict broader linguistic conclusions.

### Experimental Integrity

The clean-run protocol included:

- Corpus provenance documentation.
- Linguistic review and permission safeguards.
- Protected dataset overlap screening.
- Group-aware dataset splitting.
- Cross-partition similarity analysis.
- Frozen base model verification.
- Adapter weight change analysis.
- Exact optimizer-step accounting.
- Validation-based checkpoint selection.
- Independent adapter restoration checks.
- SHA-256 artifact integrity verification.

An earlier interrupted and inconsistent training attempt was excluded from the final clean-run experimental record.

### Results

The numerical training and evaluation results are preserved in:

- `day12_experiment_summary.csv`
- `pilot_metric_comparison.csv`
- `pilot_loss_comparison.csv`
- `pilot_training_history.csv`
- `pilot_epoch_history.csv`
- `pilot_adapter_restoration.csv`

### Research Outputs

| Artifact | Count |
|---|---:|
| CSV files | 21 |
| Research figures | 5 |
| Verified artifacts | 32 |
| Complete archive files | 33 |

### Limitations

- Small controlled pilot corpus.
- Only six held-out pilot test records.
- AI-assisted sentence-pair construction.
- No independently replicated evaluation.
- Ordinary sentence performance does not establish figurative-language improvement.

### Research Artifacts

- `notebooks/12_lora_finetuning_pilot_clean.ipynb`
- `experiments/lora_finetuning_pilot_clean/`

---

## Day 13 — Pretrained versus Adapted Figurative Translation Evaluation

### Status

Completed. Verification checks and GitHub publication were reported as successful by the researcher.

### Objectives

- Evaluate whether ordinary sentence adaptation transfers to figurative language.
- Compare pretrained NLLB with the Day 12 LoRA-adapted model.
- Evaluate lexical and embedding-based semantic metrics.
- Investigate paired translation changes.
- Quantify experimental uncertainty.
- Prepare structured human annotation materials.

### Experimental Configuration

| Configuration | Value |
|---|---|
| Protected development expressions | 20 |
| Pretrained candidate translations | 20 |
| Adapted candidate translations | 20 |
| Total candidate translations | 40 |
| Additional optimizer steps | 0 |
| Semantic embedding dimension | 384 |
| Decoding | Greedy |
| Beam count | 1 |
| Maximum source length | 128 |
| Maximum generated tokens | 128 |
| Precision | FP32 |
| Bootstrap iterations | 10,000 |
| Random seed | 42 |
| Confidence level | 95% |
| Multiple-comparison correction | Holm |

### Evaluation Metrics

- Corpus BLEU.
- Corpus chrF.
- Sentence-level BLEU.
- Sentence-level chrF.
- Semantic embedding similarity.
- Normalized exact match.
- Paired metric direction changes.
- Category-level performance.

### Statistical Analysis

- Paired percentile bootstrap confidence intervals.
- Wilcoxon signed-rank tests.
- Holm multiple-comparison correction.
- Spearman metric-change correlations.
- Automatic metric direction agreement.

### Research Integrity

The evaluation procedure included:

- Day 12 artifact verification.
- Protected dataset fingerprint verification.
- Training overlap screening.
- Adapter parameter verification.
- Model isolation verification.
- Reproducible generation settings.
- Separate annotation templates and model identity keys.
- SHA-256 artifact verification.

No additional training was performed.

### Results

The numerical comparative results are preserved in:

- `day13_experiment_summary.csv`
- `overall_model_comparison.csv`
- `figurative_translation_comparison.csv`
- `paired_metric_change_summary.csv`
- `category_metric_comparison.csv`
- `paired_bootstrap_summary.csv`
- `paired_statistical_tests.csv`
- `metric_direction_agreement.csv`

### Human Annotation Preparation

Day 13 prepared 40 candidate translations for subsequent human semantic evaluation.

The annotation template and model identity key were stored separately.

Historical semantic ratings were not automatically transferred to the new candidates.

### Research Outputs

| Artifact | Count |
|---|---:|
| CSV files | 17 |
| Research figures | 6 |
| Verified artifacts | 26 |
| Complete archive files | 27 |

### Limitations

The protected development dataset had been examined during earlier research stages and was not an independently unseen benchmark.

Automatic metric changes alone cannot establish improvements in figurative meaning preservation.

### Research Artifacts

- `notebooks/13_pretrained_vs_finetuned_evaluation.ipynb`
- `experiments/figurative_model_comparison/`

---

## Day 14 — Linguistic Error Analysis and Human Semantic Evaluation

### Status

Research workflow completion indicated by the Day 14 completion checklist.

### Objectives

- Conduct structured human semantic evaluation.
- Compare pretrained and adapted translation quality.
- Identify linguistic translation error patterns.
- Measure paired human-rated translation changes.
- Investigate agreement between automatic metrics and human judgments.
- Conduct statistical uncertainty analysis.
- Preserve transparent and reproducible human evaluation artifacts.

### Experimental Design

| Configuration | Value |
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
| Additional model training | None |
| Hardware requirement | CPU |

### Human Semantic Rating Rubric

| Rating | Interpretation |
|---:|---|
| 0 | Incorrect or substantially distorted intended meaning |
| 1 | Partially preserved intended meaning |
| 2 | Correctly preserved intended meaning |

Weighted semantic performance is calculated as:

`Weighted semantic score (%) = (Sum of human ratings / Maximum possible rating sum) × 100`

Fully correct translation percentage is reported separately.

### Linguistic Error Taxonomy

| Error category | Description |
|---|---|
| NONE | No substantive semantic error |
| LITERAL | Literal interpretation loses figurative meaning |
| SEMANTIC | Incorrect interpretation of intended meaning |
| CULTURAL | Loss of culturally dependent meaning |
| OMISSION | Important information omitted |
| ADDITION | Unsupported information introduced |
| CONTRADICTION | Meaning reversed or contradicted |
| FLUENCY | Significant grammatical or readability problem |
| OTHER | Another identifiable linguistic error |

The annotation procedure records one primary error category per candidate. Additional observations can be documented in annotation notes.

Under the implemented rubric, fully correct semantic ratings receive the NONE category, with minor non-semantic issues documented separately.

### Interactive Human Annotation

The annotation workflow was designed to provide:

- Randomized candidate presentation.
- Hausa source expressions.
- Intended English reference meanings.
- Candidate translations.
- Human semantic rating controls.
- Linguistic error selection.
- Optional linguistic explanations.
- Automatic annotation progress backups.
- Persistent Google Drive storage.
- Annotation completeness verification.
- Annotation locking before model identity association.

The procedure separates model identities during annotation but does not establish independent blinding, because the researcher previously examined model outputs.

### Research Integrity Procedures

The Day 14 protocol includes:

1. Verification of Day 13 research artifact hashes.
2. Recovery of the original annotation template.
3. Preservation of annotation source fields.
4. Completion checks for all 40 candidate annotations.
5. Validation of the semantic rating scale.
6. Validation of linguistic error categories.
7. SHA-256 fingerprinting of locked annotations.
8. Association of model identities after annotation locking.
9. Verification of candidate translation identities.
10. Reproducible statistical analysis.
11. Final artifact integrity verification.

### Human Evaluation Measurements

The experiment records:

- Weighted human semantic score.
- Fully correct translation percentage.
- Correct translation count.
- Partially correct translation count.
- Incorrect translation count.
- Mean human rating.
- Paired improvements.
- Paired deterioration.
- Unchanged translations.
- Category-level semantic performance.
- Linguistic error frequencies.
- Linguistic error transitions.

### Automatic Metric Agreement

Day 14 compares human semantic ratings against:

- BLEU.
- chrF.
- Sentence embedding semantic similarity.

The analysis includes:

- Pearson correlations.
- Spearman rank correlations.
- Automatic and human direction agreement.
- Paired metric-change correlations.
- Automatic metric disagreement cases.

Undefined correlations are retained as missing values rather than being incorrectly reported as zero.

### Statistical Methodology

| Method | Application |
|---|---|
| Paired percentile bootstrap | Estimate uncertainty in weighted human score changes |
| Wilcoxon signed-rank test | Investigate paired human rating differences |
| Exact paired sign test | Compare improvement and deterioration directions |
| Holm correction | Adjust the two paired statistical tests |
| Human rating transition matrix | Examine movement between semantic rating categories |
| Linguistic error transition matrix | Examine changes in primary error categories |

Correlation analyses are exploratory and their reported p-values are unadjusted.

### Human Evaluation Results

The experiment generates the following measurements from the actual human annotations:

| Measurement | Result source |
|---|---|
| Pretrained weighted semantic score | human_semantic_summary.csv |
| Adapted weighted semantic score | human_semantic_summary.csv |
| Human semantic score change | day14_experiment_summary.csv |
| Improved expressions | paired_human_change_summary.csv |
| Unchanged expressions | paired_human_change_summary.csv |
| Declined expressions | paired_human_change_summary.csv |
| Linguistic error frequencies | linguistic_error_frequency.csv |
| Automatic metric correlations | automatic_human_correlations.csv |
| Metric direction agreement | metric_human_direction_agreement.csv |
| Bootstrap confidence interval | human_paired_bootstrap.csv |
| Paired statistical tests | human_paired_statistical_tests.csv |

Exact numerical results are maintained in the generated experiment documentation.

No claim of improved figurative translation performance is made here without examining the measured human evaluation results.

### Research Outputs

| Artifact | Count |
|---|---:|
| Human annotation candidates | 40 |
| Paired figurative expressions | 20 |
| CSV research artifacts | 21 |
| Research visualizations | 7 |
| Configuration files | 1 |
| Documentation files | 2 |
| Artifacts covered by integrity manifest | 31 |
| Complete archive files | 32 |

### Research Visualizations

- Human semantic performance comparison.
- Human rating distribution.
- Linguistic error frequency comparison.
- Paired human translation changes.
- Human rating transition heatmap.
- Automatic metric and human judgment agreement.
- Human semantic bootstrap uncertainty.

### Limitations

- Small development dataset.
- Single-researcher human evaluation.
- No independent human annotators.
- No independently blinded evaluation.
- Previous exposure to model outputs.
- Potential researcher expectation bias.
- Reference meaning influence during annotation.
- Single primary error category per candidate.
- Limited statistical power.
- Exploratory correlation analysis.
- No external replication.
- No independently unseen figurative-language benchmark.

### Research Significance

Day 14 extends HausaBridge beyond automatic evaluation by introducing structured human linguistic assessment of pretrained and adapted model outputs.

The experiment provides a framework for investigating whether numerical metric changes correspond to meaningful linguistic improvements.

Positive, negative and unchanged outcomes are all legitimate research findings.

### Research Artifacts

- `notebooks/14_linguistic_error_analysis_and_human_evaluation.ipynb`
- `experiments/linguistic_error_analysis/`

---

# 8. Major Research Findings

The research conducted through Day 14 supports the following observations and methodological conclusions:

1. Preliminary pretrained translation experiments revealed substantial difficulty in preserving Hausa figurative meaning.

2. Multilingual tokenization and embedding representations provide useful linguistic insights but do not independently establish translation correctness.

3. BLEU and chrF can assign relatively high similarity scores to semantically contradictory translations.

4. Sentence embedding similarity can also assign higher similarity to contradictory sentences than to valid paraphrases.

5. Contextual information does not automatically improve translation performance under every experimental configuration.

6. Neural network optimization success does not guarantee reliable generalization outside the training distribution.

7. External corpus discovery must be accompanied by provenance verification, linguistic quality assessment and permission checks.

8. Unicode normalization is essential for preserving Hausa orthographic information.

9. Group-aware dataset splitting provides stronger protection against semantic-group leakage than uncontrolled random splitting in the examined experiment.

10. Character-based similarity screening is useful but insufficient for detecting every form of semantic contamination.

11. LoRA enables parameter-efficient adaptation of large multilingual translation models.

12. Controlled fine-tuning requires reliable optimizer-step accounting, checkpoint selection and restoration verification.

13. Ordinary sentence adaptation must be evaluated separately from figurative-language translation performance.

14. Automatic evaluation metrics cannot independently establish culturally accurate meaning preservation.

15. Structured human semantic evaluation provides an additional method for investigating translation quality.

16. Paired linguistic error analysis enables investigation of improvements, deterioration and persistent translation failures.

17. Statistical significance and confidence intervals must be interpreted within the limitations of small development datasets.

18. Research reproducibility requires transparent documentation of data, configurations, results and unsuccessful experiments.

---

# 9. Protected Hausa Figurative-Language Development Dataset

The protected development dataset is a central linguistic research resource within HausaBridge.

## Dataset Composition

| Category | Records |
|---|---:|
| Traditional Hausa proverbs | 14 |
| AI-assisted contemporary expressions | 6 |
| Total | 20 |

## Historical Evaluation

| Measurement | Result |
|---|---:|
| Correct | 6 |
| Partially correct | 7 |
| Incorrect | 7 |
| Fully correct percentage | 30.00% |
| Weighted semantic score | 47.50% |

These historical ratings are associated with earlier development-stage outputs and must not be automatically transferred to later model predictions.

## Dataset Protection Principles

- Preserve the original dataset.
- Maintain dataset fingerprints.
- Prevent protected records from entering training partitions.
- Investigate exact and near-duplicate overlap.
- Preserve linguistic categories.
- Document dataset provenance.
- Distinguish historical ratings from new human annotations.
- Avoid presenting previously examined development data as an independently unseen test benchmark.

## Dataset Fingerprint

SHA-256:

`4caceff9815c4dc66e8bc06637ffa4e9abda2e7c355e4577ebb28b0f2d7f6ac3`

## Dataset Location

`data/hausa_proverbs_semantic_development.csv`

---

# 10. Repository Structure

The repository follows a structured research organization. Private backups, model weights and restricted materials are maintained separately when necessary.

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
│   └── 14_linguistic_error_analysis_and_human_evaluation.ipynb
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
│   └── linguistic_error_analysis/
│
├── figures/
│   ├── README.md
│   └── Research visualizations
│
└── models/
    └── README.md
```

Each major experiment maintains its own documentation, configuration and supporting research artifacts.

---

# 11. Research Visualizations

Research figures are generated programmatically to support experimental interpretation and reproducibility.

## Context-Assisted Translation

![Context Translation Completeness](figures/context_translation_completeness.png)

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

## Day 13 — Figurative Translation Evaluation

### Lexical Metric Comparison

![Figurative Lexical Metric Comparison](figures/figurative_lexical_metric_comparison.png)

### Semantic Similarity Comparison

![Figurative Semantic Comparison](figures/figurative_semantic_comparison.png)

### Paired Semantic Changes

![Paired Semantic Changes](figures/figurative_paired_semantic_changes.png)

### Category-Level Performance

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

The complete research figure collection is documented in `figures/README.md`.

---

# 12. Research Methodology

HausaBridge follows a progressive experimental methodology.

## Stage 1 — Foundational Model Investigation

- Establish pretrained translation baselines.
- Examine multilingual tokenization.
- Investigate embedding representations.
- Analyze transformer architecture.
- Examine attention mechanisms.

## Stage 2 — Linguistic Evaluation

- Develop figurative-language datasets.
- Compare lexical evaluation metrics.
- Investigate semantic similarity.
- Evaluate context-assisted translation.
- Identify translation limitations.

## Stage 3 — Responsible Dataset Engineering

- Discover external corpora.
- Examine provenance and licensing.
- Conduct corpus quality audits.
- Preserve Unicode linguistic characters.
- Identify duplicate and conflicting records.
- Develop annotation procedures.
- Prevent cross-partition contamination.

## Stage 4 — Parameter-Efficient Model Adaptation

- Investigate LoRA configurations.
- Verify trainable and frozen parameters.
- Develop controlled pilot training data.
- Conduct parameter-efficient fine-tuning.
- Select checkpoints using validation performance.
- Verify adapter serialization and restoration.

## Stage 5 — Comparative Model Evaluation

- Compare pretrained and adapted model predictions.
- Evaluate protected development expressions.
- Calculate lexical and semantic metrics.
- Investigate paired translation changes.
- Conduct statistical uncertainty analysis.
- Prepare model-separated annotation materials.

## Stage 6 — Human Linguistic Validation

- Conduct structured human semantic annotation.
- Apply a consistent rating rubric.
- Categorize primary linguistic errors.
- Compare human-rated model performance.
- Investigate automatic metric agreement.
- Analyze linguistic error transitions.
- Document statistical uncertainty and evaluation limitations.

## Stage 7 — Future Research Development

- Expand independently reviewed datasets.
- Introduce additional human annotators.
- Investigate inter-annotator agreement.
- Develop independently unseen evaluation benchmarks.
- Conduct larger controlled training experiments.
- Investigate improved figurative translation methodologies.
- Evaluate generalization and external reproducibility.

---

# 13. Research Reproducibility

HausaBridge emphasizes transparent and reproducible experimentation.

## Reproducibility Practices

- Version-controlled research notebooks.
- Documented model identifiers and revisions.
- Recorded experimental configurations.
- Fixed random seeds.
- Explicit training and evaluation partitions.
- Preserved dataset fingerprints.
- Persistent research backups.
- Documented dependency versions.
- Training history preservation.
- Validation-based checkpoint selection.
- Adapter weight verification.
- Model restoration testing.
- Annotation progress preservation.
- Annotation locking and fingerprinting.
- Model identity verification.
- Statistical methodology documentation.
- Programmatic research visualization.
- SHA-256 artifact integrity verification.

## Running the Research Notebooks

1. Clone or download the repository.
2. Open the relevant notebook in Google Colab.
3. Install the dependencies specified in the notebook.
4. Select the appropriate runtime configuration.
5. Supply the required datasets or verified experimental archives.
6. Execute the notebook cells sequentially.
7. Complete genuine human annotation tasks where required.
8. Review generated experimental results.
9. Verify artifact integrity.
10. Preserve the generated research archive.

## Runtime Requirements

GPU acceleration is recommended for neural model training and translation generation.

CPU execution is sufficient for many dataset engineering, statistical analysis and human annotation tasks, including Day 14.

Some experiments require private research archives or adapter weights that are not automatically distributed through the public repository.

---

# 14. Research Ethics and Data Governance

HausaBridge is committed to responsible AI research.

The project follows the following principles:

- Respect linguistic and cultural diversity.
- Preserve Hausa orthographic integrity.
- Avoid unsupported claims of translation accuracy.
- Distinguish human annotations from AI-assisted assessments.
- Avoid fabricating research results.
- Document negative and inconclusive outcomes.
- Protect development datasets from training contamination.
- Respect third-party dataset licenses.
- Investigate upstream data provenance.
- Avoid unauthorized dataset redistribution.
- Maintain transparent experimental records.
- Protect private annotation materials where appropriate.
- Avoid presenting single-researcher evaluation as independent validation.
- Report statistical uncertainty and methodological limitations.

External datasets are not automatically approved for training or redistribution simply because they are publicly accessible.

Model weights, adapter artifacts and third-party datasets remain subject to their respective licenses and usage conditions.

---

# 15. AI-Assisted Research Disclosure

HausaBridge uses AI-assisted educational and research support during its development.

AI assistance has contributed to:

- Programming guidance.
- Research methodology explanations.
- Experimental code development.
- Debugging assistance.
- Documentation preparation.
- Statistical methodology guidance.
- Controlled synthetic sentence-pair generation.
- Preliminary linguistic evaluation exercises.
- Research visualization development.

AI-assisted dataset records and simulated annotation exercises are distinguished from genuine human evaluation.

The researcher is responsible for reviewing experimental procedures, executing notebooks, examining outputs and maintaining the research repository.

AI-generated numerical examples are not presented as measured experimental findings.

Day 14 human semantic ratings must originate from the human researcher rather than automated generation.

---

# 16. Current Research Limitations

HausaBridge remains an ongoing research and educational project.

Its current limitations include:

- Limited availability of independently verified Hausa–English parallel corpora.
- Small figurative-language development dataset.
- Small controlled fine-tuning pilot.
- Limited held-out pilot test size.
- AI-assisted corpus construction.
- Potential linguistic and cultural representation bias.
- Limited computing resources.
- Previously examined development expressions.
- Lack of an independently unseen figurative-language benchmark.
- Single-researcher human annotation.
- Absence of independent inter-annotator agreement measurements.
- Potential researcher expectation bias.
- Limitations of lexical and embedding-based evaluation metrics.
- Limited statistical power.
- Lack of independent external replication.
- Unverified generalization to broader Hausa language usage.

The project does not currently claim state-of-the-art Hausa translation performance, comprehensive linguistic understanding or production-ready translation reliability.

---

# 17. Research Roadmap

## Phase 1 — AI and Translation Foundations

- [x] Establish pretrained translation baseline.
- [x] Investigate multilingual tokenization.
- [x] Examine embedding representations.
- [x] Understand transformer architecture.
- [x] Investigate attention mechanisms.
- [x] Introduce automatic translation metrics.
- [x] Develop initial figurative-language dataset.
- [x] Investigate contextual translation.
- [x] Understand gradient-based optimization.
- [x] Implement neural network training demonstrations.

## Phase 2 — Responsible Dataset Engineering

- [x] Discover external Hausa–English corpora.
- [x] Investigate corpus quality.
- [x] Examine dataset provenance.
- [x] Implement Unicode normalization.
- [x] Investigate duplicate and conflicting records.
- [x] Develop structured annotation procedures.
- [x] Investigate annotation agreement through simulation.
- [x] Implement group-aware dataset splitting.
- [x] Investigate data leakage.
- [x] Establish protected development dataset safeguards.

## Phase 3 — Parameter-Efficient Adaptation

- [x] Understand LoRA architecture.
- [x] Investigate adapter rank configurations.
- [x] Verify frozen base parameters.
- [x] Examine trainable adapter parameters.
- [x] Investigate gradient behavior.
- [x] Develop controlled pilot corpus.
- [x] Conduct NLLB LoRA fine-tuning pilot.
- [x] Preserve training history.
- [x] Select validation-based checkpoint.
- [x] Verify adapter restoration.
- [ ] Independently replicate fine-tuning results.

## Phase 4 — Comparative and Human Evaluation

- [x] Compare pretrained and adapted figurative translation outputs.
- [x] Conduct lexical metric evaluation.
- [x] Conduct semantic similarity evaluation.
- [x] Investigate paired automatic metric changes.
- [x] Conduct bootstrap uncertainty analysis.
- [x] Conduct paired statistical testing.
- [x] Prepare model-separated annotation materials.
- [x] Develop interactive human annotation workflow.
- [x] Develop linguistic error taxonomy.
- [x] Implement annotation locking and identity verification.
- [x] Implement human semantic performance analysis.
- [x] Implement linguistic error transition analysis.
- [x] Implement automatic metric and human judgment comparison.
- [ ] Independently verify the numerical Day 14 results.
- [ ] Conduct independent human annotation.
- [ ] Measure genuine inter-annotator agreement.
- [ ] Establish independently unseen evaluation benchmark.

## Phase 5 — Advanced Research Development

- [ ] Expand high-quality Hausa–English parallel data.
- [ ] Establish stronger corpus provenance.
- [ ] Develop larger independently reviewed linguistic datasets.
- [ ] Investigate improved figurative-language training strategies.
- [ ] Conduct larger controlled adaptation experiments.
- [ ] Compare alternative model architectures.
- [ ] Investigate broader linguistic generalization.
- [ ] Conduct external reproducibility studies.
- [ ] Develop a HausaBridge translation demonstration.
- [ ] Prepare a comprehensive research report.

---

# 18. Academic Learning Assessment

The project incorporates structured AI education alongside practical research experimentation.

The historical cumulative assessment through Day 10 is:

| Measurement | Result |
|---|---:|
| Cumulative score | 1,313 |
| Maximum possible score | 1,365 |
| Historical assessment percentage | 96.19% |

This assessment reflects guided educational exercises and is not an externally accredited academic examination.

Subsequent practical research milestones have continued without additional formal assessment scores.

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
- Dataset splitting.
- Data leakage prevention.
- Parameter-efficient fine-tuning.
- LoRA configuration.
- Checkpoint restoration.
- Statistical hypothesis testing.
- Bootstrap confidence intervals.
- Human semantic evaluation.
- Linguistic error analysis.
- Research reproducibility.
- Scientific documentation.
- GitHub version control.

---

# 19. Academic Vision

HausaBridge represents an independent research initiative developed through progressive learning and practical experimentation in artificial intelligence.

The project reflects a long-term academic interest in:

- Natural language processing.
- Multilingual artificial intelligence.
- Low-resource language technologies.
- Neural machine translation.
- Responsible AI development.
- Computational linguistics.
- Culturally aware language systems.
- Accessible artificial intelligence.

As a prospective undergraduate applicant interested in studying artificial intelligence at Mohamed bin Zayed University of Artificial Intelligence (MBZUAI), the researcher aims to develop stronger theoretical foundations, practical research skills and responsible AI methodologies.

HausaBridge serves as a portfolio of ongoing learning, experimental research and commitment to addressing linguistic challenges affecting underrepresented languages.

The long-term ambition is to contribute to AI systems that serve diverse linguistic communities while maintaining scientific rigor, cultural sensitivity and responsible research practices.

---

# 20. References

## Transformer Architecture

Vaswani, A., et al. (2017). Attention Is All You Need.

https://arxiv.org/abs/1706.03762

## Multilingual Neural Machine Translation

NLLB Team, et al. (2022). No Language Left Behind: Scaling Human-Centered Machine Translation.

https://arxiv.org/abs/2207.04672

## Low-Rank Adaptation

Hu, E. J., et al. (2021). LoRA: Low-Rank Adaptation of Large Language Models.

https://arxiv.org/abs/2106.09685

## BLEU Evaluation

Papineni, K., Roukos, S., Ward, T., and Zhu, W. J. (2002). BLEU: A Method for Automatic Evaluation of Machine Translation.

https://aclanthology.org/P02-1040/

## chrF Evaluation

Popović, M. (2015). chrF: Character n-gram F-score for Automatic MT Evaluation.

https://aclanthology.org/W15-3049/

## Sentence Embeddings

Reimers, N., and Gurevych, I. (2019). Sentence-BERT: Sentence Embeddings Using Siamese BERT-Networks.

https://arxiv.org/abs/1908.10084

## Bootstrap Statistical Analysis

Efron, B., and Tibshirani, R. J. (1993). An Introduction to the Bootstrap. Chapman & Hall/CRC.

## Paired Statistical Testing

Wilcoxon, F. (1945). Individual Comparisons by Ranking Methods. Biometrics Bulletin, 1(6), 80–83.

## Multiple-Comparison Correction

Holm, S. (1979). A Simple Sequentially Rejective Multiple Test Procedure. Scandinavian Journal of Statistics, 6(2), 65–70.

## Annotation Agreement

Cohen, J. (1960). A Coefficient of Agreement for Nominal Scales. Educational and Psychological Measurement, 20(1), 37–46.

## Technical Documentation

- Hugging Face Transformers: https://huggingface.co/docs/transformers/
- NLLB Model: https://huggingface.co/facebook/nllb-200-distilled-600M
- PEFT: https://huggingface.co/docs/peft/
- Sentence Transformers: https://www.sbert.net/
- SacreBLEU: https://github.com/mjpost/sacrebleu
- PyTorch: https://pytorch.org/
- SciPy: https://docs.scipy.org/
- Scikit-learn: https://scikit-learn.org/
- ipywidgets: https://ipywidgets.readthedocs.io/
- Matplotlib: https://matplotlib.org/

---

# 21. License

Original HausaBridge project code is intended to be distributed under the MIT License, subject to the repository's LICENSE file.

The MIT License does not automatically extend to:

- Third-party pretrained model weights.
- External datasets.
- Restricted linguistic resources.
- Third-party software dependencies.
- Adapter artifacts subject to underlying model restrictions.
- Materials with unresolved redistribution permissions.

Users must comply with the applicable licenses and usage conditions of all external resources.

---

# 22. Acknowledgments

HausaBridge acknowledges the contributions of:

- The open-source artificial intelligence community.
- Researchers advancing multilingual neural machine translation.
- Developers of PyTorch and Hugging Face technologies.
- Researchers developing parameter-efficient fine-tuning methods.
- Contributors to low-resource language technologies.
- The Hausa-speaking linguistic community.
- Developers of open-source scientific computing tools.
- AI-assisted educational and research support systems.

The project recognizes the importance of preserving linguistic diversity and expanding access to artificial intelligence technologies for underrepresented language communities.

---

# 23. Project Status

**Project:** HausaBridge

**Researcher:** Darma

**Current research milestone:** Day 14 — Linguistic Error Analysis and Human Semantic Evaluation

**Project status:** Active and ongoing

**Research notebooks developed:** 14

**Protected figurative-language development records:** 20

**Controlled pilot training corpus:** 60 sentence pairs

**Clean pilot optimizer steps:** 120

**LoRA adapter parameters:** 1,179,648

**Day 13 candidate translations:** 40

**Day 14 human annotation candidates:** 40

**Historical academic learning assessment:** 96.19%

**Next milestone:** Day 15

---

## HausaBridge — Bridging Languages Through Artificial Intelligence

Building toward more accessible, linguistically accurate and culturally sensitive artificial intelligence for Hausa and other underrepresented languages.

**Learn. Experiment. Evaluate. Improve.**

---

*HausaBridge is an ongoing independent research and educational project. Experimental findings are documented transparently, and conclusions remain subject to dataset limitations, human evaluation and further scientific validation.*
