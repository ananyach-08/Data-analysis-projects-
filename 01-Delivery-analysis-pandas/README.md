# Supply Chain Delivery Analysis

Analysis of the DataCo Smart Supply Chain dataset (Kaggle) using Python and pandas.
Dataset: kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis

## Questions I answered
1. How many orders, customers, and categories are there?
2. What share of shipments are late?
3. How far do actual shipping days differ from scheduled?
4. Which shipping mode is worst for late deliveries?
5. Which region is worst?
6. Which categories drive the most sales?
7. Do late orders have lower profit?
8. How do monthly sales trend?
9. Which products make up 80% of sales (ABC classification)?
10. Which shipping mode is least predictable?

## Key findings
- About 58% of line items were delivered late
- First Class had the worst late rate (~99%); Standard Class the best (~38%)
- Late and on-time orders had almost the same average profit, likely because the profit column doesn't include the cost of lateness
  
## Recommendations
- First Class promises look unrealistic; revisit the scheduled delivery times

## Tools
Python, pandas, Google Colab
