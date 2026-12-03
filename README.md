# Case detection in a two-group epidemic model

Reproducibility materials for Abdellah Abou-Bakre's study of identifiability
and reconstruction stability under a constant transmission ratio.

The data are synthetic numerical outputs of deterministic experiments.
The scripts generate the incidence trajectories and perturbation directions
from the model parameters and the recorded random seed.

## Download

Download and extract [the reproducibility archive](GitHub_reproducibility_files.zip). The paths and commands below refer to the extracted folder.

## Files

- `data/multitime.json` contains model parameters and a summary of the numerical results.
- `data/diagnostics.json` contains the initial-time contrasts, Table 1 statistics,
  conditioning diagnostics, and experiments approaching symmetry.
- `reproduction/multitime.py` regenerates Figures 1–3 and the Table 1 medians.
- `reproduction/diagnostics.py` regenerates the numerical diagnostics.

## Reproduce the results

Use Python 3.13 and run the following commands from the root of the extracted archive.

```sh
python3 -m pip install -r requirements.txt
python3 reproduction/multitime.py
python3 reproduction/diagnostics.py
```

The scripts write the vector figures to `figures/`, previews and a table
summary to `reproduction/preview/`, and diagnostics to `data/diagnostics.json`.
