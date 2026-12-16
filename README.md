**English** | [فارسی](README.fa.md)

# Nightmare Data Modeling in Power BI

The data model determines what Power BI counts and how filters travel between tables. When modeling is skipped, joining an order total to three line items can make a report count the same amount three times. Filters can also reach tables unexpectedly, and unnecessary joins can slow refreshes.

The source dataset was designed by **Baraa Khatib Salkini**, who spent roughly 17 years in data, including as Lead Data Engineer at Mercedes-Benz, a BI project lead at Bosch, and a BI consultant at IBM. The workbook combines problems drawn from his projects, including separate yearly order sheets, duplicate product names, and customer records spread across several tables.

In this project, the 23-sheet Excel workbook was rebuilt as a **Power BI galaxy schema** for sales, order fulfillment, inventory, and marketing (from operational-style tables to an analytical model). The source was reshaped in Power Query, six fact tables were linked through shared dimensions, and DAX was used for measures and regional access. All 200 sales lines and their source amounts were preserved through the merges.

## Before and after

### Before · 23 sheets with mixed grains and filter paths

The workbook contains **1,484 data rows and 123 columns across 23 sheets**. The initial model mixes order lines, order headers, invoices, and payments in the same network of relationships. The screenshot shows many-to-many and bidirectional paths around orders and invoices, while inventory, campaigns, and sales targets sit apart. `Sheet1` and `shipments` contain the same 85 rows. `ORDERS_2025` and `ORDERS_2026` each have 40 orders but have 15 and 13 columns respectively. `GiftMessage` is blank on all 80 orders and `DeliveryDate` is blank on seven source shipment rows.

[![Initial model with separate yearly order tables, duplicate shipment sheets, and intertwined filter paths](images/Initial%20Phase.png)](images/Initial%20Phase.png)

<details>
<summary>All 23 source sheets by business process</summary>

| Area                             | Excel sheets                                                                                                                  |
| -------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| Orders, fulfillment, and billing | `ORDERS_2025`, `ORDERS_2026`, `order_line_items`, `dim_order`, `shipments`, `Sheet1`, `INVOICES`, `invoice_lines`, `payments` |
| Customers and geography          | `CUST_MASTER`, `customer_contacts`, `user_details`, `Address`, `cities`, `regions`                                            |
| Products and inventory           | `products`, `subcategories`, `inventory`                                                                                      |
| Campaigns and planning           | `CAMPAIGN_LOG`, `campaign_skus`, `sales_targets`                                                                              |
| Access and reference data        | `security`, `exchange_rates`                                                                                                  |

</details>

### After · 14 visible tables with shared dimensions

The final model contains **6 facts, 6 dimensions, `supp_security`, and `_measures`**. Each fact represents its own business process. Sales, inventory, and promotion coverage share the product dimension. Sales and order fulfillment share the customer dimension. There are no direct fact-to-fact relationships.

[![Final model with six fact tables, shared dimensions, regional security lookup, and a DAX measures table](images/Final%20Phase.png)](images/Final%20Phase.png)

## Power Query transformations

### Customer consolidation and product keys

- **Customers.** Test `CustomerID` `9999` was removed from `CUST_MASTER`, and 60 primary contacts were retained from the 153 rows in `customer_contacts`. Contact data and `user_details` were joined by customer ID. Street and city were brought in from `Address` via `AddressID`, and region was mapped from `cities` via `CityName`. The resulting `dim_customer` has **60 unique customers**. Keeping primary contacts prevents the merge from producing a customer row for every contact.
- **Products.** `Audio M020` and `Kitchen M006` each appeared under two codes. The rows for `ELE-901` and `HOM-902` were removed along with the placeholder `ZZZ-000`, leaving **60 product rows from 63**. `CategorySubcategory` was split at `|` and trimmed before the category was joined on subcategory. An index was added as `product_key`. Sales and inventory look up this key by product name, while promotion coverage matches by product code.

### Sales grain and order fulfillment

- **Sales.** The two yearly order sheets were appended, and `LegacyRef`, `SourceFile`, `GiftMessage`, and `OrderNotes` were dropped. Order dates were converted from text to `datetime`, then to `date` in the facts. The headers were left-joined to `order_line_items` on `OrderID`, and `OrderTotal` was excluded from the sales fact to prevent the order amount from repeating on each line. Each channel, status, and priority combination was assigned a `flag_key` in the **14-row** `dim_orders_flags`. Two lookups into `dim_geo` produced separate keys for shipping and billing cities.
- **Order fulfillment.** `orders` was joined to `shipments` and `INVOICES` on `OrderID`, then to `payments` on `InvoiceID`. The row count moved from **80 → 90 → 90 → 97** along that path. The saved fact uses `shipments`. The filtered `shipments_reformed` query sits outside this join path. Shipment and payment matches can repeat an order, which determines the grain of `fact_order_process` and how its time-to-pay measure reads.

### Inventory, campaign activity, and promotion coverage

- **Inventory.** Columns `2025-01` through `2025-12` were unpivoted into `month` and `units`. This produced **288 product-month rows from 24 product rows**, with a date and a product key on each row.
- **Campaigns and targets.** `CAMPAIGN_LOG` was split into campaign attributes in `dim_campaign` and dated `impressions`, `clicks`, and `spend` in `fact_campaign`. The current M query deduplicates `dim_campaign` by `Budget`. The six campaigns have six distinct budgets in this workbook. A future pair of campaigns sharing a budget could collapse into one dimension row. In `campaign_skus`, `PromotedSKUs` was split and trimmed to produce **30 campaign–SKU entries** with no additive measures. Monthly sales targets were kept in `fact_sales_target`, and `Period` and `TargetRevenue` were renamed to `date` and `target_revenue`.

Index keys were also added to `dim_geo`, `dim_campaign`, and `dim_orders_flags`. Source sheets such as `invoice_lines`, `regions`, and `exchange_rates` were left outside the final facts and dimensions.

## Final model and grain

| Fact table                | Rows | One row represents                                                                                        |
| ------------------------- | ---: | --------------------------------------------------------------------------------------------------------- |
| `fact_sales`              |  200 | One order line, keyed by `line_id`                                                                        |
| `fact_order_process`      |   97 | One result of joining an order to shipment, invoice, and payment milestones. There are 80 distinct orders |
| `fact_inventory`          |  288 | One product in one month                                                                                  |
| `fact_campaign`           |  140 | One campaign activity record on a date                                                                    |
| `fact_promotion_coverage` |   30 | One campaign–SKU entry, stored as a factless fact                                                         |
| `fact_sales_target`       |   20 | One revenue target for a month, dated on its first day                                                    |

The visible model has **16 relationships**. Fourteen are **one-to-many (1:\*)** with single-direction filtering from the one side. Two are **1:1** and bidirectional. The inactive billing relationship is included in the count.

| Dimension or lookup                  | Filter paths in the saved model                                                                                                                                                                                                                                                                                           |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `dim_customer` · 60 customers        | Filters `fact_sales` and `fact_order_process` through `customer_id`                                                                                                                                                                                                                                                       |
| `dim_product` · 60 products          | Filters sales, inventory, and promotion coverage through `product_key`                                                                                                                                                                                                                                                    |
| `dim_orders_flags` · 14 combinations | Filters sales through `flag_key`                                                                                                                                                                                                                                                                                          |
| `dim_geo` · 20 cities                | Filters sales through active `ship_to_city_key`. The `bill_to_city_key` relationship is inactive                                                                                                                                                                                                                          |
| `dim_campaign` · 6 campaigns         | Filters campaign activity and promotion coverage through `campaign_key`                                                                                                                                                                                                                                                   |
| `dim_date` · 730 days                | `CALENDARAUTO()` provides the daily calendar. It filters sales and order fulfillment on `order_date` and inventory on `month`. The links to `fact_campaign[date]` and `fact_sales_target[date]` are bidirectional 1:1. The four other fulfillment milestone dates do not have relationships to this shared date dimension |
| `supp_security` · 5 mappings         | Maps user email to region. The `Regional Access` role applies a DAX filter on `dim_customer[region]` using `LOOKUPVALUE` and `USERPRINCIPALNAME()`. That filter flows to sales and order fulfillment                                                                                                                      |

## Validation and analytical use

- **Sales reconciliation.** All 200 source `LineID` values occur once in `fact_sales`. Every `LineTotal` matches its loaded `line_total`, and both tables sum to **526,643.91**. Three sales lines and one promotion entry have a blank `product_key` after the left joins. The sales lines stay in the overall total and appear under a blank product when grouped by the product dimension.
- **Measure definitions.** `_measures` contains `total_sales`, `total_orders`, `total_active_customers`, `total_customers`, and `avg_order_to_pay_days`. `total_orders` distinct-counts orders in the line-level fact. `avg_order_to_pay_days` averages the DAX `DATEDIFF` column `order_to_pay` across the **75 joined rows with a payment date**. Thirteen order IDs repeat in that fact, so this calculation weights joined rows equally and can weight orders differently.
- **Cross-process analysis.** Use `dim_date[year]` and `dim_date[month]` together for actual sales versus monthly targets. Use `dim_product` to compare sales with inventory snapshots or inspect which products a campaign covered. Use the shipping city for the model's default geographic view of sales.

## Project files and walkthrough

| File                                                                                     | Contents                                                                                                 |
| ---------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| [Nightmare Dataset.xlsx](dataset/Nightmare%20Dataset.xlsx)                               | The original 23-sheet Excel workbook                                                                     |
| [Nightmare Data Model Finalized.pbix](powerbi/Nightmare%20Data%20Model%20Finalized.pbix) | The Power BI Desktop import model with Power Query M, relationships, measures, and the regional DAX role |

This README summarizes the main transformations, modeling decisions, and checks. The PBIX contains the complete implementation, including the intermediate queries and their individual steps.

1. Open the PBIX in **Power BI Desktop** and switch to **Model view** to inspect table relationships, cardinality, and filter direction. The two `dim_geo` relationships are a useful starting point.
2. Select **Home → Transform data** to open Power Query. Select any query and review **Query Settings → Applied Steps** for the full sequence of transformations, or open **Advanced Editor** to view the query's M code. Start with `dim_product`, `fact_sales`, `fact_inventory`, and `fact_order_process`.
3. To preview the queries or refresh, point the Excel source to your local copy of `Nightmare Dataset.xlsx` through **Data source settings → Change Source** in the classic editor, or edit the Excel `Source` steps. The model currently points to an absolute path ending in `raw_tables.xlsx`. The saved import model can be inspected before refreshing the source.
