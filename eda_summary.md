# Team B: Exploratory Data Analysis Summary

**Dataset:** `cleaned_data.csv` (1,337 records; Age, Gender, BMI, Children, Smoker, Region, Charges)
**Notebooks:** `EDA_Kiblat.ipynb` (Kiblat: smoking, BMI, correlation heatmap, plus a follow-up chart on smoking rates by region) · `EDA_Ehijie.ipynb` (Ehijie: charges distribution, region) · `EDA_age_children.ipynb` (Abdulkadir: age, children)

## Charts produced (8)

| # | Chart | Relationship explored |
|---|-------|-----------------------|
| 1 | Box plot | Smoking vs charges |
| 2 | Scatter plot (coloured by smoker, line at BMI 30) | BMI vs charges |
| 3 | Correlation heatmap | Age, BMI, children, smoking vs charges |
| 4 | Histogram with mean and median | Distribution of charges |
| 5 | Box plot | Region vs charges |
| 6 | Scatter plot | Age vs charges |
| 7 | Box plot | Number of children vs charges |
| 8 | Bar chart | Share of smokers by region (follow-up on the Southeast result) |

## Key findings

1. **Smoking is the strongest factor.** Smokers pay about \$32,050 on average versus about \$8,441 for non-smokers, roughly four times more. Smoking has a correlation of about 0.79 with charges, far above any other variable.

2. **BMI matters mainly for smokers.** Among non-smokers, BMI has little effect on charges. Among smokers, charges rise sharply above BMI 30: about \$41,558 on average for smokers with BMI 30 or more, compared with about \$21,363 for smokers below 30. Smoking combined with high BMI produces the highest charges in the dataset.

3. **Age has a moderate effect.** Charges tend to rise with age (correlation about 0.30), but the wide vertical spread at every age shows that age alone does not explain charges.

4. **Number of children shows no clear pattern.** Charges differ somewhat across groups, but do not increase consistently as the number of children rises. Its correlation with charges is very weak (about 0.07).

5. **Region has little effect on typical charges.** Median charges are similar across the four regions, from about \$8,799 (Southwest) to about \$10,058 (Northeast). The Southeast has a higher mean (about \$14,735) and a wider upper spread, driven by more high-cost cases. A follow-up check (chart 8) found that the Southeast also has the highest share of smokers (about 25%, compared with about 18-21% elsewhere) and the highest average BMI (about 33.4, compared with about 29-31), which likely explains its higher average better than region itself does.

6. **Charges are heavily right-skewed.** Most policyholders pay lower amounts, while a smaller group of high-cost cases reaches up to about \$63,770. The mean (about \$13,279) is well above the median (about \$9,386), so the median is the better measure of a "typical" charge.

## Answer to the research question

Of the variables studied, **smoking status is the dominant driver of insurance charges**, followed by **age** (moderate) and **BMI** (important mainly in combination with smoking). **Number of children and region have little influence** on typical charges.

## Limitations

- Correlation does not show cause; these patterns describe the dataset, not proven effects.
- The correlation heatmap measures linear relationships only, which is why BMI looks weak there despite its strong interaction with smoking.
- Group sizes are small for 4 and 5 children, so patterns for those groups are unreliable.
- Gender was not analysed in this round.
