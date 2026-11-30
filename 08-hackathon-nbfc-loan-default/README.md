# Hackathon — NBFC Loan Default Prediction

**Problem:** Predict which borrowers of a non-banking financial company will default.

**Approach:** Feature engineering and encoding, then experiments with XGBoost, CatBoost, AdaBoost and LightGBM, tuned with Optuna. Classification-threshold tuning and error analysis came last. Across LightGBM iterations, the submission score improved from about 0.853 to about 0.877.

**Files**
- `best_model_lightgbm.ipynb` — final LightGBM pipeline
- `exploration_and_experiments.ipynb` — model comparisons and tuning
- `data/Data_Dictionary.csv` — feature descriptions

**Note:** The train and test sets (about 6–27 MB each) aren't included.
