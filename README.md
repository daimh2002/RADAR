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
