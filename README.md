# Maternal Health Risk Classification

A team project for the Machine Learning course (AI3201). We used
Python and scikit-learn to classify maternal health records into
three risk levels: low, mid, and high.

## Approach

We compared Decision Tree, Random Forest, and Logistic Regression.
We used stratified group cross-validation to keep duplicate records
in the same group and reduce data leakage.

## Results

Decision Tree achieved the highest test accuracy (61.54%) and
macro F1-score (61.45%). Random Forest identified the most high-risk
cases, while mid-risk cases were the hardest to classify overall.

## My Contribution

- Documented the experimental setup, including data splitting, 
  cross-validation, and evaluation metrics.
- Contributed to the Python code used to train and evaluate the models.
- Explained model performance using accuracy, macro-averaged metrics,
  and confusion matrices.

## Dataset

[Maternal Health Risk](https://doi.org/10.24432/C5DP5D) by Marzia Ahmed
(2020), UCI Machine Learning Repository.
Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
