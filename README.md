# Adaptive Cascaded Grading (ACG)

## Overview

This repository accompanies the manuscript:

**Adaptive Cascaded Grading: A Risk-Aware Framework for Reliable and Resource-Efficient Assessment of Arabic Open-Ended Responses**

The proposed framework combines two language models, risk-aware model escalation, and selective human referral for automated assessment of Arabic open-ended responses.

## Repository Structure

| File or Directory | Description |
|---|---|
| `ACG_Experiments.ipynb` | Final experimental evaluation and statistical analysis |
| `Adaptive_Cascade_v1/` | Research dataset and experimental protocols |
| `ACG_Results/` | Experimental results, statistical analyses, and figures |
| `historical_pipeline/` | Upstream data preparation, model inference, feature extraction, and input generation notebooks |
| `requirements.txt` | Dependencies for the final experiments |
| `requirements-inference.txt` | Dependencies for model inference |
| `DATA_AVAILABILITY.md` | Dataset source, attribution, and licensing |
| `SHA256SUMS.txt` | File integrity verification |

## Dataset

The research dataset contains 1,356 Arabic student responses across six examination questions and nine class groups.

The original AR-AES dataset is publicly available under the CC BY 4.0 licence.

Source: https://huggingface.co/datasets/Rnghazawi-NLP/AR-AES

See `DATA_AVAILABILITY.md` for attribution and licensing information.

## Language Models

- Primary model: Qwen/Qwen3-4B
- Secondary model: saai-sa/ASL-4B-v1

## Reproducing the Final Experiments

1. Clone or download this repository.
2. Install the dependencies listed in `requirements.txt`.
3. Open `ACG_Experiments.ipynb`.
4. Configure the input and output paths according to the notebook instructions.
5. Run the notebook cells sequentially.

The final experiments use stored model-generated grades and extracted features. Repeating language model inference is not required to reproduce the downstream evaluation.

## Upstream Pipeline

The `historical_pipeline/` directory contains five notebooks covering:

1. Data preparation and language model inference.
2. Statistical analysis.
3. Dual-risk modeling.
4. ASL risk modeling.
5. ACG input generation.

See `historical_pipeline/README.md` for additional instructions.

The upstream notebooks document the original development pipeline. Their adapted execution paths have not been independently validated through a complete end-to-end rerun.

## Evaluation

The final evaluation includes:

- Human inter-rater agreement.
- Nested cross-question validation.
- Nested cross-class validation.
- Matched-coverage baseline comparisons.
- Component-level analysis.
- Bootstrap confidence intervals and statistical significance testing.
- Risk-tolerance sensitivity analysis.
- Human disagreement analysis.
- Question-level and gender-based analysis.
- Computational efficiency analysis.

## Research Integrity

Experimental protocols and file integrity information are provided to support transparency and