HausaBridge
Investigating Hausa–English Neural Machine Translation and Figurative Language Understanding
Project Overview
HausaBridge is an independent artificial intelligence and natural language processing (NLP) research project investigating the capabilities and limitations of neural machine translation systems for the Hausa language.

The project focuses particularly on Hausa proverbs, idiomatic expressions, figurative language and culturally dependent meanings that may not be adequately preserved by conventional machine translation systems.

HausaBridge combines computational experiments, native-speaker linguistic knowledge, human evaluation and automatic evaluation metrics to investigate these challenges.
Research Motivation
As a native Hausa speaker, I recognize the importance of language in preserving cultural identity, traditional knowledge and communication.

Hausa proverbs often convey meanings that extend beyond their literal words. Although modern multilingual translation models can translate ordinary sentences, they may struggle to preserve the cultural and figurative meanings of traditional expressions.

This project is motivated by my interest in artificial intelligence, low-resource language processing and the development of more inclusive language technologies for African languages.
Research Objectives
- Investigate the performance of pretrained Hausa–English translation models.
- Identify common errors in figurative and culturally dependent translations.
- Develop a structured Hausa figurative-language development dataset.
- Explore tokenization, embeddings and transformer attention mechanisms.
- Compare automatic translation evaluation metrics with native-speaker judgments.
- Investigate semantic similarity as a translation evaluation method.
- Explore contextual augmentation and future fine-tuning approaches.
- Contribute to the development of inclusive African language technologies.
Technologies and Tools
Technology	Purpose
Python	Programming and experimental implementation
PyTorch	Deep learning and tensor operations
Hugging Face Transformers	Pretrained language models
Hugging Face Datasets	External corpus streaming and version tracking
NumPy	Numerical analysis
NLLB-200	Hausa–English neural machine translation
SentencePiece	Subword tokenization
Pandas	Dataset preparation and analysis
Matplotlib	Research visualization
SacreBLEU	BLEU and chrF evaluation
Sentence Transformers	Semantic similarity evaluation
SciPy	Statistical correlation analysis
Scikit-learn	Dataset splitting
Google Colab	Experimental computing environment
GitHub	Version control and research documentation


Research Model
The primary translation model used in HausaBridge is:

facebook/nllb-200-distilled-600M

The model supports multilingual translation, including Hausa and English.
Language	Model language code
Hausa	hau_Latn
English	eng_Latn


The model is used for pretrained inference and forward-pass verification in the experiments completed so far. No fine-tuning of its parameters has yet been performed.
Research Progress
Day 1 — Baseline Translation Evaluation
Date: November 29, 2026

The initial experiment investigated the ability of NLLB-200 to translate ordinary Hausa sentences and figurative expressions into English.

A total of 13 expressions were evaluated using a preliminary human-rating rubric.
Category	Result
Total expressions	13
Correct translations	5
Partially correct translations	4
Incorrect translations	4
Overall weighted human score	53.85%
Ordinary sentence weighted score	85.71%
Proverb weighted score	16.67%


The preliminary results indicated that the model performed better on ordinary sentences than on the selected proverbs.

These initial ratings were exploratory and included AI-assisted judgments.

Example:
- Hausa: Mahaƙurci, wadaci.
- Model translation: He is patient, he is a man of integrity.
- Intended meaning: A patient person eventually prospers.
The model preserved the concept of patience but failed to communicate the intended relationship between patience and prosperity.

Notebook: [Baseline Translation](notebooks/01_baseline_translation.ipynb)
Day 2 — Tokenization, Embeddings and Dataset Development
Date: November 30, 2026

This stage investigated how Hausa and English text is represented numerically inside the translation model.
Tokenization Analysis
Five Hausa–English sentence pairs were compared.
Metric	Hausa	English
Total tokens	31	34
Average tokens per sentence	6.2	6.8


The selected Hausa sentences required approximately 8.82% fewer tokens than their English counterparts.

This observation applies only to the small sample and does not establish a general tokenization advantage for Hausa.
Embedding Analysis
The model's input embedding dimension was identified as 1,024.

Cosine similarity was used to explore relationships between selected Hausa word embeddings.
Word pair	Cosine similarity
karatu — ilimi	0.3123
karatu — abinci	0.1957
karatu — makaranta	0.3356


The selected education-related words showed greater similarity to karatu than the unrelated comparison word abinci.

These results provide preliminary observations about the model's raw input embeddings rather than proof of linguistic understanding.
Dataset Development
An initial structured dataset containing eight Hausa proverbs was created.
Human evaluation category	Count
Correct	0
Partially correct	4
Incorrect	4
Total	8
Weighted human score	25.00%


Notebook: [Tokenization and Dataset Development](notebooks/02_tokenization_and_dataset.ipynb)

Dataset: [Initial Development Dataset](data/hausa_proverbs_development.csv)
Day 3 — Transformer Architecture and Translation Evaluation
Date: December 1, 2026

This stage investigated transformer architecture, attention mechanisms and automatic translation evaluation.
Model Architecture
Architectural component	Value
Model parameters	615,073,792
Vocabulary size	256,206
Hidden dimension	1,024
Encoder layers	12
Decoder layers	12
Attention heads per attention module	16
Attention head dimension	64
Feed-forward dimension	4,096


Attention Analysis
Encoder self-attention was examined using the Hausa sentence:

Ina son karatu.

Attention matrices were visualized and compared between the first and final encoder layers.

The end-of-sequence token received the largest average incoming attention weight in both examined layers.
Layer	Average incoming attention to end-of-sequence token
First encoder layer	38.34%
Final encoder layer	55.88%


The observed increase was approximately 17.55 percentage points using unrounded values.

Attention weights were not interpreted as direct proof of linguistic understanding.
Automatic Translation Evaluation
BLEU and chrF were used to evaluate the initial eight-proverb development dataset.
Evaluation metric	Score
Corpus BLEU	0.88
Corpus chrF	14.02
Mean sentence BLEU	3.32
Mean sentence chrF	14.63
Weighted human score	25.00%


Correlation with Human Evaluation
Metric	Pearson correlation	Spearman correlation
BLEU	0.1302	-0.1646
chrF	0.0002	0.0000


The results showed limited alignment between automatic evaluation metrics and human judgments within this small development sample.

A controlled example also demonstrated that lexical-overlap metrics can assign higher scores to contradictory sentences than to meaningful paraphrases.

Notebook: [Transformers and Evaluation](notebooks/03_transformers_and_evaluation.ipynb)

Dataset: [Evaluated Development Dataset](data/hausa_proverbs_evaluated.csv)
Day 4 — Semantic Evaluation and Dataset Expansion
Date: December 2, 2026

This stage investigated sentence-level semantic similarity and expanded the HausaBridge development dataset.
Semantic Evaluation Model
sentence-transformers/all-MiniLM-L6-v2

The model generates 384-dimensional sentence embeddings and was applied to English model predictions and English reference meanings.
Controlled Semantic Similarity Experiment
Sentence pair	Cosine similarity
I love reading. — I enjoy studying.	0.5545
I love reading. — I do not love reading.	0.7330
I love reading. — The car is parked outside.	-0.0027


The contradictory sentence received a higher similarity score than the meaningful paraphrase.

This demonstrated that embedding-based similarity does not necessarily guarantee semantic equivalence or correct handling of negation.
Initial Eight-Expression Evaluation
Metric	Pearson correlation	Spearman correlation
BLEU	0.1302	-0.1646
chrF	0.0002	0.0000
MiniLM semantic similarity	-0.4793	-0.4364


Semantic similarity did not demonstrate reliable agreement with human judgments in this initial sample.
Dataset Expansion
The development dataset was expanded from eight to 20 expressions.
Category	Number of expressions
Hausa proverbs	14
Contemporary figurative expressions	6
Total	20


The contemporary expressions explore figurative meanings involving technology, knowledge, productivity and modern life. They are not presented as verified traditional Hausa proverbs.
Human Evaluation Results
Rating	Count
Correct	6
Partially correct	7
Incorrect	7
Total	20


Overall weighted human score: 47.50%

Fully correct translation rate: 30.00%
Category-Level Comparison
Category	Weighted human score
Hausa proverbs	28.57%
Contemporary figurative expressions	91.67%


The difference was approximately 63.10 percentage points.

The model performed better on the selected contemporary expressions than on the selected traditional-style proverbs. However, differences in expression construction, familiarity, difficulty and annotation may contribute to this result.
Expanded Dataset Correlation Analysis
Metric	Pearson correlation	Spearman correlation
BLEU	0.0282	0.0594
chrF	0.5412	0.5333
MiniLM semantic similarity	0.0982	0.0973


Among the three metrics, chrF demonstrated the strongest positive association with human ratings in the expanded development sample.

These findings remain exploratory and require validation using larger, independently evaluated datasets.

Notebook: [Semantic Evaluation and Dataset Expansion](notebooks/04_semantic_evaluation_and_dataset_expansion.ipynb)

Dataset: [Expanded Semantic Development Dataset](data/hausa_proverbs_semantic_development.csv)
Day 5 — Gradient Descent and Context-Assisted Translation
Date: December 3, 2026

This stage explored foundational machine learning optimization concepts and investigated whether additional Hausa linguistic context improves figurative translation.
Dataset Splitting
A synthetic dataset containing 100 example identifiers was used to demonstrate reproducible dataset splitting.
Dataset split	Examples
Training	80
Validation	10
Test	10


No overlapping identifiers were found between the three splits.

The actual HausaBridge development dataset was not treated as an independent test set.
Gradient Descent Experiment
A simple mathematical optimization experiment investigated the effect of different learning rates over 20 gradient descent iterations.
Learning rate	Final loss
0.01	44.570040
0.1	0.013292
0.5	0.000000
1.1	146977.156797


A learning rate of 0.5 reached the optimum in this specific quadratic optimization problem, while a learning rate of 1.1 caused divergence.

These results illustrate optimization principles and do not establish an optimal learning rate for neural machine translation models.
Context-Assisted Translation Experiment
Research question: Can additional Hausa linguistic context improve the preservation of figurative meaning without updating the model's parameters?

Five previously unsuccessful proverb translations were selected from the development dataset.

Each expression was evaluated under three conditions:
- Condition A: Proverb without additional context.
- Condition B: Proverb with a short contextual phrase.
- Condition C: Proverb with a complete situational sentence.
A total of 15 translation outputs were generated using the same pretrained model and generation settings.

Short contexts were supplied by a native Hausa speaker. Situational contexts were AI-drafted and native-speaker-reviewed.
Experimental Results
Metric	Baseline	Short context	Situational context
Total expressions	5	5	5
Extractable	5	3	0
Omitted	0	1	4
Fused	0	0	1
Uncertain	0	1	0
Extraction rate	100%	60%	0%
Omission rate	0%	20%	80%
Conditional weighted score	10%	0%	Undefined
End-to-end weighted score	10%	0%	0%


Paired Comparison
Outcome	Short context	Situational context
Improved	0	0
Unchanged	4	4
Deteriorated	1	1


Neither context-assisted condition improved the end-to-end scores under the adopted evaluation protocol.

The four unchanged expressions already had zero baseline scores, creating a floor effect that prevented further numerical deterioration.
Translation Completeness Visualization

Interpretation
The findings suggest that additional context may introduce translation completeness problems in this experimental setup.

Four situational-context outputs appeared to omit the proverb entirely, while one combined the context and proverb into a fused translation.

The mechanism responsible for this behavior has not been established.

Original and reviewed annotations are preserved to support research transparency.

Notebook: [Context-Assisted Translation](notebooks/05_context_assisted_translation.ipynb)

Experimental datasets:
- [Raw Translation Outputs](data/hausa_context_experiment_raw.csv)
- [Annotated Translation Outputs](data/hausa_context_experiment_annotated.csv)
- [Experimental Summary](data/hausa_context_experiment_summary.csv)
- [Paired Comparison](data/hausa_context_experiment_paired.csv)
Day 6 — Neural Network Training and Generalization
Date: December 4, 2026

To develop the foundations required for neural machine translation fine-tuning, a small feedforward neural network was implemented and trained using PyTorch.
Experimental Configuration
- Mathematical target: y = x²
- Training examples: 100
- Architecture: 1 → 16 → 16 → 1
- Trainable parameters: 321
- Activation function: ReLU
- Optimizer: Adam
- Learning rate: 0.01
- Training epochs: 500
- Hardware: CPU
Results
Metric	Result
Initial training MSE	17.336542
Final training MSE	0.001415
Training loss reduction	99.9918%
Interpolation MSE	0.000895
Extrapolation MSE	15.626312
Interpolation MAE	0.028023
Extrapolation MAE	3.319975


Training Performance

Generalization Performance

Key Findings
The trained network accurately approximated the quadratic relationship within its training range but demonstrated substantially higher errors outside that range.

The model was successfully saved and restored, reproducing its original predictions within numerical tolerance.

These results demonstrate the importance of independent evaluation when investigating model generalization.
Research Limitations
This educational experiment used synthetic data, one architecture, one training configuration, and ten deliberately selected evaluation examples. It does not establish translation performance or generalization across all neural networks.
Research Artifacts
- [Experiment notebook](notebooks/06_neural_networks_and_backpropagation.ipynb)
- [Experimental results](experiments/quadratic/)
- [Saved model](models/quadratic_model.pth)
This experiment provides foundational training experience for future HausaBridge fine-tuning experiments.
Day 7 — Translation Training and Fine-Tuning Preparation
Date: December 5, 2026
Research Objectives
- Understand logits and Softmax probabilities.
- Investigate cross-entropy loss.
- Implement teacher-forcing alignment.
- Apply padding and label masking.
- Prepare actual NLLB translation batches.
- Investigate dataset leakage prevention.
- Implement synthetic Low-Rank Adaptation.
- Verify actual NLLB forward propagation.
Demonstration Dataset
Five AI-assisted Hausa-English translation
pairs were reviewed and approved by a
native Hausa speaker.
Metric	Result
Translation pairs	5
Metadata columns	9
Missing values	0
Duplicate pair IDs	0
Native speaker approvals	5
Normalized exact source overlap with development dataset	0


Tokenization Results
Metric	Hausa	English
Valid tokens	44	44
Average sequence length	8.80	8.80
Padding percentage	26.67%	20.00%



Low-Rank Adaptation Experiment
A simplified LoRA implementation was
developed using PyTorch.
Metric	Result
Original matrix parameters	1,048,576
LoRA rank	8
LoRA alpha	16
Trainable adapter parameters	16,384
Trainable parameter reduction	98.4375%
Initial MSE	1.438935
Updated MSE	1.437612


The frozen weight matrix remained unchanged
after one synthetic optimization step.

Actual NLLB Forward Propagation
The pretrained NLLB-200-distilled-600M model
was loaded successfully on a Tesla T4 GPU
using FP16 precision.
Metric	Result
Model parameters	615,073,792
Allocated GPU memory	1.1496 GiB
Logits shape	[5, 11, 256206]
Valid target positions	44
Ignored target positions	11
Model loss	1.16015625
Independent FP32 loss	1.1604669094
Absolute loss difference	0.0003106594


Manual decoder input preparation matched
the model's internal implementation.

Independent cross-entropy calculation
approximately matched the model loss.
Research Significance
Day 7 established a functional preprocessing
and forward-propagation pipeline for future
parameter-efficient translation fine-tuning.
Research Limitations
The demonstration dataset is small.

The LoRA experiment used synthetic data.

Exact duplicate checks do not establish
complete absence of data leakage.

No NLLB fine-tuning was performed.

No translation accuracy improvement
has yet been established.
Research Resources
- [Day 7 notebook](notebooks/07_translation_training_and_finetuning_preparation.ipynb)
- [Demonstration dataset](data/hausa_translation_demonstration.csv)
- [Fine-tuning preparation experiments](experiments/finetuning_preparation/)
Day 8 — Corpus Discovery and Data Quality Assessment
Date: December 6, 2026

HausaBridge investigated an external Hausa-English parallel corpus to assess its suitability for future machine translation research.
Completed Experiments
- External corpus discovery and version tracking
- Structural quality analysis
- Native-speaker semantic annotation
- Automated length-based screening evaluation
- Stratified sampling estimation
- Corpus provenance and licensing documentation
Key Results
Metric	Result
External records sampled	100
Human-reviewed records	20
Length-flagged records	11
Raw semantic score	85.00%
Raw fully correct rate	75.00%
Estimated semantic score	83.67%
Estimated problematic-pair rate	31.67%
Raw screening F1-score	25.00%
Sampling-adjusted screening F1-score	9.375%


Major Research Finding
Length-ratio screening alone was insufficient for reliably identifying semantically problematic translation pairs in the examined sample.

The experiment highlights the importance of native-speaker evaluation, responsible data selection and sampling-aware statistical analysis.
Research Visualization

Research Resources
- [Day 8 notebook](notebooks/08_corpus_discovery_and_data_collection.ipynb)
- [Corpus quality experiment](experiments/corpus_quality/README.md)
Research Integrity
The external corpus assessment remains exploratory. The initial sample is not necessarily representative of the full corpus.

Underlying source permissions remain unverified. No external sentence pairs have been approved for training or redistribution.

No NLLB fine-tuning was performed.
Day 9 — Corpus Cleaning and Linguistic Annotation
Date: December 7, 2026

Day 9 developed a non-destructive, Unicode-aware screening and linguistic annotation workflow using deliberately constructed, AI-assisted examples.
Normalization and Duplicate Detection
- Safe NFC normalization, case folding and whitespace standardization preserved all nine Hausa special characters across ten controlled examples. Destructive ASCII cleaning preserved none and affected six examples.
- Among 12 controlled translation pairs, two exact duplicate occurrences and four normalized duplicate occurrences were identified, leaving eight unique normalized pairs.
- Three sources had multiple target alternatives, affecting nine records. Six unique alternatives were reviewed. Potential conflicts are not necessarily errors; tense/aspect ambiguity remains a limitation.
Near-Duplicate Screening
Among eight controlled comparisons, the 80% SequenceMatcher threshold flagged six, including two identical normalized pairs. A contradictory negation pair scored 87.5% similarity. Textual similarity is not semantic equivalence.

Linguistic Annotation and Simulated Agreement
Ten controlled pairs received preliminary native-speaker ratings. Five AI-assisted classification suggestions were accepted. The weighted semantic score remained 35%; classification refinement did not improve the translations themselves.
Error category	Original	Adjudicated
None	2	2
Omission	2	1
Addition	1	2
Mistranslation	5	1
Negation error	0	2
Misalignment	0	1
Multiple	0	1
Uncertain	0	0


Simulated agreement metric	Result
Comparisons	10
Observed agreement	80%
Expected chance agreement	35%
Unweighted Cohen's Kappa	0.6923
Linear weighted Kappa	0.7727
Quadratic weighted Kappa	0.8507


These simulated annotations demonstrate methodology, not independent human reliability.

Integrated Corpus Screening Pipeline
The six-stage workflow combines structural validation, normalization, duplicate detection, potential conflict detection, near-duplicate screening and review status assignment.
Metric	Result
Original and retained records	20
Structural issues	4
Hausa special character preservation	100%
Exact duplicate occurrences	1
Normalized duplicate occurrences	2
Potential conflict records	8
Unique valid sources	11
Pairwise comparisons	55
Near-duplicate comparisons at 80%	4
Near-duplicate affected records	7
Records requiring review	15 (75%)
Records passing screening	5 (25%)
Records deleted	0
Training-approved records	0



Similarity threshold	Flagged comparisons	Review rate
70%	6	75%
80%	4	75%
85%	2	70%
90%	1	65%
95%	0	60%
100%	0	60%


Reducing review workload does not establish better screening quality. The threshold and review priority are exploratory. All original records were preserved, and passing screening does not establish training eligibility.
Research Artifacts and Integrity
Fifteen research CSV tables and five PNG figures were exported. All 20 passed readability and structural checks; SHA-256 fingerprints matched the archived copies. A separate integrity manifest records these fingerprints. These checks do not establish semantic correctness or redistribution rights.
- [Day 9 notebook](notebooks/09_corpus_cleaning_and_linguistic_annotation.ipynb)
- [Corpus cleaning experiments](experiments/corpus_cleaning/README.md)
- [Artifact integrity manifest](experiments/corpus_cleaning/artifact_integrity_manifest.csv)
No external corpus records were used in these controlled experiments. The protected development dataset and demonstration pairs remain separate. No NLLB fine-tuning was performed.
Day 10 — Dataset Splitting and Data Leakage
[Notebook](notebooks/10_dataset_splitting_and_data_leakage.ipynb) · [Detailed experiment documentation](experiments/dataset_splitting/README.md)
Research question
Can group-aware partitioning reduce detectable cross-split overlap in a controlled Hausa–English corpus without deleting records?
Seven experiments
1. Controlled corpus: 30 AI-assisted parallel records, ten predefined groups of three; 25 unique raw sources, ten unique targets, no missing values. Separate from the protected development and demonstration datasets; not an independent linguistic benchmark.
2. Random splitting: 24/3/3 train/validation/test records; five groups cross partitions, affecting 15/30 records. All six evaluation records share training groups. No record ID overlap.
3. Exact leakage: two of six evaluation records share exact source/pair text with training; all six share target text. Target overlap alone is not proof of harmful leakage.
4. Normalization: NFC, casefold and whitespace normalization preserve punctuation and all 15 observed Hausa special characters. Unique sources decrease from 25 to 18. Normalized pair overlap increases from 2/6 to 4/6 (33.33 percentage points; 100% relative increase).
5. Similarity screening: SequenceMatcher on normalized sources; 144 evaluation–training comparisons, ten same-group comparisons. At 75%, TP=9, FP=0, FN=1, TN=134, precision=100%, recall=90%, F1=94.74%. At 80%, five of six evaluation records are flagged. A separate six-comparison semantic stress test at 75% yields TP=3, FP=2, FN=0, TN=1, precision=60%, recall=100%, F1=75%, accuracy=66.67%. Both false positives are negation examples. Labels are provisional; threshold selection and evaluation use the same controlled data.
6. Group-aware splitting: GroupShuffleSplit yields 24/3/3 records, eight/one/one groups. Validation G02, test G09. No predefined groups cross partitions. All nine evaluated overlap measures fall to zero; all records retained.
7. Exports and structural audit: random splitting fails the group-isolation check (5/6 checks pass); group-aware splitting passes all six checks. The initial archive passed 27/27 hash checks. A naming error was corrected by exporting the full 144 comparisons and six best matches separately. Corrected export target: 23 research CSVs, five PNGs and one manifest; regenerated archive verification pending confirmation.
Comparison
Metric	Random	Group-aware
Cross-partition groups	5	0
Group overlap rate	50%	0%
Affected records	15	0
Exact source overlap	33.33%	0%
Exact target overlap	100%	0%
Exact pair overlap	33.33%	0%
Normalized source overlap	66.67%	0%
Normalized target overlap	100%	0%
Normalized pair overlap	66.67%	0%
Similarity flags at 75%	100%	0%
Similarity flags at 80%	83.33%	0%
Evaluation records sharing training groups	100%	0%
Maximum character similarity	100%	64%
Record retention	100%	100%


Text overlap rates use six evaluation records per strategy; group overlap uses ten groups. Evaluation sentences differ between strategies.
Research integrity
No training-approved records, no actual NLLB fine-tuning, and no independent test set. Group isolation is a structural safeguard, not proof of semantic independence or legal permission. The corrected archive must be verified before publication.

Human Evaluation Methodology
Translations are evaluated according to their preservation of intended meaning.
Rating	Interpretation
0	Incorrect translation
1	Partially correct translation
2	Correct translation


The weighted human score is calculated as the sum of human ratings divided by the maximum possible score, multiplied by 100.

This weighted score is distinct from the percentage of fully correct translations.

For contextual translation experiments, extraction failures are recorded separately from incorrect but extractable translations.

Annotations are currently provided by one native Hausa speaker with AI-assisted review. They have not been independently validated by multiple annotators.
Repository Structure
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
│   └── 10_dataset_splitting_and_data_leakage.ipynb
├── experiments/
│   ├── quadratic/
│   │   ├── README.md
│   │   ├── quadratic_training_history.csv
│   │   ├── quadratic_generalization_results.csv
│   │   └── quadratic_experiment_summary.csv
│   ├── finetuning_preparation/
│   │   ├── README.md
│   │   ├── nllb_tokenization_analysis.csv
│   │   ├── lora_rank_comparison.csv
│   │   ├── nllb_decoder_alignment.csv
│   │   └── day7_experiment_summary.csv
│   ├── corpus_quality/
│   │   ├── README.md
│   │   ├── corpus_provenance.csv
│   │   ├── corpus_quality_summary.csv
│   │   ├── annotation_group_summary.csv
│   │   ├── screening_confusion_matrix.csv
│   │   ├── adjusted_confusion_matrix.csv
│   │   └── screening_metrics_comparison.csv
│   ├── corpus_cleaning/
│   │   ├── README.md
│   │   ├── annotation_kappa_summary.csv
│   │   ├── artifact_integrity_manifest.csv
│   │   ├── duplicate_detection_results.csv
│   │   ├── linguistic_annotation_results.csv
│   │   ├── linguistic_error_summary.csv
│   │   ├── near_duplicate_comparisons.csv
│   │   ├── near_duplicate_threshold_summary.csv
│   │   ├── normalization_summary.csv
│   │   ├── pipeline_audit_summary.csv
│   │   ├── pipeline_near_duplicate_matches.csv
│   │   ├── pipeline_review_status_summary.csv
│   │   ├── pipeline_screening_results.csv
│   │   ├── pipeline_threshold_sensitivity.csv
│   │   ├── simulated_annotation_agreement.csv
│   │   ├── translation_conflict_review.csv
│   │   └── translation_conflict_summary.csv
│   └── dataset_splitting/
│       ├── README.md
│       ├── controlled_splitting_corpus.csv
│       ├── random_split_assignments.csv
│       ├── random_split_summary.csv
│       ├── random_group_overlap.csv
│       ├── exact_cross_split_overlap.csv
│       ├── exact_leakage_results.csv
│       ├── exact_leakage_summary.csv
│       ├── normalized_splitting_corpus.csv
│       ├── normalized_leakage_results.csv
│       ├── normalization_leakage_summary.csv
│       ├── group_aware_split_assignments.csv
│       ├── group_aware_split_summary.csv
│       ├── combined_split_audit.csv
│       ├── splitting_strategy_comparison.csv
│       ├── strategy_group_overlap.csv
│       ├── random_group_distribution.csv
│       ├── group_aware_distribution.csv
│       ├── structural_integrity_comparison.csv
│       ├── day10_experiment_summary.csv
│       ├── cross_split_similarity_comparisons.csv
│       ├── source_similarity_best_matches.csv
│       ├── similarity_threshold_sensitivity.csv
│       ├── semantic_stress_test.csv
│       └── artifact_integrity_manifest.csv
├── models/
│   ├── README.md
│   └── quadratic_model.pth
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
    ├── annotation_agreement_comparison.png
    ├── corpus_cleaning_pipeline_results.png
    ├── hausa_normalization_comparison.png
    ├── linguistic_error_distribution.png
    ├── near_duplicate_threshold_sensitivity.png
    ├── exact_cross_split_leakage.png
    ├── normalized_cross_split_leakage.png
    ├── similarity_threshold_sensitivity.png
    ├── splitting_strategy_leakage_comparison.png
    └── sentence_group_distribution_comparison.png
Current Project Status
- Research days documented: 10
- Research notebooks: 10 (Day 10 publication pending)
- Protected development expressions: 20
- Separate translation demonstration pairs: 5
- External corpus records assessed: 100
- External corpus records manually reviewed: 20
- External records approved for training: 0
- Baseline translation evaluation: Completed
- Semantic and contextual evaluation: Completed
- Neural network training experiments: Completed
- NLLB fine-tuning preparation: Completed
- Exploratory corpus quality assessment: Completed
- Controlled corpus screening: Completed
- Controlled pipeline records retained: 20/20
- Controlled pipeline records requiring review: 15
- Day 9 research artifacts: 20 plus one integrity manifest
- Day 10 controlled splitting records: 30 retained
- Day 10 corrected exports: 23 research CSVs and five PNGs; regenerated manifest and archive verification pending
- Day 10 group-aware structural audit: 6/6 checks passed
- Training-approved corpus records: 0
- Actual NLLB fine-tuning: Pending
- Independent held-out translation evaluation: Pending
- External corpus permission verification: Pending
Last updated: December 8, 2026
Research Checklist
- [x] Baseline translation evaluation
- [x] Hausa and English tokenization analysis
- [x] Input embedding analysis
- [x] Initial proverb dataset development
- [x] Transformer architecture investigation
- [x] Attention visualization
- [x] BLEU and chrF evaluation
- [x] Semantic similarity evaluation
- [x] Development dataset expansion
- [x] Category-level comparison
- [x] Gradient descent experiments
- [x] Context-assisted translation pilot experiment
- [x] Neural network training and generalization
- [x] Synthetic LoRA and NLLB forward-pass verification
- [x] Exploratory external corpus quality assessment
- [x] Stratified sampling and screening evaluation
- [x] Corpus provenance documentation
- [x] Unicode-aware corpus normalization
- [x] Duplicate and conflict screening
- [x] Linguistic error categorization
- [x] Simulated annotation agreement
- [x] Integrated screening and threshold sensitivity
- [x] Research artifact integrity checks
- [x] Group-aware dataset partitioning and leakage auditing
- [ ] Corrected Day 10 archive verification and publication
- [ ] External corpus permission verification
- [ ] Larger and more diverse dataset development
- [ ] Independent native-speaker annotation
- [ ] Independent test dataset construction
- [ ] Fine-tuning experiments
- [ ] Comparative evaluation of additional translation models
- [ ] Research report preparation
Research Limitations
- The current development dataset contains only 20 expressions.
- Examples were not randomly sampled from the broader Hausa language.
- Annotations are based on one native speaker with AI-assisted review.
- Human evaluation was not blinded.
- Independent inter-annotator agreement has not been measured.
- The historical and reviewed ratings are not always identical.
- English reference meanings may not capture every valid interpretation.
- The provenance and traditional status of all expressions have not been independently verified.
- Most translation experiments use a single pretrained model.
- Contextual inputs differ in wording, length, content and authorship.
- No independent test set or formal statistical significance testing has been completed.
- The external corpus assessment uses a convenience sample of 100 records, with 20 manually reviewed.
- Sampling-adjusted estimates lack confidence intervals and do not establish full-corpus performance.
- Underlying external corpus permissions remain unverified.
- Day 9 controlled samples are deliberately constructed and not representative.
- Simulated agreement does not establish independent annotation reliability.
- Similarity thresholds and review priorities are not validated; pairwise comparison counts grow quadratically.
The reported findings should therefore be interpreted as exploratory research rather than general conclusions about Hausa machine translation.
- Day 10 uses constructed groups and a small controlled corpus; similarity thresholds are not independently validated.
- Different evaluation records across split strategies prevent model-performance comparisons.
Future Work
Future stages of HausaBridge will investigate:
- Leakage-aware corpus splitting and independent evaluation.
- Permission verification before training-data selection.
- Larger Hausa figurative-language datasets.
- Improved linguistic annotation and provenance documentation.
- Multiple independent native-speaker evaluations.
- Alternative contextual translation methods.
- Fine-tuning multilingual translation models.
- Evaluation of translation completeness and semantic preservation.
- Comparisons between pretrained and adapted translation systems.
- Construction of an independently evaluated Hausa figurative-language benchmark.
References and Resources
- NLLB-200 Model
- No Language Left Behind Research Paper
- Attention Is All You Need
- MiniLM Sentence Transformer
- Hugging Face Transformers
- PyTorch
- SacreBLEU
License
Original project code is provided under the MIT License.

Third-party models, libraries and external resources remain subject to their respective licenses and usage conditions. Dataset redistribution rights and expression provenance require further review.
Acknowledgments
HausaBridge is an independent educational research project combining native Hausa linguistic knowledge, hands-on programming, experimental analysis and AI-assisted learning and research guidance.

The project is committed to transparent documentation, responsible AI development and the inclusion of African languages in artificial intelligence research.
Project started: November 29, 2026

Last research update: December 8, 2026

Status: Active development and exploratory research.
