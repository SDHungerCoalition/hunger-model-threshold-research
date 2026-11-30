# SDHC Capstone: Hunger Free San Diego nutrition-insecurity model

UC San Diego MS in Computational Social Science capstone with the San Diego Hunger Coalition (SDHC). The project reviews and updates SDHC's model of nutrition insecurity in San Diego County: which income threshold to use, which predictors to keep, and how to handle monthly estimates and seasonality.

Team: Rosey Gutierrez, Yufei Meng, Sylvia Zuniga. SDHC host: Devanshi Singh. Faculty Advisor: Will Styler. 

## Repository layout

| Folder | Contents |
| --- | --- |
| `notebooks/` | Analysis notebooks and their README (what each notebook covers, which files it needs) |
| `requirements.txt` | Python packages the notebooks need |
| `data/` | Input data: public BLS, FRED, HUD and ACS downloads, plus copies of SDHC files |

## Setup

1. **Install the packages** into the conda environment you'll use. In Anaconda Prompt:
   ```
   conda activate your_env_name
   cd path\to\this\repo
   pip install -r requirements.txt
   ```
   Or, in VS Code with that environment selected, open a terminal (Terminal > New Terminal) at the repo's top folder and run `pip install -r requirements.txt`.
2. **Open the repo's top folder in VS Code** (not `notebooks/`) and choose the same environment as the notebook kernel.
3. **Census API key** (used by `build_training_row.ipynb`, and by `rq2_threshold.ipynb` Section 7, which falls back to a saved download without it): copy `.env.example` to `.env` in the top folder and paste your key after `CENSUS_API_KEY=` (no quotes needed). Restart the kernel. `build_training_row.ipynb` should print `Census key found in environment: True`. `.env` is in `.gitignore`, so it is never committed.

## Data use

`data/` includes files shared by SDHC under the project's NDA (`sdhc_module4_q2_2026_bands.csv`, `Q2_Self-Purchased_Estimates.xlsx`, `unemppovsd225_unemp.csv`, `model_unemp.csv`, `predict_unemp.csv`, `SD_inflation_FPL_analysis.xlsx`). **Keep this repository, and any forks always private.**
