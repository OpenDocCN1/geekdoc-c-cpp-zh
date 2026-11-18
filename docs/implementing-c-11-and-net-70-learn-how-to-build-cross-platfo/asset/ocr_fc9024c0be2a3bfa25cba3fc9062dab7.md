+   * Macro-accuracy: The value ranges from 0 to 1. The closer the value is to 1—the better.

+   * Log-Loss: The value ranges from 1 to 0. The closer the value is to 0—the better.

# ## Log-Loss reduction

The value can range from negative infinity to 1. A value of less than 0 indicates that the model performs worse than a random guess. The closer the value to 1—the better.

# ## Image classification

Image classification has the following metrics:

+   * Log-Loss: The value ranges from 1 to 0. The closer the value is to 0 - the better.

+   * Per-class Log Loss: A range of log-loss values is calculated per each image category. This helps us to determine how good the model is at identifying specific image types.

# ## Forecasting

Forecasting has the following metrics:

+   * Mean Absolute Error: The number represents the average difference between the actual and the forecasted value. The lower the number—the better.

+   * Root Mean Squared Error: It is similar to Mean Absolute Error but is based on a square root of the squared difference between the predicted and the actual values. This metric helps to identify large individual errors, as having a large number squared will produce a large average number.

# ## Regression and recommendation

These tasks have the same set of metrics, which we will have a look at now:

+   * R-Squared: The value ranges from 0 to 1. The closer the value to 1—the better. However, the value of 1 may indicate an overfitted model. And a value of 0.5 is usually acceptable.

+   * Absolute-loss: The values are positive. The closer the value to 0—the better.

+   * Squared-loss: The values are positive. The closer the value to 0—the better. However, a relatively large value does not necessarily indicate a problem.