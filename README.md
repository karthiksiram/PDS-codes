# Masked data and code

Code and masked data accompanying the paper "A Predictive Decision System for Counter-Insurgency under Incomplete Observability".

The recorded locations of the insurgent groups used in the paper are real operational data that cannot be shared. This folder contains a masked version of these data and the notebooks that estimate the five models of the paper on them and produce Tables 2, 3 and 4 and Figure 5 in the format of the paper. The masking changes the coordinates, the days, the region and the districts, so that the real locations cannot be recovered, while it keeps the time between records exactly and the distances between records up to a small random perturbation.

The state-level results on the masked data are very close to those of the paper, and the ranking of the models is the same. The region and its 24 districts are synthetic: the districts have the same areas as the real districts but different shapes and positions, so the district-level results differ more from those of the paper. Details and the results of our run are in `masked_data_supplement.pdf`.

## Contents

| Item | Content |
|---|---|
| `data/raw/model_data.csv` | Masked recorded locations (2,304 rows): `t` (day, on a shifted day count), `group` (Group A to D), `x_km`, `y_km` (coordinates in km on a plane with arbitrary origin and orientation), `on_grid` (0 = just outside the region, used as history only) |
| `data/raw/grid.csv` | Region of 79,647 boxes of 1 km: `box_id`, `x_km`, `y_km` (box centre), `district` (synthetic district) |
| `01_LGM_RW.ipynb` | LGM-RW |
| `02_LGM_GP.ipynb` | LGM-GP (exponential covariance, Kalman filter) |
| `03_LGM_TW_KDE.ipynb` | LGM-TW-KDE |
| `04_LGM_GA_KDE.ipynb` | LGM-GA-KDE (preferred model of the paper) |
| `05_GA_KDE.ipynb` | GA-KDE applied to each group as a whole |
| `06_tables.ipynb` | Tables 2, 3 and 4 from the outputs of notebooks 01 to 05 |
| `07_figure5.ipynb` | Figure 5 from the outputs of notebooks 01 to 05 |
| `data/processed/` | Outputs of our run of all notebooks (new runs write here) |
| `fig_masked_map.pdf` | Map of the masked data |
| `masked_data_supplement.pdf` (and `.tex`) | Description of the data, how to run the notebooks, and the results |

## How to run

**Locally (for example JupyterLab from the Anaconda distribution of Python).** Python 3 with numpy, pandas, scipy and matplotlib is needed. Open this folder in JupyterLab, open `01_LGM_RW.ipynb` and choose Run › Run All Cells. Then run `02` to `05`, `06_tables.ipynb` and `07_figure5.ipynb` in the same way. Each notebook reads `model_data.csv` and `grid.csv` from `data/raw/` and writes its outputs to `data/processed/`.

**Google Colab.** Open a notebook (no Google Drive is needed), upload `model_data.csv` and `grid.csv` into `data/raw/` with the Files pane, and run all cells; the last cell downloads the outputs. For `06_tables.ipynb` and `07_figure5.ipynb`, upload the ten `Instances_<model>.csv` and `Posterior_<model>.csv` files into `data/raw/`.

The first model notebook that is run computes the gang labels of the 270 settings of the gang rule (a few minutes) and saves them in `data/processed/GangLabels.npz`, so that the other notebooks reuse them.

## Settings and running time

All notebooks use the settings of the paper: the parameter grids of Table 1 (270 settings of the gang rule), forgetting factor 0.99, background weight 0.01, and out-of-sample validation by RAM and EMP at the state (whole region) and district levels. The estimation is deterministic, so the outputs in `data/processed/` are reproduced exactly.

Approximate running time on one processor: LGM-RW and GA-KDE about 10 minutes each, LGM-TW-KDE and LGM-GA-KDE about 20 to 60 minutes each, LGM-GP a few hours.
