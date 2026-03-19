# Script and notebook reference

This page is the file-level companion to:

- `Workflow overview and execution order`
- `Software requirements and environment assumptions`

It records the active scripts, notebooks, and support modules that are present in the repo. For each item, we document:

- what role it plays in the workflow,
- what it reads,
- what it writes or generates,
- what consumes its outputs,
- and any file-specific details that matter for running the repo in the intended order.

## 1. FreeSurfer reconstruction

### `code/bash/S00a_Freesurfer.discovery.CreateSwarm.sh` and `code/bash/S00a_Freesurfer.evaluation.CreateSwarm.sh`

- **Kind / scope:** bash SWARM generators; discovery and evaluation branches.
- **Role:** Write one SWARM command per subject for T1w unifization and FreeSurfer reconstruction.
- **Reads:** raw T1w anatomy from the dataset-specific download trees.
- **Writes:** per-user SWARM and log paths; `prcs_data/<SBJ>/D00_PreFreesurfer/<SBJ>_ses-1_T1w.unifize.nii.gz`; FreeSurfer subject folders under `freesurfer/`.
- **Used next by:** `S00b_Freesurfer2AFNI.*` and `S01_Preproc_Anat.*`.
- **Notes:** The generated SWARM lines call `3dUnifize` followed by `recon-all`.

## 2. FreeSurfer to SUMA/AFNI conversion

### `code/bash/S00b_Freesurfer2AFNI.discovery.CreateSwarm.sh` and `code/bash/S00b_Freesurfer2AFNI.evaluation.CreateSwarm.sh`

- **Kind / scope:** bash SWARM generators; discovery and evaluation branches.
- **Role:** Write one SWARM command per subject for converting FreeSurfer outputs into SUMA/AFNI-ready derivatives.
- **Reads:** completed FreeSurfer subject folders from `S00a_*`.
- **Writes:** per-user SWARM and log paths; SUMA specifications and AFNI-facing anatomical derivatives inside each subject's FreeSurfer tree.
- **Used next by:** `S01_Preproc_Anat.*` and the AFNI functional preprocessing scripts.
- **Notes:** The generated commands call `@SUMA_Make_Spec_FS`.

## 3. Anatomical Spatial Normalization (MNI Space)

### `code/bash/S01_Preproc_Anat.discovery.CreateSwarm.sh` and `code/bash/S01_Preproc_Anat.evaluation.CreateSwarm.sh`

- **Kind / scope:** bash SWARM generators; discovery and evaluation branches.
- **Role:** Write subject-level SWARM commands that call the anatomical worker script.
- **Reads:** SUMA / FreeSurfer outputs, especially `T1.nii.gz` and `fs_parc_wb_mask.nii.gz` in the subject FreeSurfer tree.
- **Writes:** per-user SWARM and log paths.
- **Used next by:** `code/bash/S01_Preproc_Anat.sh` does the actual work; the resulting anatomy products are then consumed by `S04` through `S07`.
- **Notes:** These generators are orchestration only; they do not themselves create the final `D01_Anatomical` files.

### `code/bash/S01_Preproc_Anat.sh`

- **Kind / scope:** bash worker script; generic.
- **Role:** Run the subject-level anatomical preprocessing / normalization step based on `sswarper2`.
- **Reads:** subject anatomy and masks from the FreeSurfer / SUMA outputs prepared upstream.
- **Writes:** `prcs_data/<SBJ>/D01_Anatomical/` with the AFNI anatomy products later referenced as `anatSS.<SBJ>.nii.gz`, `anatUAC.<SBJ>.nii.gz`, `anatQQ.<SBJ>.nii.gz`, `anatQQ.<SBJ>.aff12.1D`, and `anatQQ.<SBJ>_WARP.nii.gz`.
- **Used next by:** all AFNI functional preprocessing scripts (`S04` through `S07`).
- **Notes:** The script uses `sswarper2`.

## 4. Magnitude Only NORDIC (m-NORDIC) Denoising

### `code/bash/S02_NORDIC_Denosing.discovery.CreateSwarm.sh` and `code/bash/S02_NORDIC_Denosing.evaluation.CreateSwarm.sh`

- **Kind / scope:** bash SWARM generators; discovery and evaluation branches.
- **Role:** Write one SWARM command per scan for the MATLAB NORDIC denoising stage.
- **Reads:** raw multi-echo BOLD NIfTI files from the dataset-specific download trees.
- **Writes:** per-user SWARM and log paths.
- **Used next by:** `code/matlab/run_NORDIC.sh`; downstream `S03` and the NORDIC-on preprocessing branches (`S05` and `S07`).
- **Notes:** These scripts are orchestration only; the actual denoising is done in the MATLAB wrapper below.

### `code/matlab/run_NORDIC.sh`

- **Kind / scope:** MATLAB shell wrapper; generic.
- **Role:** Run the MATLAB `NIFTI_NORDIC(...)` call on one input scan.
- **Reads:** a multi-echo BOLD input file and the external NORDIC MATLAB source tree referenced in page 2.
- **Writes:** NORDIC-denoised echo files under `prcs_data/<SBJ>/D02_NORDIC/`, named like `<SBJ>_<SES>_task-rest_echo-<1/2/3>_bold.NORDIC.nii.gz`.
- **Used next by:** `S03_ThermalNoise_Estimation.sh` and the NORDIC-on AFNI preprocessing branches.
- **Notes:** The script depends on an external `addpath(...)` target for the NORDIC code.

## 5. Thermal-noise Estimation and Supplementary Figure 2

### `code/bash/S03_ThermalNoise_Estimation.discovery.CreateSwarm.sh` and `code/bash/S03_ThermalNoise_Estimation.evaluation.CreateSwarm.sh`

- **Kind / scope:** bash SWARM generators; discovery and evaluation branches.
- **Role:** Write one SWARM command per subject for thermal-noise estimation.
- **Reads:** original echoes from the download tree plus NORDIC-denoised echoes in `D02_NORDIC`.
- **Writes:** per-user SWARM and log paths.
- **Used next by:** `code/bash/S03_ThermalNoise_Estimation.sh`; later figure notebooks `N01a`, `N01b`, `N01c`, and `N16`.
- **Notes:** These scripts are orchestration only.

### `code/bash/S03_ThermalNoise_Estimation.sh`

- **Kind / scope:** bash worker script; generic.
- **Role:** Estimate thermal-noise masks and extract scan-level thermal-noise statistics before and after NORDIC.
- **Reads:** pre-NORDIC echoes from the original download directory and post-NORDIC echoes in `prcs_data/<SBJ>/D02_NORDIC/`.
- **Writes:** `rm.<SES>.pre_nordic.stats.nii.gz`, `rm.<SES>.post_nordic.stats.nii.gz`, session-level thermal-noise masks, the subject-wide mask `<SBJ>.thermal_noise_mask.nii.gz`, mask-size text file `<SBJ>.thermal_noise_mask.size.txt`, and per-echo thermal-noise text files in `D02_NORDIC`.
- **Used next by:** `N01a_ThermalNoise_beforeAfter_NORDIC.discovery.py`, `N01b_ThermalNoise_beforeAfter_NORDIC.evaluation.py`, `N01c_SuppFigure02_mNODIC_ThermalNoise_Reduction.py`, and Supplementary Figure 4 logic.
- **Notes:** The script uses AFNI tools such as `3dTstat`, `3dcalc`, and `3dROIstats`.

### `code/notebooks/N01a_ThermalNoise_beforeAfter_NORDIC.discovery.py`

- **Kind / scope:** notebook (`.py` export); discovery branch.
- **Paired notebook:** `code/notebooks/N01a_ThermalNoise_beforeAfter_NORDIC.discovery.ipynb`
- **Role:** Create the discovery-dataset panel for Supplementary Figure 2.
- **Reads:** thermal-noise outputs generated in `D02_NORDIC` for the discovery scans.
- **Writes:** `./figures/pBOLD_SuppFig02_a.png`.
- **Used next by:** `N01c_SuppFigure02_mNODIC_ThermalNoise_Reduction.py`.
- **Notes:** This notebook is figure-facing; it does not create upstream derivatives needed by the main processing workflow.

### `code/notebooks/N01b_ThermalNoise_beforeAfter_NORDIC.evaluation.py`

- **Kind / scope:** notebook (`.py` export); evaluation branch.
- **Paired notebook:** `code/notebooks/N01b_ThermalNoise_beforeAfter_NORDIC.evaluation.ipynb`
- **Role:** Create the evaluation-dataset panel for Supplementary Figure 2.
- **Reads:** thermal-noise outputs generated in `D02_NORDIC` for the evaluation scans.
- **Writes:** `./figures/pBOLD_SuppFig02_b.png`.
- **Used next by:** `N01c_SuppFigure02_mNODIC_ThermalNoise_Reduction.py`.
- **Notes:** This notebook is figure-facing; it does not create upstream derivatives needed by the main processing workflow.

### `code/notebooks/N01c_SuppFigure02_mNODIC_ThermalNoise_Reduction.py`

- **Kind / scope:** notebook (`.py` export); generic figure-composition notebook.
- **Paired notebook:** `code/notebooks/N01c_SuppFigure02_mNODIC_ThermalNoise_Reduction.ipynb`
- **Role:** Assemble Supplementary Figure 2 from the discovery and evaluation panels created by `N01a` and `N01b`.
- **Reads:** `./figures/pBOLD_SuppFig02_a.png` and `./figures/pBOLD_SuppFig02_b.png`.
- **Writes:** `./figures/pBOLD_SuppFig02.html`.
- **Used next by:** figure export / manuscript preparation only.
- **Notes:** The repo also includes committed preview artifacts (`pBOLD_SuppFig02.png`).

## 6. AFNI Functional Preprocessing

### Discovery Dataset, NORDIC-off

- **Files:**
  - `code/bash/S04_Afni-Preproc-fMRI_discovery-cardiac_gated_NORDIC-off.sh`
  - `code/bash/S04_Afni-Preproc-fMRI_discovery-constant_gated_NORDIC-off.sh`
- **Kind / scope:** bash generators / wrappers; discovery branch.
- **Role:** For each discovery session, write subject-specific `afni_proc.py` scripts and a session-specific SWARM file for the NORDIC-off preprocessing branch.
- **Reads:** `D01_Anatomical` outputs, raw discovery multi-echo BOLD files, FreeSurfer / SUMA followers, and the AFNI template referenced in page 2.
- **Writes:** per-session SWARM file and log directory; per-subject `afni_proc.py` scripts in `code/bash/S04_Afni-Preproc-fMRI_discovery-<SES>_NORDIC-off/`; after SWARM execution, `prcs_data/<SBJ>/D03_Preproc_<SES>_NORDIC-off/` with AFNI products such as `pb03*`, `pb04*`, motion traces, masks, combined-echo outputs, `tedana_fastica/`, and regression products.
- **Used next by:** `N02_*`, `N03a_*`, `N03b_*`, `N05`, `N06`, `N07`, `N08`, and `S10`.
- **Notes:** These scripts generate `afni_proc.py` commands and the SWARM lines activate the python environment that contains the tedana software before running the generated scripts. Call to activate the environment might have to be adapted to your environment.

### Discovery Dataset, NORDIC-on

- **Files:**
  - `code/bash/S05_Afni-Preproc-fMRI_discovery-cardiac_gated_NORDIC-on.sh`
  - `code/bash/S05_Afni-Preproc-fMRI_discovery-constant_gated_NORDIC-on.sh`
- **Kind / scope:** bash generators / wrappers; discovery branch.
- **Role:** Same as `S04`, but for the NORDIC-on preprocessing branch.
- **Reads:** `D01_Anatomical` outputs and the NORDIC-denoised echoes in `D02_NORDIC`.
- **Writes:** per-session SWARM file and log directory; per-subject `afni_proc.py` scripts in `code/bash/S05_Afni-Preproc-fMRI_discovery-<SES>_NORDIC-on/`; after SWARM execution, `prcs_data/<SBJ>/D03_Preproc_<SES>_NORDIC-on/` with the corresponding AFNI derivatives.
- **Used next by:** `N03a_*`, `N03b_*`, `N05`, `N08`, and figure notebooks that compare NORDIC on/off.
- **Notes:** The overall structure mirrors `S04`; the key difference is the use of NORDIC-denoised echoes as the functional input.

### Evaluation Dataset, NORDIC-off

- **Files:**
  - `code/bash/S06_Afni-Preproc-fMRI_evaluation-ses-1_NORDIC-off.sh`
  - `code/bash/S06_Afni-Preproc-fMRI_evaluation-ses-2_NORDIC-off.sh`
- **Kind / scope:** bash generators / wrappers; evaluation branch.
- **Role:** For each evaluation session, write subject-specific `afni_proc.py` scripts and a session-specific SWARM file for the NORDIC-off preprocessing branch.
- **Reads:** `D01_Anatomical` outputs, raw evaluation multi-echo BOLD files, FreeSurfer / SUMA followers, and the AFNI template.
- **Writes:** per-session SWARM file and log directory; per-subject `afni_proc.py` scripts in `code/bash/S06_Afni-Preproc-fMRI_evaluation-<SES>_NORDIC-off/`; after SWARM execution, `prcs_data/<SBJ>/D03_Preproc_<SES>_NORDIC-off/` with AFNI derivatives.
- **Used next by:** `N00_Revise_QC.py`, `N02_*`, `N03a_*`, `N03b_*`, `N05`, `N06`, `N07`, `N08`, `N13`, and `S10`.
- **Notes:** This is the branch that underlies later evaluation-only QC, GS, physiology, and CPM analyses.

### Evaluation Dataset, NORDIC-on

- **Files:**
  - `code/bash/S07_Afni-Preproc-fMRI_evaluation-ses-1_NORDIC-on.sh`
  - `code/bash/S07_Afni-Preproc-fMRI_evaluation-ses-2_NORDIC-on.sh`
- **Kind / scope:** bash generators / wrappers; evaluation branch.
- **Role:** Same as `S06`, but for the NORDIC-on preprocessing branch.
- **Reads:** `D01_Anatomical` outputs and the NORDIC-denoised echoes in `D02_NORDIC`.
- **Writes:** per-session SWARM file and log directory; per-subject `afni_proc.py` scripts in `code/bash/S07_Afni-Preproc-fMRI_evaluation-<SES>_NORDIC-on/`; after SWARM execution, `prcs_data/<SBJ>/D03_Preproc_<SES>_NORDIC-on/` with AFNI derivatives.
- **Used next by:** `N03a_*`, `N03b_*`, `N05`, `N08`, and figure notebooks that compare NORDIC on/off.
- **Notes:** This is the evaluation parallel to `S05`.

## 7. Final Scan Selection

### `code/notebooks/N00_Revise_QC.py`

- **Kind / scope:** notebook (`.py` export); evaluation branch.
- **Paired notebook:** `code/notebooks/N00_Revise_QC.ipynb`
- **Role:** Review AFNI QC outcomes and define which evaluation scans are retained for downstream analyses.
- **Reads:** AFNI QC review information from the evaluation `D03_Preproc_*` directories and the participants table.
- **Writes:** `resources/good_scans.txt`.
- **Used next by:** `N02_PrepapreAtlas_Power264.evaluation.py` and any later code that uses `get_dataset_index("evaluation")`.
- **Notes:** This notebook is part of the canonical evaluation workflow and should be rerun if the QC inclusion rules change.

## 8. Dataset-specific Atlas Preparation

### `code/notebooks/N02_PrepapreAtlas_Power264.discovery.py`

- **Kind / scope:** notebook (`.py` export); discovery branch.
- **Paired notebook:** `code/notebooks/N02_PrepapreAtlas_Power264.discovery.ipynb`
- **Role:** Build the discovery-specific version of the Power264 atlas restricted to ROIs that lie within the field of view of all discovery scans.
- **Reads:** Power264 coordinates / metadata, AFNI preprocessing outputs in `D03_Preproc_<SES>_NORDIC-off`, and atlas resources such as `Neuron_consensus_264.xlsx`.
- **Writes:** ROI-coordinate CSVs, dataset-specific atlas files under `atlases/Power264-discovery/`, `<ATLAS_NAME>.roi_info.csv`, restricted atlas NIfTI files, per-scan FOV-check outputs such as `rm.<SBJ>.combine.<ATLAS_NAME>.FOVcheck*` in `D03_Preproc_<SES>_NORDIC-off`, and a generated SWARM script / log folder for the per-scan FOV checks (`N02b_check_sample_FOV_vs_atlas.<atlas>.swarm.sh`).
- **Used next by:** `N03a_Basic_and_GSR_pipeline_and_ROIextract.discovery.py`, `N03b_Tedana_pipelines_and_ROIextract.discovery.py`, and any later stage that expects `Power264-discovery` atlas files.
- **Notes:** The notebook includes an explicit manual `3dUndump` step in the notebook text.

### `code/notebooks/N02_PrepapreAtlas_Power264.evaluation.py`

- **Kind / scope:** notebook (`.py` export); evaluation branch.
- **Paired notebook:** `code/notebooks/N02_PrepapreAtlas_Power264.evaluation.ipynb`
- **Role:** Build the evaluation-specific version of the Power264 atlas restricted to ROIs that lie within the field of view of all retained evaluation scans.
- **Reads:** Power264 coordinates / metadata, AFNI preprocessing outputs in `D03_Preproc_<SES>_NORDIC-off`, `resources/good_scans.txt`, and atlas resources such as `Neuron_consensus_264.xlsx`.
- **Writes:** ROI-coordinate CSVs, dataset-specific atlas files under `atlases/Power264-evaluation/`, `<ATLAS_NAME>.roi_info.csv`, restricted atlas NIfTI files, per-scan FOV-check outputs such as `rm.<SBJ>.combine.<ATLAS_NAME>.FOVcheck*` in `D03_Preproc_<SES>_NORDIC-off`, and a generated SWARM script / log folder for the per-scan FOV checks.
- **Used next by:** `N03a_Basic_and_GSR_pipeline_and_ROIextract.evaluation.py`, `N03b_Tedana_pipelines_and_ROIextract.evaluation.py`, and later evaluation analyses.
- **Notes:** This is the evaluation parallel to the discovery notebook above.

## 9. Post-processing: ROI time series, FC, and TSNR

### Basic and Global Signal Regression Pipelines

#### `code/notebooks/N03a_Basic_and_GSR_pipeline_and_ROIextract.discovery.py` and `code/notebooks/N03a_Basic_and_GSR_pipeline_and_ROIextract.evaluation.py`

- **Kind / scope:** notebooks (`.py` exports); discovery and evaluation branches.
- **Paired notebooks:**
  - `code/notebooks/N03a_Basic_and_GSR_pipeline_and_ROIextract.discovery.ipynb`
  - `code/notebooks/N03a_Basic_and_GSR_pipeline_and_ROIextract.evaluation.ipynb`
- **Role:** Build the SWARM jobs that run the Basic and GS / GSR post-processing branches for each scan.
- **Reads:** dataset-specific atlas files from `N02_*` and AFNI preprocessing outputs in `D03_Preproc_<SES>_NORDIC-<on/off>`.
- **Writes:** per-user SWARM and log paths; the scan-level ROI / FC / TSNR derivatives are then written by `code/bash/S08_Basic_and_GSR_pipeline_and_ROIextract.sh`.
- **Used next by:** `N05_Compute_pBOLD.py`, `N08_Gather_Results.py`, and figure notebooks that summarize ROI / FC / TSNR outputs.
- **Notes:** These notebooks are orchestration layers around the `S08` worker.

#### `code/bash/S08_Basic_and_GSR_pipeline_and_ROIextract.sh`

- **Kind / scope:** bash worker script; generic.
- **Role:** For one scan / echo / scenario, generate nuisance-regressed residuals for the Basic and GS branches, then extract ROI time series, FC matrices, and TSNR summaries.
- **Reads:** AFNI preprocessing outputs such as `pb03.<SBJ>.r01.<EC>.volreg+tlrc`, censor files, masks, and the dataset-specific atlas produced by `N02_*`.
- **Writes:** `errts...tproject_ALL_Basic+tlrc`, `errts...tproject_ALL_GS+tlrc`, scaled residuals `errts...spc...`, ROI time series `*.netts`, FC outputs `*.netcc`, and TSNR summaries under `tsnr_stats_regress/` such as `TSNR_FB_<EC>_<SCENARIO>.txt` and `TSNR_ROIs_<EC>_<SCENARIO>.txt`.
- **Used next by:** `N05_Compute_pBOLD.py`, `N08_Gather_Results.py`, and all downstream QC / figure notebooks that use Basic or GS outputs.
- **Notes:** The script also writes a `NoRegression` ROI / FC output based on `pb03`.

### Tedana Preprocessing Pipeline

#### `code/notebooks/N03b_Tedana_pipelines_and_ROIextract.discovery.py` and `code/notebooks/N03b_Tedana_pipelines_and_ROIextract.evaluation.py`

- **Kind / scope:** notebooks (`.py` exports); discovery and evaluation branches.
- **Paired notebooks:**
  - `code/notebooks/N03b_Tedana_pipelines_and_ROIextract.discovery.ipynb`
  - `code/notebooks/N03b_Tedana_pipelines_and_ROIextract.evaluation.ipynb`
- **Role:** Build the SWARM jobs that run the Tedana post-processing branch for each scan.
- **Reads:** dataset-specific atlas files from `N02_*` and AFNI preprocessing outputs in `D03_Preproc_<SES>_NORDIC-<on/off>`, including tedana outputs.
- **Writes:** per-user SWARM and log paths; the scan-level ROI / FC / TSNR derivatives are then written by `code/bash/S09_Tedana_pipelines_and_ROIextract.sh`.
- **Used next by:** `N05_Compute_pBOLD.py`, `N08_Gather_Results.py`, and downstream figure notebooks.
- **Notes:** These notebooks are orchestration layers around the `S09` worker.

#### `code/bash/S09_Tedana_pipelines_and_ROIextract.sh`

- **Kind / scope:** bash worker script; generic.
- **Role:** For one scan / echo / tedana scenario, create tedana-derived residuals, then extract ROI time series, FC matrices, and TSNR summaries.
- **Reads:** tedana outputs in `tedana_<type>/` such as `dn_ts_e1.nii.gz`, `dn_ts_e2.nii.gz`, `dn_ts_e3.nii.gz`, `ts_OC.nii.gz`, censor files, masks, and the dataset-specific atlas.
- **Writes:** tedana-based residuals, scaled residuals, ROI time series `*.netts`, FC outputs `*.netcc`, and TSNR summaries under `tsnr_stats_regress/`.
- **Used next by:** `N05_Compute_pBOLD.py`, `N08_Gather_Results.py`, and downstream figure notebooks that summarize Tedana outputs.
- **Notes:** The script handles multiple tedana variants through `TEDANA_TYPE` and scenario names like `ALL_Tedana-fastica`.

## 10. pBOLD computation

### `code/notebooks/N04b_Figure02_pBOLD_steps.py`

- **Kind / scope:** notebook (`.py` export); figure notebook.
- **Paired notebook:** `code/notebooks/N04b_Figure02_pBOLD_steps.ipynb`
- **Role:** Create Figure 2, which explains how pBOLD is computed from a representative multi-echo dataset.
- **Reads:** representative ROI time series and atlas metadata from earlier processing.
- **Writes:** `./figures/pBOLD_Figure02_ab.html`, `./figures/pBOLD_Figure02_c.html`, `./figures/pBOLD_Figure02_de.html`, `./figures/pBOLD_Figure02_fg.html`, `./figures/pBOLD_Figure02_hij.html`, and `./figures/pBOLD_Figure02_kl.html`.
- **Used next by:** figure export / manuscript preparation only.
- **Notes:** This notebook is explanatory; it does not replace the actual pBOLD batch-computation stage below.

### `code/notebooks/N05_Compute_pBOLD.py`

- **Kind / scope:** notebook (`.py` export); workflow notebook.
- **Paired notebook:** `code/notebooks/N05_Compute_pBOLD.ipynb`
- **Role:** Create the SWARM file that computes pBOLD for all scans in a selected dataset.
- **Reads:** ROI time-series files (`*.netts`) produced by `S08` and `S09`, plus dataset / atlas configuration chosen in the notebook.
- **Writes:** per-user SWARM file and log folder, for example `N05_Compute_pBOLD.<DATASET>.<ATLAS_NAME>.SWARM.sh` and its matching log path; after the generated jobs run, per-scan CSV files such as `errts.<SBJ>.r01.volreg.spc.tproject_<PIPELINE>.<ATLAS_NAME>_000.pBOLD_<corr/cov>.csv`.
- **Used next by:** `N08_Gather_Results.py` and later pBOLD-based figure notebooks.
- **Notes:** The notebook prompts for the dataset in an early cell and also includes a final missing-output check.

### `code/bash/compute_pBOLD.sh`

- **Kind / scope:** shell wrapper; generic.
- **Role:** Activate the expected Python environment and call the pBOLD CLI on one scan.
- **Reads:** environment variables `E01_TS_PATH`, `E02_TS_PATH`, `E03_TS_PATH`, `TE_LIST`, `METRIC`, and `OUT_PATH`.
- **Writes:** the per-scan pBOLD CSV named by `OUT_PATH`.
- **Used next by:** `N05_Compute_pBOLD.py` uses this wrapper in its SWARM lines; downstream aggregation is done by `N08_Gather_Results.py`.
- **Notes:** This wrapper is site-specific because it hard-codes the conda activation path from page 2.

### `code/python/compute_pBOLD.py`

- **Kind / scope:** Python CLI script; generic.
- **Role:** Compute pBOLD across all echo pairs from three ROI time-series inputs and save the results to CSV.
- **Reads:** three ROI time-series paths passed through `-d/--data` and echo times passed through `-e/--echo_times`.
- **Writes:** one CSV file at `-o/--output`, containing per-pair and scan-level pBOLD values.
- **Used next by:** `compute_pBOLD.sh`, `N05_Compute_pBOLD.py`, and then `N08_Gather_Results.py`.
- **Notes:** Important optional controls are `-t/--line_pref_tolerance` and `-mrq/--max_radius_quantile`, both float-valued and shipped with defaults `1e-3` and `0.95`.

## 11. Global-signal kappa / rho

### `code/notebooks/N06_Compute_GS_Kappa_and_Rho.py`

- **Kind / scope:** notebook (`.py` export); evaluation-facing workflow notebook.
- **Paired notebook:** `code/notebooks/N06_Compute_GS_Kappa_and_Rho.ipynb`
- **Role:** Create the SWARM file for estimating kappa and rho of the global signal across evaluation scans, then collect the scan-level outputs into a summary CSV.
- **Reads:** NORDIC-off preprocessed evaluation scans, their GS time series, tedana masks / outputs, and the evaluation dataset index.
- **Writes:** `./summary_files/<DATASET>_gs_kappa_rho.csv`; per-user SWARM file `N07_Compute_GS_kappa_and_rho.SWARM.sh` and matching log folder.
- **Used next by:** `code/python/GS_kappa_and_rho.sh`, `code/python/GS_kappa_and_rho.py`, `N08_Gather_Results.py`, and `N12_Figure06_KappaRho_of_GS.py`.
- **Notes:** The generated SWARM file uses a legacy `N07_...` name even though the notebook is `N06_...`.

### `code/python/GS_kappa_and_rho.sh`

- **Kind / scope:** shell wrapper; generic.
- **Role:** Activate the expected environment and call the GS kappa / rho CLI for one subject-session pair.
- **Reads:** environment variables `SBJ`, `RUN`, and `CENSOR_MODE`.
- **Writes:** the per-scan output text file created by `GS_kappa_and_rho.py`.
- **Used next by:** `N06_Compute_GS_Kappa_and_Rho.py`.
- **Notes:** The wrapper activates `generic_2025a`, so that environment must include the Python dependencies needed by `GS_kappa_and_rho.py`.

### `code/python/GS_kappa_and_rho.py`

- **Kind / scope:** Python CLI script; generic.
- **Role:** Estimate the kappa and rho of the global signal for one scan.
- **Reads:** subject (`-s/--subject`), session (`-r/--session`), censor mode (`-c/--censor_mode`), preprocessed echo data, adaptive mask, GS time series, and censor files.
- **Writes:** `<SBJ>_<SES>_GS_kappa_and_rho.<CENSOR_MODE>.txt` in `prcs_data/<SBJ>/D03_Preproc_<SES>_NORDIC-off/`.
- **Used next by:** `N06_Compute_GS_Kappa_and_Rho.py`, `N08_Gather_Results.py`, and `N12_Figure06_KappaRho_of_GS.py`.
- **Notes:** This script is the actual scan-level computation; the notebook above is the orchestration / aggregation layer.

## 12. Physiological regressors and variance explained in the global signal

### `code/notebooks/N07_Extract_Physio_Regressors.py`

- **Kind / scope:** notebook (`.py` export); evaluation-facing workflow notebook.
- **Paired notebook:** `code/notebooks/N07_Extract_Physio_Regressors.ipynb`
- **Role:** Build the workflow for physiological processing: run `physio_calc.py`, identify scans with usable physiological outputs, compute GS variance explained by physiological regressors, and create a null distribution.
- **Reads:** evaluation physiology TSV / JSON files from the download directory, GS traces from AFNI preprocessing, and the evaluation dataset index.
- **Writes:** `./summary_files/<DATASET>_CompletePhysio_ScanList.csv`, `./summary_files/<DATASET>_varexp_gs_physio.real_data.csv`, `./summary_files/<DATASET>_varexp_gs_physio.null_distribution.csv`, and three SWARM files / log folders named `N06a_*`, `N06b_*`, and `N06c_*`.
- **Used next by:** `code/python/GS_physio_exp_var.sh`, `code/python/GS_physio_exp_var.py`, `N08_Gather_Results.py`, and `N12_Figure06_KappaRho_of_GS.py`.
- **Notes:** The generated SWARM file names use a legacy `N06a/b/c` naming scheme even though the notebook is `N07_...`.

### `code/python/GS_physio_exp_var.sh`

- **Kind / scope:** shell wrapper; generic.
- **Role:** Activate the expected environment and call the physiological variance-explained CLI for one GS / physio pair.
- **Reads:** environment variables `GS_PATH`, `PHYSIO_PATH`, and `OUTPUT_PATH`.
- **Writes:** the pickled model output named by `OUTPUT_PATH`.
- **Used next by:** `N07_Extract_Physio_Regressors.py`.
- **Notes:** This wrapper is site-specific because it hard-codes the conda activation path from page 2.

### `code/python/GS_physio_exp_var.py`

- **Kind / scope:** Python CLI script; generic.
- **Role:** Fit the physiological model to a global-signal trace and save the resulting variance-explained summary to disk.
- **Reads:** `-g/--gs_path`, `-p/--slibase_path`, and `-o/--output_path`.
- **Writes:** a pickled output object at the requested output path.
- **Used next by:** `N07_Extract_Physio_Regressors.py`, then `N08_Gather_Results.py` and `N12_Figure06_KappaRho_of_GS.py`.
- **Notes:** The script expects the output directory to exist before it runs.

## 13. Result aggregation / summary files

### `code/notebooks/N08_Gather_Results.py`

- **Kind / scope:** notebook (`.py` export); generic workflow notebook.
- **Paired notebook:** `code/notebooks/N08_Gather_Results.ipynb`
- **Role:** Consolidate scan-level outputs from earlier stages into dataset-level summary artifacts under `code/notebooks/summary_files/`.
- **Reads:** ROI time series, FC outputs, per-scan pBOLD CSVs, TSNR summaries, GS kappa / rho summaries, GS traces, Tedana ICA metrics, physiology time series, and physiology regressors from earlier stages.
- **Writes:** `summary_files/<DATASET>_FC.pkl`, `summary_files/<DATASET>_pBOLD.nc`, `summary_files/<DATASET>_TSNR.pkl`, `summary_files/<DATASET>_GS_info_and_ts.pkl`, `summary_files/<DATASET>_Tedana_QC.pkl`, `summary_files/<DATASET>_ICAs.pkl`, `summary_files/<DATASET>_Physiological_Timeseries.pkl`, and `summary_files/<DATASET>_Physiological_Regressors.pkl`.
- **Used next by:** `N09`, `N10a`, `N10b`, `N11`, `N12`, `N13`, `N14`, `N15`, `N16`, and `N17`.
- **Notes:** If any upstream processing stage is rerun, this notebook should be rerun so downstream notebooks see refreshed summary files.

## 14. Connectome predictive modeling (CPM)

### `code/notebooks/N13_RunCPMAnalyses.py`

- **Kind / scope:** notebook (`.py` export); evaluation-facing workflow notebook.
- **Paired notebook:** `code/notebooks/N13_RunCPMAnalyses.ipynb`
- **Role:** Prepare cached CPM inputs and create the SWARM script for the CPM model runs.
- **Reads:** `summary_files/evaluation_FC.pkl`, evaluation motion traces, and the evaluation behavioral tables from the download directory.
- **Writes:** `code/notebooks/cache/cpm/<ses>_behavior.pkl`, `code/notebooks/cache/cpm/<ses>_<pipeline>_NORDIC-<on/off>_fc.pkl`, `code/notebooks/cache/cpm/<ses>_motion.pkl`, scenario-specific CPM output directories under `code/notebooks/cache/cpm/<ses>_<pipeline>_NORDIC_<on/off>/` (created later by the batch runs), and the SWARM script / log folder `N13_CPM_IQ.<ATLAS_NAME>.SWARM.sh`.
- **Used next by:** `code/python/cpm_batch.sh`, `code/python/cpm_batch.py`, and `N14_Figure07_CPMresults.py`.
- **Notes:** The notebook itself does not fit the CPM models; it prepares the cache and the batch commands that do so.

### `code/python/cpm_batch.sh`

- **Kind / scope:** shell wrapper; generic.
- **Role:** Activate the expected environment and call the CPM CLI for one model run.
- **Reads:** environment variables `BEHAV_FILE`, `BEHAV`, `OUT_LABEL`, `OUT_DIR`, `ITER`, `FC_PATH`, `P_THR`, `COR_MODE`, `CONFOUND_FILE`, and `OTHER_PARS`.
- **Writes:** the CPM output folder requested by `OUT_DIR` and `OUT_LABEL`.
- **Used next by:** `N13_RunCPMAnalyses.py`.
- **Notes:** This wrapper is site-specific because it hard-codes the conda activation path from page 2.

### `code/python/cpm_batch.py`

- **Kind / scope:** Python CLI script; generic.
- **Role:** Run one CPM model iteration given cached FC predictors, behaviors, and optional motion confounds.
- **Reads:** pickled behavior and FC dataframes, the target behavior name, cross-validation settings, thresholding settings, correlation mode, optional confounds, and output location.
- **Writes:** a pickled CPM output object inside the requested output directory.
- **Used next by:** `N14_Figure07_CPMresults.py` reads the resulting CPM outputs.
- **Notes:** The CLI supports multiple thresholding modes (`p`, `r`, or density), optional motion residualization, and repeated iterations.

### `code/notebooks/N14_Figure07_CPMresults.py`

- **Kind / scope:** notebook (`.py` export); evaluation figure notebook.
- **Paired notebook:** `code/notebooks/N14_Figure07_CPMresults.ipynb`
- **Role:** Build Figure 7 from the cached CPM outputs.
- **Reads:** scenario-specific CPM result folders under `code/notebooks/cache/cpm/<ses>_<pipeline>_NORDIC_<on/off>/`, produced by the `N13` + `cpm_batch.py` workflow.
- **Writes:** `./figures/pBOLD_Figure07_a.png`, `./figures/pBOLD_Figure07_b.png`, intermediate scatter panels saved with legacy names `./figures/pBOLD_Figure05_<i>.png`, and the final layout `./figures/pBOLD_Figure07.html`.
- **Used next by:** figure export / manuscript preparation only.
- **Notes:** The `Figure05`-style panel names are stale legacy names but the reuse is intentional and part of the current code.

## 15. Figure notebooks and figure helpers

### `code/notebooks/N04a_Figure01_Simulation.py`

- **Kind / scope:** notebook (`.py` export); figure notebook.
- **Paired notebook:** `code/notebooks/N04a_Figure01_Simulation.ipynb`
- **Role:** Generate Figure 1, which illustrates how covariance-based FC behaves across echoes under the two limiting signal regimes described in the manuscript.
- **Reads:** representative discovery ROI time series produced by earlier processing.
- **Writes:** `./figures/pBOLD_Figure01.html`.
- **Used next by:** figure export / manuscript preparation only.
- **Notes:** The repo also includes a committed preview PNG `code/notebooks/figures/pBOLD_Figure01.png`.

### `code/notebooks/N04c_SupplFig01.py`

- **Kind / scope:** notebook (`.py` export); figure notebook.
- **Paired notebook:** `code/notebooks/N04c_SupplFig01.ipynb`
- **Role:** Generate Supplementary Figure 1, which illustrates the heteroscedasticity example used to motivate pBOLD.
- **Reads:** representative ROI time series from earlier processing.
- **Writes:** `./figures/pBOLD_SuppFig01.html`.
- **Used next by:** figure export / manuscript preparation only.
- **Notes:** The repo also includes a committed preview PNG `code/notebooks/figures/pBOLD_SuppFig01.png`.

### `code/notebooks/N09_Figure03_pBOLDonDiscovery.py`

- **Kind / scope:** notebook (`.py` export); discovery figure notebook.
- **Paired notebook:** `code/notebooks/N09_Figure03_pBOLDonDiscovery.ipynb`
- **Role:** Create Figure 3 from the discovery summary files and selected raw trigger files.
- **Reads:** `summary_files/discovery_pBOLD.nc`, `summary_files/discovery_FC.pkl`, and selected trigger / scan-level files from the discovery dataset.
- **Writes:** `./figures/pBOLD_Figure03_b.html`, `./figures/pBOLD_Figure03_c.html`, `./figures/pBOLD_Figure03_d.html`, and `./figures/pBOLD_Figure03_e.html`.
- **Used next by:** figure export / manuscript preparation only.
- **Notes:** This notebook mixes summary-file inputs with selected scan-level files to build the final figure panels.

### `code/notebooks/N10a_TSNR_and_pBOLD_BarPlots_Figure04.evaluation.py`

- **Kind / scope:** notebook (`.py` export); evaluation figure notebook.
- **Paired notebook:** `code/notebooks/N10a_TSNR_and_pBOLD_BarPlots_Figure04.evaluation.ipynb`
- **Role:** Create Figure 4 from the evaluation summary files, and also generate panels c and d used in Supplementary Figure 3.
- **Reads:** `summary_files/evaluation_TSNR.pkl` and `summary_files/evaluation_pBOLD.nc`.
- **Writes:** `./figures/pBOLD_Figure04.html`, `./figures/pBOLD_SuppFig03_c.png`, and `./figures/pBOLD_SuppFig03_d.png`.
- **Used next by:** `N15_SuppFigure03_pBOLDandTSNR_as_function_of_mNORDIC.py` for the supplementary-figure composition.
- **Notes:** The notebook is evaluation-specific (`DATASET='evaluation'` in code).

### `code/notebooks/N10b_TSNR_and_pBOLD_BarPlots_SuppFig03.discovery.py`

- **Kind / scope:** notebook (`.py` export); discovery figure notebook.
- **Paired notebook:** `code/notebooks/N10b_TSNR_and_pBOLD_BarPlots_SuppFig03.discovery.ipynb`
- **Role:** Create panels a and b of Supplementary Figure 3 from the discovery summary files.
- **Reads:** `summary_files/discovery_TSNR.pkl` and `summary_files/discovery_pBOLD.nc`.
- **Writes:** `./figures/pBOLD_SuppFig03_a.png` and `./figures/pBOLD_SuppFig03_b.png`.
- **Used next by:** `N15_SuppFigure03_pBOLDandTSNR_as_function_of_mNORDIC.py`.
- **Notes:** The notebook is discovery-specific (`DATASET='discovery'` in code).

### `code/notebooks/N11_Figure05_ScanLevel_ProblemIdentification.py`

- **Kind / scope:** notebook (`.py` export); evaluation figure notebook.
- **Paired notebook:** `code/notebooks/N11_Figure05_ScanLevel_ProblemIdentification.ipynb`
- **Role:** Create Figure 5 by combining scan-level quality metrics, representative scan examples, instacorr maps, FC matrices, and physiology traces.
- **Reads:** evaluation summary files including `summary_files/evaluation_pBOLD.nc`, `summary_files/evaluation_TSNR.pkl`, `summary_files/evaluation_FC.pkl`, and `summary_files/evaluation_Physiological_Timeseries.pkl`, plus selected scan-level files.
- **Writes:** intermediate figure assets such as `./figures/pBOLD_Figure05_a.png` and `./figures/pBOLD_Figure05_b_ICmap.png` through `./figures/pBOLD_Figure05_g_ICmap.png`, then the final layout `./figures/pBOLD_Figure05.html`.
- **Used next by:** figure export / manuscript preparation only.
- **Notes:** The notebook is evaluation-specific (`DATASET='evaluation'` in code) even though earlier high-level descriptions may refer to a broader scan-level problem-identification theme.

### `code/notebooks/N12_Figure06_KappaRho_of_GS.py`

- **Kind / scope:** notebook (`.py` export); evaluation figure notebook.
- **Paired notebook:** `code/notebooks/N12_Figure06_KappaRho_of_GS.ipynb`
- **Role:** Create Figure 6 from the GS kappa / rho summary and the physiology variance-explained summaries.
- **Reads:** `./summary_files/evaluation_gs_kappa_rho.csv`, `./summary_files/evaluation_varexp_gs_physio.real_data.csv`, `./summary_files/evaluation_varexp_gs_physio.null_distribution.csv`, and motion traces.
- **Writes:** `./figures/pBOLD_Figure06_a.png` and `./figures/pBOLD_Figure06.html`.
- **Used next by:** figure export / manuscript preparation only.
- **Notes:** The notebook is evaluation-specific (`DATASET='evaluation'` in code).

### `code/notebooks/N15_SuppFigure03_pBOLDandTSNR_as_function_of_mNORDIC.py`

- **Kind / scope:** notebook (`.py` export); figure-composition notebook.
- **Paired notebook:** `code/notebooks/N15_SuppFigure03_pBOLDandTSNR_as_function_of_mNORDIC.ipynb`
- **Role:** Assemble Supplementary Figure 3 from the panel PNGs created by `N10a` and `N10b`.
- **Reads:** `./figures/pBOLD_SuppFig03_a.png`, `./figures/pBOLD_SuppFig03_b.png`, `./figures/pBOLD_SuppFig03_c.png`, and `./figures/pBOLD_SuppFig03_d.png`.
- **Writes:** `./figures/pBOLD_SuppFig03.html`.
- **Used next by:** figure export / manuscript preparation only.
- **Notes:** This notebook is purely compositional; it does not recompute TSNR or pBOLD.

### `code/bash/S10_SuppFigure04_GetIndividualPanels.sh`

- **Kind / scope:** bash figure helper; generic.
- **Role:** Create the individual AFNI panel images needed for Supplementary Figure 4.
- **Reads:** NORDIC on/off processed scans, differential errts volumes, and the figure directory configuration.
- **Writes:** panel PNG series such as `pBOLD_SuppFig04_<SBJ>_<SES>_mean.*.png`, `pBOLD_SuppFig04_<SBJ>_<SES>_stdv.*.png`, `pBOLD_SuppFig04_<SBJ>_<SES>_no_reg_sbco.*.png`, and `pBOLD_SuppFig04_<SBJ>_<SES>_basic_reg_sbco.*.png` under `code/notebooks/figures/`.
- **Used next by:** `N16_SuppFig04_NORDIC_removes_structure.py`.
- **Notes:** The script uses AFNI tools including `3dUndump` and `@chauffeur_afni`.

### `code/notebooks/N16_SuppFig04_NORDIC_removes_structure.py`

- **Kind / scope:** notebook (`.py` export); evaluation figure notebook.
- **Paired notebook:** `code/notebooks/N16_SuppFig04_NORDIC_removes_structure.ipynb`
- **Role:** Create Supplementary Figure 4 from the panel PNGs generated by `S10_SuppFigure04_GetIndividualPanels.sh`.
- **Reads:** the `pBOLD_SuppFig04_<SBJ>_<SES>_*` panel PNGs created by `S10`.
- **Writes:** `./figures/pBOLD_SuppFig04.html`.
- **Used next by:** figure export / manuscript preparation only.
- **Notes:** The notebook is evaluation-specific (`DATASET='evaluation'` in code) and includes example shell calls to `S10` in notebook comments.

## 16. Exploratory dashboard and support modules

### `code/notebooks/N17_Data_Exploration_Dashboard.py`

- **Kind / scope:** notebook (`.py` export); exploratory notebook.
- **Paired notebook:** `code/notebooks/N17_Data_Exploration_Dashboard.ipynb`
- **Role:** Build an interactive dashboard for exploring scan-level FC, pBOLD, TSNR, GS, Tedana, and physiology summaries.
- **Reads:** `summary_files/<DATASET>_FC.pkl`, `summary_files/<DATASET>_pBOLD.nc`, `summary_files/<DATASET>_TSNR.pkl`, `summary_files/<DATASET>_Tedana_QC.pkl`, `summary_files/<DATASET>_gs_kappa_rho.csv` (evaluation only), `summary_files/<DATASET>_GS_info_and_ts.pkl`, `summary_files/<DATASET>_ICAs.pkl`, `summary_files/<DATASET>_Physiological_Timeseries.pkl`, and `summary_files/<DATASET>_Physiological_Regressors.pkl`.
- **Writes:** no explicit saved dashboard artifact is visible in the exported code; the notebook builds a `BootstrapTemplate` in memory for interactive use.
- **Used next by:** exploratory use only.
- **Notes:** The notebook prompts the user to choose `discovery` or `evaluation` at runtime.

### `code/notebooks/utils/dashboard.py`

- **Kind / scope:** utility module; imported support code.
- **Role:** Provide plotting and panel-building helpers used by the dashboard notebook.
- **Reads:** objects passed in by callers, typically summary-file structures loaded by `N17_Data_Exploration_Dashboard.py`.
- **Writes:** no direct file outputs in normal use.
- **Used next by:** `N17_Data_Exploration_Dashboard.py` and any notebook that imports these dashboard helpers.
- **Notes:** This is not a top-level entry point.

### `code/notebooks/utils/basics.py`

- **Kind / scope:** utility module; imported support code.
- **Role:** Centralize project paths, dataset helpers, atlas helpers, echo-time helpers, and convenience functions used throughout the notebooks.
- **Reads:** project-root resources such as `resources/good_scans.txt`, ROI info files, and dataset metadata.
- **Writes:** no direct file outputs in normal use.
- **Used next by:** many notebooks and scripts across the repo.
- **Notes:** For wiki wording, use the discovery session labels that appear in actual paths and dataset helpers: `constant_gated` and `cardiac_gated`. The top-level `SESSIONS` constant in this utility still uses `constant_gating` / `cardiac_gating`, which is an implementation inconsistency rather than the canonical naming used elsewhere.

### `code/notebooks/utils/fc_matrices.py`

- **Kind / scope:** utility module; imported support code.
- **Role:** Provide helper functions for working with FC matrices and derived visualizations.
- **Reads:** data structures passed in by callers.
- **Writes:** no direct file outputs in normal use.
- **Used next by:** downstream notebooks that need FC helper routines.
- **Notes:** This is not a top-level entry point.

### `code/notebooks/utils/io.py`

- **Kind / scope:** utility module; imported support code.
- **Role:** Provide I/O helpers, including support for exporting Panel layouts to PNG through a headless browser path.
- **Reads:** panel objects or other inputs passed in by callers.
- **Writes:** exported figure images when the PNG helper is used.
- **Used next by:** notebooks or utilities that need figure export helpers.
- **Notes:** This module depends on optional extras described on page 2, including `selenium`, `firefox`, and `geckodriver`.

### `code/notebooks/utils/__init__.py`

- **Kind / scope:** package initializer; imported support code.
- **Role:** Mark `code/notebooks/utils/` as a Python package.
- **Reads:** not applicable.
- **Writes:** no outputs.
- **Used next by:** Python import machinery and notebooks that import from `code/notebooks/utils/`.
- **Notes:** This file is not a user-facing entry point.