# Adaptive Cascaded Grading (ACG)

## Overview

Adaptive Cascaded Grading (ACG) is a risk-aware and resource-efficient framework for automated assessment of Arabic open-ended responses using small language models and selective human referral.

Qwen3-4B is the primary grader and ASL-4B-v1 is selectively invoked as the secondary grader, followed by optional human referral. The notebook reproduces decision-layer experiments using existing model scores, not original LLM inference or post-referral human grades.

## Original Dataset

The Arabic Automated Essay Scoring (AR-AES) dataset contains 2,046 Arabic student responses and is publicly available under the Creative Commons Attribution 4.0 International (CC BY 4.0) license:

https://huggingface.co/datasets/Rnghazawi-NLP/AR-AES

The prepared experimental dataset contains 1,356 eligible dual-graded responses. It additionally contains processed assessment information and previously generated model scores required by the decision-layer experiments. Original student responses, individual assessment records and private model predictions are not redistributed through this repository.

## Experimental Models

- Primary model: `Qwen/Qwen3-4B`
- Secondary model: `saai-sa/ASL-4B-v1`
- Ensemble weights: 0.5 and 0.5
- Risk threshold: 0.20
- Random seed: 42

## Framework

The framework uses predicted primary grading error to selectively invoke the secondary model, then predicted residual risk to selectively refer responses to a human assessor. Terminal actions are acceptance of the primary grade, acceptance of the ensemble grade, or human referral.

| Profile | Secondary Model Limit | Human Referral Limit |
|---|---:|---:|
| ACG Efficient | 40% | 5% |
| ACG Balanced | 60% | 15% |
| ACG Reliable | 60% | 20% |

Resource limits apply during validation-based profile selection and are not guaranteed on unseen evaluation data.

## Repository Contents

- Experimental Jupyter notebook
- Initial configuration and frozen decision protocol
- Protocol checksum and experimental manifests
- Original and separately labelled reproduced aggregate results
- Manuscript figures
- Dependency requirements and reproducibility instructions

## Setup

Original recorded environment: Python 3.13.18, scikit-learn 1.6.1. CPU execution is sufficient. Other dependency versions are suggested or unpinned, not a verified full environment lock.

```bash
python -m pip install -r requirements.txt
jupyter lab
```

Open `notebooks/Arabic_AES_ACG.ipynb` and run all cells sequentially after supplying the required input artifacts. Set `ACG_INPUT_DIR` to override the default input directory.

## Required Inputs

Place the following original artifacts in `Adaptive_Cascade_v1/`:

| File | Availability |
|---|---|
| `ACG_Dataset.csv` | Not distributed |
| `ACG_Final_Protocol.sha256` | Included |
| `Step_02_Manifest.json` | Included |
| `Step_03_Manifest.json` | Included |
| `ACG_Initial_Config.json` | Included |
| `ACG_Final_Protocol.json` | Included |

Optional original validation predictions: `Step_02_Validation_Predictions.csv`, `Step_03_Validation_Predictions.csv`.

The notebook verifies the original protocol and dataset checksums. Do not bypass these checks. The prepared dataset is not distributed pending confirmation of applicable data permissions. The public dataset and repository alone are insufficient to reproduce every experiment without the prepared inputs. No student-level data or response-level assignments are distributed in this package.

## Experimental Design

| Partition | Responses |
|---|---:|
| Training | 807 |
| Validation | 279 |
| Historical test | 270 |
| Total | 1,356 |

The protocol includes ten primary-model features, twenty-seven expanded features, six supervised decision predictors, validation-only predictor and threshold selection, three frozen profiles, matched-referral baselines, ablations, cluster bootstrap, Holm-adjusted significance testing and exploratory leave-one-question-out (LOQO) evaluation.

The historical test was previously examined and is not a completely untouched external test set. LOQO uses globally selected thresholds and is exploratory rather than fully independent nested validation.

## Main Experimental Results

ACG Balanced on the historical test partition:

| Metric | Result |
|---|---:|
| Test responses | 270 |
| Secondary model invocations | 110 |
| Secondary model invocation rate | 40.74% |
| Human referrals | 40 |
| Human referral rate | 14.81% |
| Automatic coverage | 85.19% |
| MAE | 0.1266 |
| RMSE | 0.1749 |
| Quadratic weighted kappa | 0.8065 |
| Residual risk rate | 6.96% |
| Estimated inference runtime saving | 34.04% |

Accuracy and residual risk metrics concern automatically accepted responses only. Human referrals represent decisions to request human assessment, not observed human intervention outcomes. Estimated runtime savings are relative to the static two-model ensemble and exclude human assessment time and additional operational overhead.

## Results and Figures

`results/` contains original aggregate CSV tables and separately labelled reproduced aggregate tables. `figures/` contains manuscript figures covering the framework architecture, matched-referral comparisons, component analysis and cross-question evaluation.

New runs write to `ACG_Reproduction_Results/`, excluded from Git because outputs include response-level assignments.

## Reproducibility Verification

All code cells executed successfully against the original private inputs using Python 3.13.5 and scikit-learn 1.8.0. Original validation predictions matched within the notebook tolerance; historical test, bootstrap and pooled LOQO metrics reproduced to reported precision. The original environment differs from the verification environment. This establishes successful reproduction of decision-layer experiments in the tested environment, not exact reconstruction of the original software environment.

## Scope of Reproducibility

The following are outside the scope of the supplied notebook:

- Regeneration of original Qwen3-4B and ASL-4B-v1 grading predictions.
- Reconstruction of the complete prepared experimental dataset from the public dataset alone.
- Actual human assessment following referral and evaluation of post-referral grades.
- Measurement of operational human assessment costs.

## Research Ethics and Data Privacy

No new student responses were collected for the reported experiments. The repository does not redistribute original student responses, individual assessment records, private model predictions or response-level assignments. Users must comply with applicable dataset and model usage conditions, institutional requirements and data protection obligations.

## Data and Code Availability

Original AR-AES dataset: https://huggingface.co/datasets/Rnghazawi-NLP/AR-AES

This repository provides experimental code, configuration files, frozen decision protocol, aggregate results, figures and reproducibility instructions. An anonymized version is provided for double-blind peer review.

## License

The original AR-AES dataset is distributed under CC BY 4.0. This license does not automatically apply to the research software. No separate software license has yet been granted. A code license should be selected after confirming ownership and applicable data, model and third-party software conditions.

## Release Status

The experimental configuration and decision protocol have been frozen. The reported decision-layer results have been reproduced using the original prepared inputs. Keep the original repository private during manuscript preparation and double-blind review. Do not upload raw student responses or private model outputs without permission.

## Acknowledgements

The authors acknowledge the developers of the AR-AES dataset, Qwen3-4B, ASL-4B-v1 and the open-source Python scientific computing libraries used in this research.
