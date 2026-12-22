# HausaBridge — Dataset Documentation

## Low-Resource Hausa–English Machine Translation Research

**Researcher:** Darma  
**Project:** HausaBridge  
**Research Programme:** Days 1–30  
**Language Pair:** Hausa–English  
**Research Status:** Exploratory Research  

---

## 1. Overview

This directory contains dataset documentation and permitted research resources developed and investigated throughout the HausaBridge 30-day artificial intelligence research programme.

HausaBridge investigates low-resource Hausa–English neural machine translation using multilingual transformer architectures, parameter-efficient fine-tuning, systematic dataset auditing and comparative translation evaluation.

Dataset quality, linguistic reliability, provenance, training authorization and evaluation integrity are central components of the research methodology.

The dataset development workflow emphasizes:

- Preservation of original research records.
- Transparent dataset provenance.
- Linguistic quality assessment.
- Duplicate and similarity detection.
- Dataset normalization.
- Group-aware partitioning.
- Training authorization.
- Protected evaluation separation.
- Reproducible dataset auditing.
- Responsible research data management.

The datasets are intended for exploratory research and educational purposes, subject to their respective usage permissions.

---

## 2. Dataset Research Objectives

The dataset research component investigates how data quality and preparation influence the reliability of Hausa–English machine translation experiments.

The principal objectives are to:

1. Investigate Hausa–English parallel text resources.
2. Examine translation quality and meaning preservation.
3. Investigate Hausa proverbs and idiomatic expressions.
4. Identify missing, duplicated and inconsistent records.
5. Develop reproducible normalization procedures.
6. Investigate exact and approximate textual overlap.
7. Identify potential cross-partition data leakage.
8. Implement group-aware dataset splitting.
9. Preserve protected evaluation resources.
10. Document training authorization and dataset provenance.
11. Support controlled parameter-efficient fine-tuning.
12. Establish matched comparative evaluation inputs.
13. Investigate linguistic robustness and generalization.
14. Preserve transparent and reproducible dataset evidence.

---

## 3. Language Configuration

| Property | Configuration |
|---|---|
| Source language | Hausa |
| Target language | English |
| Source language code | `hau_Latn` |
| Target language code | `eng_Latn` |
| Hausa writing system | Latin script |
| Translation direction | Hausa to English |
| Primary research model | NLLB-200 Distilled 600M |
| Adaptation method | LoRA |
| Research domain | Low-resource neural machine translation |
| Dataset status | Exploratory research resources |

The current project focuses on Hausa-to-English translation.

English-to-Hausa translation remains a future research direction.

---

## 4. Dataset Categories

HausaBridge distinguishes between different dataset categories according to their research purpose.

| Dataset Category | Purpose | Training Usage |
|---|---|---|
| Raw research corpus | Preserve original collected records | Not automatically authorized |
| Exploratory translation examples | Investigate pretrained model behaviour | Not automatically authorized |
| Proverb evaluation dataset | Investigate figurative language | Evaluation only unless separately approved |
| Protected development examples | Monitor translation behaviour | Prohibited |
| Controlled splitting corpus | Investigate dataset leakage | Not intended for model training |
| Pilot training corpus | Controlled LoRA adaptation | Approved records only |
| Pilot validation partition | Model selection and validation | No optimizer updates |
| Pilot test partition | Pilot translation evaluation | Prohibited |
| Exploratory evaluation resource | Comparative model evaluation | Prohibited |
| Semantic stress-test examples | Investigate meaning sensitivity | Evaluation only |
| Computational benchmark inputs | Measure inference efficiency | Prohibited |
| System integration inputs | Test application functionality | Prohibited |

Dataset inclusion in this repository does not automatically establish permission for model training or redistribution.

---

## 5. Dataset Development Architecture

```mermaid
flowchart TD
    A[Original Research Data] --> B[Preserve Raw Records]
    B --> C[Dataset Provenance Review]
    C --> D[Structural Quality Audit]
    D --> E[Text Normalization]
    E --> F[Duplicate and Similarity Detection]
    F --> G[Linguistic Quality Review]
    G --> H[Permission and Authorization Review]
    H --> I{Training Approved?}
    I -->|Yes| J[Approved Pilot Corpus]
    I -->|No or Uncertain| K[Restricted or Quarantined Records]
    J --> L[Group-Aware Partitioning]
    L --> M[Training Partition]
    L --> N[Validation Partition]
    L --> O[Test Partition]
    P[Protected Evaluation Resource] --> Q[Contamination Audit]
    Q --> R[Comparative Translation Evaluation]
    M --> S[Controlled LoRA Adaptation]
    N --> S
    S --> R
    O --> R
    R --> T[Research Evidence and Documentation]
```

This diagram summarizes the intended dataset governance and experimental workflow.

Actual authorization and verification outcomes are documented in the corresponding research artifacts.

---

## 6. Dataset Research Timeline — Days 1–30

### Phase I — Foundational Dataset Exploration

#### Day 1 — Initial Translation Examples

The initial research stage introduced Hausa–English translation examples for investigating pretrained multilingual translation models.

Activities included:

- Preparing introductory Hausa sentences.
- Generating pretrained model translations.
- Investigating translation meaning.
- Identifying potential linguistic errors.
- Introducing native-speaker assessment.
- Examining Hausa proverb translation challenges.

These examples were exploratory evaluation resources rather than an approved training corpus.

#### Day 2 — Proverb Evaluation and Linguistic Representation

Dataset development expanded to include:

- Additional Hausa proverbs.
- Intended English meanings.
- Native-speaker translation assessments.
- Translation correctness ratings.
- Tokenization comparison examples.
- Contextual embedding examples.

The exploratory proverb dataset contained eight examples during this stage.

Previously recorded assessment results were:

| Assessment | Count |
|---|---:|
| Correct | 0 |
| Partially correct | 4 |
| Incorrect | 4 |
| Total | 8 |

Using a scoring system of 2 points for correct, 1 point for partially correct and 0 points for incorrect, the recorded weighted score was 25%.

These findings describe a small exploratory assessment and must not be generalized to all Hausa proverbs.

#### Day 3 — Transformer Input Representation

Dataset-related research investigated:

- Tokenized sentence representations.
- Vocabulary encoding.
- Attention masks.
- Encoder input sequences.
- Hausa sentence structure.
- Transformer attention behaviour.

The examples were used to investigate model architecture rather than establish a formal translation benchmark.

### Phase II — Dataset Quality and Research Integrity

#### Days 4–9 — Intermediate Dataset Research

This research phase bridges foundational translation investigation and controlled dataset integrity experimentation.

The original research notebooks document the individual daily activities.

The broader dataset research programme includes:

- Dataset inspection.
- Translation quality assessment.
- Parallel text preparation.
- Data normalization.
- Duplicate detection.
- Similarity analysis.
- Evaluation resource protection.
- Dataset provenance documentation.

Exact daily dataset sizes and experimental findings should be obtained from the corresponding historical notebooks and artifacts.

#### Day 10 — Dataset Splitting and Leakage Prevention

Day 10 investigated how conventional random splitting and group-aware splitting affect dataset partition integrity.

The research included:

- Controlled parallel translation examples.
- Related sentence groups.
- Conventional random partitioning.
- Group-aware partitioning.
- Exact cross-partition overlap detection.
- Normalized translation-pair overlap.
- Character similarity threshold analysis.
- Semantic stress testing.
- Automated structural integrity auditing.
- Original corpus preservation.

The controlled experiment contained 30 records distributed across 10 related sentence groups.

### Phase III — Training Dataset Preparation

#### Day 11 — Parameter-Efficient Adaptation Preparation

Dataset preparation supported the investigation of LoRA fine-tuning.

Research considerations included:

- Training corpus suitability.
- Source and target language configuration.
- Tokenization requirements.
- Model input preparation.
- Training authorization requirements.
- Evaluation resource protection.

#### Day 12 — Controlled Pilot Training Corpus

Day 12 introduced the controlled pilot corpus used for the historical NLLB LoRA adaptation experiment.

The dataset workflow included:

- Corpus preparation.
- Linguistic review requirements.
- Permission confirmation requirements.
- Training approval recording.
- Protected evaluation overlap auditing.
- Group-aware partitioning.
- Training, validation and test separation.
- Dataset fingerprint preservation.

The authoritative corpus size and partition counts are preserved in the final verified Day 12 artifacts.

Historical training configurations and dataset versions must not be combined without verifying their experimental lineage.

#### Days 13–18 — Post-Training Dataset Research

This phase extends the historical adaptation experiment toward systematic evaluation.

The original daily notebooks preserve the specific research procedures.

The broader dataset objectives include:

- Historical dataset preservation.
- Model and dataset lineage continuity.
- Translation evaluation preparation.
- Research data governance.
- Experimental reproducibility.
- Protected evaluation resource management.

### Phase IV — Comparative Evaluation Dataset Development

#### Day 19 — Exploratory Evaluation Resource Preparation

Research activities included:

- Evaluation resource quality assessment.
- Dataset provenance investigation.
- Reference translation preparation.
- Potential contamination auditing.
- Evaluation training-exclusion documentation.
- Preparation of matched model evaluation inputs.

The evaluation resource was intended for comparative research rather than additional model training.

#### Day 20 — Pretrained Baseline Evaluation

The exploratory evaluation dataset supported pretrained NLLB translation evaluation.

Research artifacts preserve:

- Evaluation record identifiers.
- Hausa source sentences.
- English reference translations.
- Pretrained model predictions.
- Evaluation categories.
- Automatic translation metrics.
- Evaluation configurations.

#### Day 21 — Protected Evaluation Overlap Audit

Day 21 investigated potential relationships between training and protected evaluation records.

The audit framework included:

- Exact source overlap.
- Normalized source overlap.
- Character-level similarity.
- Potential paraphrase relationships.
- Protected evaluation exclusion.
- Dataset contamination risk documentation.

Zero detected overlap does not prove that all possible forms of leakage have been eliminated.

#### Day 22 — Adapted Model Evaluation

The same exploratory evaluation inputs supported evaluation of the historical LoRA-adapted NLLB model.

The research preserved:

- Original evaluation identifiers.
- Original source sentences.
- Original reference translations.
- Adapted model predictions.
- Evaluation configurations.
- Model and adapter fingerprints.

Matched evaluation inputs support more meaningful comparative analysis.

#### Day 23 — Comprehensive Comparative Evaluation

Dataset-related research included:

- Alignment of pretrained and adapted predictions.
- Preservation of evaluation identities.
- Paired translation comparison.
- Category-level evidence organization.
- Consolidation of evaluation records.

#### Day 24 — Semantic Robustness Analysis

Research examples were used to investigate potential meaning changes associated with linguistic variation.

The analysis considered:

- Semantic sensitivity.
- Negation.
- Lexical variation.
- Figurative expressions.
- Meaning preservation.
- Limitations of automatic semantic similarity.

#### Day 25 — Generalization and Linguistic Screening

The evaluation resource supported:

- Category-level translation analysis.
- Exploratory generalization assessment.
- Potential omission detection.
- Potential addition detection.
- Repetition screening.
- Polarity disagreement screening.
- Reference similarity investigation.

Automatic screening flags are not equivalent to independently confirmed linguistic errors.

### Phase V — Statistical and Computational Research

#### Day 26 — Statistical Evaluation

The statistical research used preserved paired evaluation records and group identifiers.

The dataset structure supported:

- Group-aware bootstrap resampling.
- Paired group-level randomization testing.
- Confidence interval estimation.
- Multiple comparison correction.
- Category-level uncertainty analysis.
- Leave-one-group-out sensitivity analysis.

Related examples were treated as groups to account for potential dependencies within the evaluation resource.

#### Day 27 — Computational Benchmark Inputs

The computational research protocol defined a separate set of 12 Hausa benchmark sentences.

These inputs were intended to investigate:

- Inference latency.
- Sentence throughput.
- Generated token throughput.
- Batch-size scaling.
- Computational variability.
- Memory requirements.

The benchmark inputs were not intended to establish translation accuracy or provide additional training data.

#### Day 28 — Functional System Integration Inputs

The application testing protocol defined 10 functional Hausa test sentences.

The examples covered:

- Greetings.
- Ordinary language.
- Questions.
- Negation.
- Past tense.
- Future tense.
- Hausa orthography.
- Numerical expressions.
- Figurative expressions.
- Longer sentences.

The functional testing framework also included 12 input validation checks.

These resources were designed to verify application behaviour rather than establish linguistic accuracy.

### Phase VI — Final Dataset Evidence Synthesis

#### Day 29 — Comprehensive Reproducibility Audit

The final audit investigated:

- Historical dataset archive availability.
- Dataset fingerprint verification.
- Controlled partition integrity.
- Pilot corpus partition separation.
- Training authorization evidence.
- Evaluation training exclusion.
- Cross-day dataset identity preservation.
- Historical prediction consistency.

The initial audit identified an incomplete Day 10 archive containing figures without the required CSV files and integrity manifest.

This issue remains an evidence limitation unless the complete original archive has subsequently been recovered and verified.

#### Day 30 — Final Dataset Research Synthesis

The final research stage consolidates:

- Historical dataset evidence.
- Dataset integrity findings.
- Pilot corpus inventories.
- Training authorization evidence.
- Comparative evaluation resources.
- Linguistic screening findings.
- Statistical evidence.
- Dataset research limitations.
- Outstanding evidence gaps.
- Future dataset development priorities.

The final synthesis does not introduce additional model training or inference.

---

## 7. Hausa Linguistic Research

HausaBridge investigates linguistic characteristics that may present challenges for multilingual machine translation.

These include:

- Hausa proverbs.
- Idiomatic expressions.
- Figurative language.
- Negation and polarity.
- Context-dependent meanings.
- Orthographic variation.
- Hausa-specific Latin characters.
- Cultural references.
- Numerical expressions.
- Tense and aspect.
- Question formation.
- Lexical ambiguity.

### Hausa Orthography

The research recognizes the importance of preserving Hausa-specific characters, including:

| Character | Uppercase |
|---|---|
| ɓ | Ɓ |
| ɗ | Ɗ |
| ƙ | Ƙ |

Normalization procedures should preserve meaningful linguistic distinctions.

Removing Hausa-specific characters without justification may alter spelling, pronunciation or meaning.

---

## 8. Proverb and Figurative Language Evaluation

Hausa proverbs frequently communicate meanings that cannot be obtained through literal word-for-word translation.

The exploratory proverb research investigates:

- Literal translation.
- Intended figurative meaning.
- Cultural context.
- Meaning preservation.
- Translation omissions.
- Semantic distortion.
- Native-speaker interpretation.

### Evaluation Framework

| Score | Interpretation |
|---:|---|
| 2 | Intended meaning substantially preserved |
| 1 | Intended meaning partially preserved |
| 0 | Intended meaning not preserved |

The weighted evaluation score is calculated as:

```text
Weighted score (%) =
Total awarded points / Maximum possible points × 100
```

This framework provides an exploratory human assessment method.

The early assessments were limited in size and did not establish inter-annotator agreement or population-level translation accuracy.

---

## 9. Dataset Schema

Different research stages use different dataset schemas.

The following fields represent commonly used dataset attributes.

### Core Parallel Corpus Fields

| Field | Description |
|---|---|
| `record_id` | Unique research record identifier |
| `group_id` | Identifier for related sentence groups |
| `hausa` | Hausa source sentence |
| `english` | English target translation |
| `provenance` | Recorded source or origin |
| `split` | Assigned dataset partition |

### Dataset Governance Fields

| Field | Description |
|---|---|
| `linguistic_review_completed` | Recorded linguistic review status |
| `permission_confirmed` | Recorded permission confirmation |
| `training_approved` | Recorded training authorization |
| `training_allowed` | Whether the record is designated for training |
| `protected_exact_overlap` | Recorded exact protected-source overlap |
| `maximum_protected_similarity` | Maximum measured protected-source similarity |
| `similarity_review_flag` | Indicator requiring similarity review |

### Normalization Fields

| Field | Description |
|---|---|
| `normalized_source` | Normalized Hausa source text |
| `normalized_target` | Normalized English target text |

### Evaluation Fields

| Field | Description |
|---|---|
| `evaluation_id` | Unique evaluation example identifier |
| `group_id` | Related evaluation example group |
| `category` | Linguistic evaluation category |
| `subtype` | More specific evaluation classification |
| `hausa` | Original Hausa input |
| `english_reference` | English reference translation |
| `pretrained_translation` | Pretrained NLLB output |
| `adapted_translation` | LoRA-adapted NLLB output |

Field availability varies across research stages.

The original CSV files and experiment configurations remain the authoritative sources for their respective schemas.

---

## 10. Dataset Quality Assurance

Dataset quality assurance investigates both technical consistency and linguistic suitability.

### Structural Quality Checks

- Unique record identifiers.
- Required field availability.
- Missing values.
- Empty source sentences.
- Empty target translations.
- Duplicate records.
- Invalid partition labels.
- Dataset record accounting.
- Group assignment consistency.
- Original corpus preservation.

### Linguistic Quality Checks

- Hausa spelling.
- English spelling.
- Grammatical correctness.
- Translation adequacy.
- Meaning preservation.
- Negation consistency.
- Numerical consistency.
- Cultural appropriateness.
- Figurative language interpretation.

### Governance Checks

- Dataset provenance.
- Permission confirmation.
- Licensing restrictions.
- Training authorization.
- Protected evaluation exclusion.
- Redistribution restrictions.

Structural validity does not automatically establish linguistic quality or legal permission.

---

## 11. Text Normalization

Text normalization supports consistent dataset comparison and duplicate detection.

The research investigates normalization operations such as:

- Unicode normalization.
- Case normalization for comparison.
- Whitespace standardization.
- Removal of unnecessary surrounding whitespace.
- Consistent representation of comparable text.

Normalization procedures should not overwrite the original research records.

### Example

```python
import unicodedata


def normalize_text(text):

    text = unicodedata.normalize(
        "NFC",
        str(text)
    )

    text = text.casefold()

    text = " ".join(text.split())

    return text
```

This example illustrates a basic comparison-oriented normalization procedure.

The exact historical normalization methods are preserved in the corresponding research notebooks.

### Normalization Principles

1. Preserve original source text.
2. Preserve original target translations.
3. Store normalized representations separately.
4. Preserve meaningful Hausa characters.
5. Document normalization procedures.
6. Avoid unsupported linguistic transformations.

---

## 12. Duplicate and Similarity Detection

HausaBridge investigates multiple forms of dataset duplication.

### Exact Duplicate Detection

Identifies records containing identical source and target text.

### Normalized Duplicate Detection

Identifies records that become identical after documented normalization.

### Character-Level Similarity

Investigates textual resemblance between records that may not be exact duplicates.

### Semantic Similarity

Investigates similarity between sentence representations.

### Related Sentence Groups

Identifies examples associated with the same underlying meaning, source expression or paraphrase family.

These detection methods address different forms of potential duplication and contamination.

No individual method can establish complete semantic equivalence.

---

## 13. Semantic Similarity Limitations

High character similarity does not necessarily indicate equivalent meaning.

For example:

```text
Ina son wannan.
Ba na son wannan.
```

The sentences share substantial lexical and character-level similarity.

However, the second sentence introduces negation and changes the intended meaning.

This illustrates why duplicate detection and semantic evaluation require careful interpretation.

Potentially related records should be reviewed rather than automatically deleted solely because they exceed a similarity threshold.

---

## 14. Dataset Leakage Prevention

Data leakage occurs when information available during training unintentionally influences evaluation results.

Potential leakage mechanisms include:

- Identical translation pairs across partitions.
- Repeated source sentences.
- Normalized duplicate records.
- Related paraphrases.
- Shared proverb families.
- Highly similar sentence variants.
- Evaluation examples included in training.
- Repeated use of evaluation data for model selection.
- Unknown exposure during original model pretraining.

HausaBridge investigates these risks through systematic dataset auditing and protected evaluation management.

---

## 15. Conventional Random Splitting

Conventional random splitting distributes individual records across training, validation and test partitions.

Although convenient, this approach may separate related examples into different partitions.

For datasets containing paraphrases or related sentence families, this can produce misleading evaluation conditions.

A model may encounter closely related content during both training and evaluation.

The resulting evaluation scores may therefore overestimate generalization.

---

## 16. Group-Aware Dataset Splitting

Group-aware splitting assigns related records together.

All examples associated with the same group identifier are intended to remain within one partition.

This reduces detected cross-partition group overlap.

### Group-Aware Partitioning Principles

- Define meaningful group identifiers.
- Preserve related sentence families.
- Assign complete groups to partitions.
- Verify record uniqueness.
- Verify pairwise group isolation.
- Preserve all original records.
- Document random seeds.
- Record actual partition sizes.

Group-aware splitting controls the allocation of groups rather than guaranteeing exact record proportions when groups have unequal sizes.

### Illustrative Partitioning Procedure

```python
from sklearn.model_selection import GroupShuffleSplit


splitter = GroupShuffleSplit(
    n_splits=1,
    train_size=0.80,
    random_state=42
)

train_indices, remaining_indices = next(
    splitter.split(
        dataset,
        groups=dataset["group_id"]
    )
)

train_df = dataset.iloc[
    train_indices
].copy()

remaining_df = dataset.iloc[
    remaining_indices
].copy()

second_splitter = GroupShuffleSplit(
    n_splits=1,
    train_size=0.50,
    random_state=42
)

validation_indices, test_indices = next(
    second_splitter.split(
        remaining_df,
        groups=remaining_df["group_id"]
    )
)

validation_df = remaining_df.iloc[
    validation_indices
].copy()

test_df = remaining_df.iloc[
    test_indices
].copy()
```

This example assumes that the dataset contains enough distinct groups to construct all three partitions.

The historical experiments preserve their exact partition assignments and configurations.

---

## 17. Day 10 Controlled Splitting Results

The previously reported controlled experiment contained:

| Dataset Property | Value |
|---|---:|
| Total records | 30 |
| Unique groups | 10 |
| Training records | 24 |
| Validation records | 3 |
| Test records | 3 |
| Random seed | 42 |

### Structural Integrity Comparison

| Metric | Conventional Random | Group-Aware |
|---|---:|---:|
| Total records | 30 | 30 |
| Total groups | 10 | 10 |
| Cross-partition groups | 5 | 0 |
| Group overlap rate | 50% | 0% |
| Affected records | 15 | 0 |
| Affected record rate | 50% | 0% |
| Record retention | 100% | 100% |
| Structural verdict | FAIL | PASS |

### Additional Reported Overlap Findings

| Metric | Conventional Random | Group-Aware |
|---|---:|---:|
| Exact pair overlap | 33.33% | 0% |
| Normalized pair overlap | 66.67% | 0% |
| Similarity flags at 75% threshold | 100% | 0% |
| Similarity flags at 80% threshold | 83.33% | 0% |
| Maximum character similarity | 100% | 64% |

### Interpretation

The previously reported results indicate that group-aware splitting reduced detected cross-partition contamination within the controlled dataset.

All original records were retained.

The experiment did not independently establish that group-aware splitting improves NLLB translation accuracy.

### Evidence Qualification

During the initial Day 29 reproducibility audit, the recovered Day 10 archive contained only five PNG figures.

The required dataset CSV files and integrity manifest were unavailable in that archive.

Consequently, the numerical results above remain classified as previously reported findings unless the complete original archive is subsequently recovered and verified.

![Dataset Integrity Findings](../figures/day30_dataset_integrity_findings.png)

---

## 18. Dataset Partition Integrity Metrics

### Cross-Partition Group Overlap Rate

```text
Overlapping groups / Total unique groups × 100
```

### Affected Record Rate

```text
Records belonging to overlapping groups /
Total dataset records × 100
```

### Evaluation Contamination Rate

```text
Affected evaluation records /
Total evaluation records × 100
```

### Record Retention Rate

```text
Records retained after processing /
Original dataset records × 100
```

These metrics use different denominators and should not be treated as interchangeable.

---

## 19. Protected Development Examples

HausaBridge maintains protected development examples intended for translation investigation and evaluation.

The historical research programme identified 20 protected development examples.

These examples are not intended for model training.

### Protection Principles

- Do not include protected examples in training partitions.
- Do not authorize protected records for optimizer updates.
- Investigate exact source overlap.
- Investigate normalized source overlap.
- Investigate related sentence groups.
- Investigate potential paraphrase contamination.
- Preserve original evaluation identifiers.
- Document repeated evaluation usage.

Repeated inspection of protected development examples may influence research decisions.

Therefore, protected development examples should not automatically be considered a fully independent final test set.

A stronger future evaluation design should include an additional unseen holdout dataset.

---

## 20. Controlled Pilot Training Corpus

The historical Day 12 experiment introduced a controlled pilot corpus for NLLB LoRA adaptation.

The corpus preparation workflow investigated:

- Hausa source sentences.
- English target translations.
- Related sentence groups.
- Dataset provenance.
- Linguistic review requirements.
- Permission confirmation requirements.
- Training authorization.
- Protected evaluation overlap.
- Group-aware partitioning.

### Pilot Dataset Partitions

| Partition | Purpose |
|---|---|
| Training | Approved records used for optimizer updates |
| Validation | Monitor validation loss and select checkpoints |
| Test | Evaluate the historical pilot model |

The authoritative final record counts are maintained in:

[Final Pilot Corpus Inventory](../experiments/final_research_synthesis/final_pilot_corpus_inventory.csv)

The exact recorded training configuration and dataset fingerprints should be consulted before attempting to reproduce the experiment.

Different historical pilot runs must not be treated as a single experiment without verifying their dataset and model lineage.

---

## 21. Training Authorization

Training authorization is distinct from structural dataset integrity.

A technically valid dataset may still contain:

- Incorrect translations.
- Unverified source material.
- Restricted content.
- Unclear licensing.
- Missing consent.
- Protected evaluation examples.

HausaBridge uses recorded authorization fields to document training eligibility.

### Authorization Requirements

| Requirement | Purpose |
|---|---|
| Linguistic review | Investigate translation suitability |
| Permission confirmation | Record applicable usage permission |
| Training approval | Record eligibility for model adaptation |
| Protected overlap review | Investigate evaluation contamination |
| Provenance documentation | Preserve dataset origin information |

A recorded approval flag does not independently establish legal permission or linguistic correctness.

Training should proceed only when applicable permissions and review requirements have genuinely been satisfied.

[Final Training Authorization Evidence](../experiments/final_research_synthesis/final_training_authorization_evidence.csv)

---

## 22. Exploratory Evaluation Resource

The comparative evaluation resource supports investigation of pretrained and LoRA-adapted NLLB translation behaviour.

The resource is intended to preserve:

- Unique evaluation identifiers.
- Related example groups.
- Original Hausa source text.
- English reference translations.
- Linguistic categories.
- Evaluation subtypes.
- Training-exclusion status.
- Matched model predictions.

The resource is exploratory rather than a formally validated public benchmark.

### Evaluation Conditions

- Pretrained NLLB.
- Historically trained LoRA-adapted NLLB.

Both conditions are intended to use matched source sentences and reference translations.

The actual evaluation record counts and group counts are preserved in the final experimental summaries.

---

## 23. Reference Translation Quality

Reference translations play a central role in automatic machine translation evaluation.

Potential reference limitations include:

- Alternative valid translations.
- Literal interpretations of figurative language.
- Missing cultural context.
- Ambiguous wording.
- Inconsistent grammatical choices.
- AI-assisted translation errors.
- Incomplete human linguistic review.

A model prediction may differ from a reference translation while still preserving the intended meaning.

Conversely, a prediction may closely resemble a reference while introducing a significant semantic error.

Reference quality must therefore be considered when interpreting BLEU, chrF, exact match and semantic similarity results.

Independent native-speaker validation remains a future research priority.

---

## 24. Evaluation Dataset Identity Preservation

Comparative model evaluation requires consistent dataset identities.

HausaBridge investigates preservation of:

- Evaluation identifiers.
- Group identifiers.
- Linguistic categories.
- Hausa source sentences.
- English reference translations.
- Evaluation record ordering where relevant.
- Dataset fingerprints.

Predictions from different model conditions should be aligned using stable evaluation identifiers.

Records should not be silently removed, replaced or reordered in a way that invalidates paired analysis.

---

## 25. Statistical Dataset Considerations

The statistical evaluation framework recognizes that related translation examples may not be independent observations.

Consequently, evaluation group identifiers support:

- Group-aware bootstrap resampling.
- Paired group-level randomization.
- Confidence interval estimation.
- Sensitivity analysis.
- Category-level investigation.

Statistical inference remains conditional on:

- Evaluation dataset composition.
- Number of available groups.
- Group definitions.
- Reference quality.
- Exchangeability assumptions.
- Sample representativeness.

The evaluation resource does not establish population-level generalization across all Hausa speakers.

---

## 26. Computational Benchmark Dataset

The Day 27 computational benchmark protocol defined 12 Hausa sentences.

These examples support measurement of:

- Generation latency.
- Sentence throughput.
- Generated token throughput.
- Batch-size scaling.
- Computational variability.

### Dataset Usage Restrictions

- Computational benchmarking only.
- No additional model training.
- No translation accuracy claims.
- No independent human linguistic validation assumed.

Computational benchmark inputs should not be interpreted as a formal linguistic evaluation dataset.

---

## 27. Functional System Testing Dataset

The Day 28 system integration protocol defined 10 functional translation inputs.

These examples investigate whether the translation pipeline can process different input categories and return outputs.

The application validation framework additionally investigates:

- Empty input.
- Whitespace-only input.
- Numeric-only input.
- Punctuation-only input.
- Invalid input types.
- Character limits.
- Token limits.
- Hausa orthography.
- Multiline input.
- Extra whitespace.
- Negation.

Functional execution success does not establish translation correctness.

The application test records and actual outcomes are preserved in the corresponding experiment artifacts.

---

## 28. Dataset Preservation and Quarantine

HausaBridge prioritizes preservation of original research records.

Potentially problematic records should be:

- Flagged.
- Reviewed.
- Quarantined where necessary.
- Excluded from training when appropriate.
- Preserved for future investigation where legally permitted.

Permanent deletion is not the default response to suspected duplication or linguistic uncertainty.

Preservation supports:

- Research auditability.
- Error correction.
- Methodological improvement.
- Reproducibility.
- Transparent dataset history.

Retention must remain consistent with applicable privacy, consent and legal requirements.

---

## 29. Dataset Fingerprints and Integrity Verification

SHA-256 fingerprints support dataset and research artifact integrity verification.

A fingerprint can be calculated using:

```python
import hashlib


def sha256_file(path):

    digest = hashlib.sha256()

    with open(path, "rb") as file:

        for block in iter(
            lambda: file.read(1024 * 1024),
            b""
        ):

            digest.update(block)

    return digest.hexdigest()
```

Dataset fingerprints support:

- Verification of preserved dataset versions.
- Detection of unexpected file changes.
- Cross-day experimental continuity.
- Archive integrity verification.
- Reproducible model and dataset lineage.

Matching fingerprints establish consistency with the available reference fingerprints.

They do not independently establish:

- Translation accuracy.
- Dataset representativeness.
- Scientific correctness.
- Legal permission.
- Absence of all possible contamination.

---

## 30. Dataset Reproducibility Requirements

Reproducing a HausaBridge dataset experiment may require:

1. The original permitted dataset.
2. Stable record identifiers.
3. Group identifiers.
4. Dataset provenance information.
5. Documented normalization procedures.
6. Training authorization records.
7. Partition assignment files.
8. Random seed values.
9. Leakage audit results.
10. Source code or research notebooks.
11. Environment and package versions.
12. Dataset fingerprints.
13. Experimental configuration files.
14. Research limitations.

Where original artifacts are unavailable, the corresponding evidence gap should be explicitly documented.

---

## 31. Dataset Artifact Inventory

Dataset-related artifacts are distributed across the data and experiment directories according to their research purpose.

### Controlled Splitting Artifacts

```text
controlled_splitting_corpus.csv
random_split_assignments.csv
random_split_summary.csv
random_group_overlap.csv
exact_cross_split_overlap.csv
exact_leakage_results.csv
exact_leakage_summary.csv
normalized_splitting_corpus.csv
normalized_leakage_results.csv
normalization_leakage_summary.csv
group_aware_split_assignments.csv
group_aware_split_summary.csv
combined_split_audit.csv
splitting_strategy_comparison.csv
strategy_group_overlap.csv
random_group_distribution.csv
group_aware_distribution.csv
structural_integrity_comparison.csv
cross_split_similarity_comparisons.csv
source_similarity_best_matches.csv
similarity_threshold_sensitivity.csv
semantic_stress_test.csv
day10_experiment_summary.csv
```

### Pilot Corpus Artifacts

Historical pilot corpus artifacts include:

```text
pilot_corpus.csv
pilot_training_data.csv
pilot_validation_data.csv
pilot_test_data.csv
```

Alternative filenames may exist in earlier experimental versions.

The final verified training configuration determines the authoritative dataset version.

### Comparative Evaluation Artifacts

```text
day20_exploratory_evaluation_input.csv
baseline_predictions_evaluated.csv
adapted_predictions_evaluated.csv
comprehensive_paired_predictions.csv
generalization_analysis_predictions.csv
```

### Computational and Functional Inputs

```text
computational_benchmark_inputs.csv
benchmark_tokenization_inventory.csv
matched_benchmark_batch_inventory.csv
system_integration_test_inputs.csv
input_validation_test_results.csv
```

This inventory describes research artifacts generated or specified during the project.

It does not imply that every listed file is publicly distributed or currently available in the data directory.

---

## 32. Final Dataset Research Artifacts

The Day 30 final synthesis consolidates dataset-related evidence into the following files.

| Artifact | Purpose |
|---|---|
| `final_dataset_integrity_findings.csv` | Controlled dataset leakage findings |
| `final_pilot_corpus_inventory.csv` | Pilot dataset partition inventory |
| `final_training_authorization_evidence.csv` | Recorded training authorization evidence |
| `final_category_generalization_findings.csv` | Category-level evaluation findings |
| `final_linguistic_screening_findings.csv` | Automatic linguistic screening evidence |
| `final_statistical_evidence_summary.csv` | Statistical evaluation summary |
| `final_historical_archive_inventory.csv` | Historical archive availability |
| `final_historical_artifact_inventory.csv` | Verified historical artifact inventory |
| `final_research_evidence_gaps.csv` | Outstanding research evidence limitations |
| `final_research_limitations.csv` | Consolidated research limitations |
| `future_research_roadmap.csv` | Future dataset and model research directions |

Location:

[Final Research Synthesis](../experiments/final_research_synthesis/)

---

## 33. Dataset Research Findings

The HausaBridge dataset research provides exploratory evidence concerning:

- The importance of linguistic meaning preservation.
- Limitations of literal proverb translation.
- Potential weaknesses of character-level similarity.
- Risks associated with conventional random partitioning.
- Benefits of preserving related sentence groups.
- The importance of protected evaluation separation.
- The distinction between dataset integrity and training authorization.
- The importance of reproducible dataset fingerprints.
- Limitations of automatic translation evaluation.

These findings remain restricted to the available experimental evidence.

The project does not establish that every dataset is completely leakage-free or that the available evaluation resources represent the entire Hausa language population.

---

## 34. Dataset Limitations

The principal dataset limitations include:

| Limitation | Research Implication |
|---|---|
| Limited corpus size | Restricted linguistic coverage |
| Limited evaluation examples | Reduced statistical precision |
| Limited human annotations | Incomplete linguistic validation |
| AI-assisted references | Potential reference translation errors |
| Unknown pretraining exposure | Potential historical contamination |
| Imperfect duplicate detection | Undetected relationships may remain |
| Group assignment limitations | Related examples may be incorrectly grouped |
| Limited dialect coverage | Restricted generalization |
| Repeated development evaluation | Potential evaluation-driven bias |
| Incomplete archive coverage | Restricted historical verification |
| Permission uncertainty | Potential restrictions on dataset usage |
| Single-reference evaluation | Alternative valid translations may be penalized |

These limitations are preserved as part of the research record.

---

## 35. Dataset Ethics and Responsible AI

HausaBridge recognizes that responsible language technology development requires more than technical model performance.

The project emphasizes:

- Respect for Hausa language and cultural diversity.
- Appropriate dataset provenance documentation.
- Respect for intellectual property rights.
- Respect for applicable consent requirements.
- Protection of confidential information.
- Transparent training authorization.
- Honest reporting of linguistic limitations.
- Preservation of protected evaluation resources.
- Responsible interpretation of model predictions.

Personal, confidential or restricted information should not be included in publicly distributed research artifacts without appropriate authorization.

---

## 36. Dataset Access and Redistribution

Not every HausaBridge research dataset is intended for unrestricted public distribution.

Dataset availability depends on:

- Original source permissions.
- Applicable dataset licenses.
- Privacy considerations.
- Research restrictions.
- Training authorization.
- Evaluation protection requirements.
- Redistribution rights.

Some resources may be represented only through:

- Aggregate statistics.
- Dataset documentation.
- Research configurations.
- Integrity fingerprints.
- Evaluation summaries.
- Anonymized examples.

Repository availability does not automatically grant permission to train models using all included data.

Users are responsible for reviewing the applicable terms before using or redistributing any dataset.

---

## 37. Dataset Licensing

The licensing of individual datasets and research resources must be assessed according to their original provenance and applicable terms.

The license of a pretrained model does not automatically determine the license of its training or evaluation datasets.

Likewise, the availability of a dataset does not automatically establish permission to use it for model training.

The project uses NLLB-200 as its principal adaptation model.

The NLLB model card identifies its model license as Creative Commons Attribution-NonCommercial 4.0 International.

Model documentation:

https://huggingface.co/facebook/nllb-200-distilled-600M

Users must independently comply with all applicable dataset, model and third-party licensing requirements.

No blanket dataset license is asserted by this documentation.

---

## 38. Future Dataset Research Roadmap

Future HausaBridge dataset development may investigate:

1. Larger human-validated Hausa–English parallel corpora.
2. Independent protected final evaluation datasets.
3. Expanded Hausa proverb collections.
4. Hausa idiomatic expression resources.
5. Multiple English reference translations.
6. Blinded native-speaker evaluation.
7. Inter-annotator agreement measurement.
8. Hausa dialect and regional variation.
9. Orthographic variation.
10. More comprehensive semantic leakage detection.
11. Improved paraphrase grouping.
12. Balanced linguistic evaluation categories.
13. Dataset provenance automation.
14. Stronger training authorization workflows.
15. Collaboration with Hausa language specialists.
16. English-to-Hausa parallel evaluation resources.
17. Independent benchmark development.
18. Responsible public dataset publication where permitted.

---

## 39. Technical References

### No Language Left Behind

Costa-jussà, M. R., et al. (2022).

No Language Left Behind: Scaling Human-Centered Machine Translation.

https://arxiv.org/abs/2207.04672

### Multilingual Machine Translation

Fan, A., et al. (2020).

Beyond English-Centric Multilingual Machine Translation.

https://arxiv.org/abs/2010.11125

### BLEU

Papineni, K., Roukos, S., Ward, T., and Zhu, W. J. (2002).

BLEU: A Method for Automatic Evaluation of Machine Translation.

https://aclanthology.org/P02-1040/

### chrF

Popović, M. (2015).

chrF: Character n-gram F-score for Automatic MT Evaluation.

https://aclanthology.org/W15-3049/

### SacreBLEU

Post, M. (2018).

A Call for Clarity in Reporting BLEU Scores.

https://aclanthology.org/W18-6319/

### Datasheets for Datasets

Gebru, T., et al. (2021).

Datasheets for Datasets.

https://arxiv.org/abs/1803.09010

### Technical Documentation

- Hugging Face Datasets: https://huggingface.co/docs/datasets/
- Hugging Face Transformers: https://huggingface.co/docs/transformers/
- Scikit-learn: https://scikit-learn.org/
- Pandas: https://pandas.pydata.org/
- Unicode Standard: https://www.unicode.org/
- SacreBLEU: https://github.com/mjpost/sacrebleu

---

## 40. Related Repository Documentation

- [Main HausaBridge README](../README.md)
- [Research Notebooks](../notebooks/)
- [Experimental Documentation](../experiments/README.md)
- [Research Figures](../figures/README.md)
- [Model Documentation](../models/README.md)
- [Application Documentation](../app/README.md)
- [Final Research Report](../reports/HausaBridge_Final_Research_Report.md)
- [Final Research Synthesis](../experiments/final_research_synthesis/)

---

## 41. Citation

If referencing the HausaBridge dataset research, the following citation format may be used:

```bibtex
@misc{darma2026hausabridgedata,
  author = {Darma},
  title = {HausaBridge: Dataset Integrity, Leakage Prevention
           and Exploratory Evaluation for Low-Resource
           Hausa-English Machine Translation},
  year = {2026},
  note = {Independent exploratory AI research project}
}
```

This citation refers to the dataset research component of HausaBridge rather than a formally published or independently validated public dataset.

---

## 42. Final Dataset Research Statement

The HausaBridge dataset research component investigates the importance of high-quality, responsibly managed and reproducible datasets in low-resource neural machine translation.

Across the 30-day research programme, dataset-related investigations progressed from introductory translation examples and Hausa proverb evaluation to controlled partitioning, leakage prevention, training authorization, comparative evaluation, statistical analysis and final research evidence synthesis.

The project recognizes that reliable machine translation requires more than increasing model size or optimizing automatic evaluation metrics.

Dataset quality, linguistic meaning, cultural context, legal permission, evaluation integrity and transparent documentation remain essential.

HausaBridge provides an exploratory foundation for continued research into responsible Hausa–English machine translation and African low-resource language technologies.

---

<div align="center">

### HausaBridge — Dataset Research

**Developed by Darma**

*Preserving Language, Protecting Research Integrity and Advancing Responsible Artificial Intelligence.*

</div>
