# Data Dictionary

The project uses four tables. The sales table is the sales-line fact; the other three provide product, store and inventory context.

## `bm_sales.csv`

**Grain:** One source sales-line record. A transaction/receipt identifier is not supplied, so the rows cannot be grouped into verified customer transactions.

| Column | Meaning |
|---|---|
| `date` | Sales date |
| `store_id` | Store key |
| `sku_id` | Product/SKU key |
| `customer_id` | Customer key; blank values are retained |
| `quantity` | Units sold |
| `unit_price` | Recorded unit selling price |
| `total_value` | Recorded sales-line value |
| `channel` | Sales channel: Store, Website, MobileApp, Amazon.ae or Noon |
| `discount_pct` | Discount percentage recorded on the sales line |

## `bm_skus.csv`

**Grain:** One row per SKU.

| Column | Meaning |
|---|---|
| `sku_id` | SKU key |
| `sku_name` | Product/SKU name |
| `category` | Product category |
| `subcategory` | Product subcategory |
| `unit_price` | Catalogue unit price |
| `cost_price` | Product cost used in estimated gross-profit calculation |
| `brand` | Brand/brand grouping value supplied in source data |

## `bm_stores.csv`

**Grain:** One row per store.

| Column | Meaning |
|---|---|
| `store_id` | Store key |
| `store_name` | Store name |
| `city` | Store city |
| `store_type` | Store format/type |
| `opening_date` | Store opening date |

## `bm_inventory.csv`

**Grain:** One row per store-SKU inventory snapshot record.

| Column | Meaning |
|---|---|
| `store_id` | Store key |
| `sku_id` | SKU key |
| `stock_on_hand` | Units on hand at snapshot |
| `reorder_point` | Stock level that triggers replenishment review |
| `safety_stock` | Safety stock quantity |
| `last_restock_date` | Most recent recorded restock date |
| `snapshot_date` | Date of the inventory snapshot |

## Preparation notes

- Store city assignments were expanded from the original three-city distribution to six UAE city labels for this portfolio dataset. Treat city comparisons as illustrative, not verified real-world location facts.
- The sales table contains five channel labels: `Store`, `Website`, `MobileApp`, `Amazon.ae` and `Noon`.
- The sales file contains 45 excess exact-duplicate rows; the analysis notebook removes exact duplicate rows before aggregation.
