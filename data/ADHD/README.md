# ADHD Functional Connectivity Data

## Summary

This directory contains processed functional connectivity features and diagnostic labels for five ADHD sites used in the RADAR study. The files are derived feature matrices and labels, not raw neuroimaging data.

Each feature vector contains the upper-triangular entries of a 512 x 512 functional connectivity matrix, excluding the diagonal. Therefore, each sample has 130,816 features.

## Files

| Site | Feature file | Label file | Samples | Healthy controls | Patients | Feature dimension |
|---|---|---|---:|---:|---:|---:|
| kki | `FC_csv/kki_features.csv` | `FC_csv/kki_labels.csv` | 79 | 58 | 21 | 130816 |
| neuroimage | `FC_csv/neuroimage_features.csv` | `FC_csv/neuroimage_labels.csv` | 46 | 23 | 23 | 130816 |
| nyu | `FC_csv/nyu_features.csv` | `FC_csv/nyu_labels.csv` | 389 | 180 | 209 | 130816 |
| ohsu | `FC_csv/ohsu_features.csv` | `FC_csv/ohsu_labels.csv` | 221 | 124 | 97 | 130816 |
| peking | `FC_csv/peking_features.csv` | `FC_csv/peking_labels.csv` | 193 | 116 | 77 | 130816 |

## Variables

### Feature matrices

Each `<site>_features.csv` file is a numeric matrix with no header row.

- Rows: samples.
- Columns: vectorized functional connectivity features.
- Number of columns: 130,816.
- Vectorization: upper-triangular entries of the 512 x 512 connectivity matrix, excluding the diagonal.

### Labels

Each `<site>_labels.csv` file is a single-column numeric label file with no header row.

Allowed values:

- `0`: healthy control
- `1`: patient

## Provenance

Functional connectivity was computed from time-course data by calculating Pearson correlation coefficients between regions of interest and vectorizing the upper-triangular connectivity matrix. Diagnostic labels were converted to binary labels, where `0` indicates healthy control and all non-zero diagnostic codes indicate patient status.

The ADHD site data are derived from the ADHD-200 Consortium, distributed
through the International Neuroimaging Data-sharing Initiative (INDI):
<http://fcon_1000.projects.nitrc.org/indi/adhd200/>.

Please cite the following source when using these data:

> The ADHD-200 Consortium. The ADHD-200 Consortium: A model to advance the
> translational potential of neuroimaging in clinical neuroscience. *Frontiers
> in Systems Neuroscience* 6, 62 (2012).
> https://doi.org/10.3389/fnsys.2012.00062

## Access and use

These files are provided to support reproducibility of the RADAR study. Users are responsible for complying with the terms of use of the original source datasets and any applicable institutional or ethical requirements.

## Checksums

SHA-256 checksums are provided in `FC_csv/SHA256SUMS.txt`.

The feature files are stored with Git LFS. After cloning the repository, run
`git lfs install` followed by `git lfs pull` to retrieve the complete files.
