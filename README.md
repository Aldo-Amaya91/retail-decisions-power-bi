# From Sales Data to Store Decisions — Power BI

**A six-page Power BI report that shows a store which best sellers to reorder, which slow sellers to stop buying and which customers to focus on.**

The synthetic dataset covers 11,340 orders placed between April 2023 and April 2025 for 50 products in 12 categories, bought by 1,000 customers across 50 U.S. states, plus the current stock of every product. Sales and order counts exclude the 573 cancelled orders, which leaves 10,767 orders. The four CSV files are cleaned in Power Query, modeled as a star schema and analyzed with DAX.

[Report (PDF)](docs/retail_decisions.pdf) · [Power BI file (.pbix)](retail_decisions.pbix) · [DAX formulas](docs/measures.md) · [Data](data/)

![Landing page](images/01_landing_page.png)

## Main result

**The store's best sellers are running out of stock while its slow sellers are overstocked.** Three of the top four products by sales have less than two weeks of stock left, while four slow sellers hold 4 to 9 years of stock.

## Key findings

### 1. Sales grew steadily, led by Electronics

Monthly sales rose from about $81K in May 2023 to a peak of $207K in March 2025. Electronics brings in almost 70% of sales, and 5% of order value ($163.65K) is lost to cancellations.

![Sales page](images/02_sales.png)

### 2. Customers in their thirties bring in over half of sales

Customers in their twenties are the largest group (456 of 1,000) but rank second in sales. Customers in their thirties spend the most: $1.56M, or 51% of sales.

![Customers page](images/03_customers.png)

### 3. Top spenders simply buy more often

Order size is similar at every age, at about $280. Customers in their forties place about 36 orders each, compared with 6 for customers in their twenties. Spend per customer rises from under $100 at age 17 to about $13K around age 40, then falls sharply.

![AI Insights page](images/04_ai_insights.png)

### 4. Best sellers are running out of stock

The Apple iPad leads with $778K in sales, but 3 of the top 4 products have less than two weeks of stock left.

![Orders page](images/05_orders.png)

### 5. Slow sellers are overstocked

Four products each sold fewer than 130 units in two years but hold 50 to 109 months of stock.

![Inventory page](images/06_inventory.png)

### Drill-through: product details

Right-click any product on the Orders page to open its details: the monthly sales trend, Year and Order Status slicers, and Back and Clear all slicers buttons.

![Drill-through demo](images/drill_through.gif)

[Static screenshot of the Product Details page](images/07_product_details_drill_through.png)

## Recommendations

| Action | Evidence |
|---|---|
| **Reorder now:** Beats, Samsung Galaxy Buds, Apple iPad and Stanley Quencher | Each sold over 1,600 units in two years but has less than one month of stock left |
| **Pause purchases:** NutriBullet, Dove, Bluey and the TCL TV | Each sold fewer than 130 units in two years but holds 50 to 109 months of stock |
| **Retain** customers in their 30s and 40s | They are 23% of customers but bring in 74% of sales |
| **Grow** customers in their 20s | They are 46% of customers but only 23% of sales |
| **Activate** registered customers who never ordered | 197 customers have never placed an order |

## Data model

A star schema with `orders` as the fact table and `products`, `customer profiles` and `dates` as dimensions. `inventory` has a one-to-one relationship with `products`. Relationship keys are hidden, and a dedicated date table replaces Power BI's automatic date tables.

![Data model](images/data_model.png)

## Approach

1. **Clean:** split full names and phone extensions into separate columns in Power Query, set data types and replace blanks with "N/A".
2. **Model:** build a star schema with a dedicated `dates` table and hide the relationship keys.
3. **Measure:** write DAX measures that exclude cancelled orders without overriding slicers (`KEEPFILTERS`), show 0 instead of blank on cards (`COALESCE`) and return text answers (`TOPN`). All formulas are in [measures.md](docs/measures.md).
4. **Build:** six pages plus a drill-through page. Each page title states its takeaway. Gray marks context, navy marks focus and orange marks problems.
5. **Review:** after approval, add the two improvements the reviewer suggested: the date table and the spend-by-age chart.

## Limitations

The data is synthetic (every customer's birthday falls on April 15, for example), so the findings demonstrate the method rather than describe a real store. It ends on April 12, 2025, so the trends show full months only (May 2023 to March 2025), and ages are calculated as of that date. There is no cost or margin data, so the recommendations rely on sales and stock only. Key influencers and the scatter plots show associations, not causes.

## Repository structure

| Path | Contents |
|---|---|
| `retail_decisions.pbix` | Power BI report, with the data included |
| `docs/retail_decisions.pdf` | PDF export of the six report pages |
| `docs/measures.md` | Every DAX measure, calculated column and the date table |
| `data/` | The four source CSV files |
| `images/` | Page screenshots, data model and drill-through demo used in this README |

## Techniques used

`Power Query` · `star schema` · `date table` · `DAX measures` · `KEEPFILTERS` · `COALESCE` · `TOPN` · `calculated columns` · `drill-through` · `edit interactions` · `key influencers` · `decomposition tree` · `shape map` · `conditional formatting`

## How to open

1. Install [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop) (free) and open `retail_decisions.pbix`.
2. In Power BI Desktop, use Ctrl + click on the navigation buttons. In the Power BI service, a normal click works.
3. The *Sales by State* map is a Shape map, a preview feature. To enable it, go to File > Options and settings > Options > Preview features. The map is also visible in the PDF.
4. To refresh the data, point the four queries to the files in `data/`: Home > Transform data > Data source settings > Change Source.

## Tools

Power BI Desktop · Power Query (M) · DAX

## Author

Aldo Amaya

## Credits

Built on a project brief and synthetic datasets from Udacity's *Business Analytics with Power BI* course. The inventory analysis, the recommended actions, the dedicated date table and the spend-by-age chart were added beyond the original requirements.
