# Carbon Monoxide Prediction Using Machine Learning

An academic machine learning project exploring the prediction of CO sensor readings using Linear Regression and Decision Tree Regression.

## About the Project

This project was developed as part of the Introduction to Artificial Intelligence course during the fourth semester.

The project explores environmental gas sensor data to predict `COValue` using two regression algorithms: Linear Regression and Decision Tree Regression.

The experiments include exploratory data analysis, feature selection, model development, hyperparameter tuning, and model evaluation.

## Project Objectives

- Explore and understand environmental gas sensor data.
- Analyze relationships between sensor features.
- Investigate the effect of different feature combinations.
- Implement Linear Regression and Decision Tree Regression.
- Evaluate model performance using regression metrics.

## Dataset

Dataset: Single Elder Home Monitoring: Gas and Position.

- Total observations: 416,153
- Number of columns: 10
- Target variable: `COValue`
- Observation period: November 2019 – February 2020

## Methods

1. Exploratory Data Analysis (EDA)
2. Data Quality Analysis
3. Correlation and Multicollinearity Analysis
4. Feature Combination Experiments
5. Linear Regression
6. Decision Tree Regression
7. Hyperparameter Tuning
8. Model Evaluation

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Statsmodels
- Jupyter Notebook

## Experimental Results

The selected configurations from the experiments produced the following testing results:

| Model | Selected Features | Testing RMSE | Testing R² |
|---|---|---:|---:|
| Linear Regression | Base + MOX3 | 28.2595 | -0.5688 |
| Decision Tree | All Features | 16.7667 | 0.4478 |

The selected Decision Tree configuration achieved a lower RMSE on the testing dataset in this experiment.

The two selected configurations use different feature combinations. Therefore, this result represents a comparison of the selected configurations rather than an isolated comparison of the algorithms.

## How to Run

1. Clone this repository.
2. Install the required dependencies:

```bash
pip install -r requirements.txt
```

3. Open the Jupyter Notebook in the `Notebooks/` folder.
4. Select the appropriate Python kernel.
5. Run the notebook cells in order.

Make sure the dataset files are available in the expected directory structure before running the notebook.

## Limitations

- Model performance depends on the selected sensor features and dataset characteristics.
- Evaluation uses a chronological train-validation-test split.
- The selected configurations have different feature combinations.
- Results have not been established for other sensor devices or environmental conditions.

## Learning Outcomes

Through this project, I gained practical experience in:

- Exploratory Data Analysis.
- Data preprocessing and feature analysis.
- Regression modeling.
- Hyperparameter tuning.
- Model evaluation and interpretation.

## Academic Background

Developed as part of the Introduction to Artificial Intelligence course, 4th semester