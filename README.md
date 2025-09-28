# Car Price Prediction using Linear Regression

## Description

This project demonstrates the prediction of car prices using linear regression techniques. It covers the entire data science pipeline including data loading, cleaning, exploratory data analysis (EDA), feature engineering, outlier detection, model preparation, training, evaluation, and comparison of multiple models. The notebook is written in French but uses English for code and comments.

## Project Steps

1. **Import Libraries**: Load necessary Python libraries for data manipulation, visualization, and modeling.
2. **Load and Inspect Dataset**: Read the dataset and perform initial inspections.
3. **Data Cleaning**: Remove unnecessary columns and fix invalid values.
4. **Data Consistency Check**: Verify for missing values, duplicates, and inconsistencies.
5. **Exploratory Data Analysis**: Perform statistical summaries and visualizations.
6. **Feature Engineering**: Encode categorical variables using dummy variables.
7. **Outlier Detection**: Identify and analyze outliers using boxplots and scatter plots.
8. **Model Preparation**: Normalize data and split into train/test sets.
9. **Model Training**: Train linear regression models using statsmodels and sklearn.
10. **Model Evaluation**: Assess models using R², RMSE, residual tests (normality, homoscedasticity), and ANOVA.

## Key Skills Demonstrated

- **Data Cleaning and Preprocessing**: Handling missing values, duplicates, and invalid data entries.
- **Exploratory Data Analysis (EDA)**: Statistical summaries, data visualization (histograms, heatmaps, boxplots, scatter plots), and correlation analysis.
- **Feature Engineering**: Encoding categorical variables using dummy variables, normalization of numerical features.
- **Outlier Detection**: Identifying outliers using boxplots and influence measures (Cook's distance).
- **Statistical Modeling**: Building linear regression models using OLS, handling multicollinearity, and variable selection.
- **Model Evaluation and Diagnostics**: Assessing model performance with R², RMSE, MSE; testing residuals for normality (Shapiro-Wilk test) and homoscedasticity (Breusch-Pagan test).
- **Advanced Techniques**: Box-Cox transformation for handling heteroscedasticity, ANOVA for categorical variable analysis.
- **Python Programming**: Proficiency in libraries such as pandas, numpy, matplotlib, seaborn, scikit-learn, and statsmodels.

## Importance of the Project

This project illustrates the end-to-end process of developing a predictive model for car prices, highlighting the critical role of data preprocessing and statistical validation in machine learning. Accurate price prediction models can inform business decisions in automotive industries, such as pricing strategies, market analysis, and inventory management. It also demonstrates the application of regression analysis in real-world scenarios, emphasizing the need for model assumptions verification to ensure reliable and unbiased predictions.

## Dependencies

The following Python libraries are required:

- pandas
- numpy
- matplotlib
- seaborn
- scipy
- statsmodels
- scikit-learn

## How to Run

1. Ensure Python 3.x is installed on your system.
2. Install the required dependencies using pip:
   ```
   pip install pandas numpy matplotlib seaborn scipy statsmodels scikit-learn
   ```
3. Download or ensure the dataset `CarPrice_Assignment.csv` is in the project directory.
4. Open `Car_price_prediction.ipynb` in Jupyter Notebook or Jupyter Lab.
5. Execute the cells in order to reproduce the analysis and models.

## Results

The project builds and compares four models:
- Model 1: Initial OLS with all features.
- Model 2: OLS with significant variables only.
- Model 3: OLS with Box-Cox transformation.
- Model 4: OLS with encoded categorical variables.

Model comparison is based on R², AIC, and RMSE. The best model is selected accordingly.

