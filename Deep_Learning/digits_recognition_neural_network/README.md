# digits recognition neural network

Recognize handwritten digits using a neural network.

## Files

- `digits_recognition_neural_network.ipynb`: notebook steps and results.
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
| Single-layer test accuracy | 90.33% | Saved evaluation output |
| Hidden-layer test accuracy | 93.12% | Saved evaluation output |
| Flattened model | 93.13% | Small additional change |

The hidden-layer model improves around 2.8 points over the simplest model; flattening adds little.
<!-- verified-results-end -->
