# RADAR

## Data availability

The extracted functional connectivity matrices and diagnostic labels for a subset of the datasets analyzed in this study are available in `data/ADHD/FC_csv`.

The remaining datasets are available from the corresponding author upon reasonable request.

## ADHD functional connectivity CSV files

The ADHD subset includes five sites: `kki`, `neuroimage`, `nyu`, `ohsu`, and `peking`.

For each site, two CSV files are provided:

- `<site>_features.csv`: functional connectivity feature matrix with shape `n_samples x 130816`.
- `<site>_labels.csv`: diagnostic labels with shape `n_samples x 1`.

Label coding:

- `0`: healthy control
- `1`: patient

More details are provided in `data/ADHD/README.md`.

## Repository structure and reproducibility

This public repository corresponds to `RADAR-data`. It exposes only the
pre-extracted functional connectivity features and diagnostic labels from a
subset of ADHD sites under `data/ADHD/FC_csv`. These CSV files are provided
for data inspection and reproducibility support, but they are not consumed
directly by the current training entry point in `main.py`.

The RADAR training code, environment files, experiment configurations and
running instructions are maintained in the private `RADAR-code` repository.
The `splits/` directory, HCP source-domain data, target-disorder data and
pre-trained model files are not included in this public data repository. They
are available from the corresponding author upon reasonable request.

The feature files are stored with Git LFS. After cloning this repository, run:

```bash
git lfs install
git lfs pull
```
