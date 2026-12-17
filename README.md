# Supermarket Sales Analysis Dashboard

**Student:** Azeen Sattar | **Course:** Data Analytics | **Tool used:** Excel

---

## 1. Project overview

The supermarket's management has a raw sales dataset, but it is hard to see from it which products sell best, how the different outlets compare, and what the sales patterns look like. So I built an interactive Excel dashboard that shows the key sales numbers, compares product categories and outlet types, checks whether shelf visibility affects sales, and looks at how spread out the sales values are. It is made for the management team so they can quickly decide what to stock, which outlets need attention, and where not to waste effort.

## 2. Dataset

- The dataset has 8,523 rows and 12 columns: Item Fat Content, Item Identifier, Item Type, Outlet Establishment Year, Outlet Identifier, Outlet Location Type, Outlet Size, Outlet Type, Item Visibility, Item Weight, Sales and Rating.
- There are 16 item types, 10 outlets, 4 outlet types and 3 location tiers. Outlets were established between 2011 and 2022.
- The data has no order date, so a sales trend over time is not possible.
- The brief had 4 objectives:
  - **Objective 1:** overall sales performance (total sales, average sales, average visibility)
  - **Objective 2:** product category and outlet comparison (top 4 categories' share, highest and lowest categories, sales by outlet type)
  - **Objective 3:** outlet performance and relationships (Low Fat vs Regular by outlet, visibility vs sales, categories across outlet types)
  - **Objective 4:** statistical analysis (average, median, min, max, variation, unusual values, average sales by category, outlet type and location)

The original dataset is saved untouched in the `data` folder.

## 3. Data preparation

- **Checks done:** I checked for missing values, duplicates, data types and inconsistent spellings in every column.
  - No duplicate rows were found.
  - The `Sales` column has no blanks and all values are numbers.
- **Inconsistent fat content labels (fixed):** The `Item Fat Content` column had 5 spellings for just 2 values: `Low Fat` (5,089 rows), `low fat` (112), `LF` (316), `Regular` (2,889) and `reg` (117). If I had used it as it was, the charts would have shown 5 groups. I made a helper column called `Fat Content Clean` with a formula that turns all of them into either `Low Fat` or `Regular`. After cleaning there are 5,517 Low Fat rows and 3,006 Regular rows. I used this cleaned column for every chart and slicer, and kept the original column as it was.
- **Zero visibility values (fixed):** 526 rows had an `Item Visibility` of 0. A product that is on sale cannot take zero shelf space, so I treated these as missing values. I made a second helper column, `Visibility Clean`, which leaves those cells blank, so they are not counted in the average visibility.
- **Blank item weights (left as they are):** 1,463 rows have no `Item Weight`. No question in the brief uses weight, so I did not fill or remove them.
- **Outlet size inconsistency (left as it is):** a few outlets (for example OUT045 and OUT017) appear with more than one outlet size. No question needs outlet size for a result, so I only kept it as a slicer.
- **Fields I created:** `Fat Content Clean` and `Visibility Clean`.
- **Cancelled and returned orders:** this dataset has no order status, so there was nothing to remove. Every row is treated as a valid sales record.
- **Formatting:** money is shown with the ₹ symbol and percentages use the % format.

## 4. KPI definitions

The KPI cards are linked to a small PivotTable, so they change when I use a slicer. They are not typed in.

- **Total Sales** = sum of the Sales column. Result: ₹12,01,681.49
- **Average Sales** = average of the Sales column (average per record). Result: ₹140.99
- **Average Visibility** = average of `Visibility Clean` (zeros left out). Result: 7.05%
- **Median, Min, Max** = `MEDIAN`, `MIN` and `MAX` of the Sales column. Results: ₹143.01, ₹31.29 and ₹266.89
- **Standard Deviation** = `STDEV.S` of the Sales column. Result: about ₹62.28
- **Outlier limits** = Q1 − 1.5 × IQR and Q3 + 1.5 × IQR, where Q1 = ₹93.81, Q3 = ₹185.66 and IQR = Q3 − Q1. Limits: about −₹44 and ₹323.44
- **Correlation of visibility and sales** = `CORREL` of the two columns. Result: about −0.001

I checked every total against a simple SUM or AVERAGE of the original column and they match.

## 5. Dashboard preview

![Dashboard](screenshots/dashboard.png)

A PDF copy is also in `screenshots/dashboard.pdf`.

## 6. Key findings

1. **Half of all sales come from 4 categories.** Fruits and Vegetables (₹1.78L), Snack Foods (₹1.75L), Household (₹1.36L) and Frozen Foods (₹1.19L) bring in 50.6% of total sales. The other 12 categories share the remaining 49.4%.
2. **The lowest sellers are tiny.** Seafood (₹9,078), Breakfast (₹15,597) and Starchy Foods (₹21,880) sell the least.
3. **Supermarket Type1 does most of the selling.** It brings in ₹7.88L, about 65% of total sales. The Grocery Store (₹1.52L, about 13%), Type2 (₹1.31L, about 11%) and Type3 (₹1.31L, about 11%) bring in far less. Part of this is because Type1 has many more records (5,577) than the other types.
4. **Average sales are almost the same everywhere.** Average sales per record are about ₹140 for every outlet type and every location tier, so the large difference in total sales comes from the number of records and not from higher prices.
5. **Low Fat sells about 1.8 times more than Regular in every outlet.** This holds for all 10 outlets, but the data also has more Low Fat records (5,517 against 3,006), so part of the gap is the size of the range. OUT010 and OUT019 sell about half as much as the other outlets.
6. **Visibility does not affect sales.** Average sales stay between about ₹135 and ₹145 in every visibility range, and the correlation is about −0.001.
7. **Sales vary a lot, but there are no unusual values.** Sales range from ₹31 to ₹267 with a standard deviation of about ₹62. Everything is inside the outlier limits, so there are no unusually high or low records.
8. **Average sales by category.** Household has the highest average sales per record (about ₹149) and Baking Goods the lowest (about ₹126).

## 7. Recommendations

1. **Focus stock and promotions on the top 4 categories.** They bring in more than half of sales, so keeping them always in stock and on the best shelves protects the most revenue.
2. **Review the lowest sellers.** Seafood, Breakfast and Starchy Foods sell very little, so the store should cut their stock or check if they are worth keeping.
3. **Don't spend money on extra shelf space.** Visibility has no effect on sales, so the money and effort is better spent on stock, pricing or promotions.
4. **Look closely at OUT010, OUT019 and the Grocery Store type.** They sell about half as much as the other outlets, so the store should check their stock, location and size before investing more.
5. **Keep a wide Low Fat range, but test the Regular range.** Low Fat sells more, but it also has more products, so a small test of adding more Regular products would show whether Regular can sell as well.
6. **Look into Baking Goods.** It has the lowest average sales per record, so its pricing and product mix may need a check.

## 8. How to use the dashboard

- **Slicers:** There are 4 slicers (Fat Content Clean, Item Type, Outlet Size, Outlet Type). Click a value and all the charts and KPI cards change together. Hold Ctrl to pick more than one value. Click the funnel icon with the cross to clear the filter.
- **KPI cards:** Total Sales, Average Sales and Average Visibility are linked to a PivotTable, so they update when a slicer is used.
- **Sheets:** `Objective 1` to `Objective 4` have the formulas, PivotTables and charts for each objective. The `Dashboard` sheet puts everything together.
- **Tip:** clear all slicers before saving, so the dashboard opens showing the full totals.

## 9. Limitations

- There is no date column, so I could not look at sales trends over time.
- There is no order status, so cancelled or returned items cannot be analysed.
- Sales are per record, and the dataset has no quantity or price column, so I cannot say how many units were sold.
- The 526 zero-visibility values were treated as missing and left out of the visibility average. The correlation and the scatter-style analysis still include them.
- 1,463 item weights are missing and were not filled in.
- Outlet size is not consistent for a few outlets, so size results should be treated with care.
- Some charts do not have data labels, because they have too many bars or points and the labels overlapped and made the chart messy.
- There is no store location or city, only the location tier.

---

## Repository structure

```
supermarket-sales-analysis-dashboard/
├── README.md
├── data/
│   └── (original dataset, untouched)
├── dashboard/
│   └── Supermarket_Sales_Analysis_Dashboard.xlsx
└── screenshots/
    ├── dashboard.png
    └── dashboard.pdf
```
