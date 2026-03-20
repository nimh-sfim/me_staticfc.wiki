# `compute_pBOLD.py`

`compute_pBOLD.py` is a stand-alone command-line program for computing **pBOLD** from a set of ROI time series, one file per echo. It is useful when you already have parcellated multi-echo fMRI time series and want a scan-level pBOLD estimate without running the full repository workflow.

The program reads ROI time series for each echo, computes across-echo functional connectivity matrices, evaluates how strongly those matrices follow the expected **BOLD-like** versus **So-like** cross-echo behavior, and writes the resulting pBOLD values to a CSV file. This is consistent with the manuscript’s description of computing pBOLD from ROI-wise covariance structure across echo combinations.

## Python requirements

The script imports the following Python packages:

- `argparse`
- `itertools`
- `numpy`
- `pandas`
- `nilearn.connectome.sym_matrix_to_vec`

In practice, the required non-standard Python dependencies are:

- `numpy`
- `pandas`
- `nilearn`

A minimal install would therefore look like:

```bash
pip install numpy pandas nilearn
```

## Command usage

The program requires:

- one ROI time-series file per echo
- one echo time per file
- an output CSV path

Basic syntax:

```bash
python compute_pBOLD.py \
  -d <echo1_ts.csv>,<echo2_ts.csv>,<echo3_ts.csv> \
  -e <te1_ms>,<te2_ms>,<te3_ms> \
  -o <output_csv>
```

Optional arguments:

```bash
-m {cov,corr}
-t <line_preference_tolerance>
-mrq <max_radius_quantile>
```

### Arguments

`-d, --data`  
Comma-separated paths to the ROI time-series files, one file per echo.

`-e, --echo_times`  
Comma-separated echo times in milliseconds, in the same order as the files passed to `-d`.

`-m, --fc_metric`  
Functional connectivity metric used internally. Choices are:

- `cov` = covariance
- `corr` = correlation

Default: `cov`

`-o, --output`  
Path to the output CSV file.

`-t, --line_pref_tolerance`  
Tolerance used when deciding whether an edge is equally close to the BOLD-like and So-like lines.  
Default: `1e-3`

`-mrq, --max_radius_quantile`  
Quantile used to cap point weights when averaging edge preferences.  
Default: `0.95`

## Assumptions about input data

This program assumes the input files are already prepared ROI time series. From the code, the key assumptions are:

### 1. One file per echo
You must provide exactly one time-series file for each echo time. The script checks that the number of file paths matches the number of echo times.

### 2. Plain numeric text files
The files are loaded with `numpy.loadtxt()`. That means they should be plain text numeric arrays with no non-numeric headers. Space-delimited text is safest; simple delimiter-free numeric text also works.

### 3. Shape is timepoints × ROIs
The code transposes the loaded arrays before computing covariance/correlation, which means it expects each file to be arranged as:

- rows = time points
- columns = ROIs

This matches the repository’s ROI-extraction workflow, where each file is an ROI time-series matrix for one echo.

### 4. Same shape across echoes
All echo files should correspond to the same scan, same parcellation, same ROI ordering, and same number of time points.

### 5. ROI time series are already preprocessed/parcellated
`compute_pBOLD.py` does not perform motion correction, nuisance regression, atlas extraction, masking, or synchronization across echoes. Those must already be done upstream. In the manuscript, pBOLD is computed from representative ROI time series extracted from a whole-brain parcellation after preprocessing.

### 6. Echo times are in milliseconds
The script uses the supplied TE values directly to define the BOLD-like line slope, so they should be passed in milliseconds, matching the manuscript description.

### 7. Intended use is ROI-level pBOLD
This implementation computes pBOLD from ROI-by-ROI connectivity edges, not from voxelwise data. That aligns with the manuscript’s formulation using ROI connectivity matrices and edge distributions across echo-pair combinations.

## What the program computes

For each pair of echo-pair FC matrices, the program:

1. computes an FC matrix for every echo pair
2. vectorizes the upper triangle of each FC matrix
3. compares the edge cloud to:
   - the **So-like** line: slope 1, intercept 0
   - the **BOLD-like** line:
     - for `cov`: slope depends on the product of echo times
     - for `corr`: slope is 1
4. estimates a pBOLD value for each echo quadruple
5. computes a final scan-level pBOLD as a weighted average across all quadruples

This matches the manuscript’s theory section and scan-level averaging strategy across echo combinations.

## Output

The output is a CSV file with:

- one row per echo quadruple
- one final row named `scan`

The `pBOLD` value in the `scan` row is the main scan-level summary.

For a 3-echo dataset, the output will include all unique echo-quadruple comparisons used by the script, plus the final scan-level result.

## Example command line

Example for a 3-echo dataset:

```bash
python compute_pBOLD.py \
  -d sub-01_echo1.netts,sub-01_echo2.netts,sub-01_echo3.netts \
  -e 13.7,30.0,47.0 \
  -m cov \
  -o sub-01_pBOLD_cov.csv
```

A correlation-based run would be:

```bash
python compute_pBOLD.py \
  -d sub-01_echo1.netts,sub-01_echo2.netts,sub-01_echo3.netts \
  -e 13.7,30.0,47.0 \
  -m corr \
  -o sub-01_pBOLD_corr.csv
```

## Practical notes

- The repository’s shell wrapper `code/bash/compute_pBOLD.sh` shows the intended usage pattern: provide three echo-specific ROI time-series files, a TE list, an FC metric, and an output path.
- In the repository workflow, the typical inputs are ROI time-series files extracted after preprocessing, named like `*.netts`.
- Although the `-d` help string says “csv files,” the actual loader is `numpy.loadtxt()`, so the safest interpretation is “plain numeric text files,” not spreadsheet-style CSVs with headers.
