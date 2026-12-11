# churn

Predict customer churn with a simple classification workflow.

## Files

- `churn.ipynb`: notebook steps and results.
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
| Test accuracy | 79.13% | 1,409 customers |
| Churn recall | 55% | Class 1 · 386 churners |
| Churn F1 | 0.59 | Class 1 |

The model misses about 45% of churners. Check class balance and recall before making retention decisions.
<!-- verified-results-end -->
