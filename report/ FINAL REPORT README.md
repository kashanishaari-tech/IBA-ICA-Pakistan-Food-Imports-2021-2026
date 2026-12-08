### Pakistan's Food Import Bill: A Comparative Analysis of Palm Oil, Soybean Oil and Tea (2021–2026)

## Introduction to Computer Applications | IBA Karachi

## Final project report — verification draft

## Student	Role	ERP

Shaari Kashani	Group Lead	36150
Huzaifa Millwala	Data Lead	36137
Aliyan Irfan	Analysis Lead	36140
Rumaisah Faisal	Story Lead	36072
## Research question:

How have import quantities, import expenditure and average import unit prices of palm oil, soybean oil and tea changed in Pakistan between 2021 and 2026, and to what extent have these commodities contributed to the concentration of Pakistan's total food import expenditure?
## Introduction and selection rationale:

This project examines the expenditure concentration of selected food imports using PBS annual trade statistics. Palm oil and soybean oil allow comparison within edible oils, while tea provides a distinct food category. Wheat and pulses are excluded to keep the scope manageable.
 
## Data cleaning and preparation:

The source files recorded in the submitted notebooks are Import_June_2023.pdf, Import_June_2024.pdf and Import_June-2026.xlsx. Exact publication dates and revision status must be checked against the original releases. Fiscal years run July–June. Quantity is measured in metric tons; published expenditure is recorded in PKR million and USD thousand. Convert USD thousand to USD by multiplying by 1,000. Divide USD expenditure by positive quantity for average unit value. Divide commodity USD expenditure by the same year's Total Food Group USD expenditure and multiply by 100 for percentage share. Exclude Total Food Group from individual commodity sums.
The submitted cleaning notebook reports 20 rows and seven raw columns, with zero pandas nulls before conversion. Hyphens in Quantity_MT are missing-value markers. The cleaning code strips commas and whitespace, converts numeric strings using errors="coerce", and derives USD expenditure, average unit value and expenditure share. The cleaned output has 20 rows and ten columns, with five missing quantities and five missing unit values, all for Total Food Group. No imputation was performed. The diagnostic checks confirm USD and unit-value formulas and a share difference rounding to zero. Duplicate counts were not printed in the original cleaning notebook; the integrated notebook includes checks for full-row and commodity-year duplicates.
## Data analysis:

Across the five years, palm oil expenditure was USD 17.15 billion, tea USD 3.15 billion and soybean oil USD 1.09 billion. Their respective shares of the total food bill were 39.69%, 7.30% and 2.53%, or approximately 49.5% combined. Palm oil quantity rose from 2.82 million to 3.48 million metric tons. Soybean oil quantity fluctuated from 143,530 tons initially to a peak of 321,211 tons in FY 2024–25, then 97,521 tons in FY 2025–26. Tea quantities ranged from 231,597 to 262,777 tons.
Descriptive analysis compares annual quantities, expenditure and unit values. Diagnostic analysis separates expenditure changes into quantity and unit-value components. For example, in FY 2023–24 palm oil expenditure fell by approximately USD 862.2 million; the archived decomposition attributes USD 92.5 million to the quantity component and USD 769.7 million to the unit-value component. These are accounting components, not causal estimates.
 
## Visualizations and findings:
 
Figure 1. Palm oil has the largest quantity in every year. Soybean oil varies substantially, while tea quantities remain comparatively stable.
 
Figure 2. Palm oil has the highest expenditure among the selected commodities in every year. Its expenditure falls in FY 2023–24 and rises thereafter.
 
## Visualizations (continued)
 
Figure 3. Palm oil average unit value falls to USD 927.22 per ton in FY 2023–24 before recovering. Tea has the highest unit value throughout.
 
Figure 4. The selected commodities account for approximately 45%–53% of annual total food expenditure, based on rounded shares. Palm oil is the largest selected contributor throughout.
 
## Additional analytical findings

The descriptive notebook reports the following five-year totals and annual averages. Values are in USD million; quantities are metric tons.
Commodity	Total MT	Mean MT	Total USD m	Mean USD m
Palm oil	15,592,677.77	3,118,535.55	17,148.47	3,429.69
Soybean oil	909,495.44	181,899.09	1,094.96	218.99
Tea	1,257,127.75	251,425.55	3,154.09	630.82
Palm oil expenditure peaked in FY 2025–26 (USD 3,785.77 million); soybean oil peaked in FY 2024–25 (USD 344.03 million); tea peaked in FY 2025–26 (USD 664.60 million).
 
Cumulative expenditure composition
 
The three selected commodities account for 49.52% of the food bill; the remainder is other food imports.
 
Selected-item value versus tonnage
 
Palm oil represents 80.14% of selected-item expenditure and 87.80% of selected-item tonnage.
 
Quantity and unit-value accounting decomposition
 
In FY 2023–24, the palm oil unit-value component was approximately −USD 769.7 million, compared with −USD 92.5 million for quantity. These are accounting contributions.
 
Illustrative expenditure reduction
 
A 10% reduction in oil import quantities at unchanged unit values, applied to historical mean expenditure, implies about USD 365 million in gross annual expenditure reduction. This is not a forecast or net saving.
Limitations and implications
Annual aggregates do not capture seasonal changes. Average unit values are not retail or world market prices. Mixed release vintages may contain revisions. The three commodities are a focused subset, not the entire food basket. Domestic production and consumption are absent, so expenditure concentration cannot establish import dependency. Observed relationships and accounting decompositions do not establish causation.
The concentration of expenditure suggests that monitoring palm oil import quantities and unit values is particularly relevant to understanding the food import bill. Further investigation of domestic supply and international market data would be necessary before evaluating specific policy measures.
## Conclusion: 

Across the five years, palm oil expenditure was USD 17.15 billion, tea USD 3.15 billion and soybean oil USD 1.09 billion. Their respective shares of the total food bill were 39.69%, 7.30% and 2.53%, or approximately 49.5% combined. Palm oil quantity rose from 2.82 million to 3.48 million metric tons. Soybean oil quantity fluctuated from 143,530 tons initially to a peak of 321,211 tons in FY 2024–25, then 97,521 tons in FY 2025–26. Tea quantities ranged from 231,597 to 262,777 tons.
## Sources and verification: 

Pakistan Bureau of Statistics, External Trade Statistics: https://www.pbs.gov.pk/external-trade-statistics/. Findings are based on the four submitted notebooks and their saved outputs. Original CSV files and PBS releases were not supplied for independent rerunning or source verification.
GenAI disclosure
Generative AI assisted with basic python syntaxes.

 


