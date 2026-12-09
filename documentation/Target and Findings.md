Target Calculation and Findings (Analysis Lead)

Data: pbs_food_imports_clean.csv, FY 2021-22 to FY 2025-26 (five annual observations per commodity)
Commodities: Palm Oil, Soybean Oil, Tea
Notebook: notebooks/diagnostic_target.ipynb

Findings
Palm Oil dominates spending. Expenditure ranged from USD 2,779m (FY 2023-24) to USD 3,786m (FY 2025-26). The FY 2023-24 fall (-23.7%) came with only a -2.5% change in quantity but a -21.7% change in unit value. The FY 2024-25 rise (+22.2%) came with +7.3% quantity and +13.9% unit value.
Soybean Oil is small but volatile. Expenditure changed by +60.0%, -58.9%, +165.5% and -68.4% in successive years, almost all of it matching changes in quantity (unit value moved by 4% or less in three of the four years).
Tea is steady. Expenditure stayed between USD 569m and USD 665m, and no year changed by more than 20%.
Unusual years (expenditure change above 20%): Soybean Oil in FY 2022-23, 2023-24, 2024-25 and 2025-26; Palm Oil in FY 2023-24 and 2024-25. Tea had none.
Link, not causation. Expenditure = quantity x unit value, so changes in quantity and expenditure move together by construction. The correlation between the two is r = 0.99 across 12 year-on-year changes (0.75 without Soybean Oil), driven by the large Soybean Oil swings.
Why we do not forecast

Each commodity has only five annual observations (four year-on-year changes). A straight-line trend explains little (R-squared: Palm Oil 0.01, Soybean Oil 0.05, Tea 0.37), unusual years cannot be separated from noise, and the data has no exchange rate, global price, policy or domestic production information.

Illustrative 10% reduction target (a target, not a forecast)

Baseline: FY 2025-26 (latest year, PBS July-June 2025-26 cumulative release).

	Baseline (USD m)	10% target (USD m)	Quantity cut at same unit value (MT)
Palm Oil	3,785.8	378.6	348,264
Soybean Oil	108.7	10.9	9,752
Combined	3,894.5	389.4	358,016

For reference only: 10% of the five-year average palm + soybean spend is about USD 365m, and 10% of FY 2025-26 palm + soybean + tea is about USD 456m.

Assumptions: the FY 2025-26 bill is the baseline; unit values and the exchange rate stay the same; the saving is gross (it ignores the cost of producing the domestic substitute); domestic production can replace the cut volume at comparable quality.

Required actions: expand domestic oilseed production and yields; use or build crushing and refining capacity; give farmers incentives and a price signal; track import quantity and spending each year against the target.

Captions
expenditure_trends.png: Palm Oil dominates import spending and moves the most in dollars; Tea is steady; Soybean Oil is small but volatile.
diagnostic.png: Each point is one year-over-year change. Points on the dashed line mean spending moved with quantity (unit value unchanged); points off the line mean unit value also moved. The link is mechanical (expenditure = quantity x unit value), so this shows association, not causation.
