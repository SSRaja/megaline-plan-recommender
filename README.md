# Megaline plan recommender

A first machine learning project: a classifier that looks at a subscriber's monthly calls, minutes, texts and data and says which of two mobile plans, Smart or Ultra, goes with that usage.

It is the Sprint 7 project (Introduction to Machine Learning) of TripleTen's Data Scientist program. The brief and the data come from the course, and Megaline is the course's scenario. The task was an accuracy of at least 0.75 on a held-out test set.

**Notebook:** [megaline-plan-recommender.ipynb](megaline-plan-recommender.ipynb)

## Results

- **Test accuracy 0.795**, from a random forest (`max_depth=13`, 90 trees). Always answering Smart would score 0.695 on the same test set, so the model is about 10 points better than the simplest baseline.
- On the validation set the forest (0.802) beat the best decision tree (0.774) and logistic regression (0.700).
- The accuracy comes mostly from the larger Smart group: the model gets 90.8% of Smart rows right but recognizes only 53.6% of Ultra rows. When it answers Ultra, it is right 71.9% of the time.

## What the model does and doesn't do

The brief calls this a recommender. The target, though, is the plan each subscriber already has, so the model learns which plan goes with which usage. That only amounts to a recommendation if subscribers have already chosen well. A Smart subscriber who goes over the allowances every month might be better off on Ultra, and the model would be marked wrong for saying so.

A real recommendation needs a definition of the right plan, for example the cheaper one for the subscriber's usage. That takes the plans' prices and allowances, which aren't in this dataset.

## Approach

- Checked the data (no cleaning needed) and the class balance: about 69% Smart and 31% Ultra.
- Split 60/20/20 into training, validation and test sets and checked that each has about the same share of Ultra.
- Compared a decision tree, a random forest and logistic regression on the validation set, and picked the model by a rule stated before the results: highest validation accuracy.
- Retrained the chosen model on the training and validation sets together and tested it once.

## What was added after the course project

Section 7: the point above about what the model predicts, the confusion matrix with precision and recall, and a look at the logistic regression with standardized features (0.726, no better than without). Everything else is the project as submitted.

## Limits

- The split is not stratified. The Ultra share happens to be about the same in each set.
- The data has no subscriber ids, so the same subscriber can appear in several rows and in both the training and test sets, which would make the test accuracy look a little better than it is.
- One result doesn't reproduce exactly: the logistic regression scored 0.700 on the course platform and scores 0.729 in a local run of the same code. The tree and forest results are identical in both. The notebook keeps the platform's output and says so.

## Data

`users_behavior.csv`: 3,214 rows, one per subscriber per month, with `calls`, `minutes`, `messages`, `mb_used` and the target `is_ultra`. The file comes from the TripleTen course and isn't included in this repository.

## Run it

The notebook looks for the data in `/datasets` (the course platform), then in a `data/` folder next to the notebook. Setting the `DATA_DIR` environment variable overrides both.

```
python3.9 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt jupyter
jupyter notebook megaline-plan-recommender.ipynb
```

`requirements.txt` pins the versions the notebook was last run with, on Python 3.9.

## Tools

Python, pandas, scikit-learn, Jupyter
