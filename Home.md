# Introduction

This repository contains the code used for this publication "TO BE DETERMINED"

In this wiki you will find instructions of how to conduct the analyses by running all notebooks in the correct order (as described below).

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

* ```Discovery Dataset```: use [```00b_Freesurfer2AFNI.discovery.CreateSwarm.sh```](../code/bash/00b_Freesurfer2AFNI.discovery.CreateSwarm.sh)

* ```Evaluation Dataset```: use [```00b_Freesurfer2AFNI.evaluation.CreateSwarm.sh```](../code/bash/00b_Freesurfer2AFNI.evaluation.CreateSwarm.sh)

### 3. Estimate spatial transformation from T1 to MNI space

Now, we will use AFNI program [```sswarper2```](https://afni.nimh.nih.gov/pub/dist/doc/program_help/sswarper2.html) to estimate a combination of linear and non-linear transformation to bring each subject T1 high resolution anatomical data into MNI space, as defined by the template ```MNI152_2009_template_SSW```

This can be accomplished using the following scripts:

* ```Discovery Dataset```:

* ```Evaluation Dataset```:

