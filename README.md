# Credit Card Fraud Detection Using Machine Learning
This project explores the use of machine learning to classify credit card
transactions as genuine or fraudulent.

## Dataset
The project uses the public Credit Card Fraud Detection dataset from Kaggle:
https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud
The dataset is not included in this repository because of its size.
It does not contain PNB customer transaction data.

## Tools used
- Python
- Jupyter Notebook
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn

## Models
- Majority-class baseline
- Logistic Regression
- Random Forest

## Results
Random Forest was selected using validation results. At a decision
threshold of 0.20, it detected 73 of 95 fraud cases in the test set.
- Fraud precision: 87.95%
- Fraud recall: 76.84%
- Fraud F1-score: 82.02%
- Average precision: 0.7826
These results apply to this public historical dataset and the
experimental split used in the notebook.

## How to run
1. Download the dataset from the Kaggle link above.
2. Extract `creditcard.csv` and place it in the same folder as the notebook.
3. Install the required Python libraries.
4. Open the notebook in Jupyter and run the cells in order.
