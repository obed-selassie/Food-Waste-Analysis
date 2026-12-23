# Food Waste Analysis, 2025

**Tools:** Power BI, Excel

## 1. Overview

This project looks at food purchases, sales and waste across 2025. It shows where waste is highest and how better ordering and production planning could reduce it without leaving shelves empty.

## 2. Objectives

1. Analyse how much food is purchased, sold and wasted, and which food categories and business types waste the most.
2. Examine the reasons behind waste: overproduction, expiry, low demand and storage problems.
3. Investigate how weather, promotions, shelf life and storage temperature affect waste, sales and stock-outs.
4. Recommend practical actions that reduce waste and help businesses buy the right amount of food.

## 3. Data

7,908 cleaned records covering January to December 2025, from an original 8,204.

**Cleaning steps:**

1. Removed repeated IDs, invalid dates, and rows with errors in units sold or shelf life.
2. Standardised business type, food category and promotion names.
3. Converted storage temperature from text to numbers.
4. Labelled missing weather and donation details as "Unknown".
5. Estimated missing demand, shelf life and temperature, and added flag columns so every estimated value can be told apart from a real one.

## 4. Approach

1. **What happened:** totals and rates such as waste rate, sell-through, demand met and stock-out rate.
2. **Why it happened:** waste rates compared across food category, business type, weather, promotions, shelf life, storage temperature and waste reason.
3. **Presenting it:** results built into a Power BI dashboard.

## 5. Key findings

1. **Prepared food wastes the most.** Its waste rate is about 8%, roughly twice that of other food groups.
2. **Overproduction is the main cause.** About two-thirds of all waste is recorded as overproduction.
3. **Rainy days are linked to more waste.** About one in ten purchased units is wasted, around three times the rate on sunny days.
4. **Over-buying and stock-outs happen together.** Orders stay about the same size whatever the weather.
5. **Short shelf life means more waste.** Food lasting one or two days wastes about twice as much as food lasting six days or more.
6. **Promotions cut waste but can empty shelves.**
7. **Donations are rare.** One was recorded in fewer than one in four waste incidents.
8. **Waste is steady through the year.** There is no strong seasonal pattern.

Overall, about one in twenty purchased units was wasted.

## 6. Recommendations

1. Adjust orders to expected demand using weather forecasts and recent sales.
2. Prepare food in smaller batches, mark it down later in the day and donate safe surplus.
3. Review production and order levels regularly to reduce overproduction.
4. Give short-life food extra care: smaller, more frequent orders and stock rotation.
5. Plan enough stock for promotions.
6. Make donation part of closing routines, and tailor actions to each site.

> **Note:** Savings described in the report are examples, not forecasts, and the opportunities overlap, so they should not be added together.

## 7. Files

| File | What it is |
|---|---|
| `Food_Waste_Report.pbix` | Power BI report |
| `food_waste_dataset.xlsx` | Raw and cleaned data |
| `Food_Waste_Findings.docx` | Findings report |

## 8. How to open

Open `Food_Waste_Report.pbix` in Power BI Desktop.
