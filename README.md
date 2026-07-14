# Hotel Cancellation Prediction

Machine learning model to predict hotel booking cancellations and optimize occupancy rates.

## Project Description

This project develops a predictive model to forecast booking cancellations for a hotel chain. Early identification of likely cancellations helps optimize room allocation, reduce revenue loss, and improve operational efficiency.

Key objectives:
- Predict which bookings are likely to be cancelled
- Optimize overbooking thresholds to maximize occupancy
- Identify key factors driving cancellation behavior

## Tech Stack

- Python (Pandas, NumPy, Matplotlib, Seaborn)
- Scikit-learn
- CatBoost, XGBoost, LightGBM
- Optuna (hyperparameter optimization)
- SHAP (model interpretation)
- SQLAlchemy (PostgreSQL)

## Data

The dataset includes historical booking records with features such as:
- Guest demographics
- Booking lead time
- Stay duration
- Room type and price
- Special requests
- Previous cancellation history

Note: Actual data is not included in this repository due to confidentiality.

## Model Development

1. Exploratory Data Analysis (EDA)
2. Feature engineering
3. Model training with gradient boosting algorithms
4. Hyperparameter optimization using Optuna
5. Model interpretation using SHAP
6. Business threshold optimization

## Results

| Model | ROC-AUC | Precision | Recall |
|-------|---------|-----------|--------|
| Logistic Regression | X.XX | X.XX | X.XX |
| XGBoost | X.XX | X.XX | X.XX |
| CatBoost (optimized) | X.XX | X.XX | X.XX |

Note: Replace X.XX with actual metrics from your model.

## Business Impact

The model enables:
- Optimized overbooking strategy
- Reduced revenue loss from empty rooms
- Better resource allocation
- Data-driven decision making for pricing and promotions

## Installation

Clone the repository:

```bash
git clone https://github.com/rozaovalgasergeevna-tech/hotel-cancellation-prediction.git
cd hotel-cancellation-prediction
