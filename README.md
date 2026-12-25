# Adaptive Cascaded Grading (ACG)

Research artifact for risk-aware Arabic open-ended response grading. Qwen3-4B is the primary grader; ASL-4B-v1 is selectively invoked, followed by optional human referral. The notebook reproduces decision-layer experiments from existing model scores, not LLM inference or post-referral human grades.

## Setup
Original recorded environment: Python 3.13.18, scikit-learn 1.6.1. CPU execution is sufficient. Other dependency versions are suggested or unpinned, not a verified full environment lock.

```bash
python -m pip install -r requirements.txt
jupyter lab
```

Open `notebooks/Arabic_AES_ACG.ipynb` and run all cells after supplying the missing artifacts below. Set `ACG_INPUT_DIR` to override the default input directory.

## Required inputs
Place the following original artifacts in `Adaptive_Cascade_v1/`:

- `ACG_Dataset.csv` (not distributed; restricted pending data permission)
- `ACG_Final_Protocol.sha256` (included; original checksum)
- `Step_02_Manifest.json` (included)
- `Step_03_Manifest.json` (included)
- `ACG_Initial_Config.json` (included)
- `ACG_Final_Protocol.json` (included)

Optional original validation predictions: `Step_02_Validation_Predictions.csv`, `Step_03_Validation_Predictions.csv`. The notebook verifies the original protocol and dataset checksums. Do not bypass these checks. No student-level data or assignments are distributed in this package.

## Experiments
807 training, 279 validation, 270 historical test responses. Six decision predictors, validation-only threshold selection, three frozen profiles, matched-referral baselines, ablations, cluster bootstrap and exploratory leave-one-question-out transfer. The historical test was previously examined; LOQO uses globally selected thresholds. Metrics concern automatically accepted responses only. Resource limits apply to validation selection, not guaranteed test budgets.

`results/` contains original aggregate CSV tables and separately labelled reproduced aggregate tables. `figures/` contains supplied manuscript figures. New runs write to `ACG_Reproduction_Results/`, excluded from Git because outputs include response-level assignments.

## Release status
All code cells executed successfully against the original private inputs using Python 3.13.5 and scikit-learn 1.8.0. Original validation predictions matched within the notebook tolerance; historical test, bootstrap and pooled LOQO metrics reproduced to reported precision. Original environment differs from the verification environment. Keep private during preparation and double-blind review. No license is granted by this draft; select a code license after confirming ownership and data/model terms. Do not upload raw student responses or private model outputs without permission.
