# steps in machine learning

* problem framing
* collecitng / clenaing data
* splitting into training/test data
* preparing data ( feature engineering )
* training model
* validating model
* deploy or re-iteratre

# terms

* residual = (actual - predcted)  .. postive is under-prediction, negative residual is over-prediction

# linear regression

* scaling is optoinal in OLS (ordinary linear regression)  even if there are multiple features
* regularization is the process of bring co-efficients down so that we dont have overfitting

# lasso(l1) and ridge(l2)

# classification


Actual  0   1  <- Predicted
 |   0  TN  FP
 v   1  FN  TP

* False positive - type1 error
* False negative - type2 error
* TP / (TP + FP) = precision score .. remember PP - prcecision divies by predicted positives
* FN / (TP + FN) = recall score       remember    - recall     divies by actual    positives
