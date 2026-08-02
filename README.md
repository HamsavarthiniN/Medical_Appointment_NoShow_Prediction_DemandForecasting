# Medical Appointment No-Show Prediction & Demand Forecasting

## Project Objective

This project aims to improve healthcare operations by developing machine learning models for:

- Predicting patient no-shows before scheduled appointments.
- Forecasting overall daily appointment demand.
- Forecasting specialty-wise appointment demand.
- Supporting staffing, scheduling, and resource allocation through an interactive Streamlit application.

---

## Project Structure

```text
Medical_Appointment_NoShow_Prediction_DemandForecasting/
│
├── Data
│   ├── Medical_appointment_data.csv
│   ├── Medical_appointment_data_cleaned.pkl
│   ├── Medical_appointment_data_encoded.pkl
│   └── daily_volume_history.pkl
│
├── Notebooks
│   ├── cleaning.ipynb
│   ├── EDA.ipynb
│   ├── feature_eng.ipynb
│   ├── no_show_class_model.ipynb
│   └── demand_forcastiing.ipynb
│
├── Streamlit Application
│   ├── home.py
│   ├── no_show.py
│   ├── prediction.py
│   ├── demand_forecast.py
│   ├── forecasting.py
│   ├── utils.py
│   └── dashboard.py
│
├── Trained Models
│   ├── XGB.pkl
│   ├── demand_forecast_model.pkl
│   ├── specialty_*_RandomForest.pkl
│   ├── specialty_*_GradientBoosting.pkl
│   ├── feature_names.pkl
│   ├── forecast_features.pkl
│   ├── place_mapping.pkl
│   └── scaler.pkl
│
├── Feature Importance
│   └── *_feature_importance.csv
│
└── Documentation
    └── Medical_Appointment_summary.docx
```

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- LightGBM
- Matplotlib
- Plotly
- Streamlit
- Joblib

---

## Models Used

### No-Show Prediction

- Logistic Regression
- Decision Tree
- Random Forest
- Gradient Boosting
- XGBoost
- LightGBM

**Final Model:** XGBoost

### Demand Forecasting

- Random Forest Regressor
- Gradient Boosting Regressor

**Final Models:**

- **Overall Demand:** Random Forest
- **Specialty-wise Demand:** Random Forest / Gradient Boosting (based on specialty)

---

## How to Run

```bash
pip install -r requirements.txt
streamlit run home.py
```
