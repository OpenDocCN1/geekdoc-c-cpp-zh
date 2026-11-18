+   - RMB-loss: The values are positive. As with any type of loss, the closer the value to 0—the better.

# Clustering metrics

The accuracy of a clustering model can be assessed by looking at the following metrics:

+   - Average distance: The closer the value is to 0—the better the model. A value closer to 0 correlates with more clustered data.
+   - Davies Bouldin index: The closer the value is to 0—the better. More dispersed data will result in a better score.
+   - Normalized mutual information: The value is between 0 and 1. The closer the value is to 1—the better.

# Anomaly detection metrics

When we are interested in evaluating the performance of our anomaly detection algorithm, here are the metrics we should be looking at:

+   - Area Under ROC Curve: The value ranges from 0 to 1. The closer the value is to 1—the better. However, values lower than 0.5 means that the model is useless.
+   - Detection Rate at false positive count: The value ranges from 0 to 1. The closer the value is to 1—the better. This means that there are fewer false positives being detected.

# Ranking metrics

Ranking ML models can be evaluated by looking at the following metrics:

+   - Discounted Cumulative gains: The numeric value is unbounded. The higher the value - the better.
+   - Normalized Discounted cumulative gains: The numeric value can range from 0 to 1. The closer the value is to 1—the better.

This summarizes the main metrics for each model type. So far, we have used a combination of CLI and code to build our model. But if you are a Windows user, you can build your ML.NET models in a low-code fashion by using GUI. This is what we will have a look at next.