# Inventory Analysis Dashboard

Reorder point review, demand forecast accuracy and a simulated cycle count, built with Excel, Power Query and Power BI.

## Business questions
- Which SKU-warehouse pairs need a higher reorder point?
- How accurate is the demand forecast?
- How can count discrepancies be tracked and prioritised?

## Data
- Source: [High-Dimensional Supply Chain Inventory Dataset](https://www.kaggle.com/datasets/ziya07/high-dimensional-supply-chain-inventory-dataset) (Kaggle, synthetic)
- 91,250 daily records, January to December 2024
- 50 SKUs across 5 warehouses (250 SKU-warehouse pairs)
- Cycle count quantities and causes are **simulated**

## Process
1. Checked and standardised the data in Power Query.
2. Added a `Warehouse` table with one-to-many relationships.
3. Recalculated reorder points per SKU and warehouse:
   `NewROP = AvgDemand × LeadTime + 1.65 × StdDemand × √LeadTime`
4. Measured forecast error with WAPE and Bias.
5. Simulated a cycle count and analysed accuracy, variance value and causes.

## Dashboard

### Inventory Risk
![Inventory Risk](images/inventory_risk.png)

### Supplier & Forecast
![Supplier and Forecast](images/supplier_forecast.png)

### Cycle Count (simulated data)
![Cycle Count](images/cycle_count.png)

## Key findings
- **46 of 250** SKU-warehouse pairs have a recalculated reorder point above the current one.
- 16 of those 46 pairs have a 14-day lead time.
- The share of records below the current reorder point is 5.25%, with little difference between warehouses (5.18% to 5.30%).
- Forecast WAPE is 11.87% and bias is 0.14%.
- Simulated cycle count: 89.2% accuracy, 27 variance lines out of 250, variance value of about 1,777. WH_1 is lowest at 86%.

## Recommendations
- Review the 46 flagged pairs, starting with large gaps and long lead times.
- Check possible overstock among the other pairs before lowering any reorder point.
- Recount high-value variances and check transactions and locations before adjusting stock.

## Limitations
- The dataset is synthetic, and the cycle count results say nothing about real warehouse performance.
- Lead time is fixed for each SKU-warehouse pair, so supplier delivery reliability cannot be assessed.
- The reorder point formula ignores lead time variability and uses one service factor (1.65) for all SKUs.

## Credits
The project idea follows the `supply-chain-inventory-analysis` project by Xypherpila223 on GitHub. The reorder point, forecast error and cycle count work here was added or redone.
