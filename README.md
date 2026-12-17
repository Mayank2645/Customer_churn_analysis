# Customer Churn Analysis & Retention Risk Prediction

An end-to-end Python project analyzing the public **IBM Telco Customer Churn dataset (7,043 records)** to identify attrition drivers and predict customer churn risk using **Pandas**, **Matplotlib**, and **Scikit-Learn**.

## Files Included
- `Customer_churn_analysis.ipynb` — Google Colab notebook with data loading, cleaning, EDA, visualization, and Logistic Regression modeling.
- `churn_chart.png` — Bar chart comparing churn rates across contract types.

## Key Steps
1. **Data Loading & Cleaning:** Loaded the 7,043-row CSV via Pandas, converted `TotalCharges` from text to numeric (`errors="coerce"`), filled the 11 missing values with the median, and encoded `Churn` and `Contract` into numbers.
2. **Retention Analysis:** Used `groupby()` to compare churn rates across contract plans (`Month-to-month`: 42.71%, `One year`: 11.27%, `Two year`: 2.83%).
3. **Visualization:** Exported `churn_chart.png` illustrating higher attrition among month-to-month customers.
4. **Churn Risk Modeling:** Trained a baseline `LogisticRegression` model (`80/20` train-test split, **80.41% test accuracy**) and generated individual churn probability scores (`churn_risk_pct`) to prioritize high-risk customers.

## Key Takeaway
Month-to-month contracts show the highest churn rate, while one-year and two-year contracts retain customers far better. Targeting high-risk, low-tenure users with annual-plan discounts is the most direct retention lever.

![Churn Chart](churn_chart.png)
