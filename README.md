# Powerlifting Meets Classification

Predicting which federation a powerlifting meet belongs to, using meet data.

## What's inside
powerlifting_classification.ipynb — cleaning, feature engineering (year and month from the meet date), label encoding, scaling, and a comparison of several classifiers with a grid search on Random Forest.

## Dataset
The notebook expects meets.csv in the same folder.

## Evaluation
Models are compared on accuracy and macro F1, since the federations are imbalance

## Results

![Model comparison](./pl-model-comparison.png)

Accuracy per model on the test set. Random Forest came out best.

![Confusion matrix](./pl-confusion-matrix.png)

Confusion matrix for the four federations on the test set.
