## **REAL ESTATE PRICE PREDICTION MODEL USING MACHINE LEARNING**





PROJECT OVERVIEW



\- Predicting house prices is a classic regression problem in machine learning, combining numerical, categorical, and textual data.



\- The project explores data cleaning, feature engineering, and model selection to achieve high predictive accuracy.



\- Emphasis is placed on model interpretability, performance, and reproducibility.







DATASET



\- Source: Kaggle – https://www.kaggle.com/c/house-prices-advanced-regression-techniques



\- The dataset contains features describing different aspects of residential homes, including:



  --> Lot size, year built, total rooms, basement area, garage features, neighborhood info, and more.



\- The dataset is divided into training and testing sets.







KEY STEPS



1\. Exploratory Data Analysis (EDA)



   - Identify missing values, outliers, and feature distributions.



   - Visualizations such as histograms, boxplots, and correlation heatmaps.





2\. Data Preprocessing



   - Handle missing values using imputation strategies.



   - Encode categorical variables with one-hot encoding.



   - Normalize numerical features to improve model performance.





3\. Model Selection \& Training



   - Experimented with multiple regression algorithms:



     --> Linear Regression, Decision Tree, Random Forest, Gradient Boosting, XGBoost, SVR, MLPRegressor.



   - Gradient Boosting Regressor was selected for its superior performance.





4\. Evaluation \& Prediction



   - Evaluate models using cross-validation and R-squared scores.



   - Generate predictions for the test dataset and save results in CSV format.







PERFORMANCE



\- Model Type: Gradient Boosting Regressor



\- Evaluation Metric: R² (R-squared)


\- Achieved Score: ~87%






LIBRARIES \& TOOLS



\- Python 3.x

- NumPy, Pandas



\- Matplotlib, Seaborn



\- Scikit-learn, XGBoost







FUTURE ENHANCEMENTS



\- Explore deep learning regression models for potentially higher accuracy.


- Add automated hyperparameter tuning for optimal model selection.



\- Deploy the trained model as a REST API for real-time predictions.







PROJECT INSIGHTS



\- Key features affecting house prices include location, year built, total area, and quality of construction.


- Gradient Boosting demonstrates robustness in handling heterogeneous features with moderate missing data.



