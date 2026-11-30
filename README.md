# AI & Machine Learning Portfolio — UT Austin Post Graduate Program

Projects I completed in the **Post Graduate Program in Artificial Intelligence & Machine Learning** (UT Austin McCombs, delivered with Great Learning), 2025. Each folder has a notebook, the dataset (where it's small enough to include) and the business presentation I delivered for that project.

| # | Project | Business problem | Techniques | Stack |
|---|---------|------------------|------------|-------|
| 1 | [FoodHub — Exploratory Data Analysis](01-eda-foodhub) | Understand demand and delivery performance for a NYC food-delivery aggregator | EDA, univariate/bivariate analysis, statistical summaries | pandas, seaborn, SciPy |
| 2 | [Personal Loan Campaign — Decision Trees](02-decision-trees-loan) | Predict which bank customers will accept a personal loan offer | Decision trees with pre- and post-pruning (cost-complexity) | scikit-learn |
| 3 | [EasyVisa — Ensemble Models](03-ensemble-easyvisa) | Predict whether a US work-visa application will be certified | Bagging, Random Forest, AdaBoost, Gradient Boosting, XGBoost; over/undersampling; hyperparameter tuning | scikit-learn, XGBoost, imbalanced-learn |
| 4 | [Bank Churn — Neural Networks](04-neural-networks-bank-churn) | Predict which customers will leave the bank | Feed-forward neural networks; SGD vs Adam; dropout; SMOTE | TensorFlow / Keras |
| 5 | [Medical Assistant — NLP with Generative AI (RAG)](05-nlp-rag-medical-assistant) | Answer clinical questions grounded in a medical reference manual | Retrieval-Augmented Generation, chunking, embeddings, vector search, prompt engineering, LLM-based evaluation | LangChain, llama.cpp (Mistral), Hugging Face, Chroma |
| 6 | [HelmNet — Computer Vision](06-computer-vision-helmnet) | Detect whether workers in images are wearing safety helmets | CNNs, transfer learning (VGG-16), data augmentation | TensorFlow / Keras, OpenCV |
| 7 | [SuperKart — Model Deployment](07-model-deployment-superkart) | Forecast store-product sales revenue and serve predictions | Gradient Boosting / XGBoost regression, model serialization, Flask REST API, Streamlit front end, Docker, Hugging Face Spaces | scikit-learn, XGBoost, Flask, Streamlit |
| 8 | [Hackathon — NBFC Loan Default](08-hackathon-nbfc-loan-default) | Predict loan default for a non-banking financial company | Feature engineering, LightGBM / XGBoost / CatBoost, Optuna tuning, threshold optimization | LightGBM, Optuna |

## Running the notebooks

The notebooks were written in Google Colab and read data from Google Drive (`drive.mount(...)`). To run one locally, point the file path in the data-loading cell at the CSV in that project's `data/` folder.

Some datasets aren't included because of size (the HelmNet image array, the hackathon train/test sets) or licensing (the medical reference manual used in Project 5). Each project README says what's missing.

## About me

Conner McCloskey — Business Analyst working across process discovery, requirements and Power Platform delivery, with a background in MIS and Marketing (East Carolina University).
