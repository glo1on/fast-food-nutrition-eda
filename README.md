# Calories, Sodium and Sugar: What Really Makes Fast Food Unhealthy?

**Exploratory data analysis (EDA) class project, 2025** | Excel | Research poster

**Research question:** Do high-calorie fast-food items also have the most sodium and sugar?

**Short answer:** Partly. Calories track closely with fat and sodium, but sugar is a separate problem that lives mostly in drinks and shakes. Judging fast food by calories alone misses half the risk.

![Research poster](poster.png)

[Full-resolution poster (PDF)](Fast_Food_Nutrition_EDA_Poster.pdf) | [Analysis workbook (Excel)](FastFood_EDA_Analysis.xlsx)

## Data

* **Source:** [Kaggle Fast Food Nutrition Menu dataset](https://www.kaggle.com/datasets/joebeachcapital/fast-food) (`FastFoodNutritionMenuV3.csv`)
* **Scope:** 1,147 menu items from 6 chains (Burger King, Wendy's, Taco Bell, McDonald's, Pizza Hut, KFC)
* **Variables:** company, item, calories, total and saturated fat, sodium, carbs, sugar, protein, plus a food / drink / dessert category I assigned from the item name

## Key Findings

| Finding | Evidence |
|---|---|
| Calories track fat | Calories vs total fat: r = 0.84, R² ≈ 0.71 (y = 13.46x + 136.66) |
| Sodium rises with calories | r = 0.73 across all items; 99% of high-sodium items (≥ 1,150 mg) are food |
| Sugar mostly does not | r = 0.26 overall, but r = 0.90 within drinks |
| Drinks dominate sugar | Average sugar: 40.1 g for drinks vs 21.2 g for desserts and 14.8 g for food; 68% of high-sugar items (≥ 25 g) are drinks |
| Chains differ | Burger King has the highest average calories per item (359), KFC the lowest (215) |
| Extremes are extreme | Several family-size sides top 100% of the FDA daily sodium value; half-gallon lemonades reach over 450% of the 50 g sugar reference |

## How I Did It

1. **Cleaning:** converted nutrient columns to numbers and treated values like `<1` and `<5` as midpoint estimates (0.5 and 2.5), then assigned each item a food, drink or dessert category.
2. **Summary stats:** mean and median nutrients by chain with `AVERAGEIF` / `COUNTIFS`.
3. **Correlation:** `CORREL` of each nutrient against calories, split by category to show how sugar behaves differently in drinks.
4. **Regression:** calories vs total fat scatter with a linear trendline.
5. **Thresholds:** share of each chain's menu over 1,500 mg sodium, 75 g sugar or 800 calories, plus the top 10 items by % of FDA daily value.
6. **Poster:** turned the workbook charts into a one-page research poster.

## Workbook Tabs

| Tab | What it holds |
|---|---|
| INFO | Question, dataset link, cleaning notes, limitations, AI use disclosure |
| RAW DATA / Cleaned Data | Original and cleaned 1,147-row dataset |
| Summary by Chain | Mean and median nutrients per chain |
| Correlations | Correlation with calories for all items, food, drinks and desserts |
| Top Offenders | Top 10 sodium and sugar items as % of FDA daily value |
| Calories vs Fat | Scatter data and regression |
| Sugar by Category | Average, median and max sugar by category |
| Chain Extremes | Share of each chain's menu over extreme thresholds |
| Two Problems | Food vs drink vs dessert makeup of high-sodium and high-sugar items |

## Limitations

* Rows are not serving-equivalent (one nugget and a 32 oz shake each count as one item).
* The dataset reports total sugars, while the FDA 50 g daily value is for added sugars, so it is used as a reference point only.
* Categories are rule-based on item names, so a few items may be misclassified.
* Pizza Hut has a smaller sample (74 items) than the other chains.

## Next Steps

Compare items by serving size and price, or build a combined nutrition-risk score from calories, sodium, sugar and fat.

## AI Use

I used Claude to help clean the 1,147-row dataset and format the poster. I reviewed the final charts and wrote the interpretation.

## Author

**Glory Ndubuisi Oluavu** ([LinkedIn](https://www.linkedin.com/in/gloryuno))
