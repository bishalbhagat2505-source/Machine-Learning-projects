# cnn flower image classification data augmentations

Classify flower photos and demonstrate image augmentation.

## Files

- `cnn_flower_image_classification_data_augmentations.ipynb`: notebook steps and results.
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
| Baseline test accuracy | 60.78% | Saved evaluation output |
| After augmentation | 56.54% | Saved evaluation output |
| Change | −4.25 pp | This saved run did not improve |

The saved accuracy falls after augmentation and dropout; the earlier 73.74% claim disagrees with the evaluation output.
<!-- verified-results-end -->
