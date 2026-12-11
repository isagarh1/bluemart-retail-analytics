# BlueMart | Retail Performance & Inventory Analytics

**A retail analytics case study covering sales performance, estimated gross profit, product mix, store and city contribution, channel mix, and inventory prioritisation.**

[Business findings](BUSINESS_FINDINGS.md) · 🌐 [View Live Interactive Dashboard](https://isagarh1.github.io/bluemart-retail-analytics/) · [Jupyter analysis](notebooks/BlueMart_Retail_Analytics.ipynb) · [Data dictionary](data_dictionary.md)

> **Project brief:** How can a multi-location retailer understand where sales and estimated gross profit are generated, which products and channels matter most, and which store–SKU inventory combinations deserve management attention?

## Executive snapshot

| Measure | Result |
|---|---:|
| Sales value | **73.21M** |
| Estimated gross profit | **21.10M** |
| Estimated gross margin | **28.8%** |
| Sales lines after exact-row de-duplication | **641,798** |
| Stores | **50** |
| Products (SKUs) | **200** |
| Store–SKU inventory snapshot records | **8,735** |
| Reporting period | **01 Jan 2021 – 31 Oct 2025** |

All monetary amounts are shown in the source-data units. The source files do not specify a currency.

![BlueMart executive analysis preview](docs/assets/executive_preview.png)

*Static preview generated from the analysis tables. The interactive Chart.js dashboard is provided separately in `docs/index.html`.*

## What the analysis found

1. **Electronics dominates the portfolio.** It contributes **55.7% of sales** and **56.2% of estimated gross profit**.
2. **Profit is concentrated in a small number of subcategories.** Batteries, Cables and Chargers together contribute **45.8%** of estimated gross profit.
3. **Dubai is the largest city by recorded sales**, at **26.30M (35.9%)**. City assignments were expanded for this portfolio dataset, so this is an illustrative comparison rather than verified real-world market evidence.
4. **Store is the largest individual channel**, contributing **41.3%** of sales. Digital channels combined contribute **58.7%**.
5. **Inventory review is a prioritisation exercise, not a stockout forecast.** A relative rule flags **1,974 of 8,735** store–SKU records with above-median 90-day unit sales and below-median on-hand stock; **0** records are below their stated reorder point.

See [Business Findings & Recommendations](BUSINESS_FINDINGS.md) for the full interpretation, action points, and limitations.

## Skills and tools demonstrated

- **Python analysis:** pandas, NumPy, Matplotlib and Seaborn.
- **Data quality:** schema and missing-value review, duplicate assessment, data-type conversion and referential-integrity checks.
- **Analytical modelling:** many-to-one joins for product and store context; store–SKU inventory analysis at its correct grain.
- **Commercial analysis:** sales trends, category and subcategory contribution, store/city/channel mix, and estimated gross-profit calculations.
- **Communication:** interactive Chart.js dashboard, executive findings, recommendations and a documented methodology.

## Interactive dashboard

The dashboard is a standalone HTML report built with Chart.js. It includes KPI cards, category sales/estimated-gross-profit switching, subcategory contribution, top-store sales, city and channel comparisons, a 58-month sales trend, and an inventory watchlist summary.

- **Dashboard file:** [`docs/index.html`](docs/index.html)
- **How to publish it as a live page:** follow [Publish the dashboard](#publish-the-dashboard-with-github-pages).
- **Dashboard dependency:** Chart.js is loaded from jsDelivr, so the browser needs internet access when opening the dashboard.

## Analysis scope

The project uses four tables and keeps their grains separate:

| Table | Grain | Role in analysis |
|---|---|---|
| `bm_sales.csv` | One source sales-line record (no transaction ID supplied) | Sales value, quantity, channel, date and discount analysis |
| `bm_skus.csv` | One row per SKU | Product attributes and cost-price input for estimated gross profit |
| `bm_stores.csv` | One row per store | Store name and city context |
| `bm_inventory.csv` | One row per store–SKU snapshot | Stock on hand, reorder point and safety stock |

### Business questions

- How does recorded sales value change over time?
- Which product categories and subcategories contribute the most sales and estimated gross profit?
- Which stores and cities have the highest recorded sales?
- Which sales channels contribute the most value?
- Which store–SKU combinations combine stronger recent unit demand with relatively lower stock?
- Which SKUs have above-median sales but below-median estimated gross profit?

## Methodology

1. **Profile** the sales, product, store and inventory tables; inspect dimensions, data types, missing values, duplicates and key validity.
2. **Clean** date types and remove exact duplicate sales rows for the analysis dataset.
3. **Join** sales to the SKU master using `sku_id` and to the store master using `store_id`. Both joins are many-to-one; row count is checked after joining.
4. **Estimate gross profit** as `total_value - (quantity × cost_price)`. This is a product-level estimate before operating expenses, not net profit.
5. **Analyse** sales by month, category, subcategory, store, city and channel.
6. **Review inventory** at its actual `store_id + sku_id` grain. Aggregate trailing 90-day sales units at the same grain and join on both keys.

## Data-quality notes and limitations

- The source sales table contains **641,843 rows**. The notebook removes **45 excess exact-duplicate rows**, leaving **641,798 rows** for analysis. There is no transaction-line identifier to establish whether identical rows are accidental duplicates or legitimate repeats; de-duplication is an explicit assumption.
- **159,821 sales rows (24.9%)** have a blank `customer_id`. Customer-level analysis is outside the current scope; blanks are retained.
- City values were deliberately expanded from the original three-city distribution to six UAE cities during project preparation. City-level findings should therefore be treated as illustrative results on the transformed dataset, not as independently verified market coverage.
- The inventory file is a point-in-time snapshot dated **31 October 2025**. The relative watchlist uses median thresholds, not supplier lead times, demand forecasts or service-level targets.
- The gross-profit measure uses SKU `cost_price` and excludes operating expenses, fulfilment fees, rent, payroll, marketing and other overheads.
- Monetary units are unspecified in the source data.
- Customer and promotion tables are intentionally excluded from this analysis scope.

## Repository map

```text
BlueMart-Retail-Analytics/
├── README.md                         # Hiring-manager project overview
├── BUSINESS_FINDINGS.md              # Findings, interpretation and recommendations
├── data_dictionary.md                # Table and column definitions
├── validation_summary.json           # Data-quality and scope summary
├── requirements.txt                  # Python dependencies
├── Tables/                           # Four analysis tables
├── notebooks/
│   └── BlueMart_Retail_Analytics.ipynb
└── docs/
    └── index.html                    # Interactive dashboard (GitHub Pages entry point)
```

## Reproduce the analysis

```bash
# 1. Clone the repository
git clone <your-repository-url>
cd BlueMart-Retail-Analytics

# 2. Create and activate a virtual environment (Windows PowerShell)
python -m venv .venv
.venv\Scripts\Activate.ps1

# 3. Install dependencies
pip install -r requirements.txt

# 4. Launch Jupyter
jupyter notebook
```

Open `notebooks/BlueMart_Retail_Analytics.ipynb` and run the cells from top to bottom. The notebook reads the CSV files from `Tables/` using paths relative to the repository root.

## Publish the dashboard with GitHub Pages

1. Push this repository to GitHub.
2. Open **Settings → Pages** in the repository.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch **`main`** and folder **`/docs`**, then save.
5. After deployment, open the Pages URL shown in Settings → Pages. Add that URL to the link row at the top of this README so visitors can open the live dashboard directly.

## Before making the repository public

Confirm that you have permission to publish the supplied data. If redistribution is not permitted, remove the raw CSV files and replace them with a permitted sample or a documented data-generation script. Do not publish confidential or personally identifying information.
