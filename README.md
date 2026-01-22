# PythonJupyter
This repository contains a comprehensive data science project focused on predicting customer attrition for PowerCo, a major utility provider. The project addresses a critical business hypothesis: Is price sensitivity the primary driver of customer churn? By analyzing a dataset of over 14,000 customers, I performed end-to-end analytics, from raw data exploration to building a high-performance machine learning model.

Technical Workflow
1. Exploratory Data Analysis (EDA)
In the initial phase (documented in BCG.ipynb), I conducted a deep dive into customer behavior.

Data Cleaning: Handled missing values and outliers in consumption data using Log-transformation to normalize skewed distributions.

Visualization: Utilized Seaborn and Matplotlib to create stacked histograms and correlation heatmaps.

Insight: Preliminary EDA revealed a highly imbalanced dataset (9.7% churn rate) and suggested that while price is a factor, customer tenure and annual consumption (cons_12m) are stronger predictors of churn.

2. Feature Engineering & Modeling
Using the insights from EDA, I transitioned to predictive modeling (documented in Task 4 - Modeling):

Model Selection: Implemented a Random Forest Classifier, an ensemble method chosen for its ability to handle non-linear relationships and provide feature importance rankings.

Imbalance Handling: Utilized the class_weight='balanced' parameter and threshold tuning to address the 90/10 data split.

3. Performance Evaluation
Instead of relying on simple accuracy, I evaluated the model using metrics that drive business value:

Precision & Recall: Focused on maximizing Recall to ensure at-risk customers are not missed.

Threshold Tuning: By adjusting the classification threshold to 0.2, I increased the model's ability to capture churners by 27%, providing a more proactive tool for retention teams.

Key Conclusions
The analysis concludes that Price Sensitivity has a moderate impact, but the length of the customer relationship and energy consumption patterns are the most significant indicators of churn. This project demonstrates my ability to translate a business problem into a technical solution using Python (Pandas, Scikit-learn) and Power BI.
