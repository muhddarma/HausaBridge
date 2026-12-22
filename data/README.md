# HausaBridge Dataset Documentation

## Overview

The HausaBridge development dataset is a collection of Hausa proverbs and contemporary figurative expressions designed to investigate the capabilities and limitations of Hausa–English neural machine translation.

The dataset focuses on the preservation of intended meaning rather than literal word-for-word translation alone.

It is currently an exploratory development resource, not an independently validated benchmark.

## Dataset Objectives

- Document Hausa figurative expressions.
- Preserve intended cultural and figurative meanings.
- Identify translation errors in pretrained multilingual models.
- Compare human evaluation with automatic evaluation metrics.
- Support future research into Hausa machine translation.

## Dataset Development History

| Date | Research stage | Expressions |
|---|---|---:|
| November 30, 2026 | Initial proverb development dataset | 8 |
| December 1, 2026 | Automatic evaluation of initial dataset | 8 |
| December 2, 2026 | Semantic evaluation and dataset expansion | 20 |
| December 3, 2026 | Context-assisted translation pilot | 5 selected existing expressions |

The context-assisted experiment generated 15 translation outputs from five existing expressions. These outputs do not increase the main development dataset size.

## Current Development Dataset

| Category | Count |
|---|---:|
| Hausa proverbs | 14 |
| Contemporary figurative expressions | 6 |
| Total expressions | 20 |

The contemporary expressions explore modern themes such as technology, productivity, knowledge and personal responsibility. They are not claimed to be established traditional proverbs.

## Available Dataset Files

### 1. Initial Development Dataset

**File:** `hausa_proverbs_development.csv`

Contains eight Hausa proverbs, English reference meanings, baseline model translations and human ratings.

**Dimensions:** 8 rows × 5 columns.

### 2. Evaluated Development Dataset

**File:** `hausa_proverbs_evaluated.csv`

Extends the initial dataset with sentence-level BLEU, chrF and normalized human scores.

**Dimensions:** 8 rows × 8 columns.

### 3. Expanded Semantic Development Dataset

**File:** `hausa_proverbs_semantic_development.csv`

Contains 20 expressions with automatic evaluation metrics, semantic similarity scores and additional linguistic and annotation metadata where available.

**Dimensions:** 20 rows × 15 columns.

Some optional metadata is missing for earlier expressions because it was not collected during the initial dataset development stage. Missing metadata has not been fabricated.

### 4. Raw Context-Assisted Experiment

**File:** `hausa_context_experiment_raw.csv`

Contains the original model inputs and outputs from the three-condition contextual translation experiment.

**Dimensions:** 15 rows × 4 columns.

### 5. Annotated Context-Assisted Experiment

**File:** `hausa_context_experiment_annotated.csv`

Contains raw translations, initial annotations, reviewed annotations, extraction classifications, extracted translations, English reference meanings and end-to-end evaluation ratings.

### 6. Context Experiment Summary

**File:** `hausa_context_experiment_summary.csv`

Contains aggregate evaluation statistics for the baseline, short-context and situational-context conditions.

**Dimensions:** 3 rows × 10 columns.

### 7. Context Experiment Paired Comparison

**File:** `hausa_context_experiment_paired.csv`

Contains expression-level comparisons between the baseline and context-assisted conditions.

The five selected expressions are represented as rows, with condition ratings and changes from baseline.

## Dataset Collection Methodology

Expressions and intended meanings were contributed or reviewed by a native Hausa speaker.

English references aim to communicate intended figurative meanings rather than requiring strictly literal translations.

AI assistance was used for experimental design, annotation review, code development and documentation.

The expressions were selected for exploratory research rather than through representative random sampling.

Independent verification of the provenance and traditional status of all expressions remains future work.

## Dataset Column Descriptions

| Column | Description |
|---|---|
| hausa | Original Hausa expression |
| english_reference | Intended English meaning |
| literal_translation | Literal English rendering, where available |
| category | Expression category |
| theme | Linguistic or conceptual theme |
| baseline_translation | Original pretrained model translation |
| human_rating | Reviewed human evaluation rating |
| initial_human_rating | Human rating before review, where recorded |
| annotation_reason | Explanation of reviewed annotation |
| initial_annotation_reason | Original annotation explanation, where recorded |
| annotation_method | Method used to produce annotations |
| human_score_percent | Human rating normalized to a percentage |
| bleu | Sentence-level BLEU score |
| chrf | Sentence-level chrF score |
| semantic_similarity | Cosine similarity between English prediction and reference embeddings |

Not every dataset version contains every column.

## Human Annotation Guidelines

The following rubric is used to evaluate the preservation of intended meaning.

| Rating | Classification | Description |
|---|---|---|
| 0 | Incorrect | Intended meaning is not adequately preserved |
| 1 | Partially correct | Some important meaning is preserved, but significant information is missing or distorted |
| 2 | Correct | Intended meaning is adequately preserved |

A literal translation may receive a correct rating if it successfully communicates the intended figurative meaning.

Annotations are currently based on one native Hausa speaker with AI-assisted review.

## Weighted Human Evaluation

The weighted human score is calculated as:

Weighted human score = Sum of human ratings / Maximum possible human score × 100

The maximum possible human score is twice the number of evaluated expressions.

This metric is not equivalent to the fully correct translation rate.

## Initial Eight-Expression Dataset Results

| Human rating | Count |
|---|---:|
| Correct | 0 |
| Partially correct | 4 |
| Incorrect | 4 |

**Weighted human score:** 25.00%

### Automatic Evaluation

| Metric | Score |
|---|---:|
| Corpus BLEU | 0.88 |
| Corpus chrF | 14.02 |
| Mean sentence BLEU | 3.32 |
| Mean sentence chrF | 14.63 |

### Correlation with Human Ratings

| Metric | Pearson | Spearman |
|---|---:|---:|
| BLEU | 0.1302 | -0.1646 |
| chrF | 0.0002 | 0.0000 |
| MiniLM semantic similarity | -0.4793 | -0.4364 |

The initial sample demonstrated limited agreement between automatic evaluation metrics and human judgments.

## Expanded 20-Expression Dataset Results

| Human rating | Count |
|---|---:|
| Correct | 6 |
| Partially correct | 7 |
| Incorrect | 7 |
| Total | 20 |

**Weighted human score:** 47.50%

**Fully correct translation rate:** 30.00%

### Mean Automatic Evaluation Scores

| Metric | Mean |
|---|---:|
| Sentence BLEU | 4.2053 |
| Sentence chrF | 15.7428 |
| Semantic cosine similarity | 0.2624 |

### Category-Level Evaluation

| Category | Expressions | Weighted human score |
|---|---:|---:|
| Hausa proverbs | 14 | 28.57% |
| Contemporary figurative expressions | 6 | 91.67% |

### Correlation with Human Ratings

| Metric | Pearson | Spearman |
|---|---:|---:|
| BLEU | 0.0282 | 0.0594 |
| chrF | 0.5412 | 0.5333 |
| MiniLM semantic similarity | 0.0982 | 0.0973 |

These results are exploratory and should not be interpreted as definitive estimates of metric reliability.

## Context-Assisted Translation Dataset

Five expressions with previously unsuccessful baseline translations were selected for a pilot experiment.

Three conditions were evaluated:

- A: Baseline translation.
- B: Short contextual phrase followed by the proverb.
- C: Situational sentence followed by the proverb.

The experiment generated 15 outputs.

### Extraction Classification

| Status | Description |
|---|---|
| Extractable | An identifiable proverb translation is present |
| Omitted | No identifiable proverb translation is present |
| Fused | Context and proverb cannot be reliably separated |
| Uncertain | Correspondence between source proverb and generated text cannot be confidently established |

Extraction failures are assigned missing proverb-only human ratings and zero end-to-end ratings.

### Additional Experimental Columns

| Column | Description |
|---|---|
| condition | Experimental translation condition |
| input_text | Complete model input |
| raw_translation | Unmodified model output |
| initial_extraction_status | Extraction status before review |
| extraction_status | Reviewed extraction status |
| extracted_translation | Identifiable proverb translation |
| end_to_end_rating | Human rating with extraction failures counted as zero |
| historical_human_rating | Previous rating from the development dataset |

### Context Experiment Results

| Metric | Baseline | Short context | Situational context |
|---|---:|---:|---:|
| Extractable | 5 | 3 | 0 |
| Omitted | 0 | 1 | 4 |
| Fused | 0 | 0 | 1 |
| Uncertain | 0 | 1 | 0 |
| Extraction rate | 100% | 60% | 0% |
| Omission rate | 0% | 20% | 80% |
| Conditional weighted score | 10% | 0% | Undefined |
| End-to-end weighted score | 10% | 0% | 0% |

Neither contextual condition improved the end-to-end score of any selected expression.

Original and reviewed annotations are preserved to document the evaluation process.

One regenerated baseline translation received a different human rating from its historical annotation despite having identical translation text. This difference is retained for transparency.

## Dataset Quality Control

Quality-control procedures include:

- Duplicate expression detection.
- Required-field missing-value checks.
- Human-rating validity checks.
- Experimental condition validation.
- Duplicate experimental pair detection.
- Verification that extracted translations occur in the original model outputs.
- Preservation of raw translation outputs.
- Preservation of initial and reviewed annotations where available.
- UTF-8 encoding for Hausa orthographic characters.

Missing optional metadata and undefined conditional scores are retained where appropriate.

## Dataset Splitting and Data Leakage

The current 20-expression dataset is a development dataset.

Because the expressions have already been examined during model evaluation and experimental design, they should not be presented as an untouched independent test set.

Future research will require separately collected training, validation and test datasets, with checks for duplicate and near-duplicate expressions.

## Dataset Limitations

- Small development sample.
- Non-random expression selection.
- Single native-speaker annotator.
- AI-assisted and non-blinded annotation.
- No independent inter-annotator agreement measurements.
- Limited English reference meanings.
- Incomplete optional metadata for earlier expressions.
- Unverified provenance for some expressions.
- Limited model diversity.
- Selection bias and floor effects in the contextual translation experiment.
- No independent test set or formal statistical significance testing.

## Responsible Use

This dataset is intended for educational and exploratory research into Hausa natural language processing.

It should not be treated as a definitive representation of Hausa cultural knowledge or as an independently validated translation benchmark.

Researchers should consider linguistic diversity, cultural context, alternative interpretations and dataset provenance when using these expressions.

Dataset redistribution rights require further review. Third-party model outputs and resources remain subject to applicable terms.

## Versioning Policy

Earlier dataset files are preserved to maintain a transparent research history.

New dataset versions are stored separately rather than overwriting previous experimental datasets.

Current dataset statistics are updated as the development dataset expands, while historical experimental results remain documented.

---

**Dataset development started:** November 30, 2026

## Day 7 — Translation Demonstration Dataset

File: `hausa_translation_demonstration.csv`

### Purpose

Demonstrate the preprocessing and batch
preparation pipeline required for future
Hausa-English neural machine translation
fine-tuning.

### Dataset Statistics

- Translation pairs: 5
- Metadata columns: 9
- Missing values: 0
- Duplicate pair IDs: 0
- Normalized Hausa duplicates: 0
- Normalized English duplicates: 0
- Native speaker approvals: 5

### Data Dictionary

| Column | Description |
|---|---|
| pair_id | Unique demonstration identifier |
| hausa | Hausa source sentence |
| english | English reference translation |
| source_language | NLLB source language identifier |
| target_language | NLLB target language identifier |
| category | Linguistic category |
| provenance | Origin of the translation pair |
| native_speaker_review | Linguistic review status |
| dataset_role | Intended dataset purpose |

### Provenance

The translation pairs were AI-assisted
and reviewed by a native Hausa speaker.

### Dataset Separation

All five examples have the dataset role
`demonstration`.

No normalized exact Hausa source overlap
was detected with the existing 20-expression
development dataset.

This does not establish complete semantic
independence or absence of pretraining overlap.

The demonstration dataset must not be
presented as an independent test dataset.

All previous development dataset versions
remain preserved.

**Last update:** December 3, 2026

**Current development dataset size:** 20 expressions

**Status:** Exploratory development dataset.

## External Corpus Assessment — Day 8

An exploratory assessment of the MT560-derived Hausa-English parallel corpus was conducted on December 6, 2026.

The assessment included 100 streamed sentence pairs and 20 native-speaker annotations.

External sentence pairs are not included in this directory because underlying source permissions remain unverified.

Aggregate statistics and provenance metadata are available in the [corpus quality experiment](../experiments/corpus_quality/README.md).

### Dataset Separation

- The existing 20 development expressions remain protected from training.
- The five translation demonstration pairs remain a separate educational dataset.
- External corpus records remain under exploratory assessment.
- No external records have been approved for model training or redistribution.

Existing HausaBridge datasets have been preserved without modification.

## Day 9 — Controlled Corpus Cleaning Experiments

Day 9 introduced controlled AI-assisted examples for
normalization, duplicate detection, linguistic error
categorization, and corpus screening experiments.

These experimental records are stored separately in:

[Corpus Cleaning Experiments](../experiments/corpus_cleaning/)

The integrated screening corpus contains 20 controlled
translation pairs, of which 15 require further review.

All original records were preserved.

These examples are not an approved training corpus.

The protected 20-expression development dataset,
five translation demonstration pairs, and external
corpus assessment remain separate.

No existing development datasets were modified.
No external corpus records were redistributed.
No records were approved for training.

## Day 10 — Dataset Splitting and Data Leakage

Date: December 8, 2026

A separate controlled corpus containing 30 AI-assisted Hausa-English parallel records distributed across 10 predefined sentence groups was constructed to investigate dataset partitioning and leakage prevention.

### Dataset Integrity

- Total controlled records: 30
- Predefined sentence groups: 10
- Records retained: 30
- Records deleted: 0
- Training-approved records: 0
- Record retention rate: 100%

### Dataset Partitioning

Both conventional random splitting and group-aware splitting produced 24 training records, 3 validation records and 3 test records.

Conventional random splitting produced five cross-partition groups, while group-aware splitting produced zero predefined group overlap.

### Dataset Separation

The controlled splitting corpus remains separate from:

- The 20 protected HausaBridge development expressions.
- The five translation demonstration pairs.
- The external corpus assessed during Day 8.
- The controlled corpus cleaning experiments conducted during Day 9.

These datasets must not automatically be combined into a training corpus.

### Research Resources

Day 10 controlled datasets, partition assignments and leakage audit results are documented in:

[Dataset Splitting Experiments](../experiments/dataset_splitting/README.md)

### Responsible Dataset Usage

Structural integrity does not establish linguistic quality, independent evaluation validity or legal permission for model training.

All controlled records remain unapproved for training. Provenance, licensing, linguistic review and independent evaluation requirements must be addressed before actual NLLB fine-tuning.

## Day 11 — LoRA Configuration and Gradient Verification

Date: December 9, 2026

The existing five Hausa-English demonstration pairs were reused to investigate parameter-efficient adapter integration, forward propagation and gradient behavior.

No new training corpus was introduced.

### Dataset Usage

- Demonstration records: 5
- Protected development expressions: 20
- Training-approved corpus records: 0
- Optimizer updates: 0

The demonstration pairs were used for computational verification rather than model optimization.

The protected figurative-language development dataset remains separate.

No external corpus records were used for this experiment.

### Research Resources

[LoRA Configuration Experiments](../experiments/lora_configuration/README.md)

### Research Integrity

Gradient calculation does not constitute parameter optimization.

The experiment does not establish translation accuracy improvement or training-data suitability.

Actual corpus-based fine-tuning remains conditional on appropriate data permissions, linguistic review and leakage auditing.

## Day 12 — Responsible Pilot Training Corpus

Day 12 introduces a controlled AI-assisted Hausa–English parallel corpus for parameter-efficient model adaptation.

### Dataset characteristics

| Attribute | Value |
|---|---|
| Total sentence pairs | 60 |
| Sentence groups | 30 |
| Training records | 48 |
| Validation records | 6 |
| Test records | 6 |
| Splitting strategy | Group-aware |
| Random seed | 42 |
| Protected development records used for training | 0 |
| External corpus records used for training | 0 |

The corpus preparation pipeline incorporates Unicode normalization, duplicate detection, linguistic review, permission confirmation, group-aware partitioning and character-similarity screening.

Only the training partition is authorized for optimizer updates.

The existing 20-record figurative-language development dataset remains separate from the pilot training corpus.

Authorized research artifacts are maintained in `experiments/lora_finetuning_pilot_clean/`.

### Limitations

The controlled corpus is small and AI-assisted. It is not representative of the full linguistic diversity of Hausa. Research permission and redistribution permission are treated separately.

Add Day 13 pretrained versus LoRA-adapted figurative translation evaluation and statistical analysis

## Day 14 — Human Semantic Annotation

Day 14 introduces structured human evaluation of 40 candidate translations generated from the protected 20-record Hausa figurative-language development dataset.

The annotation procedure applies a three-point semantic rating rubric and a structured linguistic error taxonomy.

Annotations are supplied by the researcher and are distinguished from automatic metric scores and simulated annotation exercises.

Model identities are associated with completed annotations after the annotation-lock procedure.

The evaluation does not constitute independently blinded human assessment or an independently unseen benchmark.

Private annotation materials and identity keys are preserved separately when necessary.

## Day 15 — Evidence-Informed Corpus Expansion Strategy

Day 15 consolidates the findings from the controlled LoRA fine-tuning pilot, automatic figurative translation evaluation and human semantic evaluation.

A proposed future corpus contains 200 sentence pairs distributed across four research components.

| Corpus component | Proposed records |
|---|---:|
| Ordinary Hausa–English sentences | 80 |
| New authenticated figurative expressions | 60 |
| Semantic contrast and negation examples | 40 |
| Culturally contextualized expressions | 20 |
| Total | 200 |

The proposed corpus proportions are exploratory research design decisions.

No new sentence pairs were collected or approved for training during Day 15.

Future records require documented provenance, linguistic review, permission verification, Unicode-preserving normalization, duplicate detection and leakage-aware partitioning.

The protected 20-record figurative-language development dataset remains excluded from training.

An independently unseen evaluation resource is required for stronger generalization assessment.

Research planning artifacts are maintained in `experiments/research_consolidation/`.

## Day 16 — Figurative-Language Candidate Corpus Development

Day 16 introduces a controlled AI-assisted Hausa–English candidate corpus intended to support future research into figurative-language translation.

### Corpus Composition

| Category | Candidate records |
|---|---:|
| Ordinary Hausa–English sentences | 80 |
| Figurative-language candidates | 60 |
| Semantic contrast and negation | 40 |
| Culturally contextualized expressions | 20 |
| Total | 200 |

The corpus contains 50 original construction groups.

The figurative component consists of 20 idiomatic seeds with three variants per seed. These records are not presented as independently authenticated traditional Hausa proverbs.

### Quality Assurance

The corpus development pipeline incorporates:

- Unicode-preserving normalization.
- Duplicate detection.
- Translation conflict screening.
- Protected development dataset overlap screening.
- Previous pilot corpus overlap screening.
- Internal character-similarity analysis.
- Conservative leakage clustering.
- Provisional group-aware partitioning.
- Structured linguistic review preparation.

A total of 19,900 internal pairwise comparisons are performed.

### Corpus Authorization

- Human-reviewed records: 0.
- Authenticated traditional expressions: 0.
- Training-approved records: 0.
- Additional optimizer steps: 0.

The candidate corpus requires genuine linguistic review and permission verification before model training.

The protected 20-record figurative-language development dataset remains excluded from future training.

Research artifacts are maintained in `experiments/figurative_corpus_development/`.

## Day 17 — Corpus Validation and Training Authorization

Day 17 introduces a responsible corpus validation pipeline for the 200 AI-assisted Hausa–English candidate records developed during Day 16.

The validation methodology includes:

- Structural corpus validation.
- Linguistic diversity assessment.
- Automated review prioritization.
- Persistent human linguistic review.
- Preservation of original and corrected sentence pairs.
- Duplicate and translation conflict screening.
- Protected dataset overlap reassessment.
- Internal and cross-partition similarity analysis.
- Permission verification.
- Explicit training authorization safeguards.

Human review progress is recorded using actual researcher annotations. Missing ratings are not fabricated.

The original corpus and protected development dataset remain preserved.

No candidate records receive automatic training approval.

Private linguistic review materials and permission documentation are maintained separately.

Research artifacts are maintained in `experiments/corpus_validation/`.
