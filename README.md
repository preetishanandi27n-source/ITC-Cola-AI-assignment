# TC-Cola-AI-assignment
Python-based AI project for beverage demand forecasting and ITC’s cola business strategy using machine learning, data analysis and visualizations.
# ITC Cola AI Assignment

## Project Overview

This project uses Python and machine learning to forecast beverage demand and explore business strategies for ITC’s B Natural Coconut Cola.

The project uses the Kaggle Food Demand Forecasting dataset to demonstrate how AI can support pricing, promotion, inventory and distribution decisions.

## Objectives

- Perform data cleaning and preprocessing.
- Analyse beverage demand using Python.
- Develop and evaluate machine learning models.
- Compare model performance.
- Generate business recommendations for ITC.

## Dataset

Source: [Kaggle – Food Demand Forecasting](https://www.kaggle.com/datasets/kannanaikkal/food-demand-forecasting)

| Dataset Information | Value |
| --- | --- |
| Historical records | 456,548 |
| Test records | 32,573 |
| Beverage records | 127,890 |
| Beverage products | 12 |
| Fulfilment centres | 77 |
| Forecast records | 8,891 |

Important: The dataset contains anonymous food-delivery beverage orders. It does not contain actual ITC sales or exclusively cola products. It is used as a proxy for the business case.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab / Jupyter Notebook

## Machine Learning Models

- Dummy Regressor
- Linear Regression
- Random Forest Regressor

## Model Evaluation Results

| Model | MAE | RMSE | R² |
| --- | ---: | ---: | ---: |
| Dummy Baseline | 241.171 | 336.184 | -0.011 |
| Linear Regression | 110.613 | 200.079 | 0.642 |
| Random Forest | 80.093 | 133.643 | 0.840 |

Random Forest achieved the lowest RMSE and MAE on the validation weeks.

## Repository Structure

ITC-Cola-AI-Assignment/
- ITC_Cola_AI_Assignment.ipynb
- AI_Based_Beverage_Demand_Forecasting.pptx
- README.md
- requirements.txt
- docs/
  - PROJECT_DOCUMENTATION.md
  - REFERENCES.md
- data/
  - model_metrics.csv
- visualizations/
  - INDEX.md
  - order_distribution.png
  - weekly_orders.png
  - centre_type_orders.png
  - region_orders.png
  - price_vs_orders.png
  - email_promotion.png
  - homepage_featured.png
  - correlation_heatmap.png
  - model_evaluation.png
  - feature_importance.png
  - future_forecast.png

## How to Run

### Google Colab

1. Download the dataset from Kaggle.
2. Open Google Colab.
3. Upload ITC_Cola_AI_Assignment.ipynb.
4. Select Runtime → Run all.
5. Upload the four CSV files when prompted.
6. Review the charts and model evaluation results.

### Jupyter Notebook

1. Install Python.
2. Install dependencies using:

   pip install -r requirements.txt

3. Place the four CSV files in the notebook's working directory.
4. Run:

   jupyter notebook

5. Open the notebook and run all cells.

## Key Findings

- Beverage demand varies considerably across weeks.
- Checkout price has a negative rank correlation with orders.
- Email-promoted records average 1.46 times the orders of non-email records.
- Homepage-featured records average 2.44 times the orders of non-featured records.
- Random Forest achieved an R² of 0.840 on the validation period.

These findings describe associations and do not establish causal effects.

## Business Recommendations

- Conduct controlled pricing experiments.
- Test quick-commerce promotional placements.
- Use demand forecasts to support inventory planning.
- Prioritize stock availability at high-volume outlets.
- Collect actual ITC sales and stock-out data.

## Limitations

- No actual ITC sales data.
- Anonymous product and location codes.
- No calendar dates or stock-out information.
- Promotion comparisons cannot establish causation.
- The validation period was also used for model selection.

## References

See [References](docs/REFERENCES.md) and [Project Documentation](docs/PROJECT_DOCUMENTATION.md).

## Author

Preetisha Nandi  
Roll Number: JN25PG219

## Assignment Topic

ITC Enters Cola Business to Add Fizz
