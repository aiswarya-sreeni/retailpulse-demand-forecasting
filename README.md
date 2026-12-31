# RetailPulse: Demand Forecasting and Stock Planning

Forecasts next week's demand for the top 50 products of a UK online retailer and suggests stock levels.

**Data:** [UCI Online Retail](https://archive.ics.uci.edu/dataset/352/online+retail) (CC BY 4.0), 541,909 rows, 519,269 after cleaning

## Results (9-week test period)
| Model | WAPE (lower is better) |
|---|---|
| Last week's sales | 66.5 |
| 4-week average | 54.6 |
| Random Forest | 53.2 |
| LightGBM (final) | 51.5 |

LightGBM was chosen on an earlier 8-week validation period.

![Actual vs forecast](actual_vs_forecast.png)

## Stock planning
90th percentile forecast, weekly ordering, one-week lead time:
- 86.4% of product-weeks fully covered (target 90%)
- 82.1% of units demanded were met

## Key findings
- The model under-forecasts by 28.2%, missing the October-November surge
- With one year of data, it has not seen a previous holiday build-up
- A forecast alone is not enough for stocking; a buffer is needed

## Limitations and next steps
- Cancellation matching is approximate
- The Christmas closure week appears as zero demand
- Some products need very large buffers
- Next: two years of data (Online Retail II)

## How to run
Download the dataset, open the notebook in Colab, upload `Online Retail.xlsx`, and run all cells.
