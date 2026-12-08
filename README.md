# SDHC Capstone: Hunger Free San Diego nutrition-insecurity model

UC San Diego MS in Computational Social Science capstone with the San Diego Hunger Coalition (SDHC). The project reviews and updates SDHC's model of nutrition insecurity in San Diego County: which income threshold to use, which predictors to keep, and how to handle monthly estimates and seasonality.

Team: Rosey Gutierrez, Yufei Meng, Sylvia Zuniga. SDHC host: Devanshi Singh. Faculty Advisor: Will Styler. 

## Why the threshold matters

**What is it?** SDHC counts someone as nutrition insecure if their household income is below a set multiple of the federal poverty guidelines, currently 225%. In 2026 that is \$74,250 a year for a family of four. The line is meant to mark the income below which a household cannot afford three healthy meals a day in San Diego. Everything downstream depends on it: the monthly model is trained on the share of San Diegans below the line, the county estimate is split across ZIP codes by the share below it, and the meal gap starts from that population.

**Why revisit it?** The poverty guidelines are the same across the 48 contiguous states and D.C., so a local line has to account for San Diego's costs. The 225% figure came from adjusting the 1982 guidelines for San Diego inflation, which understates the cost that sets San Diego apart most: rents about 80% above the national level. Adjusting for housing with the federal Supplemental Poverty Measure method gives about 280%. SDHC's food-spending data show households above 225% still spend well short of a healthy diet, so the current line leaves out people in the same situation as those it counts. (`notebooks/rq2_threshold.ipynb`)

**What raising it would do.** At 280% the October 2026 estimate rises from about 744,000 to 989,000 people (22% to 30% of the county), and at 300% to about 1,069,000. The count grows smoothly, by roughly 40,000-48,000 people for every 10 points, and the trend over time keeps the same shape, so year-to-year comparisons still hold. The model fits as well at 280% as at 225% and its uncertainty barely changes, so the switch needs a new training target, not a new model. The main practical cost is at the ZIP level: Census publishes ZIP counts below 200% and 300% but not 280%, so a 280% line needs a ZIP-level estimate between the two. (`notebooks/threshold_comparison.ipynb`)

**What it doesn't measure:** Any income line measures economic access only. It assumes households above it have the knowledge, time and physical access to turn adequate income into healthy, culturally appropriate meals; diet quality, cultural fit and physical access would need survey or local data.

## Summary / FAQ 

The key point is that the threshold is a ceiling, not a band. "Below 280% FPL" means everyone from 0% up to 280%, so raising the line only adds people at the top. Nobody below 225% is dropped.

**Nested groups:** everyone below 225% is also below 280%. In 2024, 25.3% of San Diegans were below 225%. Raising the line to 280% keeps all of them and adds the next 7.8%, for 33.1% in total. The training-targets table in the notebook shows this every year, since the shares always rise from left to right.

Ultimately, raising the FPL threshold widens the count rather than shifting it: everyone below 225% FPL is still included at 280%, and the change adds households between 225% and 280% whose food spending also falls short of a healthy diet. It works like a height line on a measuring stick. Raising the line from 5'6" to 6'0" doesn't stop counting the people under 5'6"; it adds those between 5'6" and 6'0".

**But wouldn't a bigger count spread attention or resources thinner?**

The meal gap is built by income band. Each band has its own food spending, so the lower-income households still show the largest shortfall per person. Adding people above 225% adds their (smaller) gap to the total; it doesn't shrink anyone else's.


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
