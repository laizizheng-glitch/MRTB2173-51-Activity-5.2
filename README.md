# MRTB2173 Activity 5.2 - Predictive Revenue Dashboard

This project builds a machine learning model to predict sales revenue and integrates the trained model into an interactive Streamlit dashboard.

## Objective

The objective of this activity is to extend a descriptive sales dashboard into a predictive revenue dashboard using machine learning.

## Agile Sprint Goal

Extend the sales dashboard with a machine learning model that predicts expected revenue based on sales inputs.

## Project Structure

MRTB2173-51-Activity-5.2/
|-- data/
|   |-- sales.csv
|-- dashboard/
|   |-- predictive_dashboard.py
|-- models/
|   |-- revenue_model.pkl
|-- train_model.py
|-- requirements.txt
|-- README.md

## Files Description

| File / Folder | Description |
|---|---|
| data/ | Stores the sales dataset |
| models/ | Stores the trained machine learning model |
| dashboard/ | Stores the Streamlit dashboard file |
| train_model.py | Trains and saves the revenue prediction model |
| requirements.txt | Lists Python libraries required for deployment |
| README.md | Project documentation |

## Model Used

The model used in this activity is Linear Regression.

Categorical variables such as region and product are encoded using OneHotEncoder.

## Input Features

- units_sold
- region
- product

## Target Variable

- revenue

## How to Run the Training Script

python train_model.py

## How to Run the Streamlit Dashboard

streamlit run dashboard/predictive_dashboard.py

## Streamlit Cloud Deployment Setting

Use this main file path:

dashboard/predictive_dashboard.py

## Reflection

This activity demonstrates how Agile Data Science teams improve an existing data product through incremental delivery.

Sprint 1 focused on descriptive analytics.

Sprint 2 adds predictive analytics using machine learning.

The dashboard becomes a decision support tool because users can simulate sales scenarios and predict expected revenue.