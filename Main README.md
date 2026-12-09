# HausaBridge

### Investigating Hausa–English Neural Machine Translation and Figurative Language Understanding

## Project Overview

HausaBridge is an independent artificial intelligence and natural language processing research project investigating the capabilities and limitations of neural machine translation systems for the Hausa language.

The project focuses on Hausa proverbs, idiomatic expressions, figurative language and culturally dependent meanings that may not be adequately preserved by conventional translation systems.

HausaBridge combines computational experiments, native-speaker linguistic knowledge, human evaluation, automatic evaluation metrics and responsible dataset preparation.

## Research Motivation

As a native Hausa speaker, I recognize the importance of language in preserving cultural identity, traditional knowledge and communication.

Hausa proverbs often convey meanings that extend beyond their literal words.

This project investigates how multilingual translation systems handle these expressions and explores methods for improving the representation of African languages in artificial intelligence.

## Research Objectives

- Investigate pretrained Hausa-English translation models.
- Identify figurative and culturally dependent translation errors.
- Develop structured Hausa linguistic datasets.
- Investigate tokenization, embeddings and transformer architecture.
- Compare automatic metrics with native-speaker judgments.
- Explore contextual translation approaches.
- Investigate corpus quality and responsible dataset selection.
- Develop Unicode-aware corpus cleaning workflows.
- Investigate dataset leakage prevention.
- Explore parameter-efficient fine-tuning.
- Establish reproducible model adaptation and evaluation procedures.

## Technologies and Tools

| Technology | Purpose |
|---|---|
| Python | Experimental implementation |
| PyTorch | Neural network computation |
| Hugging Face Transformers | Pretrained language models |
| Hugging Face Datasets | Corpus discovery |
| Hugging Face PEFT | Parameter-efficient adaptation |
| NLLB-200 | Hausa-English translation |
| SentencePiece | Subword tokenization |
| NumPy | Numerical analysis |
| Pandas | Dataset analysis |
| Matplotlib | Research visualization |
| SacreBLEU | Translation evaluation |
| Sentence Transformers | Semantic similarity |
| SciPy | Statistical analysis |
| Scikit-learn | Dataset partitioning and agreement analysis |
| SequenceMatcher | Character similarity screening |
| Unicode normalization | Hausa text preservation |
| Safetensors | Adapter serialization |
| SHA-256 | Artifact integrity verification |
| Google Colab | Experimental computing |
| GitHub | Research documentation |

## Primary Research Model

facebook/nllb-200-distilled-600M

| Language | Model language code |
|---|---|
| Hausa | hau_Latn |
| English | eng_Latn |

| Architectural component | Value |
|---|---:|
| Parameters | 615,073,792 |
| Vocabulary size | 256,206 |
| Hidden dimension | 1,024 |
| Encoder layers | 12 |
| Decoder layers | 12 |
| Attention heads per module | 16 |
| Attention head dimension | 64 |
| Feed-forward dimension | 4,096 |

The model is used for pretrained inference, translation evaluation and parameter-efficient adaptation experiments.

No corpus-based NLLB fine-tuning has yet been performed.

---

## Research Progress

### Day 1 — Baseline Translation Evaluation

Date: November 29, 2026

The initial experiment investigated pretrained NLLB translation performance on ordinary Hausa sentences and figurative expressions.

| Metric | Result |
|---|---:|
| Expressions evaluated | 13 |
| Correct | 5 |
| Partially correct | 4 |
| Incorrect | 4 |
| Overall weighted human score | 53.85% |
| Ordinary sentence weighted score | 85.71% |
| Proverb weighted score | 16.67% |

The preliminary results indicated weaker preservation of intended meaning for the selected proverbs.

The initial judgments were exploratory and included AI assistance.

[Day 1 Notebook](notebooks/01_baseline_translation.ipynb)

---

### Day 2 — Tokenization, Embeddings and Dataset Development

Date: November 30, 2026

Five Hausa-English sentence pairs were used to investigate subword tokenization.

| Metric | Hausa | English |
|---|---:|---:|
| Total tokens | 31 | 34 |
| Average tokens | 6.2 | 6.8 |

The selected Hausa sentences required approximately 8.82% fewer tokens than their English counterparts.

This small sample does not establish a general tokenization advantage.

#### Input Embedding Analysis

| Word pair | Cosine similarity |
|---|---:|
| karatu — ilimi | 0.3123 |
| karatu — abinci | 0.1957 |
| karatu — makaranta | 0.3356 |

The selected education-related words showed greater raw embedding similarity than the unrelated comparison word.

#### Dataset Development

An eight-proverb development dataset was created.

| Rating | Count |
|---|---:|
| Correct | 0 |
| Partially correct | 4 |
| Incorrect | 4 |
| Weighted human score | 25% |

[Day 2 Notebook](notebooks/02_tokenization_and_dataset.ipynb)

[Initial Development Dataset](data/hausa_proverbs_development.csv)

---

### Day 3 — Transformers and Translation Evaluation

Date: December 1, 2026

Transformer architecture, attention mechanisms and automatic translation metrics were investigated.

#### Automatic Evaluation

| Metric | Result |
|---|---:|
| Corpus BLEU | 0.88 |
| Corpus chrF | 14.02 |
| Mean sentence BLEU | 3.32 |
| Mean sentence chrF | 14.63 |
| Weighted human score | 25% |

#### Correlation with Human Ratings

| Metric | Pearson | Spearman |
|---|---:|---:|
| BLEU | 0.1302 | -0.1646 |
| chrF | 0.0002 | 0.0000 |

The results demonstrated limited agreement between automatic evaluation metrics and human judgments in the initial development sample.

Controlled comparisons also demonstrated that lexical overlap can reward contradictory translations.

[Day 3 Notebook](notebooks/03_transformers_and_evaluation.ipynb)

[Evaluated Dataset](data/hausa_proverbs_evaluated.csv)

---

### Day 4 — Semantic Evaluation and Dataset Expansion

Date: December 2, 2026

The all-MiniLM-L6-v2 sentence transformer was used to investigate semantic similarity.

| Sentence comparison | Cosine similarity |
|---|---:|
| Meaningful paraphrase | 0.5545 |
| Contradictory sentence | 0.7330 |
| Unrelated sentence | -0.0027 |

The contradictory sentence received a higher similarity score than the paraphrase.

#### Expanded Development Dataset

| Category | Records |
|---|---:|
| Traditional proverb category | 14 |
| Contemporary figurative expressions | 6 |
| Total | 20 |

The contemporary expressions were AI-assisted and are not presented as verified traditional proverbs.

| Human rating | Count |
|---|---:|
| Correct | 6 |
| Partially correct | 7 |
| Incorrect | 7 |
| Weighted human score | 47.50% |
| Fully correct rate | 30% |

#### Category Comparison

| Category | Weighted score |
|---|---:|
| Traditional proverb category | 28.57% |
| Contemporary expressions | 91.67% |
| Difference | 63.10 percentage points |

#### Expanded Automatic Evaluation

| Metric | Mean |
|---|---:|
| Sentence BLEU | 4.2053 |
| Sentence chrF | 15.7428 |
| Semantic similarity | 0.2624 |

| Metric | Pearson | Spearman |
|---|---:|---:|
| BLEU | 0.0282 | 0.0594 |
| chrF | 0.5412 | 0.5333 |
| MiniLM | 0.0982 | 0.0973 |

chrF demonstrated the strongest positive association with human ratings within the expanded sample.

These results remain exploratory.

[Day 4 Notebook](notebooks/04_semantic_evaluation_and_dataset_expansion.ipynb)

[Expanded Development Dataset](data/hausa_proverbs_semantic_development.csv)

---

### Day 5 — Gradient Descent and Context-Assisted Translation

Date: December 3, 2026

Synthetic dataset partitioning and mathematical optimization were investigated.

#### Gradient Descent

| Learning rate | Final loss |
|---|---:|
| 0.01 | 44.570040 |
| 0.1 | 0.013292 |
| 0.5 | 0 |
| 1.1 | 146977.156797 |

The experiment demonstrated convergence and divergence in a specific quadratic optimization problem.

#### Context-Assisted Translation

Five previously unsuccessful proverb translations were evaluated under three conditions.

| Metric | Baseline | Short context | Situational context |
|---|---:|---:|---:|
| Expressions | 5 | 5 | 5 |
| Extractable | 5 | 3 | 0 |
| Omitted | 0 | 1 | 4 |
| Fused | 0 | 0 | 1 |
| Uncertain | 0 | 1 | 0 |
| Extraction rate | 100% | 60% | 0% |
| End-to-end weighted score | 10% | 0% | 0% |

Neither contextual condition improved end-to-end evaluation scores.

A floor effect affected the paired comparison because four baseline examples already received zero scores.

The experiment does not establish the mechanism responsible for contextual translation failures.

![Context translation completeness](figures/context_translation_completeness.png)

[Day 5 Notebook](notebooks/05_context_assisted_translation.ipynb)

[Raw Results](data/hausa_context_experiment_raw.csv)

[Annotated Results](data/hausa_context_experiment_annotated.csv)

[Experimental Summary](data/hausa_context_experiment_summary.csv)

[Paired Comparison](data/hausa_context_experiment_paired.csv)

---

### Day 6 — Neural Network Training and Generalization

Date: December 4, 2026

A feedforward neural network was trained to approximate y = x².

| Configuration | Value |
|---|---|
| Architecture | 1 → 16 → 16 → 1 |
| Training examples | 100 |
| Trainable parameters | 321 |
| Optimizer | Adam |
| Learning rate | 0.01 |
| Epochs | 500 |

| Metric | Result |
|---|---:|
| Initial training MSE | 17.336542 |
| Final training MSE | 0.001415 |
| Loss reduction | 99.9918% |
| Interpolation MSE | 0.000895 |
| Extrapolation MSE | 15.626312 |
| Interpolation MAE | 0.028023 |
| Extrapolation MAE | 3.319975 |

The network demonstrated strong interpolation but substantially weaker extrapolation.

The model checkpoint was saved and restored successfully.

![Training loss](figures/quadratic_training_loss.png)

![Generalization](figures/quadratic_generalization.png)

[Day 6 Notebook](notebooks/06_neural_networks_and_backpropagation.ipynb)

[Quadratic Experiments](experiments/quadratic/README.md)

---

### Day 7 — Translation Training and Fine-Tuning Preparation

Date: December 5, 2026

Translation batch preparation, label masking, teacher forcing, cross-entropy and synthetic LoRA were investigated.

Five AI-assisted demonstration pairs received native-speaker linguistic review.

#### Synthetic LoRA

| Metric | Result |
|---|---:|
| Original matrix parameters | 1,048,576 |
| Rank | 8 |
| Adapter parameters | 16,384 |
| Trainable parameter reduction | 98.4375% |
| Initial loss | 1.438935 |
| Updated loss | 1.437612 |

The synthetic experiment performed one optimization step without updating the frozen original matrix.

#### Actual NLLB Forward Pass

| Metric | Result |
|---|---:|
| Model parameters | 615,073,792 |
| Allocated GPU memory | 1.1496 GiB |
| Logits shape | [5, 11, 256206] |
| Valid target positions | 44 |
| Ignored target positions | 11 |
| Model loss | 1.16015625 |
| Independent FP32 loss | 1.1604669 |

Manual decoder alignment and independent loss calculations were verified.

No NLLB optimizer updates were performed.

![Tokenization](figures/nllb_tokenization_comparison.png)

![Synthetic LoRA efficiency](figures/lora_rank_parameter_efficiency.png)

[Day 7 Notebook](notebooks/07_translation_training_and_finetuning_preparation.ipynb)

[Demonstration Dataset](data/hausa_translation_demonstration.csv)

[Fine-Tuning Preparation](experiments/finetuning_preparation/README.md)

---

### Day 8 — Corpus Discovery and Data Quality Assessment

Date: December 6, 2026

An external Hausa-English parallel corpus was investigated through a streamed convenience sample.

Dataset identifier:

michsethowusu/english-hausa_sentence-pairs_mt560

Dataset revision:

2b194e424d50a2fa2dd22efcbc2608e6307a8df5

| Metric | Result |
|---|---:|
| External records assessed | 100 |
| Manually reviewed | 20 |
| Length-flagged records | 11 |
| Raw weighted semantic score | 85% |
| Raw fully correct rate | 75% |
| Estimated weighted semantic score | 83.67% |
| Estimated problematic-pair rate | 31.67% |
| Raw screening F1 | 25% |
| Sampling-adjusted screening F1 | 9.375% |

Length-ratio screening alone demonstrated limited ability to identify semantic translation problems.

The sampling-adjusted estimates remain uncertain because the manually reviewed sample was small and the original corpus sample was not randomly selected.

Underlying source permissions remain unverified.

No external records were approved for training or redistributed.

![Corpus length distribution](figures/corpus_length_distribution.png)

![Length screening](figures/length_screening_performance.png)

![Adjusted screening](figures/sampling_adjusted_screening.png)

[Day 8 Notebook](notebooks/08_corpus_discovery_and_data_collection.ipynb)

[Corpus Quality Experiments](experiments/corpus_quality/README.md)

[Corpus Provenance](experiments/corpus_quality/corpus_provenance.csv)

---

### Day 9 — Corpus Cleaning and Linguistic Annotation

Date: December 7, 2026

A non-destructive corpus screening workflow was developed using controlled AI-assisted examples.

#### Unicode Normalization

| Metric | Destructive ASCII | Safe normalization |
|---|---:|---:|
| Observed Hausa special characters | 9 | 9 |
| Characters preserved | 0 | 9 |
| Preservation rate | 0% | 100% |
| Affected examples | 6 | 0 |

#### Duplicate and Conflict Detection

| Metric | Result |
|---|---:|
| Controlled pairs | 12 |
| Exact duplicate occurrences | 2 |
| Normalized duplicate occurrences | 4 |
| Additional formatting duplicates | 2 |
| Unique normalized pairs | 8 |
| Potential conflict groups | 3 |
| Affected records | 9 |

Potential conflicts require linguistic review and do not automatically establish translation errors.

#### Near-Duplicate Screening

| Similarity threshold | Flagged comparisons |
|---:|---:|
| 70% | 7 |
| 75% | 7 |
| 80% | 6 |
| 85% | 5 |
| 90% | 4 |
| 95% | 3 |
| 100% | 2 |

A contradictory negation pair received 87.5% character similarity.

#### Linguistic Annotation

| Rating | Count |
|---|---:|
| Correct | 2 |
| Partially correct | 3 |
| Incorrect | 5 |
| Weighted score | 35% |

AI-assisted classification review refined the error categories without changing the translations or weighted scores.

#### Simulated Annotation Agreement

| Metric | Result |
|---|---:|
| Observed agreement | 80% |
| Expected agreement | 35% |
| Unweighted Kappa | 0.6923 |
| Linear weighted Kappa | 0.7727 |
| Quadratic weighted Kappa | 0.8507 |

These results demonstrate agreement measurement methodology rather than independent human reliability.

#### Integrated Corpus Screening

| Metric | Result |
|---|---:|
| Controlled records | 20 |
| Structural issues | 4 |
| Exact duplicate occurrences | 1 |
| Normalized duplicate occurrences | 2 |
| Potential conflict records | 8 |
| Near-duplicate affected records | 7 |
| Records requiring review | 15 |
| Records passing screening | 5 |
| Records retained | 20 |
| Training-approved records | 0 |

All original records were preserved.

Fifteen research CSV files and five PNG figures were exported and verified.

![Normalization](figures/hausa_normalization_comparison.png)

![Near-duplicate sensitivity](figures/near_duplicate_threshold_sensitivity.png)

![Linguistic errors](figures/linguistic_error_distribution.png)

![Annotation agreement](figures/annotation_agreement_comparison.png)

![Screening pipeline](figures/corpus_cleaning_pipeline_results.png)

[Day 9 Notebook](notebooks/09_corpus_cleaning_and_linguistic_annotation.ipynb)

[Corpus Cleaning Experiments](experiments/corpus_cleaning/README.md)

---

### Day 10 — Dataset Splitting and Data Leakage

Date: December 8, 2026

Conventional random splitting and group-aware partitioning were compared using 30 controlled Hausa-English records distributed across ten predefined groups.

Both strategies produced 24 training, three validation and three test records.

#### Normalization Results

| Metric | Raw | Normalized |
|---|---:|---:|
| Unique Hausa sources | 25 | 18 |
| Unique parallel pairs | 25 | 18 |
| Observed Hausa special characters | 15 | 15 |

Normalized pair overlap increased from 33.33% to 66.67% under conventional random splitting.

#### Character Similarity Analysis

A total of 144 evaluation-to-training comparisons were performed.

| Threshold | Precision | Recall | F1 |
|---:|---:|---:|---:|
| 60% | 34.48% | 100% | 51.28% |
| 65% | 62.50% | 100% | 76.92% |
| 70% | 81.82% | 90% | 85.71% |
| 75% | 100% | 90% | 94.74% |
| 80% | 100% | 70% | 82.35% |
| 85% | 100% | 60% | 75% |
| 90% | 100% | 40% | 57.14% |
| 95% | 100% | 40% | 57.14% |
| 100% | 100% | 40% | 57.14% |

The highest observed F1 was 94.74% at a 75% threshold.

A separate six-comparison semantic stress test produced 60% precision, 100% recall and 75% F1 at the same threshold.

Both false positives involved negation.

#### Group-Aware Splitting Results

| Audit metric | Random | Group-aware |
|---|---:|---:|
| Exact source overlap | 33.33% | 0% |
| Exact target overlap | 100% | 0% |
| Exact pair overlap | 33.33% | 0% |
| Normalized source overlap | 66.67% | 0% |
| Normalized target overlap | 100% | 0% |
| Normalized pair overlap | 66.67% | 0% |
| Similarity flags at 75% | 100% | 0% |
| Similarity flags at 80% | 83.33% | 0% |
| Evaluation records sharing training groups | 100% | 0% |

| Structural metric | Random | Group-aware |
|---|---:|---:|
| Cross-partition groups | 5 | 0 |
| Group overlap rate | 50% | 0% |
| Affected records | 15 | 0 |
| Maximum character similarity | 100% | 64% |
| Structural checks passed | 5/6 | 6/6 |
| Record retention | 100% | 100% |
| Verdict | FAIL | PASS |

Group-aware partitioning prevented predefined groups from crossing partitions while preserving every original record.

The findings do not establish complete absence of leakage or improved translation accuracy.

#### Research Artifact Verification

- Research CSV files: 23
- Research PNG figures: 5
- Verified artifact hashes: 28/28
- Total archived files: 29
- Publication: Completed, as reported by the project author.

![Exact leakage](figures/exact_cross_split_leakage.png)

![Normalized leakage](figures/normalized_cross_split_leakage.png)

![Similarity sensitivity](figures/similarity_threshold_sensitivity.png)

![Splitting strategy comparison](figures/splitting_strategy_leakage_comparison.png)

![Group distribution](figures/sentence_group_distribution_comparison.png)

[Day 10 Notebook](notebooks/10_dataset_splitting_and_data_leakage.ipynb)

[Dataset Splitting Experiments](experiments/dataset_splitting/README.md)

---

### Day 11 — Parameter-Efficient Fine-Tuning and LoRA Configuration

Date: December 9, 2026

This stage investigates actual LoRA adapter integration within the pretrained NLLB-200-distilled-600M translation model.

#### Research Objectives

- Inspect encoder and decoder attention projections.
- Identify suitable LoRA target modules.
- Compare trainable parameter requirements.
- Investigate rank sensitivity.
- Verify standard LoRA initialization.
- Investigate gradient propagation.
- Verify adapter weight preservation.
- Save and restore initialized adapters.
- Export reproducible experimental artifacts.

#### Selected Configuration

| Component | Configuration |
|---|---|
| Base model | NLLB-200-distilled-600M |
| Adaptation method | LoRA |
| Rank | 8 |
| Alpha | 16 |
| Dropout | 0.05 |
| Target projections | q_proj, v_proj |
| Bias training | None |
| Random seed | 42 |

#### Analytical Parameter Estimates

For the expected NLLB architecture, the selected configuration targets 72 attention projection modules.

| Metric | Expected value |
|---|---:|
| Original parameters | 615,073,792 |
| Adapter parameters | 1,179,648 |
| Combined parameters | 616,253,440 |
| Trainable percentage | Approximately 0.1914% |
| Reduction versus full fine-tuning | Approximately 99.8082% |

These values are analytical expectations.

Actual measured parameter counts, gradient statistics and numerical consistency results are recorded in the generated experiment documentation.

#### Rank Sensitivity

| Rank | Expected adapter parameters |
|---:|---:|
| 1 | 147,456 |
| 2 | 294,912 |
| 4 | 589,824 |
| 8 | 1,179,648 |
| 16 | 2,359,296 |
| 32 | 4,718,592 |
| 64 | 9,437,184 |

Alternative ranks are evaluated analytically rather than through comparative translation training.

#### Forward-Pass Verification

The experiment compares pretrained model outputs with outputs obtained after standard LoRA initialization.

Five existing demonstration pairs are used for computational consistency checks.

#### Gradient Verification

The experimental implementation calculates adapter gradients while keeping pretrained model parameters frozen.

No optimizer steps are included.

#### Adapter Restoration

Initialized adapters are serialized using Safetensors and restored for numerical consistency verification.

The checkpoint is not a fine-tuned translation model.

#### Research Figures

![Parameter efficiency](figures/lora_parameter_efficiency.png)

![Rank sensitivity](figures/lora_rank_sensitivity.png)

![Target module comparison](figures/lora_target_module_comparison.png)

![Forward-pass comparison](figures/lora_forward_pass_comparison.png)

![Gradient propagation](figures/lora_gradient_propagation.png)

#### Research Resources

[Day 11 Notebook](notebooks/11_parameter_efficient_finetuning_and_lora.ipynb)

[LoRA Configuration Experiments and Measured Results](experiments/lora_configuration/README.md)

[Experimental Summary](experiments/lora_configuration/day11_experiment_summary.csv)

[Parameter Efficiency Results](experiments/lora_configuration/parameter_efficiency_comparison.csv)

[Gradient Audit](experiments/lora_configuration/gradient_audit.csv)

[Adapter Restoration](experiments/lora_configuration/adapter_restoration_results.csv)

#### Research Integrity

- Implementation is AI-assisted.
- Experimental results are generated automatically from actual execution.
- No protected development examples are used for training.
- Training-approved corpus records remain zero.
- No optimizer updates are performed.
- No translation accuracy improvement is claimed.
- Adapter weights remain private pending applicable redistribution review.

Day 11 completion is subject to successful execution and automated artifact verification.

---

## Human Evaluation Methodology

| Rating | Interpretation |
|---|---|
| 0 | Incorrect |
| 1 | Partially correct |
| 2 | Correct |

Weighted human score is calculated by dividing the sum of ratings by the maximum possible score and multiplying by 100.

Weighted human scores are distinct from fully correct translation rates.

Contextual translation experiments additionally distinguish extractable, omitted, fused and uncertain outputs.

Current annotations are based on one native Hausa speaker with AI-assisted review.

Independent annotation reliability has not yet been established.

## Dataset Governance

| Dataset | Size | Purpose |
|---|---:|---|
| Protected development expressions | 20 | Figurative translation evaluation |
| Demonstration pairs | 5 | Computational verification |
| External corpus sample | 100 | Exploratory quality assessment |
| External reviewed subset | 20 | Linguistic assessment |
| Day 9 controlled corpus | 20 | Cleaning pipeline evaluation |
| Day 10 controlled corpus | 30 | Leakage auditing |

These datasets must not automatically be combined into a training corpus.

The protected development dataset has been repeatedly inspected and cannot be considered an independent test set.

A separate unseen evaluation dataset is required.

## Repository Structure

    HausaBridge/
    ├── README.md
    ├── LICENSE
    ├── .gitignore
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
    │   └── 11_parameter_efficient_finetuning_and_lora.ipynb
    ├── experiments/
    │   ├── quadratic/
    │   ├── finetuning_preparation/
    │   ├── corpus_quality/
    │   ├── corpus_cleaning/
    │   ├── dataset_splitting/
    │   └── lora_configuration/
    │       ├── README.md
    │       ├── environment_information.csv
    │       ├── attention_projection_modules.csv
    │       ├── attention_projection_summary.csv
    │       ├── selected_lora_modules.csv
    │       ├── parameter_audit.csv
    │       ├── parameter_efficiency_comparison.csv
    │       ├── lora_rank_sensitivity.csv
    │       ├── lora_target_module_comparison.csv
    │       ├── lora_initialization_audit.csv
    │       ├── lora_initialization_summary.csv
    │       ├── forward_pass_comparison.csv
    │       ├── translation_output_comparison.csv
    │       ├── gradient_audit.csv
    │       ├── gradient_summary.csv
    │       ├── adapter_weight_integrity.csv
    │       ├── adapter_restoration_results.csv
    │       ├── day11_experiment_summary.csv
    │       └── artifact_integrity_manifest.csv
    ├── models/
    │   ├── README.md
    │   ├── quadratic_model.pth
    │   └── initialized_lora_adapter/
    │       └── adapter_config.json
    └── figures/
        ├── README.md
        ├── context_translation_completeness.png
        ├── quadratic_training_loss.png
        ├── quadratic_generalization.png
        ├── nllb_tokenization_comparison.png
        ├── lora_rank_parameter_efficiency.png
        ├── corpus_length_distribution.png
        ├── length_screening_performance.png
        ├── sampling_adjusted_screening.png
        ├── hausa_normalization_comparison.png
        ├── near_duplicate_threshold_sensitivity.png
        ├── linguistic_error_distribution.png
        ├── annotation_agreement_comparison.png
        ├── corpus_cleaning_pipeline_results.png
        ├── exact_cross_split_leakage.png
        ├── normalized_cross_split_leakage.png
        ├── similarity_threshold_sensitivity.png
        ├── splitting_strategy_leakage_comparison.png
        ├── sentence_group_distribution_comparison.png
        ├── lora_parameter_efficiency.png
        ├── lora_rank_sensitivity.png
        ├── lora_target_module_comparison.png
        ├── lora_forward_pass_comparison.png
        └── lora_gradient_propagation.png

The structure includes planned Day 11 publication artifacts.

Earlier experiment directories retain their original detailed research files.

## Current Project Status

| Research component | Status |
|---|---|
| Research days documented | 11 |
| Previous research days completed | 10 |
| Day 11 implementation | Prepared |
| Protected development expressions | 20 |
| Demonstration pairs | 5 |
| External corpus records assessed | 100 |
| External manually reviewed records | 20 |
| Baseline translation evaluation | Completed |
| Semantic evaluation | Completed |
| Context-assisted translation pilot | Completed |
| Synthetic neural network training | Completed |
| NLLB forward-pass preparation | Completed |
| Corpus quality assessment | Completed |
| Corpus cleaning pipeline | Completed |
| Dataset leakage auditing | Completed |
| Day 10 artifact verification | Completed |
| Actual LoRA integration | Day 11 execution and verification |
| Independent human annotation | Pending |
| External corpus permissions | Pending |
| Independent test dataset | Pending |
| Training-approved records | 0 |
| Actual NLLB fine-tuning | Pending |

## Research Checklist

- [x] Baseline translation evaluation
- [x] Tokenization analysis
- [x] Input embedding analysis
- [x] Transformer architecture investigation
- [x] Attention visualization
- [x] BLEU and chrF evaluation
- [x] Semantic similarity evaluation
- [x] Development dataset expansion
- [x] Context-assisted translation
- [x] Gradient descent experiments
- [x] Neural network training
- [x] Generalization analysis
- [x] Model checkpoint restoration
- [x] Synthetic LoRA implementation
- [x] NLLB forward-pass verification
- [x] Corpus discovery and quality assessment
- [x] Corpus provenance documentation
- [x] Unicode-aware normalization
- [x] Duplicate and conflict detection
- [x] Linguistic error annotation
- [x] Simulated annotation agreement
- [x] Integrated corpus screening
- [x] Conventional random dataset splitting
- [x] Normalized cross-split leakage detection
- [x] Character similarity stress testing
- [x] Group-aware dataset partitioning
- [x] Structural integrity auditing
- [x] Day 10 artifact verification
- [ ] Day 11 LoRA integration and verification
- [ ] External corpus permission verification
- [ ] Independent native-speaker annotation
- [ ] Independent held-out dataset
- [ ] Actual parameter-efficient NLLB fine-tuning
- [ ] Comparative translation evaluation
- [ ] Comprehensive error analysis
- [ ] Final research report

## Research Limitations

### Dataset and Annotation

- The development dataset is small and repeatedly inspected.
- Expressions are not representative of the entire Hausa language.
- Traditional expression provenance requires additional verification.
- English references may not capture every valid interpretation.
- Independent human annotation reliability remains unmeasured.
- Simulated annotation agreement is not independent human agreement.

### Translation Evaluation

- Automatic metrics can reward contradictory translations.
- Contextual inputs differ in length and linguistic construction.
- No independent held-out evaluation has been completed.
- No formal generalization or statistical significance claims are established.

### Corpus Quality and Leakage

- External corpus sampling is exploratory.
- Sampling-adjusted estimates lack confidence intervals.
- Underlying corpus permissions remain unverified.
- Controlled datasets are deliberately constructed.
- Similarity thresholds are not independently validated.
- Zero detected overlap does not establish complete absence of leakage.

### Parameter-Efficient Adaptation

- Day 11 uses one selected LoRA configuration.
- Alternative ranks and target selections are analytical comparisons.
- Demonstration data is not an approved training corpus.
- Parameter efficiency does not establish memory savings.
- Gradient verification does not establish learning.
- Initialized adapters do not establish translation improvement.

## Research Integrity Principles

HausaBridge preserves original records where lawful and appropriate, documents dataset provenance, maintains reproducible experimental configurations and distinguishes structural validity from linguistic quality and legal permission.

AI-assisted implementations are explicitly acknowledged.

Measured findings are distinguished from analytical estimates and expected results.

Research artifact integrity checks do not constitute scientific validation.

Unsuccessful experiments and methodological limitations are documented transparently.

## Future Work

- Verify suitable corpus permissions.
- Develop larger and more diverse Hausa datasets.
- Conduct independent linguistic annotation.
- Establish an unseen evaluation dataset.
- Investigate actual parameter-efficient fine-tuning.
- Compare pretrained and adapted translation models.
- Evaluate figurative meaning preservation.
- Conduct comprehensive translation error analysis.
- Investigate translation completeness and cultural interpretation.
- Prepare a final reproducible research report.

Actual corpus-based fine-tuning remains conditional on responsible training-data approval.

## Research Documentation

[Dataset Documentation](data/README.md)

[Quadratic Neural Network Experiments](experiments/quadratic/README.md)

[Fine-Tuning Preparation](experiments/finetuning_preparation/README.md)

[Corpus Quality Assessment](experiments/corpus_quality/README.md)

[Corpus Cleaning and Linguistic Annotation](experiments/corpus_cleaning/README.md)

[Dataset Splitting and Leakage Auditing](experiments/dataset_splitting/README.md)

[LoRA Configuration Experiments](experiments/lora_configuration/README.md)

[Research Figures](figures/README.md)

[Model Documentation](models/README.md)

## References and Resources

- [NLLB-200 Model](https://huggingface.co/facebook/nllb-200-distilled-600M)
- [No Language Left Behind](https://arxiv.org/abs/2207.04672)
- [Attention Is All You Need](https://arxiv.org/abs/1706.03762)
- [LoRA: Low-Rank Adaptation of Large Language Models](https://arxiv.org/abs/2106.09685)
- [Hugging Face PEFT](https://huggingface.co/docs/peft/)
- [Hugging Face Transformers](https://huggingface.co/docs/transformers/)
- [Hugging Face Datasets](https://huggingface.co/docs/datasets/)
- [MiniLM Sentence Transformer](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2)
- [PyTorch](https://pytorch.org/)
- [SacreBLEU](https://github.com/mjpost/sacrebleu)
- [Scikit-learn](https://scikit-learn.org/)
- [Safetensors](https://huggingface.co/docs/safetensors/)
- [Python Unicode Documentation](https://docs.python.org/3/library/unicodedata.html)
- [Python SequenceMatcher Documentation](https://docs.python.org/3/library/difflib.html)
- [Python Hashlib Documentation](https://docs.python.org/3/library/hashlib.html)

## License

Original project code is provided under the MIT License.

Third-party models, datasets and libraries remain subject to their respective licenses and usage conditions.

The project license does not automatically grant permission to redistribute third-party resources or train on externally sourced datasets.

## Acknowledgments

HausaBridge combines native Hausa linguistic knowledge, hands-on experimental computing, AI-assisted programming and research guidance.

The project is committed to transparent documentation, responsible AI development and greater inclusion of African languages in artificial intelligence research.

---

Project started: November 29, 2026

Last research update: December 9, 2026

Research days documented: 11

Status: Active development and exploratory research.

Training-approved corpus records: 0

Actual NLLB fine-tuning: Pending.
