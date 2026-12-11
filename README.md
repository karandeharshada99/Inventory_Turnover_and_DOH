# Identifying €615K in Excess Inventory: From Inventory Analysis to Replenishment Decisions.
Python (pandas, matplotlib, sqlite3, openpyxl) · 36 products · 10 warehouses · 5 Spanish regions · 2024–2025 · 

## Executive summary ##
LogiMax Retail sells consumer electronics and home appliances across five regions in Spain. The finance team raised concerns about increasing amounts of money tied up in inventory, particularly in high-value products.
Taking the role of a Supply Chain Analyst, I used Python and SQL to evaluate inventory performance, identify persistent excess stock and recommend where replenishment should be temporarily paused.

### My recommendation to the COO is to temporarily pause replenishment for 20 SKU-warehouse pairs holding about €615k in inventory value above the company's 61-day target.
Of the 360 SKU-warehouse pairs analysed, 27 had Days of Inventory on Hand (DOH) above 61 days in both 2024 and 2025. However, only 20 still had stock coverage above target on 31 December 2025.
The five pairs with the highest excess inventory value account for 51% of the €615k, about €312k. These pairs should receive particular management attention.
The €615k represents stock LogiMax has already purchased, not money saved. A replenishment pause prevents additional stock from being purchased while existing inventory is sold.


## Findings

### Finding 1:Persistent Excess Inventory: 27 of 360 SKU-Warehouse Pairs Exceeded the Target in Both Years
LogiMax should investigate the reasons behind persistent excess inventory rather than treating it as a temporary issue.

A total of 27 of the 360 SKU-warehouse pairs had DOH above 61 days in both 2024 and 2025. Of these, 20 pairs still held about €615k of inventory value above target on 31 December 2025.

This pattern suggests possible oversupply, with money remaining tied up in inventory for extended periods. However, the analysis does not establish what caused the excess.

| Area | Analysis |
| --- | --- |
| **Business question** | Where is excess inventory persistent, and how much inventory value is above target? |
| **What I found** | 27 of the 360 pairs had DOH above 61 days in both 2024 and 2025. Of these, 20 pairs hold about €615k above target at year-end. |
| **Why it matters** | Money is tied up in stock that LogiMax has already purchased, suggesting possible oversupply. |
| **Next step** | Investigate whether slow-moving products or large purchases made at a discount contributed to the excess. |
| **What remains unknown** | The underlying reasons for persistent excess inventory. |

### Finding 2: Temporarily Pause Replenishment for 20 Pairs: Five Hold 51% of the Excess Inventory Value
LogiMax should temporarily pause replenishment for the 20 SKU-warehouse pairs that meet the decision criteria.

A pair qualifies for a pause when:
-  Annual DOH exceeds 61 days in 2024.
-  Annual DOH exceeds 61 days in 2025.
- Stock coverage on 31 December 2025 exceeds 61 days.

The five pairs with the highest inventory value above target account for 51% of the €615k, about €312k. This shows that half of the excess inventory value is concentrated in a small number of pairs.

The remaining seven persistent-excess pairs do not require a replenishment pause. Although their annual DOH exceeded the target in both years, their year-end stock coverage had fallen to 61 days or less.

| Area | Analysis |
| --- | --- |
| **Business question** | Which SKU-warehouse pairs should have replenishment temporarily paused? |
| **What I found** | 20 pairs qualify for a pause. The top 5 hold 51% of the €615k, about €312k. |
| **Why it matters** | Pausing replenishment avoids adding more stock while existing inventory is sold. The excess inventory value does not represent money saved. |
| **Next step** | Pause replenishment for all 20 qualifying pairs, prioritise the highest-value pairs for management attention and monitor stock coverage monthly. |
| **What remains unknown** | How long each pause will last and whether changes in demand or supplier lead times could increase stockout risk. |

![Inventory value above target by SKU-warehouse pair](charts/value_above_target_spain.png)

## Recommendations

| **Priority** | **Action** | **Expected impact** | **Metric to track** | **Suggested owner** |
| --- | --- | --- | --- | --- |
| 1 | Temporarily pause replenishment for the 20 qualifying pairs. | Avoid adding more stock while existing excess inventory is sold. | Current stock coverage and inventory value above target. | Replenishment Planner |
| 2 | Give particular attention to the 5 pairs holding about €312k above target. | Focus management attention on the largest concentration of excess inventory value. | Inventory value above target by SKU-warehouse pair. | Supply Chain Manager |
| 3 | Review paused pairs monthly and resume replenishment when stock coverage reaches 61 days. | Reduce excess inventory while managing stockout risk. | Current days of stock coverage and average daily sales. | Inventory Planner |
| 4 | Investigate the causes of persistent excess across the 27 pairs. | Identify opportunities to prevent excess inventory from recurring. | Annual DOH, purchasing quantities and sales demand. | Procurement and Supply Chain Teams |

## Assumptions, limits and what needs further investigation
### Assumptions:

- The decision is based on the inventory position on 31 December 2025.

- The inventory target is 61 days for all products.

- Average daily sales in 2025 represent expected demand in the coming months.

- There are no outstanding purchase orders or contractual commitments preventing a temporary replenishment pause.

- Supplier lead times are short enough for replenishment to resume before a stockout occurs.

### Limits:
- A single inventory target is used for all products, although different products may have different replenishment requirements.

- Historical average daily sales may not reflect future changes in customer demand.

- The analysis identifies patterns of excess inventory but does not establish their underlying causes.

- The €615k represents existing inventory value above target, not guaranteed savings or financial benefits.

### Further Investigation:
- Why did the 27 SKU-warehouse pairs consistently exceed the inventory target?

- Could slow-moving products or large purchases made at a discount explain some of the excess?

- How long will each qualifying pair take to return to the 61-day target?

- Should inventory targets differ according to product demand, value and supplier lead times?

- How much additional purchasing expenditure could be avoided during the replenishment pause?

## About the data
The analysis uses a SQLite database containing sales, inventory and product information for 36 products across 10 warehouses in five Spanish regions.
| Table | Description |
| --- | --- |
| `warehouses` | Warehouse details and geographical regions. |
| `sales` | Sales transactions for 2024 and 2025. |
| `inventory` | Monthly average inventory levels. |
| `products` | Product names, categories and acquisition costs in euros. |
| `inventory_levels` | Stock levels recorded on the 15th and final day of each month. |

