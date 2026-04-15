# Car-Price-Prediction-using-Python

# 📌 Project Overview
- Using Python to analyze the attributes in the Car dataset.
- Statistical tests such as T-test, ANOVA, and Pearson correlation were used as an initial step for feature selection to identify variables with potential relationships with the target. Finally, build a car price prediction model by using Linear Regression model.

# 📊 Dataset & Library:
- Dataset: Car Prices Dataset
- Library:
    - Pandas
    - Numpy
    - Matplotlib
    - Seaborn
    - Scikit-Learn
    - Scipy

# 🛠 Statistical Analysis
- T-test was used to compare mean prices between two groups (e.g., fuel type)
- ANOVA was applied to categorical variables with multiple groups (e.g., car body)
- Pearson Correlation was used for numerical variables

# 🔄 Workflow
- Using pandas librabry to read the data.
- Understanding each attribute provided in the dataset.
- Finding the relationship between car brand and name, detect and correct data errors.
- Considering the data types of the attributes and convert them to the correct types.
- Conducting an analysis of the relationship between each attribute and price using frequency graphs, and hypothesis.
- Analyzing the factors that influence prices.
- Drawing a heatmap showing the correlation between the quantitative variables (consider which variables are strongly correlated with each other, and only include one of those variables in the model).
- Encoding to create dummy variables from the initial category variables (nominal scales)
- Building a linear regression model using the sklearn library, and use feature selection to choose the best attributes.
- Building a linear regression model on the variables selected by the feature selection method.
- Using other libraries to build the model, such as statsAPI.OLS.
- Evaluating the quality of the two models based on parameters such as R_square and the mean squared errors.

# 📈 Model Evaluation
Model performance was evaluated using standard regression metrics:
- Mean Squared Error (MSE)
- R-squared (R²) and Adjusted R-squared

# 💡 Business Insights:
From a business perspective, these findings highlight that vehicle pricing is primarily driven by performance specifications and market positioning, which can support pricing strategies and product segmentation.
