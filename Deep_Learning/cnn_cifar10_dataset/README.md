# cnn cifar10 dataset

Classify small CIFAR-10 images with a basic CNN.

## Files

- `cnn_cifar10_dataset.ipynb`: notebook steps and results.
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
| ANN test accuracy | 34.00% | 10,000 test images |
| CNN test accuracy | 49.29% | Saved evaluation output |
| CNN gain | +15.29 pp | Compared with saved ANN report |

The saved test results replace earlier 48.48% and 70.28% notes. These are short runs on training subsets.
<!-- verified-results-end -->
