The usages of this algorithm include anything that requires to determine if a given record belongs in a given category. For example, we may use it to determine which age group a particular person belongs to based on their interests, income, job title, and home ownership status. As multiclass classification is conceptually similar to binary classification, it belongs in the supervised learning category.

A multiclass classification model can also be created by executing the mlnet classification command.

The algorithms supported by this task are as follows:

+   LightGbmMulticlassTrainer
+   SdcaMaximumEntropyMulticlassTrainer
+   SdcaNonCalibratedMulticlassTrainer
+   LbfgsMaximumEntropyMulticlassTrainer
+   NaiveBayesMulticlassTrainer
+   OneVersusAllTrainer
+   PairwiseCouplingTrainer

# Regression

Regression is an attempt to predict how a particular feature will change based on the changes in related features. When we use a regression algorithm to train our model, we try to make it come up with a mathematical function that will produce a reasonably accurate result when the values of the features change.

Regression can be used to predict how house prices will change in the future based on house attributes and historic market data. It can also be used to predict changes in stock prices. Regression is a type of supervised learning.

A regression model can be created by executing the following command:

```
mlnet regression
```

The supported arguments are as follows:

+   --dataset <dataset> (REQUIRED)
+   File path to single dataset or training dataset for train/test approaches.
+   --label-col <label-col> (REQUIRED) Name or zero-based index of label (target) column to predict.
+   --cache <Auto|Off|On>
+   Specify [On|Off|Auto] for cache to be turned on, off, or auto-determined (default). [default: Auto]