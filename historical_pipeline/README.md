# Adaptive Cascaded Grading — upstream research notebooks

This is a cleaned archival copy of the five supplied upstream notebooks, not a validated end-to-end release. Run in numerical order in separate kernels. Notebook 06 (final experiments) was not supplied in this batch and must be added separately.

Set `ACG_PROJECT_ROOT` to the same absolute directory in every notebook before running the setup cell. In Colab, mount Drive manually if desired. Notebook 01 requires a CUDA GPU and downloads the ARAES dataset and pinned model revisions; its installation cell retains the original package constraints. Notebook 03 creates a new timestamped run directory: set `ACG_DUAL_RISK_RUN_ID` to that directory name before running 04 and 05. The default identifies the original archived run.

| Notebook | Main artifact |
|---|---|
| 01 | Final_Research_v1 (checkpoints, split manifest, predictions) |
| 02 | Final_Research_v1/Supplementary_Statistics |
| 03 | Dual_Risk_Final_Results/<run_id> |
| 04 | Dual_Risk_ASL_Experiment |
| 05 | Unified_Framework_v1 and Adaptive_Cascade_v1 |

Original experimental and exploratory stages, frozen hashes and assertions are retained. Some hashes are tied to original artifacts; regenerated inference scores, timing or serialization may differ and cause an intentional stop. Do not bypass checks to claim reproduction. Original archived inputs and compatible environment may be required. No datasets, student answers, checkpoints or generated results are bundled. Saved cell outputs and notebook metadata were cleared. Review source and data permissions before public release. Python syntax and notebook structure were checked; no experiments were executed. The original notebooks remain unchanged.
