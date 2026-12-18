# Energy-Disaggregation

The focus is predicting rooftop PV generation from weather data. The project uses three years (July 2010 – June 2013) of half-hourly smart-meter data from 300 Ausgrid solar homes in Sydney, paired with historical ERA5 weather and sun-position data from Open-Meteo. Models are compared on how well they generalize to new days, new customers, and both. **Read the Report**.

> **Just want the results?** Ready-made predictions (`regression_predictions.csv`) can be downloaded from the [Releases](https://github.com/codettlaff/Energy-Disaggregation/releases) page. Put the file in `results/` and skip to step 4 below.

## Quick Start

1. **Clone the repository** and stay on the `main` branch (the most up-to-date working version).
   ```bash
   git clone https://github.com/codettlaff/Energy-Disaggregation.git
   cd Energy-Disaggregation
   ```

2. **Get the data.** Download `data.zip` from [Releases](https://github.com/codettlaff/Energy-Disaggregation/releases) and extract it into the repository root, so you have a `data/` folder (e.g. `data/ausgrid/Solar home 2010-2011.csv`).

3. **Create the Conda environment.**
   ```bash
   conda env create -f environment.yml
   conda activate Energy-Disaggregation
   ```
   `environment.yml` was exported on Windows. On macOS/Linux, if it fails, create a plain environment instead:
   ```bash
   conda create -n Energy-Disaggregation python=3.11
   conda activate Energy-Disaggregation
   pip install pandas numpy scipy scikit-learn matplotlib seaborn plotly pvlib geopandas requests ipywidgets jupyterlab
   ```

4. **Run the notebooks in order** (start Jupyter with `jupyter lab` from the repo root). Each notebook reads the previous one's output.

   | # | Notebook | Output |
   |---|---|---|
   | 1 | `data_generation/data_generation_ausgrid.ipynb` | `processed_data/ausgrid_processed_data.csv`: one row per customer per half-hour, in UTC |
   | 2 | `data_generation/data_generation_open_meteo.ipynb` | `processed_data/open_meteo_processed_data.csv`: weather and sun position per postcode. Downloads from the Open-Meteo API (cached in `data/open_meteo/`, so reruns are quick) |
   | 3 | `data_generation/data_processing_for_regression.ipynb` | `processed_data/processed_data_for_regression.csv`: merged features and train/test split |
   | 4 | `regression/regression_pca_combined.ipynb` | Adds the average-baseline and PCR predictions to `results/regression_predictions.csv` |
   | 5 | `regression/machine_learning_regression.ipynb` | Adds the six ML model predictions to the same file |
   | 6 | `regression/regression_model_evaluation.ipynb` | `results/regression_metrics.csv`: MAE/RMSE tables and bar plot |
   | 7 | `data_visualization/visualization.ipynb` | Interactive dashboards. Saved figures go to `figures/` |

   If you downloaded the predictions from Releases, you only need steps 6 and 7.

Rendered copies of the main notebooks (with outputs) are in `notebook_htmls/` if you just want to read them.

## Data at a Glance

| Column | Meaning |
|---|---|
| `Eload` | Household consumption (general + controlled load), kWh per half-hour |
| `Egen` | Gross PV generation, kWh per half-hour (**prediction target**) |
| `Enet` | `Eload − Egen`. Positive = importing from the grid |
| `Generator Capacity` | Installed PV size (kW) |

All timestamps are **UTC** and label the **end** of each half-hour interval. Multiply kWh by 2 to get average kW.

## Models and Results

Every model predicts zero at night (`solar_zenith ≥ 90°`) and clips negative values. The ML models predict generation per kW of capacity, then scale back up.

- **Average baseline**: mean daily curve by season and customer (or by postcode for unseen customers).
- **PCR**: PCA on weather and sun-position features (8 components, 95% variance) followed by linear regression.
- **Machine learning**: histogram gradient boosting, random forest, and MLP, each in a small and a large version.

MAE in kWh per half-hour (lower is better):

| Method | Unseen days | Unseen customers | Unseen customers + days |
|---|---|---|---|
| Average baseline | 0.054 | 0.068 | 0.068 |
| PCR | 0.043 | 0.044 | 0.044 |
| HGB-Deep | **0.041** | **0.032** | 0.037 |
| HGB-Shallow | 0.043 | 0.036 | **0.036** |
| MLP-Large | 0.045 | 0.034 | 0.037 |

All models beat the baseline. Gradient boosting performs best overall, and the tree and neural-network models are clearly better than PCR on customers they haven't seen. The full MAE/RMSE tables are in `regression_model_evaluation.ipynb`.

## Other Folders

- `data_exploration/`: early interactive dashboards for the smart-meter data and the LBNL *Tracking the Sun* dataset.
- `data_generation/data_generation_TTS.ipynb` and `siting_cost/`: processing of LBNL *Tracking the Sun* US installation data and a simple model that predicts PV installation cost from system size, year, and location (KNN). These need the TTS CSV, Census state shapefiles, and US cities file in `data/`.

## License

See [LICENSE](LICENSE).
