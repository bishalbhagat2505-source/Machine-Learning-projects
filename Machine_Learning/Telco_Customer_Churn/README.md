# Telco Customer Churn

Explore customer churn records and build a simple model.

## Files

- `Telco_Customer_Churn.ipynb`: notebook steps and results.
- `datasets/`: data used by the notebook.

## Run it

1. Install the packages listed in the `requirements.txt` file.
2. Open this notebook and run cells from top to bottom.
3. Keep the notebook working folder set to this project folder so the `datasets` paths work.

## Note

This is a learning exercise. Check data quality and model results before using them for real decisions.

<!-- verified-results-start -->
## Verified results

![Results summary](Images/results_summary.svg)

| Metric | Result | Context |
| --- | ---: | --- |
| Test accuracy | 78.18% | 1,407 customers |
| Churn recall | 55% | Class 1 · 374 churners |
| Churn F1 | 0.57 | Class 1 |

The model misses about 45% of churners on this split. Use recall and F1 alongside accuracy.
<!-- verified-results-end -->
