# Workflow overview and execution order

## What this page covers

This page documents the **order in which the repository is meant to be used**. It focuses on:

- the major stages of the workflow,
- which files are the entry points for each stage,
- the main inputs and outputs of each stage,
- how the discovery and evaluation branches diverge,
- when figure notebooks should be run.

This page does **not** try to document every parameter of every script. Those details belong in the [Script and notebook reference](Script_and_Notebook_Reference.md).

## How this repo is organized at runtime

A key point from the code is that the repo has three different kinds of executable items.

1. **SWARM generators**
   - Examples: `S00a_*CreateSwarm.sh`, `S00b_*CreateSwarm.sh`, `S02_*CreateSwarm.sh`, `N02_*`, `N03a_*`, `N03b_*`, `N05_Compute_pBOLD.py`, `N06_Compute_GS_Kappa_and_Rho.py`, `N07_Extract_Physio_Regressors.py`, `N13_RunCPMAnalyses.py`.
   - These items typically **write SWARM files and log directories**. They do not, by themselves, complete the expensive computation.

2. **Worker scripts / wrappers that do the actual computation**
   - Examples: `S01_Preproc_Anat.sh`, `code/matlab/run_NORDIC.sh`, `S03_ThermalNoise_Estimation.sh`, `S08_Basic_and_GSR_pipeline_and_ROIextract.sh`, `S09_Tedana_pipelines_and_ROIextract.sh`, `code/bash/compute_pBOLD.sh`, `code/python/GS_kappa_and_rho.sh`, `code/python/GS_physio_exp_var.sh`, `code/python/cpm_batch.sh`.
   - These are usually called from SWARM jobs.

3. **Interactive analysis / figure notebooks**
   - Examples: `N01*`, `N04*`, `N08`, `N09`, `N10*`, `N11`, `N12`, `N14`, `N15`, `N16`, `N17`.
   - These either summarize upstream outputs, create figure artifacts, or build interactive dashboards.

**Important:** the repo contains paired notebook exports (`.py`) and interactive notebooks (`.ipynb`). In this wiki, the file names below refer to the exported `.py` files tracked in the repo, but the paired `.ipynb` notebooks are present and are the interactive entry points.

## Dataset and path conventions used by the current code

The current code assumes a site-specific project root:

- `PRJ_DIR = /data/SFIMJGC_HCP7T/BCBL2024/`

Important subdirectories used repeatedly across the workflow:

| Location | Role in the workflow |
|---|---|
| `openeuro/meica_eval/` | discovery dataset as originally downloaded |
| `openeuro/des003592-download/` | evaluation dataset as originally downloaded |
| `freesurfer/` | FreeSurfer subject folders and SUMA outputs |
| `prcs_data/<SBJ>/D00_PreFreesurfer/` | unifized anatomical input written before `recon-all` |
| `prcs_data/<SBJ>/D01_Anatomical/` | anatomical normalization outputs used by AFNI preprocessing |
| `prcs_data/<SBJ>/D02_NORDIC/` | NORDIC-denoised echoes and thermal-noise outputs |
| `prcs_data/<SBJ>/D03_Preproc_<SES>_NORDIC-<on/off>/` | main AFNI preprocessing outputs, ROI TS, FC, TSNR, pBOLD, GS-related outputs |
| `prcs_data/<SBJ>/D04_Physio/` | physiological regressor outputs created by `physio_calc.py` |
| `code/notebooks/summary_files/` | dataset-level consolidated summary artifacts created by `N08_Gather_Results.py` and some related notebooks |
| `code/notebooks/cache/cpm/` | cached CPM inputs and CPM output pickles |
| `code/notebooks/figures/` | committed figure outputs and previews |

Session naming used by the code:

- **discovery**: `constant_gated`, `cardiac_gated`
- **evaluation**: `ses-1`, `ses-2`

## Canonical execution order

| Step | Stage | Primary entry points | Main inputs | Main outputs / side effects | Notes |
|---|---|---|---|---|---|
| 1 | FreeSurfer reconstruction | [`code/bash/S00a_Freesurfer.discovery.CreateSwarm.sh`](https://github.com/nimh-sfim/me_staticfc/tree/main/code/bash/S00a_Freesurfer.discovery.CreateSwarm.sh); `code/bash/S00a_Freesurfer.evaluation.CreateSwarm.sh` | Raw T1w anatomy in the original download directories | SWARM script + logs; `prcs_data/<SBJ>/D00_PreFreesurfer/<SBJ>_ses-1_T1w.unifize.nii.gz`; FreeSurfer subject directories under `freesurfer/` | The SWARM commands call `3dUnifize` and `recon-all`. |
| 2 | FreeSurfer to SUMA/AFNI conversion | `code/bash/S00b_Freesurfer2AFNI.discovery.CreateSwarm.sh`; `code/bash/S00b_Freesurfer2AFNI.evaluation.CreateSwarm.sh` | Completed FreeSurfer subject folders from step 1 | SWARM script + logs; SUMA/AFNI derivative files under each subject’s FreeSurfer directory | These commands call `@SUMA_Make_Spec_FS`. |
| 3 | Anatomical preprocessing / normalization | `code/bash/S01_Preproc_Anat.discovery.CreateSwarm.sh`; `code/bash/S01_Preproc_Anat.evaluation.CreateSwarm.sh`; worker: `code/bash/S01_Preproc_Anat.sh` | FreeSurfer/SUMA outputs, especially `T1.nii.gz` and `fs_parc_wb_mask.nii.gz` | `prcs_data/<SBJ>/D01_Anatomical/` with the AFNI anatomy products later referenced as `anatSS.<SBJ>.nii.gz`, `anatUAC.<SBJ>.nii.gz`, `anatQQ.<SBJ>.nii.gz`, `anatQQ.<SBJ>.aff12.1D`, `anatQQ.<SBJ>_WARP.nii.gz` | Step 6 depends directly on these outputs. |
| 4 | m-NORDIC denoising | `code/bash/S02_NORDIC_Denosing.discovery.CreateSwarm.sh`; `code/bash/S02_NORDIC_Denosing.evaluation.CreateSwarm.sh`; worker: `code/matlab/run_NORDIC.sh` | Original multi-echo BOLD NIfTI files from the download directories | SWARM script + logs; `prcs_data/<SBJ>/D02_NORDIC/<SBJ>_<SES>_task-rest_echo-<1/2/3>_bold.NORDIC.nii.gz` | This stage creates the NORDIC-on branch used later by S05/S07 and by the thermal-noise comparison. |
| 5 | Thermal-noise estimation | `code/bash/S03_ThermalNoise_Estimation.discovery.CreateSwarm.sh`; `code/bash/S03_ThermalNoise_Estimation.evaluation.CreateSwarm.sh`; worker: `code/bash/S03_ThermalNoise_Estimation.sh` | Original echoes from the download directories + NORDIC-denoised echoes from `D02_NORDIC` | Subject-level thermal-noise mask (`<SBJ>.thermal_noise_mask.nii.gz`), mask size text file, and per-echo thermal-noise text files in `D02_NORDIC` | |
| 6 | AFNI functional preprocessing | Discovery NORDIC-off: `S04_Afni-Preproc-fMRI_discovery-*.sh`; discovery NORDIC-on: `S05_Afni-Preproc-fMRI_discovery-*.sh`; evaluation NORDIC-off: `S06_Afni-Preproc-fMRI_evaluation-*.sh`; evaluation NORDIC-on: `S07_Afni-Preproc-fMRI_evaluation-*.sh` | `D01_Anatomical` outputs, FreeSurfer/SUMA ROIs, and either original or NORDIC-denoised multi-echo BOLD data | Generated `afni_proc.py` scripts and SWARM files; `prcs_data/<SBJ>/D03_Preproc_<SES>_NORDIC-<on/off>/` with AFNI products such as `pb03*`, `pb04*`, motion files, masks, `tedana_fastica/`, and residual time series | This is the main preprocessing fork point. `S04/S06` create the NORDIC-off branch; `S05/S07` create the NORDIC-on branch. |
| 7 | QC scan selection (evaluation only) | `code/notebooks/N00_Revise_QC.py` | AFNI QC outputs / review tables produced after step 6 | `resources/good_scans.txt` | The evaluation dataset index used downstream is read from `resources/good_scans.txt`. |
| 8 | Dataset-specific Power264 atlas preparation and FOV QC | `code/notebooks/N02_PrepapreAtlas_Power264.discovery.py`; `code/notebooks/N02_PrepapreAtlas_Power264.evaluation.py` | Base Power264 atlas resources; `D03_Preproc_<SES>_NORDIC-off` combined data and masks; `resources/good_scans.txt` for the evaluation branch | Dataset-specific atlas folders such as `atlases/Power264-discovery/` and `atlases/Power264-evaluation/`; ROI coordinate CSVs; `*.roi_info.csv`; `*.RemovedROIs.nii.gz`; restricted atlas NIfTI files; generated FOV-check SWARM scripts | These notebooks replace the retired top-level `check_sample_FOV_vs_atlas.sh`. They should be run **after** NORDIC-off preprocessing exists. |
| 9 | Basic and GSR ROI extraction / FC / TSNR | `code/notebooks/N03a_Basic_and_GSR_pipeline_and_ROIextract.discovery.py`; `code/notebooks/N03a_Basic_and_GSR_pipeline_and_ROIextract.evaluation.py`; worker: `code/bash/S08_Basic_and_GSR_pipeline_and_ROIextract.sh` | Dataset-specific Power264 atlas from step 8 + `D03_Preproc_<SES>_NORDIC-<on/off>` | Per-echo ROI time series (`*.netts`), FC matrices (`*.netcc`), TSNR NIfTI maps, and TSNR summary text files inside `D03_Preproc_<SES>_NORDIC-<on/off>` | Runs both the Basic and GS/GSR branches. |
| 10 | Tedana ROI extraction / FC / TSNR | `code/notebooks/N03b_Tedana_pipelines_and_ROIextract.discovery.py`; `code/notebooks/N03b_Tedana_pipelines_and_ROIextract.evaluation.py`; worker: `code/bash/S09_Tedana_pipelines_and_ROIextract.sh` | Dataset-specific Power264 atlas from step 8 + `D03_Preproc_<SES>_NORDIC-<on/off>` | Tedana-based per-echo ROI time series (`*.netts`), FC matrices (`*.netcc`), TSNR NIfTI maps, and TSNR summary text files inside `D03_Preproc_<SES>_NORDIC-<on/off>` | This is the Tedana parallel to step 9. |
| 11 | pBOLD computation | `code/notebooks/N05_Compute_pBOLD.py`; worker wrappers: `code/bash/compute_pBOLD.sh` -> `code/python/compute_pBOLD.py` | ROI time-series files from steps 9-10 for e01/e02/e03, per pipeline, per NORDIC state | Per-scan pBOLD CSV files in `D03_Preproc_<SES>_NORDIC-<on/off>`, e.g. `errts.<SBJ>.r01.volreg.spc.tproject_<PIPELINE>.<ATLAS_NAME>_000.pBOLD_<corr/cov>.csv` | `N04b_Figure02_pBOLD_steps.py` is explanatory / figure-oriented; it does not replace this computation stage. |
| 12 | Global-signal kappa/rho | `code/notebooks/N06_Compute_GS_Kappa_and_Rho.py`; worker wrappers: `code/python/GS_kappa_and_rho.sh` -> `code/python/GS_kappa_and_rho.py` | NORDIC-off preprocessed data in `D03_Preproc_<SES>_NORDIC-off`, including `pb03*`, `pb06*`, `tedana_fastica/adaptive_mask.nii.gz`, `tedana_fastica/ts_OC.nii.gz`, and censor files | Per-scan GS kappa/rho text files in `D03_Preproc_<SES>_NORDIC-off`; dataset-level summary CSV `code/notebooks/summary_files/<DATASET>_gs_kappa_rho.csv` | In the current repo, this notebook is set up for the evaluation branch. |
| 13 | Physiological regressors and GS variance explained | `code/notebooks/N07_Extract_Physio_Regressors.py`; worker wrappers: `code/python/GS_physio_exp_var.sh` -> `code/python/GS_physio_exp_var.py` | Downloaded physiology TSV/JSON, `D03_Preproc_<SES>_NORDIC-off` GS files, and `physio_calc.py` inputs | `prcs_data/<SBJ>/D04_Physio/` products; per-scan GS physiology-model pickles in `D03_Preproc_<SES>_NORDIC-off`; summary CSVs in `code/notebooks/summary_files/` for complete scan list, real-data variance explained, and null distribution | In the current repo, this notebook is also evaluation-focused. |
| 14 | Gather summary files | `code/notebooks/N08_Gather_Results.py` | Outputs from steps 9-13 (FC, pBOLD, TSNR, GS, Tedana, ICA, physiology) | Dataset-level artifacts in `code/notebooks/summary_files/`: `{DATASET}_FC.pkl`, `{DATASET}_pBOLD.nc`, `{DATASET}_TSNR.pkl`, `{DATASET}_GS_info_and_ts.pkl`, `{DATASET}_Tedana_QC.pkl`, `{DATASET}_ICAs.pkl`, `{DATASET}_Physiological_Timeseries.pkl`, `{DATASET}_Physiological_Regressors.pkl` | Most downstream figure notebooks depend on these consolidated files. Rerun this notebook whenever upstream outputs change. |
| 15 | CPM cache creation and CPM model runs (evaluation only) | `code/notebooks/N13_RunCPMAnalyses.py`; worker wrappers: `code/python/cpm_batch.sh` -> `code/python/cpm_batch.py` | `summary_files/evaluation_FC.pkl`, motion traces from `D03_Preproc_*_NORDIC-off`, and behavior CSVs from the evaluation download directory | Cached CPM inputs in `code/notebooks/cache/cpm/` (`*_behavior.pkl`, `*_fc.pkl`, `*_motion.pkl`), SWARM script, and per-iteration CPM output pickles in scenario-specific subfolders | `N14_Figure07_CPMresults.py` depends on this stage. |
| 16 | Figure generation | `N01a/b/c`, `N04a/b/c`, `N09`, `N10a/b`, `N11`, `N12`, `N14`, `N15`, `N16`, and helper `code/bash/S10_SuppFigure04_GetIndividualPanels.sh` | Depends on earlier stage-specific artifacts | HTML/PNG figure outputs under `code/notebooks/figures/` | Figure prerequisites are not identical for all notebooks; see the section below. |
| 17 | Optional dashboard | `code/notebooks/N17_Data_Exploration_Dashboard.py`; `code/notebooks/utils/dashboard.py` | `summary_files/` outputs from step 14 | Interactive dashboard session built from the consolidated summary files | This is optional and does not feed back into manuscript figures. |

## Practical run order by branch

### Discovery branch

1. Steps 1-6, using the discovery scripts (`S00a/S00b/S01/S02/S03/S04/S05`)
2. Step 8 with `N02_PrepapreAtlas_Power264.discovery.py`
3. Steps 9-10 with the discovery versions of `N03a_*` and `N03b_*`
4. Step 11 with `N05_Compute_pBOLD.py`
5. Step 14 with `N08_Gather_Results.py` configured for `DATASET='discovery'`
6. Discovery-facing figure notebooks such as `N01a`, `N04a`, `N04b`, `N04c`, `N09`, `N10b`, and `N15`

### Evaluation branch

1. Steps 1-6, using the evaluation scripts (`S00a/S00b/S01/S02/S03/S06/S07`)
2. Step 7 with `N00_Revise_QC.py`
3. Step 8 with `N02_PrepapreAtlas_Power264.evaluation.py`
4. Steps 9-10 with the evaluation versions of `N03a_*` and `N03b_*`
5. Step 11 with `N05_Compute_pBOLD.py`
6. Step 12 with `N06_Compute_GS_Kappa_and_Rho.py`
7. Step 13 with `N07_Extract_Physio_Regressors.py`
8. Step 14 with `N08_Gather_Results.py` configured for `DATASET='evaluation'`
9. Step 15 with `N13_RunCPMAnalyses.py`
10. Evaluation-facing figure notebooks such as `N01b`, `N10a`, `N11`, `N12`, `N14`, and `N16`

## When the figure notebooks should be run

This table is intentionally about **timing**, not about full figure-generation instructions.

| Figure target | Primary notebook(s) / helper(s) | Earliest practical point to run it |
|---|---|---|
| Figure 1 | `N04a_Figure01_Simulation.py` | After ROI time-series outputs from steps 9-10 exist |
| Figure 2 | `N04b_Figure02_pBOLD_steps.py` | After ROI time-series outputs from steps 9-10 exist |
| Supplementary Figure 1 | `N04c_SupplFig01.py` | After ROI time-series outputs from steps 9-10 exist |
| Supplementary Figure 2 | `N01a_*`, `N01b_*`, `N01c_*` | After steps 4-5 are complete |
| Figure 3 | `N09_Figure03_pBOLDonDiscovery.py` | After `N08_Gather_Results.py` has created discovery `summary_files/` |
| Figure 4 | `N10a_TSNR_and_pBOLD_BarPlots_Figure04.evaluation.py` | After `N08_Gather_Results.py` has created evaluation `summary_files/` |
| Figure 5 | `N11_Figure05_ScanLevel_ProblemIdentification.py` | After evaluation `summary_files/` exist; this notebook also writes intermediate figure panels |
| Figure 6 | `N12_Figure06_KappaRho_of_GS.py` | After steps 12-13 are complete and their summary CSVs exist |
| Figure 7 | `N14_Figure07_CPMresults.py` | After step 15 (`N13_RunCPMAnalyses.py` + CPM batch runs) is complete |
| Supplementary Figure 3 | `N10b_*` and `N15_*` | After the corresponding discovery/evaluation `summary_files/` exist |
| Supplementary Figure 4 | `code/bash/S10_SuppFigure04_GetIndividualPanels.sh`; `N16_SuppFig04_NORDIC_removes_structure.py` | After the required panel inputs exist for the evaluation branch |

