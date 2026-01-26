# Introduction

This repository contains the code used for this publication: Gonzalez-Castillo et al. "A new fMRI quality metric using multi-echo information: theory, validation and applications"

In this wiki you will find instructions of how to conduct the analyses by running all notebooks in the correct order (as described below).

# Software Requirements

1. <u>Matlab</u>: it is used to run NORDIC denoising
2. <u>NORDIC</u>: available [here](https://github.com/SteenMoeller/NORDIC_Raw)
3. <u>Freesurfer (v.7.4.1)</u>: for pre-processing of anatomical data
4. <u>AFNI</u>: for pre-processing of anatomical and functional data
5. <u>tedana (v 25.0.1)</u>: for multi-echo based automatic denoising
5. <u>Phython 3.10 environment</u>: please see provided [yaml](add link when available) file to see all required packages.

# Datasets used in this work

In this work, we utilize two different datasets:

### 1. Small (n<10) Multi-Echo dataset with regular and irregular repetition time.

We refer to this dataset throughout the publication and code as the ```discovery dataset```. We use this dataset to test our theoretical observations on empirical data that is both dominated by BOLD fluctuations (regular TR and low motion) and S0 fluctuations (irregular TR).

* Original Publication describing the dataset: Gonzalez-Castillo et al. "[Evaluation of multi-echo ICA denoising for task based fMRI studies: Block designs, rapid event-related designs, and cardiac-gated fMRI](https://www.sciencedirect.com/science/article/pii/S1053811916303639)" NeuroImage 2016.

* Access to publicly available version of the dataset: [coming soon]

### 2. Large (n > 400) Multi-echo Dataset:

We refer to this dataset throughout the publication and code as the ```evaluation dataset```. We use this dataset to evaluate how $p_{BOLD}$ (our newly defined QC metric) can help us elucidate pre-processing issues not discernible when relying on more traditional QC metrics such as temporal signal to noise ratio. 

* Original Publication describing the dataset: Spreng et al. "[Neurocognitive aging data release with behavioral, structural and multi-echo functional MRI measures](https://www.nature.com/articles/s41597-022-01231-7)"

* You can download this dataset [here](https://openneuro.org/datasets/ds003592). 

# Data Pre-processing

Data pre-processing and analyses were conducted on the NIH High Computing Performance System [Biowulf](biowulf.nih.gov) using its batch job capabilities. What this means, is that you will (often) find the following files associated with each pre-processing step:

* ```Swarm File creation script```: this can be a bash script ending in ```.CreateSwarm.sh``` or a python notebook. What this code does is to generate a swarm file (ending in ```<job_descriptor>_SWARM.sh```) that will contain one line per dataset. At the top of the swarm file there will be a commented line with the swarm call to submit this file into the batch management system. It is likely that you might need to modify these files to match your computing infrastructure.

* ```Swarm File```: as described above, these are files ending in ```<job_descriptor>_SWARM.sh``` that will contain one line per dataset. These files (as used at NIH) are available in this repo at the location [].

* ```Logging folder```: for most pre-processing steps the code will create a folder where the batch management system will write log files. These files can be helpful when debugging jobs that did not finalize correctly (e.g., due to time limitations, memory limitation, etc.). Log folders and files are not included in this repository.

Pre-processing for both datasets was conducted as follows:

### 1. Pre-process anatomical scans with Freesurfer

We run T1 scans through Freesurfer [```recon-all``` pipeline](https://surfer.nmr.mgh.harvard.edu/fswiki/recon-all) prior to any other analyses. The main purpose for doing this is to have subject specific masks of the grey matter ribbon, white matter and CSF compartments that will be used later as part of basic denoiding.

This is accomplished using the following scripts:

* ```Discovery Dataset```: use [```S00a_Freesurfer.discovery.CreateSwarm.sh```](../code/bash/S00a_Freesurfer.discovery.CreateSwarm.sh)

* ```Evaluation Dataset```: use [```S00a_Freesurfer.evaluation.CreateSwarm.sh```](../code/bash/S00a_Freesurfer.evaluation.CreateSwarm.sh)

### 2. Convert freesurfer outputs to SUMA/AFNI readable files

Next, we run AFNI program [```@SUMA_Make_Spec_FS```](https://afni.nimh.nih.gov/pub/dist/doc/program_help/@SUMA_Make_Spec_FS.html) to convert Freesurfer surfaces to SUMA format and parcellation files to NIFTI format.

This is accomplished using the following scripts:

* ```Discovery Dataset```: use [```S00b_Freesurfer2AFNI.discovery.CreateSwarm.sh```](../code/bash/00b_Freesurfer2AFNI.discovery.CreateSwarm.sh)

* ```Evaluation Dataset```: use [```S00b_Freesurfer2AFNI.evaluation.CreateSwarm.sh```](../code/bash/00b_Freesurfer2AFNI.evaluation.CreateSwarm.sh)

### 3. Estimate spatial transformation from T1 to MNI space

Now, we will use AFNI program [```sswarper2```](https://afni.nimh.nih.gov/pub/dist/doc/program_help/sswarper2.html) to estimate a combination of linear and non-linear transformation to bring each subject T1 high resolution anatomical data into MNI space, as defined by the template ```MNI152_2009_template_SSW```

This can be accomplished using the following scripts:

* ```Discovery Dataset```: use [```S01_Preproc_Anat.discovery.CreateSwarm.sh```](../code/bash/S01_Preproc_Anat.discovery.CreateSwarm.sh)

* ```Evaluation Dataset```: use [```S01_Preproc_Anat.evaluation.CreateSwarm.sh```](../code/bash/S01_Preproc_Anat.evaluation.CreateSwarm.sh)

These scripts rely underneath on [```S01_Preproc_Anat.sh```](../code/bash/S01_Preproc_Anat.sh) to convert input files to sswarper2 from NIFTI to BRIK/HEAD format prior to calling sswarper2.

### 4. NORDIC Denoising

[NORDIC](https://www.sciencedirect.com/science/article/pii/S1053811920310247) has been recently proposed as a way to reduce the amount of thermal noise in fMRI data. As part of this project, we will test the effects of running NORDIC in different preprocessing pipelines, and, importantly its interaction with tedana denoising.

NORDIC denoising (when applicable) must be performed on functional data prior to any other pre-processing step. 

There are different flavors of NORDIC, with one version requiring both magnitude and phase data, and another version requiring only magnitude data. Here we use the magnitude-only version, as no phase data is available for either dataset.

To run NORDIC denoising, please use the following scripts:

* ```Evaluation Dataset```: use [```S02_NORDIC_Denosing.evaluation.CreateSwarm.sh```](../code/bash/S02_NORDIC_Denosing.evaluation.CreateSwarm.sh)

* ```Discovery Dataset```: use [```S02_NORDIC_Denosing.discovery.CreateSwarm.sh```](../code/bash/S02_NORDIC_Denosing.discovery.CreateSwarm.sh)

These scripts create the batch jobs that will call [```run_NORDIC.sh```](../code/matlab/run_NORDIC.sh). This is a short bash script that opens a matlab session and runs the NORDIC software on a given dataset. For the purpose of this project, NORDIC is run separately on each echo. Also, note that you will have to change the path to your NORDIC installation on line 25 (addpath call).

### 5. Evaluate NORDIC denoising

To ensure that NORDIC performed as expected, we next estimate the amount of thermal noise in each dataset. We do this independently for each echo time. Optimally, estimation of thermal noise requires the acquisition of a few "noise" scans during which the RF gradients are Off. Our data does not contain such "noise" volumes, so we have to use an alternative method that estimates thermal noise from a region of interest outside the brain devoid of signal contributions. 

To estimate the thermal noise in each echo, please use the following scripts:

* ```Discovery Dataset```: [```S03_ThermalNoise_Estimation.discovery.CreateSwarm.sh```](../code/bash/S03_ThermalNoise_Estimation.discovery.CreateSwarm.sh)

* ```Evaluation Dataset```: [```S03_ThermalNoise_Estimation.evaluation.CreateSwarm.sh```](../code/bash/S03_ThermalNoise_Estimation.evaluation.CreateSwarm.sh)

These scripts create swarm files with one entry per echo per scan that call [```S03_ThermalNoise_Estimation.sh```](../code/bash/S03_ThermalNoise_Estimation.sh). This program does two things: 1) generates an ROI free of signal contributions by ensuring signal levels are the same across all echoes; 2) Estimates the standard deviation across space within the ROI for each acquisition and then averages those.

Once we have estimates of thermal noise for all scans and echoes, we use notebook [```N00_NORDIC_Evalaution.ipynb```](../code/notebooks/N00_NORDIC_Evalaution.ipynb) to load these estimates and show them as bar plots.

<center>[ADD FIGURE HERE]</center>

### 6. Pre-process Functional Data

In this project we will pre-process the functional data using several different pipelines that differ in terms of:

* Whether or not we apply NORDIC denoising prior to any additional pre-processing step.
* Whether or not we include the Global Signal as a nuisance regressor
* Whether or not we include tedana "rejected" components as additional nuisance regressors
* Whether or not tedana uses fastica or robustica during component estimation.

So, in a nutshell, depending on whether or not we apply NORDIC denoising and on which nuisance signals we incorporate as regressors on the regression step, we end up with 8 different pre-processing pipelines

<u>1. Basic pipeline with NORDIC off</u>
   * Despiking
   * Time-shift correction
   * Head motion estimation
   * Spatial normalization towards MNI space (pre-computed as explained above)
   * Nuisance regression: Motion + First Derivative of Motion + 5th order Legendre Polynomial + aCompCorr

<u>2. GSR with NORDIC off</u>
   * Same as Pipeline 1 but also including the Global Signal as an additional regressor.

<u>3. Tedana-fastica with NORDIC off</u>
   * Same as Pipeline 1 but also including "rejected" components estimated with [tedana](https://tedana.readthedocs.io/en/stable/) using fastica.

<u>4. Tedana-robustica with NORDIC off</u>
   * Same as Pipeline 1 but also including "rejected" components estimates with [tedana](https://tedana.readthedocs.io/en/stable/) using [robustICA](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/s12859-022-05043-9).   

<u>5. Basic pipeline with NORDIC on</u>
   * Same as Pipeline 1 but providing as input to the pipeline data the outputs from running NORDIC magnitude-only denoising.

<u>6. GSR with NORDIC on</u>
   * Same as Pipeline 2 but providing as input to the pipeline data the outputs from running NORDIC magnitude-only denoising.

<u>7. Tedana-fastica with NORDIC on</u>
   * Same as Pipeline 3 but providing as input to the pipeline data the outputs from running NORDIC magnitude-only denoising.

<u>8. Tedana-robustica with NORDIC on</u>
   * Same as Pipeline 4 but providing as input to the pipeline data the outputs from running NORDIC magnitude-only denoising.

To implement all these pipelines we use a combination of scripts and notebooks that I will describe next:

* [```S04_Afni-Preproc-fMRI_discovery-cardiac_gated_NORDIC-off.CreateSwarm.sh```](../code/bash/S04_Afni-Preproc-fMRI_discovery-cardiac_gated_NORDIC-off.CreateSwarm.sh) and [```S04_Afni-Preproc-fMRI_discovery-constant_gated_NORDIC-off.CreateSwarm.sh```](S04_Afni-Preproc-fMRI_discovery-cardiac_gated_NORDIC-off.CreateSwarm.sh): run the basic pipeline and the tedana-fastica pipeline with NORDIC off on the evaluation dataset (i.e., pipelines 1 and 3 above). These scripts call ```afni_proc``` for each individual scan and then creates a swarm file with the calls to all resulting pre-processing scripts. Those were then submitted as batch jobs in biowulf.

* [```S05_Afni-Preproc-fMRI_discovery-cardiac_gated_NORDIC-on.CreateSwarm.sh```](../code/bash/S05_Afni-Preproc-fMRI_discovery-cardiac_gated_NORDIC-on.CreateSwarm.sh) and [```S05_Afni-Preproc-fMRI_discovery-constant_gated_NORDIC-on.CreateSwarm.sh```](S05_Afni-Preproc-fMRI_discovery-cardiac_gated_NORDIC-on.CreateSwarm.sh): run the basic pipeline and the tedana-fastica pipeline with NORDIC on on the evaluation dataset (i.e., pipelines 1 and 3 above). These scripts call ```afni_proc``` for each individual scan and then creates a swarm file with the calls to all resulting pre-processing scripts. Those were then submitted as batch jobs in biowulf.

# Table with info regarding where each figure, table is created

| Figure | Notebook |
|:------ | :------- |
| Supp. Fig. 2.a | [```N01_ThermalNoise_beforeAafter_NORDIC.discovery```](../code/notebooks/N01_ThermalNoise_beforeAfter_NORDIC.discovery.ipynb) |
| Supp. Fig. 2.b | [```N01_ThermalNoise_beforeAafter_NORDIC.evalaution```](../code/notebooks/N01_ThermalNoise_beforeAfter_NORDIC.evaluation.ipynb) |

