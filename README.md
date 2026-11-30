# MarketLens — Nigeria Retail Sales Insights

MarketLens is a lightweight browser dashboard for turning order-level CSV data into an exploratory retail sales report. It highlights sales, units, average order value, product performance, and category mix. Import a file from your device; the dashboard processes it locally without uploading it.

**Demo:** https://canuhackij.github.io/naija-retail-insights/  
**Sample:** the included dataset is synthetic and clearly marked as illustrative.

## Features

- Import a CSV file with required `date`, `product`, `quantity`, and `unit_price` columns.
- Filter by date range, category, region, and transaction search.
- Review revenue, units, average order value, and gross profit where a `cost` column is available.
- Explore monthly sales trends, category revenue, and product contribution.
- Export the filtered transaction set to CSV.
- Responsive layout with local browser processing and no runtime dependencies.

## Run locally

Open `index.html` in a modern browser, or serve the project folder over HTTP so the bundled sample CSV can load:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

## CSV format

```csv
order_id,date,product,category,quantity,unit_price,cost,region
NG-001,2025-01-03,Grain Pack,Pantry,2,18000,11200,Lagos
```

The required fields must contain valid values, dates should use `YYYY-MM-DD`, and `cost` is a per-unit cost. Quoted commas and escaped quotes in text fields are supported. Each row is treated as a line item; average order value groups rows by `order_id` (or by row when no order ID is supplied).

## Metric definitions and limits

- Revenue = quantity × unit price.
- Gross profit = quantity × (unit price − unit cost), shown only where cost data is available.
- Average order value = revenue ÷ distinct order IDs.
- Revenue mix is calculated from the currently filtered rows.

This is an exploratory analysis aid, not an accounting system. It does not infer taxes, returns, shipping, discounts, inventory changes, or missing costs. Validate data before using results for decisions. Imported data is held in memory only and clears on reload. No financial or customer data is transmitted.

## Project structure

```text
index.html             Responsive dashboard and CSV import/export logic
sample_data/sales.csv  Synthetic Nigerian retail sample
.github/workflows/     GitHub Pages deployment
```

## License

MIT.

