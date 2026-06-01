# Sales Forecasting with Machine Learning

## Project Overview

This project applies supervised Machine Learning techniques to forecast future sales for Rossmann stores using historical sales data, store characteristics, promotional activities, competition information, and temporal patterns.

The objective is to develop predictive models capable of estimating future sales and uncovering the key factors that influence store performance. The resulting forecasts can support inventory planning, promotional strategy optimization, demand forecasting, and data-driven business decisions.

---

## Objectives

* Analyze historical sales behavior
* Identify seasonal and promotional sales patterns
* Engineer time-based features for forecasting
* Develop Machine Learning forecasting models
* Compare model performance
* Generate future sales predictions
* Extract business insights from sales data

---

## Dataset

Rossmann Store Sales Dataset

The dataset contains:

* Historical daily sales records
* Store information
* Promotional campaign details
* Competition information
* Holiday indicators
* Assortment information

Dataset source:

https://www.kaggle.com/competitions/rossmann-store-sales/data

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Random Forest Regressor
* XGBoost Regressor
* Jupyter Notebook

---

## Project Pipeline

1. Data Loading
2. Dataset Integration
3. Data Understanding
4. Exploratory Data Analysis (EDA)
5. Data Cleaning
6. Missing Values Treatment
7. Feature Engineering
8. Time-Based Feature Creation
9. Data Preprocessing
10. Temporal Train-Test Split
11. Random Forest Modeling
12. XGBoost Modeling
13. Model Evaluation
14. Forecast Analysis
15. Feature Importance Analysis
16. Future Sales Forecasting
17. Business Insights and Conclusions

---

## Sales Distribution

The sales distribution shows a positively skewed pattern, where most stores generate moderate sales volumes while a smaller number of observations reach significantly higher sales values.

This behavior is common in retail datasets and highlights the importance of using robust Machine Learning models capable of handling nonlinear relationships.

![Sales Distribution](images/sales_distribution.png)

---

## Monthly Sales Trend

Monthly sales analysis reveals fluctuations over time, indicating the presence of seasonality and changing business conditions throughout the observation period.

Understanding these patterns is essential for building reliable forecasting models.

![Monthly Sales Trend](images/monthly_sales_trend.png)

---

## Promotion Impact Analysis

Promotional campaigns have a strong positive effect on sales performance.

Stores running promotions achieved substantially higher average sales compared to periods without promotions, confirming that marketing actions play a significant role in revenue generation.

![Promotion Impact](images/promotion_impact.png)

---

## Feature Importance Analysis

The Random Forest model identified the variables that contributed most to forecasting performance.

The most influential features were:

* Competition Distance
* Store Identification
* Promotional Campaigns (Promo)
* Competition Opening Information
* Time-Based Variables

The results suggest that competitive pressure, store-specific behavior, promotional activities, and temporal patterns are key drivers of sales performance.

![Feature Importance](images/feature_importance.png)

---

## Forecasting Models

Two Machine Learning models were developed and compared:

### Random Forest Regressor

An ensemble learning algorithm based on decision trees capable of capturing nonlinear relationships and complex sales patterns.

### XGBoost Regressor

A gradient boosting algorithm optimized for predictive performance and efficiency.

After evaluation, Random Forest achieved the best forecasting performance and was selected as the final model.

---

## Future Sales Forecast

The selected forecasting model successfully captured the overall sales trend and recurring seasonal patterns observed in the historical data.

Predicted sales closely followed actual sales throughout the evaluation period, demonstrating the model's ability to generalize to future observations and generate realistic forecasts.

![Future Sales Forecast](images/future_sales_forecast.png)

---

## Forecasting on Unseen Data

After validation, the final model was applied to the Rossmann test dataset to generate sales predictions for previously unseen observations.

The resulting forecasts were exported as:

```text
sales_forecast_predictions.csv
```

This simulates a real-world forecasting scenario where future sales must be estimated using only historical information and business-related features.

---

## Key Business Insights

* Promotional campaigns significantly increase sales performance.
* Competition proximity strongly influences store revenue.
* Individual store characteristics contribute to sales variability.
* Temporal features help capture seasonality and recurring sales patterns.
* Machine Learning can effectively support demand forecasting and business planning.

---

## Conclusion

This project successfully developed a complete sales forecasting pipeline using Machine Learning techniques.

Historical sales data, promotional activities, competition information, and temporal patterns were combined to build predictive models capable of estimating future store sales.

The final Random Forest model demonstrated strong forecasting capability by accurately capturing sales trends and generating realistic predictions for future periods.

These results highlight the value of Machine Learning for:

* Demand Forecasting
* Inventory Planning
* Promotional Strategy Optimization
* Resource Allocation
* Data-Driven Decision Making

---

## Project Structure

```bash
Sales-Forecasting/
│
├── data/
│   ├── train.csv
│   ├── store.csv
│   ├── test.csv
│   └── sales_forecast_predictions.csv
│
├── images/
│   ├── sales_distribution.png
│   ├── monthly_sales_trend.png
│   ├── promotion_impact.png
│   ├── feature_importance.png
│   └── future_sales_forecast.png
│
├── notebooks/
│   └── sales_forecasting.ipynb
│
├── README.md
├── requirements.txt
```

---

## Author

Talita Niqian Lin Wu

LinkedIn:
https://www.linkedin.com/in/talita-niqian-lin-wu/

GitHub:
https://github.com/TalitaNLinWu