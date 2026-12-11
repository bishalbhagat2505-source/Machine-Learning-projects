# Practice

Practice regression and decision-tree classification.

## Files

- `Practice.ipynb`: notebook steps and results.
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
| Iris test accuracy | 100% | 30 held-out flowers |
| Setosa correct | 10 / 10 | Saved confusion matrix |
| Other two classes | 20 / 20 | One 30-row test split |

One Iris decision-tree exercise among several. A perfect score on one small split does not guarantee new-data performance.
<!-- verified-results-end -->
