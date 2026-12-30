# Adaptive Cascaded Grading (ACG)

Risk-aware and resource-efficient assessment of Arabic open-ended responses.

## Revised experiments

This revision supersedes the earlier fixed-split evaluation. It uses 1,356 dual-graded AR-AES responses, stored Qwen3-4B and ASL-4B grades, nested leave-one-question-out (six outer folds) and nested leave-one-class-group-out (nine outer folds). Predictor and threshold selection uses inner out-of-fold predictions; duplicate groups crossing outer evaluation boundaries are excluded from training. The primary operating profile is Balanced.

| Protocol | Coverage | MAE | Estimated inference time saving |
|---|---:|---:|---:|
| Cross-question, Balanced | 87.17% | 0.1490 | 29.05% |
| Cross-class, Balanced | See Group_Results.csv | 0.1281 | 31.45% |

The cross-question profile invokes the secondary model 632 times and refers 174 responses. Residual risk among accepted responses is 11.17%. Time savings exclude human review and orchestration overhead.

## Repository contents

- `notebooks/ACG_Revised_Experiments.ipynb`: revised analysis, including sensitivity and extended statistical audit. Outputs cleared for public sharing; portable input and export paths added.
- `Adaptive_Cascade_v1/`: original configuration and integrity manifests required as inputs; not the revised operating thresholds.
- `results/`: original aggregate exports from the revised execution, with SHA-256 manifests and extended audit.
- `figures/`: four figures extracted from the revised manuscript.

## Reproduction

1. Obtain authorized access to the exact derived `ACG_Dataset.csv` used in the experiments. The public AR-AES source is https://huggingface.co/datasets/Rnghazawi-NLP/AR-AES . The derived dataset contains stored model grades and features and is not identical to the public source dataset.
2. Place the derived CSV in `Adaptive_Cascade_v1/` locally. Do not commit it. Expected SHA-256: `d9db4b3d3a2465f24865375732e5e6657de7bee2117689096b55c3a087a61dcc`.
3. Create a Python environment and install dependencies with `python -m pip install -r requirements.txt`.
4. Open the notebook in JupyterLab and run all cells. The notebook accepts the `ACG_INPUT_DIR` environment variable for alternative input locations. The CPU analysis does not repeat LLM inference. Generated outputs are written to `ACG_Revised_Results/`.

The original revised execution manifest reports Python 3.13.18 and scikit-learn 1.6.1. Other exact dependency versions were not recorded in that manifest. The portable notebook has not been re-executed after packaging.

## Results and limitations

`results/Primary_Results.csv` and `results/Group_Results.csv` contain the main comparisons; configuration CSVs record fold-specific selections. `results/Bootstrap.csv` and `results/Extended_Audit/Group_Bootstrap.csv` contain paired comparisons. Sensitivity, human agreement and subgroup exports are also included. Extended audit outputs are exploratory and are not all reported in the manuscript.

This is retrospective internal validation, not independent external validation. Student identifiers are unavailable. Human referral is evaluated without actual human regrading. Bootstrap inference is conditional on fitted policies. Full reproduction requires authorized derived inputs; exact original model revisions and prompt verification remain separate requirements. No individual student records are included in this package.
