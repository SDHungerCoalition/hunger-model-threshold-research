# Source: sdhc_module4_q2_2026_bands.csv

Transcribed by hand from SDHC, *Estimating Self-Purchased Meals by Income Band and ZIP Code*, Research Methodology Module 4 (September 2026), page 9, "Results: self-purchased meals per person (Q2 2026)". Project file: `self purchased meals.pdf`. SDHC document; covered by the project NDA.

What the columns are, per the same document:

- `households_n`: consumer units in the band after cleaning (page 7). Starting sample: 9,203 households from two BLS Consumer Expenditure Interview family files, `fmli244` and `fmli251` (Q4 2024 and Q1 2025 interviews); 8,682 remain after dropping households with monthly spending per person of $1 or less, spending net of SNAP of zero or less, or quarterly food spending above a quarter of annual income. Bands above 400% FPL are not in the table, so the rows sum to less than 8,682.
- Band assignment: household income before taxes (`FINCBTXM`) and household size, against the 2026 HHS poverty guidelines (`fpl-2026.csv`).
- `monthly_spend_per_person`: monthly food spending per person, net of SNAP, brought to current prices with the San Diego-Carlsbad CPI-U for food.
- `self_purchased_meals_per_month`: monthly spend / the urban cost of one Moderate-plan meal, $4.5645 (Q2 2026, from SDHC's Cost of a Meal module).
- Need: 3 meals x 365 / 12 = 91.25 meals per person per month; at $4.5645 a meal, $416.51.
- `in_meal_gap`: SDHC uses only the seven bands below 225% FPL in the meal gap; the three above are shown as a check. SDHC notes the 225-230% band rests on 84 households and shouldn't be read on its own.

## Traced to SDHC's working files (Nov 30, 2026)

Checked against two SDHC working files from the project's resources folder: `self_purchased_May_2026.ipynb` (the Module 4 code) and `Q3_Self-Purchased_Estimates.xlsx` (September 2026). They are ongoing working files, so they are not stored in this repo; this note records what they confirmed.

- **Household counts** are reproduced exactly by SDHC's notebook `self_purchased_May_2026.ipynb` (saved output of its last cell: 133, 431, 343, 383, 608, 256, 477, 84, 976, 1,248).
- **Spending:** the notebook's band means of `MonthlyFoodSpendPerPersonNoSnap` (e.g., $287.90 for 200-225%), multiplied by 1.0193 in every band, give the PDF values. That factor matches the food-CPI "Inflation Multiplier" (1.01921) in `Q3_Self-Purchased_Estimates.xlsx`, sheet *Self Purchased Sept 2026*: San Diego CPI-U food at home (BLS CUURS49ESAF1), Sept 2025 to Sept 2026.
- **Q3 workbook:** its summary sheet (*Self-Purchased Meals*) has the same spending figures to within a few cents, for the seven bands below 225% only. It uses the Q3 meal cost ($4.5731 urban, $4.9216 rural) instead of Q2's $4.5645.

Notes on the code, for discussion with SDHC (not corrected here):
1. Band means are unweighted: the survey weight `FINLWT21` is loaded but not used.
2. Groceries are scaled by 0.85 (`.85*GROCERPQ`), while the code comment says 90%.
3. Bands use `>=` lower and `<=` upper bounds, so a household exactly on a boundary counts in two bands.
