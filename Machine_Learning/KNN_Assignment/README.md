# KNN Assignment

Practice K-nearest-neighbour classification.

## Files

- `KNN_Assignment.ipynb`: notebook steps and results.
- The notebook uses a built-in dataset or downloads its example data when run.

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
| Wine classification | 97.22% | Scaled KNN · 36 test samples |
| California housing MAE | 0.446 | Target units (USD 100,000s) |
| Correct RMSE | 0.658 | Previously printed MSE as RMSE |

The Wine score was 75.00% without scaling. Housing R² is 0.670. Results come from single holdout splits.
<!-- verified-results-end -->
