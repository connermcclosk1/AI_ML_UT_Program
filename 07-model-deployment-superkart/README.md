# Project 7 — SuperKart: Sales Forecasting & Model Deployment

**Problem:** Forecast product sales revenue per store for a retail chain and make the forecasts available to business users.

**Approach:** EDA and feature engineering, then tuned Gradient Boosting and XGBoost regressors (R² about 0.68). The final XGBoost model was serialized and served through a Flask REST API backend with a Streamlit front end, both containerized and deployed to Hugging Face Spaces.

**Files**
- `superkart_sales_forecast_deployment.ipynb` — modeling and deployment notebook (the app, API and Dockerfile code is written out from cells inside it)
- `data/SuperKart.csv` — sales dataset
- `presentation.pdf` — business presentation

**Note:** Hugging Face access tokens were removed and replaced with `<YOUR_HF_TOKEN>`.
