# OIBSIP_dataanalytics_03
Task 3: House Price Prediction using Linear Regression
Internship

Oasis Infobyte – Data Science Internship (Virtual)

Project Goal

The objective of this project was to develop a predictive model that accurately estimates house prices using Linear Regression.
The focus was on building a fully interpretable model through a complete Machine Learning pipeline — from data preparation and feature engineering to model validation and performance analysis.
This project provides valuable insights for real estate pricing strategies and investment decisions.

Dataset

The project utilized the Housing.csv dataset, which includes attributes related to residential properties such as area, number of bedrooms, bathrooms, stories, parking availability, and price.
These variables were analyzed to identify the strongest predictors of property value.

Key Steps & Methodology

Data Cleaning & Preparation:

Performed outlier treatment on key continuous variables like Price and Area.

Handled missing values and standardized categorical data for consistency.

Feature Engineering:

Converted binary categorical variables (e.g., mainroad, airconditioning) using Binary Mapping (0/1).

Applied One-Hot Encoding for multi-level categorical features (furnishingstatus).

Scaled all numerical features using MinMax Scaling to normalize the data range.

Feature Optimization:

Split the data into Training (70%) and Testing (30%) sets.

Implemented Recursive Feature Elimination (RFE) to identify the top 6 most influential predictors.

Model Building & Validation:

Built the Linear Regression model using statsmodels and sklearn.

Checked for multicollinearity using the Variance Inflation Factor (VIF).

Conducted Residual Analysis to confirm model assumptions and accuracy.

Actionable Insights:

Key price drivers identified: Area, Bathrooms, Stories, Air Conditioning, Parking, and Preferred Area.

Derived an interpretable regression equation showcasing the relationship between these variables and price.

Performance Evaluation:

The model achieved a competitive R² score, confirming strong predictive performance and reliability.

Tools and Libraries

Python

Pandas & NumPy: Data handling and processing.

Matplotlib & Seaborn: Data visualization and correlation plots.

Scikit-learn (sklearn): Linear Regression, train_test_split, RFE, MinMaxScaler, r2_score.

Statsmodels: Model interpretation, P-values, VIF, and statistical validation.

Actionable Conclusions & Model Outcome

The final model offers accurate price estimation based on key real estate factors.

Enables data-driven decisions for investors and developers.

Provides a statistically interpretable equation useful for understanding property valuation trends.

File Structure

house_price_prediction_linear_regression.py – Main Python script with full ML pipeline.

Housing.csv – Dataset used for model training and validation.

README.md – Documentation file (this file).
