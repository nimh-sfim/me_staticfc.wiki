Welcome to the wiki for the analysis code associated with the manuscript: **"A new fMRI quality metric using multi-echo information: Theory, validation and applications"**

This wiki is meant to help readers:

- understand the **order in which the code is meant to be run**,
- identify the **software and environment assumptions** baked into the repo,
- look up the **inputs, outputs, and handoff points** of each script and notebook,
- and find the **entry points needed to generate each figure**.

Here are a few links of where to start depending on your goals:

| Goal | Start with | Then go to |
|---|---|---|
| Run the workflow in the correct order | [Workflow overview and execution order](Workflow_Overview_and_Execution_Order.md) | [Software requirements and environment assumptions](Software_Requirements_and_Environment_Assumptions.md), then [Script and notebook reference](Script_and_Notebook_Reference.md) |
| Check what software or cluster setup is assumed | [Software requirements and environment assumptions](Software_Requirements_and_Environment_Assumptions.md) | [Workflow overview and execution order](Workflow_Overview_and_Execution_Order.md) |
| Look up what a specific script or notebook reads and writes | [Script and notebook reference](Script_and_Notebook_Reference.md) | [Workflow overview and execution order](Workflow_Overview_and_Execution_Order.md) |
| Regenerate a manuscript figure | [Figure generation guide](Figure_Generation_Guide.md) | [Script and notebook reference](Script_and_Notebook_Reference.md) if you need more detail on upstream dependencies |
| Use the stand-alone `compute_pBOLD.py` program for your own project | [compute_pBOLD usage / instrusctions](computepBOLD_usage.md) |

## Datasets used in this work
In this work, we utilize two different datasets:

1. Small (n<10) Multi-Echo dataset with regular and irregular repetition time.
We refer to this dataset throughout the publication and code as the discovery dataset. We use this dataset to test our theoretical observations on empirical data that is both dominated by BOLD fluctuations (regular TR and low motion) and S0 fluctuations (irregular TR).

Original Publication describing the dataset: Gonzalez-Castillo et al. "[Evaluation of multi-echo ICA denoising for task based fMRI studies: Block designs, rapid event-related designs, and cardiac-gated fMRI](https://www.sciencedirect.com/science/article/pii/S1053811916303639)" NeuroImage 2016.

Access to publicly available version of the dataset: [coming soon]

2. Large (n > 400) Multi-echo Dataset:
We refer to this dataset throughout the publication and code as the evaluation dataset. We use this dataset to evaluate how pBOLD (our newly defined QC metric) can help us elucidate pre-processing issues not discernible when relying on more traditional QC metrics such as temporal signal to noise ratio.

Original Publication describing the dataset: Spreng et al. "[Neurocognitive aging data release with behavioral, structural and multi-echo functional MRI measures](https://www.nature.com/articles/s41597-022-01231-7)"

You can download this dataset [here](https://openneuro.org/datasets/ds003592).


## Wiki Contents

### [Workflow overview and execution order](Workflow_Overview_and_Execution_Order.md)

Use this page first if you want the big picture. It explains:

- the three runtime roles used throughout the repo: SWARM generators, worker scripts, and interactive notebooks,
- the canonical stage order from FreeSurfer through CPM,
- where the discovery and evaluation branches differ,
- and when figure notebooks should be run relative to the upstream workflow.

### [Software requirements and environment assumptions](Software_Requirements_and_Environment_Assumptions.md)

Use this page before trying to execute anything. It documents:

- external neuroimaging software used by the repo,
- Python environment and package assumptions,
- hard-coded project-root and directory-layout expectations,
- cluster and SWARM assumptions,
- and notebook-specific caveats that affect execution.

### [Script and notebook reference](Script_and_Notebook_Reference.md)

Use this page when you need file-level detail. For each active script or notebook, it records:

- its role in the workflow,
- its main inputs,
- its explicit outputs or side effects,
- what consumes those outputs downstream,
- and any item-specific execution notes that are visible in the code.

### [Figure generation guide](Figure_Generation_Guide.md)

Use this page when your goal is to recreate figure outputs rather than to rerun the entire workflow. It provides:

- a figure-to-code map,
- minimum upstream requirements for each figure,
- code-selected inputs where notebooks hard-code example scans,
- and the explicit figure files written by the current code.

## Workflow at a glance

At the highest level, the current repo follows this order:

1. FreeSurfer reconstruction and SUMA/AFNI conversion
2. Anatomical spatial normalization
3. m-NORDIC denoising
4. Thermal-noise estimation
5. AFNI functional preprocessing for NORDIC-off and NORDIC-on branches
6. Evaluation-only QC scan selection
7. Dataset-specific atlas preparation
8. ROI extraction, FC generation, and TSNR computation
9. pBOLD computation
10. GS kappa/rho and physiology analyses
11. Summary-file aggregation
12. Evaluation-only CPM analyses
13. Figure generation and optional dashboard use

For the full stage-by-stage entry points, inputs, and outputs, see [Workflow overview and execution order](Workflow_Overview_and_Execution_Order.md).

## How to use the wiki efficiently

A practical reading order for most users is:

1. Read [Workflow overview and execution order](Workflow_Overview_and_Execution_Order.md).
2. Check [Software requirements and environment assumptions](Software_Requirements_and_Environment_Assumptions.md) against your environment.
3. Use [Script and notebook reference](Script_and_Notebook_Reference.md) while running or inspecting individual steps.
4. Use [Figure generation guide](Figure_Generation_Guide.md) only after the required upstream products exist.