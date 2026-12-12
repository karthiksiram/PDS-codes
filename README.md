# Masked data and code

Code and masked data accompanying the paper "A Predictive Decision System for Counter-Insurgency under Incomplete Observability".

The recorded locations of insurgent groups used in the paper are real operational data of a confidential nature, and so they cannot be shared in their original form. Instead, we provide a masked version of the data, along with the notebooks that we use to fit the five models of the paper. The notebooks produce Tables 2, 3 and 4 and Figure 5 in the same format as in the paper. In the masked data, the coordinates, the days, the region and the districts are all changed so that the real locations cannot be recovered. However, the time between any two records is kept as it is, and the distance between them is changed only by a small amount.

At the state level, the results on the masked data are very close to those in the paper, and the models are ranked in the same order. The region and the districts, on the other hand, are synthetic. The 24 districts have the same areas as the real districts, but with different shapes and positions. So the district-level results differ more from the paper. More details and the results of our run are in `masked_data_supplement.pdf`.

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

**Google Colab.** Open one of the notebooks. Google Drive is not needed. Upload `model_data.csv` and `grid.csv` into `data/raw/` with the Files pane and run all cells. The last cell downloads the outputs. For `06_tables.ipynb` and `07_figure5.ipynb`, upload the ten `Instances_<model>.csv` and `Posterior_<model>.csv` files into `data/raw/`.

The first model notebook to be run computes the gang labels for the 270 settings of the gang rule, which takes a few minutes. These are saved in `data/processed/GangLabels.npz` and reused by the other notebooks.

## Settings and running time

All the notebooks use the same settings as the paper. We use the parameter grids of Table 1, which give 270 settings of the gang rule, the forgetting factor 0.99 and the background weight 0.01. The out-of-sample validation is based on RAM and EMP, at the state (whole region) and district levels. The estimation is deterministic, and so a new run gives exactly the same outputs as in `data/processed/`.

On one processor, our run took about 6 minutes for LGM-RW, 10 minutes for GA-KDE, 17 minutes for LGM-TW-KDE, 62 minutes for LGM-GA-KDE and 1.5 hours for LGM-GP.
