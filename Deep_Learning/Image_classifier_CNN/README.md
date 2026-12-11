# CIFAR-10 Image Classification with a Dense ANN

A short CNN image-classification exercise.

## Files

- `Image_classifier_CNN.ipynb`: notebook steps and results.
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
| Test accuracy | 28.81% | Saved CIFAR-10 evaluation |
| Test loss | 1.9197 | Three training epochs |
| Model type | Dense ANN | No convolution layer in current code |

The current notebook has a flattened dense ANN, not a CNN. It trains on 10,000 images for three epochs.
<!-- verified-results-end -->
