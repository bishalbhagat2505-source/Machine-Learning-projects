# Project 1 (House Price prediction)

Estimate house prices using Bengaluru housing data.

## Files

- `Project 1 (House Price prediction).ipynb`: notebook steps and results.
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
| Holdout R² | 0.8588 | 20% test split · 1,346 records |
| Holdout MAE | ₹18.49 lakh | Average absolute error |
| Holdout RMSE | ₹31.19 lakh | Larger errors weighted more |

Five ShuffleSplit scores average R² 0.8232 (range 0.7538–0.8737). Historical listings and outlier rules limit use.
<!-- verified-results-end -->

Standalone app repository: [Bangalore House Price Prediction on GitHub](https://github.com/bishalbhagat2505-source/Bangalore_House_price_prediction). It contains the beginner-friendly Streamlit app, trained model, data, notebook, and figures.
