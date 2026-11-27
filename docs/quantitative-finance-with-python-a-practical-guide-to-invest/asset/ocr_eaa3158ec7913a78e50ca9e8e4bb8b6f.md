be noted, however, that some research has shown that classification techniques may be more effective than trying to estimate a continuous return variable. Estimation error and a low signal to noise ratio of the continuous return estimates are potential reasons this approach might be more effective. In the next example, we construct a simple example using classification in the context of forecasting the sign of an equity return, using SVM.

# ## 21.4.8 Classification in Practice: Using Classification Techniques in an Alpha Signal

In this example, we leverage the corresponding coding sample in the supplementary repository to show a naive approach for predicting SPY returns in a classification framework. To do this, we take the previous daily return as the only feature in order to predict the sign of the next day’s return, via SVM. We then check the model performance on both the training set and an out-of-sample test period using built-in functions in sklearn. In the following chart, we show the probability of a positive return over time:

![](bbox=[0.28, 0.405, 0.72, 0.615])

Unsurprisingly, in our naive model it is difficult to discern positive from negative returns and the result is positive return probability slightly greater than 50% in most time periods. The reader is encouraged to try to extend this simplified model with a more realistic feature set to try to improve the robustness of the predictions.

# ## 21.5 FEATURE IMPORTANCE & INTERPRETABILITY

# ### 21.5.1 Feature Importance & Interpretability

As mentioned earlier in the chapter, one of the main challenges associated with machine learning techniques, especially in a financial context, is the difficulty in interpreting the model. The need to truly understand the underlying workings of a model of course varies in different settings. In a high frequency trading algorithm, or a technique to understand alternative data, we may not require full knowledge of the model dynamics. In other situations, practitioners may be uncomfortable with