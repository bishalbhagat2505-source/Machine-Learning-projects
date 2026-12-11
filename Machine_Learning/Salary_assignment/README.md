# Salary assignment

Explore and predict salary from experience and related fields.

## Files

- `Salary_assignment.ipynb`: notebook steps and results.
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
| Simple regression R² | 0.8683 | MAE: 5,173 salary units |
| Multiple regression R² | 0.9103 | MAE: 4,240 salary units |
| MAE reduction | 933 units | On the saved test split |

Multiple regression performs better on the saved split. The sample is limited; feature coefficients are not causal.
<!-- verified-results-end -->
