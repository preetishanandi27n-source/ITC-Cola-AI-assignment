# Project Documentation

## 1. Introduction

ITC’s B Natural Coconut Cola provides the business context for this assignment.

The project demonstrates how Python-based AI techniques can support beverage demand forecasting and business decision-making.

The analysis uses the Kaggle Food Demand Forecasting dataset as a proxy. It does not represent actual ITC sales.

## 2. Problem Statement

How can machine learning predict beverage demand and help ITC plan pricing, promotions and distribution?

## 3. Project Objectives

- Understand beverage demand patterns.
- Clean and transform historical data.
- Analyse pricing and promotion associations.
- Develop machine learning models.
- Evaluate forecast accuracy.
- Recommend business actions for ITC.

## 4. Dataset Description

The project uses four CSV files.

| File | Description |
| --- | --- |
| train 2.csv | Historical orders, prices and promotions |
| test 2.csv | Future records requiring predictions |
| meal_info (1).csv | Product categories and cuisine |
| fulfilment_center_info (1).csv | Centre types and anonymous location codes |

### Important Variables

| Variable | Meaning |
| --- | --- |
| week | Week number |
| center_id | Fulfilment centre identifier |
| meal_id | Product identifier |
| checkout_price | Final checkout price |
| base_price | Standard price |
| emailer_for_promotion | Email promotion indicator |
| homepage_featured | Homepage featuring indicator |
| num_orders | Number of orders |
| category | Product category |
| center_type | Fulfilment centre type |
| region_code | Anonymous region code |

## 5. Data Preprocessing

The following steps were performed.

1. Loaded the four CSV files.
2. Checked missing values and duplicates.
3. Checked invalid prices and order counts.
4. Merged historical records with product information.
5. Merged centre information.
6. Filtered the Beverages category.
7. Created additional features.

### Feature Engineering

- price_diff: Base price minus checkout price.
- discount_pct: Price difference divided by base price, multiplied by 100.
- any_promotion: Indicates whether email or homepage promotion was used.

## 6. Exploratory Data Analysis

The analysis examined

- Weekly beverage orders.
- Order distribution.
- Demand by centre type.
- Demand by region.
- Price and order relationships.
- Email promotion comparisons.
- Homepage featuring comparisons.
- Correlations between numerical variables.

## 7. Query Design and Logic

| Business Question | Python Approach | Business Use |
| --- | --- | --- |
| Which weeks have the highest demand? | Group by week | Capacity planning |
| Which centres lead? | Group by center_id | Stock prioritization |
| Which regions lead? | Group by region_code | Distribution analysis |
| Which centre types perform best? | Group by center_type | Pilot selection |
| How does demand vary by price? | Price quartiles | Pricing experiments |
| How do email promotions compare? | Group by email flag | Promotion testing |
| How does homepage featuring compare? | Group by homepage flag | Placement testing |
| Which products lead? | Group by meal_id | Product analysis |
| How do promoted weeks compare within pairs? | Group and reshape | Promotion analysis |

## 8. Model Development

Three models were evaluated.

### Dummy Regressor

Predicts the training mean. It provides a baseline for comparison.

### Linear Regression

Models relationships between input features and order counts.

### Random Forest Regressor

Uses multiple decision trees to capture nonlinear relationships and feature interactions.

### Training and Validation

- Training weeks: 1–135
- Validation weeks: 136–145
- Future prediction weeks: 146–155

The notebook uses a chronological split and fits preprocessing on training data only.

Linear Regression and Random Forest use log-transformed targets.

## 9. Model Evaluation

| Model | MAE | RMSE | R² |
| --- | ---: | ---: | ---: |
| Dummy Baseline | 241.171 | 336.184 | -0.011 |
| Linear Regression | 110.613 | 200.079 | 0.642 |
| Random Forest | 80.093 | 133.643 | 0.840 |

### Evaluation Metrics

- MAE measures average absolute prediction error.
- RMSE gives greater weight to larger errors.
- R² measures explained variation relative to the mean baseline on the evaluation data.

### Selected Model

Random Forest performed best by validation RMSE.

Its total predicted demand was 14.5% below actual demand during the validation period. The same validation weeks were used to select the model and report its performance.

## 10. Business Insights

- Weekly orders ranged from 120,450 to 494,640.
- The price-order rank correlation was approximately -0.27.
- Email-promoted records averaged 1.46 times the orders of non-email records.
- Homepage-featured records averaged 2.44 times the orders of non-featured records.
- The top 10 centres accounted for approximately 27.4% of beverage orders.

These results describe observed associations. They do not establish causal effects.

## 11. Recommendations for ITC

- Run controlled price experiments.
- Test quick-commerce banners and notifications.
- Forecast demand weekly for inventory planning.
- Monitor stock availability at high-volume outlets.
- Collect actual ITC sales, price, margin and stock-out data.
- Compare pilot and control markets.

## 12. Limitations

- Products cannot be identified as ITC colas.
- Location codes are anonymous.
- Calendar dates are unavailable.
- Stock-outs and competitor prices are unavailable.
- Promotion comparisons may reflect differences in product mix and timing.
- Model selection and reporting use the same validation period.

## 13. Future Improvements

- Collect actual ITC outlet-level data.
- Add lagged demand features.
- Use rolling time-based validation.
- Reserve a separate final holdout.
- Conduct randomized pricing and promotion experiments.

## 14. Output

The notebook generates beverage_demand_predictions.csv for 8,891 future beverage records.

Forecast accuracy cannot be measured on these records without actual order counts.

## 15. Conclusion

The project demonstrates how Python and machine learning can support demand forecasting.

Random Forest achieved the best validation performance among the three models tested. The approach can inform ITC’s pilot planning, provided it is validated with ITC-specific data.
