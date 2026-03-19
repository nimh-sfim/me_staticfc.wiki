# Software requirements and environment assumptions

This page documents the **software stack and execution assumptions that are explicit in the current code**. It focuses on:

- external software that the code calls directly,
- Python environments and packages that are visible in imports or wrapper scripts,
- site-specific runtime assumptions baked into shell scripts and notebooks,
- items that will likely need editing on a new system.

> **NOTE**: This page does **not** try to provide a full installation guide.

## Assumed Execution Environment

| Assumption | Evidence in code | Practical implication |
|---|---|---|
| POSIX-style shell environment | The repo relies on `bash` scripts, shell utilities such as `find`, `dirname`, `basename`, `whoami`, and filesystem operations such as `os.symlink()` in notebook code. | The code is written for a Unix-like environment rather than a platform-neutral runtime. |
| Jupyter-based notebook execution | The repo tracks paired `.ipynb` notebooks and exported `.py` notebook scripts. | For notebook-driven steps, the `.ipynb` files are the safer interactive entry points. |
| Cluster job orchestration with `swarm` | Multiple shell scripts and notebooks generate `swarm` files and log directories instead of running heavy computation directly. | On a non-`swarm` system, those generators will need to be adapted or bypassed. |
| Environment modules | Shell scripts use both `module load ...` and `ml ...`, for example `module load afni`, `module load matlab`, and `ml afni`. | The current code assumes a module system or an equivalent wrapper, as it is the case in the Biowulf cluster. |
| `tcsh` is available | The AFNI preprocessing swarm entries run `tcsh -xef ${AFNI_PROC_OUT_SCRIPT}`, and ROI-level TSNR summaries use `compute_ROI_stats.tcsh`. | A pure-`bash` environment is not enough for the full workflow. |

## Required external neuroimaging software

| Software | Why it is needed in this repo | Where it is visible in code |
|---|---|---|
| [**AFNI**](https://afni.nimh.nih.gov/) | Core preprocessing, anatomical warping, ROI extraction, FC estimation, TSNR computation, thermal-noise estimation, QC parsing, physiology handling, and figure helper scripts. | `S01_Preproc_Anat.sh`, `S03_ThermalNoise_Estimation.sh`, `S04*`, `S05*`, `S06*`, `S07*`, `S08_Basic_and_GSR_pipeline_and_ROIextract.sh`, `S09_Tedana_pipelines_and_ROIextract.sh`, `S10_SuppFigure04_GetIndividualPanels.sh`, `N02_*`, `N07_Extract_Physio_Regressors.py`, `N08_Gather_Results.py` |
| [**FreeSurfer**](https://surfer.nmr.mgh.harvard.edu/) | T1 preprocessing and anatomical derivatives used downstream. | `S00a_Freesurfer.discovery.CreateSwarm.sh`, `S00a_Freesurfer.evaluation.CreateSwarm.sh` call `recon-all`. |
| **SUMA / AFNI FreeSurfer bridge** | Conversion of FreeSurfer outputs into SUMA/AFNI derivatives. | `S00b_Freesurfer2AFNI.discovery.CreateSwarm.sh` and `.evaluation.CreateSwarm.sh` call `@SUMA_Make_Spec_FS`, which it is distributed as part of `AFNI`. |
| [**MATLAB**](https://www.mathworks.com/products/matlab.html) | Execution of the NORDIC denoising stage. | `code/matlab/run_NORDIC.sh` uses `module load matlab` and launches `matlab -nojvm`. |
| [**NORDIC source code**](https://github.com/SteenMoeller/NORDIC_Raw) | The MATLAB stage calls `NIFTI_NORDIC(...)` from NORDIC Raw | `code/matlab/run_NORDIC.sh` does `addpath('/data/SFIMJGC_Introspec/NORDIC_Raw/')`. |
| [**tedana**](https://github.com/ME-ICA/tedana) | Multi-echo denoising during AFNI preprocessing and kappa/rho estimation for the global signal. | AFNI preprocessing swarm entries activate the `tedana_2025a` python environment which includes the latest version of tedana; `code/python/GS_kappa_and_rho.py` imports `tedana.metrics.collect.generate_metrics` and `tedana.io.OutputGenerator`. |

## Required Python Packages

### Numerical and data handling

- `numpy`
- `pandas`
- `xarray`
- `scipy`
- `statsmodels`
- `scikit-learn`
- `tqdm`

### Neuroimaging and AFNI-adjacent Python modules

- `nilearn`
- `nibabel`
- `tedana`
- `afnipy`: distributed with `AFNI`

### Interactive plotting, dashboards, and static figures

- `panel`
- `holoviews`
- `hvplot`
- `bokeh`
- `matplotlib`
- `seaborn`

### Additional plotting / annotation helpers

- `networkx`
- `nxviz`
- `statannotations`

### External non-repo Python namespace

- `sfim_lib`: available from https://github.com/nimh-sfim/sfim_lib

## Folder Structure

The repo is **not self-contained**. The code assumes a larger project directory around the repo checkout.

The central path is:

- `PRJ_DIR = /data/SFIMJGC_HCP7T/BCBL2024/`

From that root, the code expects sibling directories such as:

- `openeuro/meica_eval/`: location where to download the discovery dataset
- `openeuro/des003592-download/`: location where to download the evaluation dataset.
- `freesurfer/`: location where freesurfer will write outputs
- `prcs_data/`: location where pre-processed data resides
- `atlases/`: location where dataset specific versions of the Powers 264 atlas reside.
- `resources/`: location where to write intermediate summary files
- `swarm.<USERNAME>/`: location where to write SWARM jobs
- `logs.<USERNAME>/`: location where SWARM job writes log files.

This means that simply cloning the repo is **not** enough to run it. The surrounding project tree must also exist in the layout expected by the code.

## Hard-coded paths and names that will likely need editing on a new system

| Current code assumption | Where it appears | What will need attention on a new system |
|---|---|---|
| `/data/SFIMJGC_HCP7T/BCBL2024/` as project root | `code/notebooks/utils/basics.py` and many shell scripts | This is the main root that should be centralized and edited first. |
| `/data/SFIMJGC_HCP7T/Apps/miniconda38/etc/profile.d/conda.sh` | `compute_pBOLD.sh`, `GS_kappa_and_rho.sh`, `GS_physio_exp_var.sh`, `cpm_batch.sh`, and AFNI preprocessing swarm lines | The conda initialization path is site-specific. |
| `generic_2025a`, `tedana_2025a`, `BOLD WAVES 2024a` | caonda environments | A single conda enviroment can be created with all requirements, and its name used anywhere where these environments are called. |
| `/data/SFIMJGC_Introspec/NORDIC_Raw/` | `code/matlab/run_NORDIC.sh` | The MATLAB `addpath(...)` target will need to be updated to reflect the location of NORDIC Raw in your system. |
| `swarm.<USERNAME>/` and `logs.<USERNAME>/` under `PRJ_DIR` | many generator notebooks and shell scripts | The orchestration layout is built around per-user swarm and log folders. |

## Notebook-specific assumptions

A few notebook-level assumptions are worth recording here because they affect how the repo should be used:

- The paired `.ipynb` files are the intended interactive notebook entry points.
- Several exported `.py` notebook files still contain notebook magics, so they are not clean standalone command-line scripts in all cases.
- The two `N02_PrepapreAtlas_Power264.*` notebooks call `nilearn.datasets.fetch_coords_power_2011(False)`. If the Power atlas metadata are not already cached locally, this step may require a successful nilearn dataset download.
- The `N02_PrepapreAtlas_Power264.*` notebooks also include an explicit manual AFNI `3dUndump` step in notebook text for creating the initial atlas NIfTI. `AFNI` must be available.

## Practical checklist before attempting to run this repo on a new system

1. Create or map a project root that mirrors the path layout expected by `PRJ_DIR`.
2. Ensure AFNI is installed broadly enough to provide both the command-line programs and the Python/TC-shell helpers used here.
3. Ensure FreeSurfer is available for the anatomical stages.
4. Ensure MATLAB is available, and edit `run_NORDIC.sh` so its `addpath(...)` points to a real NORDIC Raw installation.
5. Build Python environment(s) that contain the imported package inventory above, including `sfim_lib` and any AFNI-adjacent Python modules needed by the selected stages.
6. Decide whether you will preserve the current `swarm`/module/SLURM execution model or rewrite those generators for your scheduler or local execution strategy.
7. Update the hard-coded paths and environment names before trying to run any generated jobs.
8. Use the `.ipynb` notebooks, not the exported `.py` notebook files, for interactive notebook stages.
