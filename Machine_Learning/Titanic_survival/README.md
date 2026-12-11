# Titanic survival

Practice a passenger survival classification problem.

## Files

- `Titanic_survival.ipynb`: notebook steps and results.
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
| Test accuracy | 80.45% | 179 test passengers |
| Survival recall | 73% | Class 1 |
| Survival F1 | 0.76 | Class 1 |

A small historical dataset and a single split do not show performance on other populations.
<!-- verified-results-end -->
