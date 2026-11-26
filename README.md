# Statistical Analysis | Excel

An Excel-based statistical analysis of 1,000 e-commerce orders across 10 Indian cities. The project looks at how order value is distributed and whether average sales differ across product categories.

## Business Questions
- What does a "typical" order look like?
- Do bigger discounts lead to bigger orders?
- Do product categories differ in order value?

## Dataset
- **1,000 orders**, 18 columns, 326 customers, 20 products, 5 categories
- Covers customer details, product, price, discount, sales, profit, rating, payment, shipping, delivery and returns
- Column meanings are listed in the `Column_Details` sheet

## Workbook Structure
| Sheet | What's inside |
|---|---|
| `Ecommerce_Data` | Raw order data |
| `Column_Details` | Data dictionary (meaning and type of each column) |
| `Descriptive_Analysis` | Mean, median, std. dev., min/max, Q1, Q3, IQR and the discount–sales correlation, all as live formulas |
| `Visualizations` | Histogram and box plot of Sales |
| `Inferential_Analysis` | Sales split by category using `FILTER()`, as input for ANOVA |
| `ANOVA` | One-way ANOVA (single factor) across the 5 categories |

## Methods
- **Descriptive statistics:** `AVERAGE`, `MEDIAN`, `STDEV.S`, `QUARTILE.INC`, `CORREL`
- **Visualization:** Histogram and box plot (outlier detection)
- **Inferential statistics:** One-way ANOVA at 5% significance level
  - H₀: all category means are equal
  - H₁: at least one category mean is different

## Key Findings
- **Typical order is ~₹1,869 (median), not ₹2,479 (mean).** A few very large orders pull the average up by 33%.
- **Middle 50% of orders fall between ₹1,065 and ₹3,319** (IQR = ₹2,254).
- **Sales are highly spread out.** Orders range from ₹269 to ₹22,618, and the std. dev. (₹2,158) is about 87% of the mean.
- **Discounts don't drive bigger orders.** Discount vs. sales correlation is -0.056, which is almost zero.
- **Distribution is right-skewed.** 72% of orders are below ₹3,000. Only 6% are above ₹6,000.
- **Outliers matter.** 39 orders (3.9%) above ₹6,700 bring in 15% of revenue.
- **Categories differ significantly** (F = 97.10, p ≈ 8.8 × 10⁻⁷⁰, so H₀ is rejected):

| Category | Avg. Order Value |
|---|---|
| Electronics | ₹4,070 |
| Home & Kitchen | ₹3,127 |
| Clothing | ₹2,098 |
| Beauty | ₹1,515 |
| Grocery | ₹945 |

- Electronics and Home & Kitchen make up 44.5% of orders but 65% of total sales.

## Takeaways
- Use the **median** rather than the mean when reporting a typical order.
- Electronics and Home & Kitchen are the main revenue drivers.

## Tools
Microsoft Excel (formulas, dynamic arrays, Data Analysis ToolPak, charts)
