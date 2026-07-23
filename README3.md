# Salary Prediction using Polynomial Regression (Assignment 3)

## Objective
To build a Polynomial Regression model capable of predicting employee salaries based on their position level, accommodating the non-linear nature of the dataset.

## Dataset Link
[Position Salaries (Kaggle)](https://www.kaggle.com/datasets/akram24/position-salaries)

## Libraries Used
- **Pandas**: Data handling
- **NumPy**: Array processing
- **Matplotlib**: Generating plots
- **Scikit-Learn**: Machine learning operations (model, metrics, preprocessing)

## Methodology
1. **Understanding & Preprocessing**: Imported data, checked summary statistics, and verified no missing values. The data was split into training (80%) and test (20%) sets.
2. **Model Construction**: Transformed the 'Level' feature into polynomial degrees (3). Then applied standard linear regression to find the best fit.
3. **Assessment**: The model was evaluated on MAE, MSE, and R2. Finally, the polynomial regression curve was visualized over the original data.

## Results
The curve matched the data remarkably well, adapting to the sharp rise in salary for the highest position levels. The R-squared value demonstrated a reliable fit.

## Conclusion
Through this analysis, we applied polynomial regression to predict salaries based on job levels. The **key findings** highlight that salary progression in this dataset is highly non-linear. 

The primary **difference between Linear Regression and Polynomial Regression** is that linear regression constructs a simple linear boundary (a straight line), whereas polynomial regression maps input features to a higher-degree space, creating a curved fit.

**One key advantage of Polynomial Regression for this dataset** is its flexibility. It effortlessly fits the rapid spike in salary for higher position levels.
