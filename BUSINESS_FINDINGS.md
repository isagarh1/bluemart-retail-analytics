# BlueMart Retail Analytics — Business Findings & Recommendations

**Analysis period:** 01 January 2021 to 31 October 2025  
**Inventory snapshot:** 31 October 2025  
**Analysis sales lines:** 641,798 after exact-row de-duplication  
**Currency:** Not stated in the source data; all amounts below are source-data units.

## Executive takeaway

The dataset records **73.21M in sales value** and **21.10M in estimated gross profit**, equivalent to an estimated gross margin of **28.8%**. Results are concentrated in Electronics and a small set of high-contribution subcategories. Store is the largest individual sales channel, while digital channels combined account for more than half of recorded value. The inventory review identifies a relative watchlist for investigation, but does not indicate a confirmed stockout risk.

## KPI summary

| KPI | Result | Definition |
|---|---:|---|
| Sales value | 73,209,782.99 | Sum of `total_value` after exact-row de-duplication |
| Estimated gross profit | 21,097,410.56 | `total_value - quantity × cost_price` |
| Estimated gross margin | 28.8% | Estimated gross profit divided by sales value |
| Sales lines | 641,798 | Source rows after exact duplicate removal; no transaction ID is supplied |
| Stores | 50 | Distinct store keys |
| SKUs | 200 | Distinct product keys |
| Inventory records | 8,735 | Store–SKU snapshot rows |

## Findings

### 1. Electronics is the core sales and profit category

Electronics contributes **40.79M in sales (55.7%)** and **11.85M in estimated gross profit (56.2%)**.

**Interpretation:** The overall result is materially exposed to Electronics performance. A change in its product availability, selling price or cost base could have a large effect on total sales and estimated gross profit.

**Recommended response:** Monitor Electronics sales, cost and estimated gross margin together. Protect availability for key subcategories, while checking whether concentration is consistent with the retailer's intended assortment strategy.

### 2. Three subcategories contribute almost half of estimated gross profit

| Subcategory | Sales value | Estimated gross profit |
|---|---:|---:|
| Batteries | 12,530,863.56 | 3,961,439.04 |
| Cables | 11,490,862.59 | 3,393,750.71 |
| Chargers | 9,227,916.96 | 2,311,019.26 |

Batteries, Cables and Chargers contribute **9.67M**, or **45.8%** of total estimated gross profit.

**Interpretation:** Profit contribution is concentrated in a small number of subcategories.

**Recommended response:** Review availability, price changes and cost movement for these subcategories regularly. Use store-level demand and stock position to determine where replenishment attention is warranted.

### 3. Dubai is the largest city by recorded sales

| City | Sales value | Share of sales |
|---|---:|---:|
| Dubai | 26,296,423.49 | 35.9% |
| Abu Dhabi | 14,662,347.04 | 20.0% |
| Sharjah | 11,675,602.53 | 15.9% |
| Ajman | 7,389,269.20 | 10.1% |
| Al Ain | 7,296,473.58 | 10.0% |
| Ras Al Khaimah | 5,889,667.15 | 8.0% |

Dubai contributes **26.30M (35.9%)** of recorded sales, followed by Abu Dhabi and Sharjah.

**Interpretation:** Dubai is the largest market by total sales in this prepared dataset. This is a measure of total value, not store productivity or per-capita demand.

**Recommended response:** Before using city totals for store expansion or investment decisions, compare sales per store, store format, operating days and store size. **Important data note:** city assignments were expanded from the original three-city distribution to six UAE cities during project preparation. City-level results are illustrative and should not be presented as verified real-world geographic coverage.

### 4. Store is the largest individual channel; digital channels combined are larger

| Channel | Sales value | Share of sales |
|---|---:|---:|
| Store | 30,227,603.54 | 41.3% |
| Website | 20,299,836.60 | 27.7% |
| MobileApp | 13,097,435.70 | 17.9% |
| Amazon.ae | 6,470,717.92 | 8.8% |
| Noon | 3,114,189.23 | 4.3% |

Store contributes **30.23M (41.3%)** and is the largest individual channel. Website, MobileApp, Amazon.ae and Noon together contribute **58.7%**.

**Interpretation:** The physical store channel leads individually, but digital channels are important in aggregate.

**Recommended response:** Compare channels using contribution after discounts, marketplace fees, fulfilment and marketing cost before reallocating channel investment. Those cost components are not included in this analysis.

### 5. Leading stores have closely grouped total sales

The top 10 stores by recorded sales range from **1.481M to 1.500M** over the reporting period.

**Interpretation:** The leading stores have similar total sales values. This does not establish equal productivity because store size, operating days, footfall and local catchment are not included.

**Recommended response:** Add operating context such as store format, selling area and trading days before diagnosing store efficiency or setting targets.

### 6. Inventory watchlist highlights relative demand/stock combinations

The inventory snapshot contains **8,735 store–SKU records**. The analysis compares inventory with trailing 90-day sales from **03 Aug 2025 to 31 Oct 2025**, aggregated at the same `store_id + sku_id` grain.

| Inventory measure | Result |
|---|---:|
| Records with above-median 90-day unit sales and below-median stock | 1,974 (22.6%) |
| Records with zero sales in the 90-day window | 591 (6.8%) |
| Records below their stated reorder point | 0 |

**Interpretation:** The relative watchlist is a screening list, not a stockout forecast. No record is below its stated reorder point in this snapshot. Records with no recent sales may be slow-moving, seasonal or newly stocked; the dataset alone does not establish which.

**Recommended response:** Review the 1,974 watchlist rows against supplier lead times, safety stock, seasonality and upcoming demand before changing replenishment. Separately review zero-sales records before replenishing them.

### 7. Eight SKUs have above-median sales but below-median estimated gross profit

The rule is based on **absolute SKU sales and absolute estimated gross profit**, not gross margin. The medians are **203,032.31 sales** and **59,359.58 estimated gross profit** per SKU.

| SKU | Sales value | Estimated gross profit |
|---|---:|---:|
| Household_Paper Products_1028 | 321,556.41 | 58,348.01 |
| Personal Care_Soap_1156 | 279,936.17 | 53,765.73 |
| Grocery_Rice_1121 | 252,178.55 | 36,236.60 |
| Grocery_Pasta_1196 | 240,533.99 | 56,561.85 |
| Household_Cleaning Supplies_1179 | 225,473.13 | 59,049.43 |
| Grocery_Canned Goods_1029 | 221,385.97 | 53,295.53 |
| Dairy_Cream_1015 | 216,990.20 | 53,024.38 |
| Grocery_Spices_1128 | 210,567.09 | 53,687.09 |

**Interpretation:** These SKUs sell above the portfolio median but produce below-median total estimated gross profit. This is not proof of a low gross margin; high sales volume and total profit are different measures.

**Recommended response:** Review selling price, discount mix, cost price and unit economics for these SKUs before changing assortment or pricing.

## Recommended management priorities

1. **Protect the high-contribution range:** monitor the Electronics category and the Batteries, Cables and Chargers subcategories.
2. **Triage inventory, do not automate from the watchlist:** verify demand, lead time, seasonality and supplier constraints for the 1,974 relative watchlist records.
3. **Review product economics:** investigate the eight high-sales / below-median-profit SKUs at unit-margin level.
4. **Evaluate channel economics:** combine sales with channel-specific fees, fulfilment and marketing cost before making investment decisions.
5. **Normalize store and city comparisons:** bring in store format, size, operating days and footfall before judging productivity.

## Method and limitations

- **Sales de-duplication:** the source contains 641,843 rows and 45 excess exact-duplicate rows. The analysis uses `drop_duplicates()` and retains 641,798 rows. Because there is no transaction-line ID, identical lines cannot be conclusively classified as errors or legitimate repeats.
- **Missing customer IDs:** 159,821 sales rows (24.9%) have blank `customer_id`. These are retained; customer-level analysis is excluded.
- **Profit proxy:** estimated gross profit is `total_value - (quantity × cost_price)`. It excludes operating expenses and channel-specific costs. It is not net profit.
- **Currency:** not specified in the supplied data.
- **Inventory:** a single snapshot, not a time series. The relative watchlist is based on median thresholds and does not model lead time, forecast demand, seasonality or service levels.
- **Geography:** store city assignments were deliberately expanded from three to six UAE cities for this portfolio dataset. City distribution and resulting city rankings are illustrative, not verified market facts.
- **Scope:** customers and promotions are outside the current analysis scope.
