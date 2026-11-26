decision trees to build predictive models.

The following figure illustrates a simple decision tree model on data that is collected in a city park regarding whether people purchase ice cream. The response variable is binary: 1 for the people who bought ice cream and 0 for the people who didn't buy ice cream. There are three predictors in this example: Sunny and Hot?, Have Extra Money?, and Crave Ice Cream?. In this example, all of these predictors are binary, with values YES and NO. In the example, the chance is 80% that people who have extra money on a sunny and hot day will buy ice cream.

![](bbox=[0.09, 0.3, 0.94, 0.75])

A typical decision tree model for a categorical variable contains three steps:

+   1. Grow a decision tree as deep as possible based on a splitting criterion and the training data.
+   2. Prune back some nodes on the decision tree based on an error function on the validation data.
+   3. For each leaf, the probability of a response outcome is estimated