# DAX reference

Every measure, calculated column and calculated table in [`retail_decisions.pbix`](../retail_decisions.pbix), copied from the model. Only the line breaks and indentation were changed, for readability.

Two rules run through the measures:

- **Cancelled orders are excluded** from sales, order and unit counts. `KEEPFILTERS` adds this condition to any Order Status slicer instead of replacing it.
- **Cards show 0 instead of blank** when a filter leaves no rows, thanks to `COALESCE(..., 0)`.

## Measures

### Sales and orders

Sales, excluding cancelled orders.

```dax
Total Sales =
CALCULATE(
    SUM(orders[Total Amount]),
    KEEPFILTERS(orders[Order Status] <> "Cancelled")
)
```

Number of orders, excluding cancelled orders.

```dax
Total Orders =
CALCULATE(
    COUNTROWS(orders),
    KEEPFILTERS(orders[Order Status] <> "Cancelled")
)
```

Units sold, excluding cancelled orders.

```dax
Units Sold =
CALCULATE(
    SUM(orders[Quantity]),
    KEEPFILTERS(orders[Order Status] <> "Cancelled")
)
```

Sales per order.

```dax
Average Order Value =
COALESCE(DIVIDE([Total Sales], [Total Orders]), 0)
```

Value of cancelled orders.

```dax
Lost to Cancellations =
COALESCE(
    CALCULATE(
        SUM(orders[Total Amount]),
        KEEPFILTERS(orders[Order Status] = "Cancelled")
    ),
    0
)
```

Sales in 2025, through the last order on April 12. The filter goes through the `dates` table.

```dax
Sales 2025 =
COALESCE(
    CALCULATE([Total Sales], dates[Year] = 2025),
    0
)
```

Card versions of the two base measures.

```dax
Total Sales (Card) =
COALESCE([Total Sales], 0)
```

```dax
Total Orders (Card) =
COALESCE([Total Orders], 0)
```

### Customers

Registered customers, whether or not they ordered.

```dax
Total Customers =
COUNTROWS('customer profiles')
```

`Total Customers` as text with a thousands separator (1,000), for the landing page card.

```dax
Customers =
FORMAT(COALESCE([Total Customers], 0), "#,0")
```

Registered customers who never placed an order. `CALCULATE` turns each customer row into a filter on `orders`.

```dax
Customers Without Orders =
COALESCE(
    COUNTROWS(
        FILTER(
            'customer profiles',
            ISBLANK(CALCULATE(COUNTROWS(orders)))
        )
    ),
    0
)
```

Sales divided by all customers in the current filter, including those who never ordered.

```dax
Sales per Customer =
DIVIDE(COALESCE([Total Sales], 0), [Total Customers])
```

### Inventory

Units currently in stock.

```dax
Units in Stock =
SUM(inventory[Number in Stock])
```

How many months the current stock lasts at the average monthly pace of the 24 months of data. `ALL(orders)` keeps the length of the period fixed when filters are applied.

```dax
Months of Stock =
VAR MonthsOfData =
    DATEDIFF(
        CALCULATE(MIN(orders[Order Date]), ALL(orders)),
        CALCULATE(MAX(orders[Order Date]), ALL(orders)),
        MONTH
    )
RETURN
    DIVIDE([Units in Stock], DIVIDE([Units Sold], MonthsOfData))
```

### Text answers

The product with the highest sales, or "No data" when a filter leaves no sales.

```dax
Best-Selling Product =
IF(
    ISBLANK([Total Sales]),
    "No data",
    MAXX(
        TOPN(1, VALUES(products[Product Description]), [Total Sales]),
        products[Product Description]
    )
)
```

The age group with the most customers.

```dax
Largest Age Group =
IF(
    ISBLANK([Total Customers]),
    "No data",
    MAXX(
        TOPN(1, VALUES('customer profiles'[Age Group]), [Total Customers]),
        'customer profiles'[Age Group]
    )
)
```

The age group with the highest sales.

```dax
Top Spending Age Group =
IF(
    ISBLANK([Total Sales]),
    "No data",
    MAXX(
        TOPN(1, VALUES('customer profiles'[Age Group]), [Total Sales]),
        'customer profiles'[Age Group]
    )
)
```

Title of the trend chart on the Product Details page. It names the product opened from the drill-through.

```dax
Trend Title =
"Monthly Sales Trend: " & SELECTEDVALUE(products[Product Description], "All products")
```

## Calculated columns

### customer profiles

Age on the date of the last order (April 12, 2025). The date comes from the data instead of being typed in, so it moves if the data is refreshed. In a calculated column, `MAX` without `CALCULATE` reads all orders, not only the current customer's.

```dax
Age =
VAR LastOrderDate = MAX(orders[Order Date])
RETURN
    INT(YEARFRAC('customer profiles'[Date of Birth], LastOrderDate))
```

Ten-year age bands, sorted by `Age Group Order`.

```dax
Age Group =
SWITCH(
    TRUE(),
    [Age] < 20, "Teens",
    [Age] < 30, "Twenties",
    [Age] < 40, "Thirties",
    [Age] < 50, "Forties",
    [Age] < 60, "Fifties",
    [Age] < 70, "Sixties",
    "Seventies"
)
```

Hidden helper that sorts the age groups from youngest to oldest.

```dax
Age Group Order =
ROUNDDOWN([Age], -1)
```

Keeps Thirties and Forties and groups everyone else as "Other ages", for the highlight colors on the AI Insights page. Sorted by `Age Highlight Order`.

```dax
Age Highlight =
IF(
    'customer profiles'[Age Group] IN {"Thirties", "Forties"},
    'customer profiles'[Age Group],
    "Other ages"
)
```

Hidden helper that lists Thirties, Forties and then Other ages in the legends.

```dax
Age Highlight Order =
SWITCH('customer profiles'[Age Group], "Thirties", 1, "Forties", 2, 3)
```

### inventory

Classifies each product by its months of stock. Referencing the measure in a calculated column evaluates it for each product row.

```dax
Stock Status =
SWITCH(
    TRUE(),
    [Months of Stock] < 1, "Running out (under 1 month)",
    [Months of Stock] > 24, "Overstocked (over 2 years)",
    "Healthy"
)
```

## Calculated table

One row per day, from January 1 of the first order's year to December 31 of the last order's year. It is marked as the date table, with `Date` as its key, and filters `orders` through `orders[Order Date]`. `Month Start` is formatted as "mmmm yyyy" and is the axis of the monthly trends.

```dax
dates =
ADDCOLUMNS(
    CALENDAR(
        DATE(YEAR(MIN(orders[Order Date])), 1, 1),
        DATE(YEAR(MAX(orders[Order Date])), 12, 31)
    ),
    "Year", YEAR([Date]),
    "Month Start", DATE(YEAR([Date]), MONTH([Date]), 1)
)
```
