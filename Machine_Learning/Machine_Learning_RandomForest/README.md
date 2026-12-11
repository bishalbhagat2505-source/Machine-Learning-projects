# Machine Learning RandomForest

Learn a random forest classification example.

## Files

- `Machine_Learning_RandomForest.ipynb`: notebook steps and results.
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
| Classification accuracy | 96.11% | 360 test records |
| OOB score | 96.99% | Out-of-bag estimate |
| Housing regression R² | 0.805 | California Housing · separate task |

Separate classification and regression tasks. California Housing regression MAE is 0.328 and RMSE is 0.506.
<!-- verified-results-end -->
