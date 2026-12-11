# Logistic regression assignment

Practice logistic regression using student exam data.

## Files

- `Logistic_regression_assignment.ipynb`: notebook steps and results.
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
| Test accuracy | 94.00% | 2,000 held-out records |
| Macro F1 | 0.94 | Balanced across both classes |
| Train accuracy | 93.91% | Close to test accuracy |

The split is balanced, but correlated scores do not establish why a student passes. Validate on new cohorts before use.
<!-- verified-results-end -->
