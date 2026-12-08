Dataset splitting and leakage auditing — Day 10
Date: December 8, 2026 | Seed: 42

[Research notebook](../../notebooks/10_dataset_splitting_and_data_leakage.ipynb)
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
Figures
- [Exact overlap](../../figures/exact_cross_split_leakage.png)
- [Normalized overlap](../../figures/normalized_cross_split_leakage.png)
- [Threshold sensitivity](../../figures/similarity_threshold_sensitivity.png)
- [Strategy comparison](../../figures/splitting_strategy_leakage_comparison.png)
- [Group distribution](../../figures/sentence_group_distribution_comparison.png)
Reproducibility and limitations
Python 3.13.18, pandas 2.2.3, NumPy 2.4.6, scikit-learn 1.6.1, Unicode 15.1.0. Preserve source ordering, group definitions, split assignments, code and artifact fingerprints. CSV shape and PNG readability checks do not establish scientific validity. Small constructed groups, equal group sizes, provisional labels and different evaluation records limit inference. Zero detected overlap is not proof of zero leakage. No actual NLLB fine-tuning or independent model evaluation was performed. Training-approved records: zero. Verify provenance, licensing and linguistic quality before training or redistribution.

Two separate guided exercises verified a 40-record 60/20/20 group split and detected two overlapping groups in a 12-record structural audit. They are not independent programming assessments.
