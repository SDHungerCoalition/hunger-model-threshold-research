# SDHC capstone notebooks (Rosey Gutierrez)

Run each notebook from this `notebooks/` folder; they read files from `../data/` (the repo's `data/` folder). File names below refer to that folder. Uses pandas, numpy, scipy, scikit-learn, matplotlib and openpyxl, plus requests and python-dotenv for the notebooks that call the Census API; no statsmodels needed (OLS is done in NumPy and matches `smf.ols`).

| Notebook | What it covers | Feeds |
| --- | --- | --- |
| `rq2_threshold.ipynb` | Inflation re-indexing and SDHC's original 225% workbook, BEA price-level and housing-adjusted thresholds, update-rule backcast, food spending vs. need, cost-of-living benchmarks, ZIP-level counts at 300% | RQ2 report, Sections 4-8 |
| `rq3_rq4_model.ipynb` | Spliced-target check, in-sample fits, backtest + leave-one-out comparison, LASSO, monthly estimates and smoothing (15 training years, 2010-2024) | RQ3 and RQ4 docs |
| `threshold_comparison.ipynb` | Rebuilds the training target at 200, 225, 250, 280 and 300% FPL for 2010-2024 from PUMS (validated against SDHC's 200%/225% values and population), refits the current model at each line (fit, backtest, prediction intervals), latest monthly estimate and people added at each step | Report, RQ2 "Testing the New Threshold" and "Justification for 280%" |
| `build_training_row.ipynb` | Builds the 2025 row of the training file: PUMS share below 225% (validated against SDHC's 2024 value), employment, earnings, CPI, population | 16th training year |

## Files to add later

| File (save in `data/`) | Where to get it | Unlocks |
| --- | --- | --- |
| (none: Census API) | ACS 2025 1-year PUMS and B01003 | 225% share, population for 2025; the 2025 row in `threshold_comparison.ipynb` (add 2025 to `YEARS`) |
| `psam_p06_<year>.csv` or `psam_p06_<year>_5yr.csv` (optional) | Census PUMS page, California person file (`csv_pca.zip`), renamed | Local alternative to the API in `build_training_row.ipynb` and `threshold_comparison.ipynb`; large, kept out of git by `.gitignore` |

`data/bls_cpi_us_1995_2009.xlsx` (added Nov 29) feeds RQ2 Section 1b (base years 1995-2009). `data/SD_inflation_FPL_analysis.xlsx` (SDHC's original 225% workbook, found Nov 29) feeds RQ2 Section 1c. `data/acs2024_5yr_s1701_zcta_ca.csv` (ACS 2024 5-year S1701, California ZCTAs) and `data/san_diego_county_zips.csv` (181 county ZIPs from zip-codes.com) feed RQ2 Section 7. `data/RPPSERVERENT41740.csv` (BEA housing-rent price parity, 2008-2024, from FRED) and `data/hud_fy26_fmrs_revised.xlsx` (HUD FY2026 county FMRs; only a malformed metadata date removed so pandas can read it) and `data/acs2024_b25031_us_san_diego.csv` / `data/acs2025_b25031_us_san_diego.csv` feed RQ2 Section 3. `data/SMU06417400500000001.csv` and `data/SMU06417400500000011.csv` (FRED, Jan 2010 to Oct 2026) feed RQ3/RQ4 Section 4b; `data/SMU06417400500000001SA.csv` (FRED's seasonally adjusted employment) feeds Section 4c.

`data/pums_sd_<year>.csv` (and `pums_sd_2020_5yr.csv`) are San Diego extracts of the ACS PUMS (columns `PUMA`, `PWGTP`, `POVPIP`), saved by `threshold_comparison.ipynb` after the first download so later runs are fast and work offline. They are public Census data and can be deleted to force a fresh download. The 2010 and 2011 files use the 2000-vintage PUMAs (San Diego = 08101-08116); later years use 073xx.

`data/sdhc_module4_q2_2026_bands.csv` is SDHC's Q2 2026 food-spending table (Module 4, p. 9), transcribed by hand; `data/sdhc_module4_q2_2026_bands_SOURCE.md` documents the page, survey files and cleaning rules, and RQ2 Section 5 checks the transcription against SDHC's meals column.

`data/` contains copies of SDHC files (`sdhc_module4_q2_2026_bands.csv`, `Q2_Self-Purchased_Estimates.xlsx`, `SD_inflation_FPL_analysis.xlsx`, `unemppovsd225_unemp.csv`, `model_unemp.csv`, `predict_unemp.csv`); keep them out of public repos (NDA).

`data/CASAND5URN.csv`, `data/CASAND5LFN.csv` (FRED, 1990-Sep 2026), `data/bls_cpi_sd_2025.xlsx` (BLS CUURS49ESA0, 2023-2025) and `data/acs2025_b01003_us_san_diego.csv` (ACS 2025 1-year population) added Nov 29 for the 2025 training row.

## Why the threshold matters

See **Why the threshold matters** in the repo README for the short version. In these notebooks: `rq2_threshold.ipynb` asks *where* the line should be, and `threshold_comparison.ipynb` asks *what changes* if it moves.

## Census API key

`build_training_row.ipynb`, `threshold_comparison.ipynb` and `rq2_threshold.ipynb` (Section 7, ZIP-level counts) read the key from `CENSUS_API_KEY`. `threshold_comparison.ipynb` needs it for the first run, which downloads 15 years of microdata; after that it reads the saved `pums_sd_<year>.csv` files. Section 7 also works without it: the request is small enough to run keyless, and if the API can't be reached it uses `data/acs2024_5yr_s1701_zcta_ca.csv`. To set the key, either put it in a `.env` file at the repo root (see the repo README) or set it as a Windows environment variable (`setx CENSUS_API_KEY "your_key"`, then restart VS Code). None of the notebooks prints the key.

## Sharing as HTML

Run the notebook top to bottom, save, then from the `notebooks/` folder:

```
jupyter nbconvert --to html rq2_threshold.ipynb              # with code
jupyter nbconvert --to html --no-input rq2_threshold.ipynb   # text, tables and charts only (for readers)
```
