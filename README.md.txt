🧠 Task 3: Linear Regression

🎯 Objective
Implement and understand both simple and multiple Linear Regression models to predict house prices using numerical and categorical features.

🧰 Tools Used
- Python  
- Pandas  
- NumPy  
- Scikit-learn  
- Matplotlib  
- Seaborn  
 

⚙️ Steps Performed

1. Data Loading  
Uploaded dataset using Google Colab (`files.upload()`).

2. Preprocessing  
- Dropped missing values  
- Encoded binary categorical columns (yes/no → 1/0)  
- Applied one-hot encoding to `furnishingstatus`  
- Selected relevant numerical and categorical features  

 3. Train–Test Split  
Split data into training and testing sets using an 80–20 ratio.

 4. Model Training  
Trained a Linear Regression model using `sklearn.linear_model.LinearRegression`.

 5. Predictions  
Generated predictions on the test set.

 6. Evaluation Metrics  
Evaluated model using:  
- MAE (Mean Absolute Error)  
- MSE (Mean Squared Error)  
- RMSE (Root Mean Square Error)  
- R² Score  

 7. Model Interpretation  
Extracted:  
- Intercept  
- Feature coefficients  
to understand the impact of each variable on house prices.

 8. Visualization  
(Optional)  
Plotted a simple regression line for Area vs Price.

📝 Key Insights
- Larger area, more bedrooms, and additional facilities significantly increase house price.  
- Encoded categorical features provided meaningful contributions to the model.  
- R² score indicates how well the model fits the dataset.

 ✅ Output
A trained Linear Regression model capable of predicting house prices, along with evaluation metrics and coefficient interpretation.
