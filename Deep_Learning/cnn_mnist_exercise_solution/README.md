# cnn mnist exercise solution

Classify handwritten digits with a small neural network.

## Files

- `cnn_mnist_exercise_solution.ipynb`: notebook steps and results.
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
| ANN test accuracy | 93.38% | Test loss: 0.2337 |
| CNN test accuracy | 97.04% | Test loss: 0.0987 |
| CNN gain | +3.66 pp | On the saved test split |

The CNN is stronger on this saved test evaluation; these scores apply to MNIST.
<!-- verified-results-end -->
