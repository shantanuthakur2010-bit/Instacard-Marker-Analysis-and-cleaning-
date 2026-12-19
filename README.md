# Instacart Market Basket Analysis

An end-to-end data analysis of about 3.3 million grocery orders, using **pandas, matplotlib and seaborn**. The project covers cleaning, merging six tables, feature engineering, 15+ business insights and a set of visualizations.

## Dataset
The Instacart Market Basket Analysis dataset from Kaggle.

| Table | What it holds |
|---|---|
| `orders` | One row per order (user, day, hour, days since prior order) |
| `order_products__prior` / `order_products__train` | The products inside each order (about 33.8M rows combined) |
| `products`, `aisles`, `departments` | Product catalog with 49,688 products, 134 aisles and 21 departments |

About 206,000 users, each with 4 to 100 orders. The dataset has no prices and no real dates.

## Project workflow
1. **Cleaning:** nulls, duplicates, placeholder labels (`missing` and `other` relabelled as `unknown`), and validation checks on keys and ranges
2. **Merging:** six tables combined into one master table, with row counts checked after every merge
3. **Transformation:** day names, time of day, basket size, reorder rates (per product, aisle, department and user), loyalty flag, weekend flag
4. **Insights:** product, time, department and customer analysis
5. **Visualization:** heatmap, histogram, bar charts, box plot, pie charts and a subplot dashboard

## Working with large data
The master table has about 33.8M rows, so memory mattered:
- Downcast integer columns after checking each column's min and max (an int16 overflow on `user_id` was caught and fixed)
- Text columns converted to `category`
- Saved the cleaned data as **Parquet**, which is smaller than CSV and keeps dtypes
- Counted **unique orders** (not rows) wherever the question was about orders

## Key insights
- **Top products:** fresh fruit, vegetables and organic items lead. Bananas are the most ordered product.
- **Busiest days:** two days stand out as the peak. I assumed 0 and 1 are Saturday and Sunday (the dataset does not label days).
- **Reorder habits:** staples such as water and milk have the highest reorder rates (products with at least 272 purchases). Items such as mustard and birthday candles have the lowest.
- **Departments:** dairy eggs has the highest reorder rate and personal care the lowest, and the biggest department (produce) is not the most reordered.
- **Loyal customers:** 25% of users are loyal (20 or more orders), but they produce about 61% of the volume. Their average reorder rate is 64% against 37% for others, while basket size is about 10 items for both groups.
- **Cart behaviour:** reordered items are added to the cart earlier than new items (about position 7 against 10, and about 50% against 61% of the way through the cart).
- **Order gaps:** weekly reordering (7 days) is the most common exact gap, and the 30-day value is a cap that means "30 or more days".
- **Time of day vs department:** most departments are within a small margin of the overall share, so shopping time depends only slightly on what people buy.

## Visualizations
All charts are inside the notebook `02_transformation_insights_plotting.ipynb`:
- Heatmap of orders by day and hour
- Histogram of days since the prior order (with the spike at 30)
- Bar charts: top products, top aisles, reorder rate by department, top and bottom products by reorder rate
- Diverging bar chart: departments leaning toward the morning
- Box plot of basket size by day
- Pie charts: orders by time of day, reordered vs first-time items
- A 2x2 subplot dashboard

## Tech stack
Python, pandas, NumPy, matplotlib, seaborn, Jupyter Notebook, Parquet (pyarrow)

## Repository structure
```
.
├── 01_cleaning_and_merging.ipynb
├── 02_transformation_insights_plotting.ipynb
└── README.md
```

## How to run
1. Download the dataset from Kaggle (search "Instacart Market Basket Analysis") and put the CSV files in a folder.
2. Install the libraries: `pip install pandas numpy matplotlib seaborn pyarrow`
3. Run `01_cleaning_and_merging.ipynb` first. It saves the cleaned Parquet file.
4. Run `02_transformation_insights_plotting.ipynb`.

## Limitations
- `days_since_prior_order` is capped at 30, so the average gap is underestimated.
- The day-of-week labels are an assumption based on order volume.
- The data has no prices, so nothing can be said about revenue or spending.

## Author
**Shantanu Thakur**
GitHub: User name :- shantanuthakur2010-bit profile :- https://github.com/shantanuthakur2010-bit | LinkedIn: https://www.linkedin.com/in/shantanu-thakur-992374430/
