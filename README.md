# Bank loan analysis

A 2022 mini project: which customers of a bank are likely to take a personal loan, and what could the bank do about it?

## What it does

The notebook `Bank Loan Availer Analysis Project Final AI Model.ipynb` works on `Bank_Personal_Loan_Modelling.csv` (5,000 customers; age, experience, income, family size, card spending, education, mortgage, whether they took a loan).

1. Cleans the data (for example negative "years of experience" values) and removes extreme mortgage values.
2. Looks at six questions, such as loans against age, income, card use and education, each with a stated guess and whether the data backs it.
3. Trains and compares ten models: logistic regression, Naive Bayes, kNN, decision tree, random forest, bagging, AdaBoost, gradient boosting, XGBoost and a support-vector machine.
4. Picks XGBoost as the best balance of precision and recall, and uses its feature weights to build a simple credit score. Education, income, CD account and card spending matter most.

## Results to know about

Test accuracy sits around 95-97% for most models. Fewer than one customer in ten takes a loan (128 of 1,469 in the test split), so accuracy alone is flattering; the notebook also reports precision, recall and ROC curves. The credit score is a first idea, not a validated scoring model.

## Run it

Open the notebook in Jupyter with pandas, scikit-learn, xgboost, seaborn and scipy installed.

The data file comes from a public practice dataset.
