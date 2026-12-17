# HausaBridge — Day 15

## Research Consolidation and Model Improvement Strategy

Researcher: Darma

Run ID: 20261217_185905_287687

## Research Objective

Consolidate previous fine-tuning, automatic evaluation
and human linguistic evaluation findings to establish
evidence-informed future research priorities.

## Source Experiments

- Day 12: Controlled NLLB LoRA fine-tuning.
- Day 13: Automatic figurative translation evaluation.
- Day 14: Human semantic evaluation.

A total of 89 historical artifact hashes were verified.

## Human Evaluation Findings

Weighted human semantic score change:
+0.00 percentage points.

- Improved expressions: 2
- Unchanged expressions: 16
- Declined expressions: 2

Both models achieved identical weighted human semantic scores.

## Semantic Failure Analysis

- Correctness preserved:
  10

- Failures resolved:
  2

- New semantic failures:
  2

- Persistent semantic failures:
  6

## Annotation Consistency

Identical model outputs: 3

Identical outputs with different human ratings:
0

Original human ratings were preserved.

A secondary sensitivity analysis excludes identical-output
rating disagreements without modifying original annotations.

## Future Research Priorities

Highest observed severity-weighted error priorities:

LITERAL

The priority score is an exploratory planning heuristic
rather than an independently validated measure of
linguistic importance.

## Proposed Corpus Expansion

A future 200-record corpus is proposed:

- Ordinary sentences: 80
- New figurative expressions: 60
- Semantic contrast examples: 40
- Cultural context examples: 20

No new corpus records were collected or approved today.

Protected development expressions remain excluded
from future training.

## Future Experimental Design

Compare pretrained NLLB, ordinary-language adaptation
and mixed-corpus adaptation using controlled training
budgets and a common independently unseen evaluation set.

## Research Integrity

- Historical artifact verification: passed
- Experimental continuity: verified
- Additional optimizer steps: zero
- New human annotations: zero
- Original annotations modified: false
- Future intervention effectiveness: unverified

## Limitations

The previous evaluation dataset is small and has been
examined repeatedly.

The human evaluation relies on one researcher.

The proposed corpus proportions and severity weights
are exploratory design decisions.

Observed failure patterns do not establish the causes
of model behavior.

The proposed interventions have not been experimentally
tested and cannot be claimed to improve translation.

## Next Research Stage

Develop new, independently reviewed figurative-language
resources with explicit provenance and training permission.
