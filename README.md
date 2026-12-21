# Megaline plan recommender

A machine learning classification project for Megaline, a telecom operator. The model looks at a subscriber's monthly use of calls, minutes, texts and data and recommends one of two plans, Smart or Ultra.

## The question

Can a model recommend the right plan from monthly behavior with an accuracy of at least 0.75 on new data?

## Data

The data comes from the TripleTen Data Scientist course and isn't included in this repository. The notebook reads it from `/datasets/users_behavior.csv`, the path used on the course platform: 3,214 user-months of subscribers who already switched to the new plans, with four usage features and the plan (`is_ultra`).

## Approach

- Checked the data (no cleaning needed) and the class balance: about 69% Smart and 31% Ultra.
- Split the data 60/20/20 into training, validation and test sets, and checked that each set has about the same share of Ultra (close to 0.31).
- Compared a decision tree, a random forest and logistic regression on the validation set over a range of depths and numbers of trees, and picked the model by one rule stated before the results: the highest validation accuracy.
- Retrained the chosen model with the same settings on the training and validation sets together and checked it once on the test set.
- Compared it with simple baselines.

## Key results

- On the validation set, the random forest did best (accuracy 0.802 with `max_depth=13` and 90 trees), ahead of the best decision tree (0.774) and logistic regression (0.700).
- **Test set accuracy: 0.795**, above the 0.75 target.
- Always recommending Smart would score 0.695 on the same test set, so the model beats that baseline by about 10 percentage points.
- Accuracy doesn't show how well the model finds the smaller Ultra group, so checking recall would be a useful next step.

## Tools

Python, pandas, scikit-learn, Jupyter Notebook

## Files

```
README.md
megaline-plan-recommender.ipynb   the notebook, with its outputs
```
