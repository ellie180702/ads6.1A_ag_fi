# ads6.1A_ag_fi
Fist Year Assignment of Data Science and Python

# Meetings
- 12/05/2026 - Go through the assignment gradually and document your learning curve. The initial challenges are easy (url, adding a new column), then the EDA and hypothesis testing is similar to what we did in class. For t-test this is like the equivalent of chi-square for numerical. The meat of the assignment is the data splitting and regression.
- 19/05/2026 - Be aware that the dataset might be imbalanced across the wine type for the different qualities. Therefore something to take into consideration during the t-test. Also when doing the boxplots do consider stratifying across the different qualities of wine. You are free to deviate from the script as long as you document everything.
- 26/05/2026 - On the topic of rigor, specifically stratification in boxplots, it is entirely up to you. Just because you are investigating it does not mean you will find a pattern, yet the more you investigate the stronger your argument. Evaluate what time is left and what duties you have. The idea of T-Test is to check if there is a difference in the mean across different groups. There are different approaches to this, yet be mindful of the representation bias in wine color (white is overly represented than red), furthermore the bias in representation of wine quality across wine color, a specific color might represent higher quality wine more than the other.In regression there are two types to consider, simple linear regression where you use on predictor, and multiple linear regression where you use multiple predictors. Start with all predictors against the target (quality), then check the statistics summary of the model. Reject the model if the p-value (Prob F-Statistic) is lower than 0.05. Then check the p-value of the predictors, drop any if their p-value is higher than 0.05. Having multiple models you need to compare, check the F-Statistic and retain the model with the higher F-statistic value. Then if the model has 1 predictor (simple linear regression) check the r-squared value, otherwise check the adjusted r-squared value. These values explain the variability in your data.

# References 
Combing the 2 datasets into 1
    - https://stackoverflow.com/questions/70069614/pandas-add-additional-column-to-an-existing-csv-file
    - https://www.geeksforgeeks.org/python/pandas-concat-function-in-python/

Saving to JSON
    - https://www.geeksforgeeks.org/python/exporting-pandas-dataframe-to-json-file/

T-Tests: 
https://www.investopedia.com/terms/t/t-test.asp#toc-types-of-t-tests

Random sampling: 
https://www.geeksforgeeks.org/python/python-pandas-dataframe-sample/

Data splitting: 
https://www.geeksforgeeks.org/machine-learning/how-to-split-a-dataset-into-train-and-test-sets-using-python/
https://www.geeksforgeeks.org/python/how-to-split-the-dataset-with-scikit-learns-train_test_split-function/

Linear Regression:
https://www.w3schools.com/Python/python_ml_linear_regression.asp

Multiple regression:
https://www.w3schools.com/Python/python_ml_multiple_regression.asp

OLS(Ordinary least squares) models:
https://www.geeksforgeeks.org/machine-learning/ordinary-least-squares-ols/

RMSE: 
https://www.geeksforgeeks.org/machine-learning/calculating-rmse-using-scikit-learn/

Linear Algebra:
https://www.geeksforgeeks.org/numpy/numpy-linear-algebra/