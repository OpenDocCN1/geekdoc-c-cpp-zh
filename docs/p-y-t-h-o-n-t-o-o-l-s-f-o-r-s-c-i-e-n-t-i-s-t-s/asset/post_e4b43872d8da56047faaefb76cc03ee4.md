

| | k | train_score_ave | cv_score_ave |
|---|---|---|---|
| 0 | 1 | 1.000000 | 0.984 |
| 1 | 2 | 0.996900 | 0.988 |
| 2 | 3 | 0.989995 | 0.988 |
| 3 | 4 | 1.000000 | 0.996 |
| 4 | 5 | 1.000000 | 0.996 |
| 5 | 6 | 0.999990 | 0.996 |
| 6 | 7 | 0.977995 | 0.996 |
| 7 | 8 | 0.996900 | 0.996 |
| 8 | 9 | 0.997995 | 0.996 |
| 9 | 10 | 0.997995 | 0.996 |

Best k for current training and testing set: 4

Figure 20-30: The first 10 rows in the cv_metrics DataFrame and the cv choice for best k value

To plot the cv results, in a new cell, enter the following and then press SHIFT-ENTER:

```python
# Plot cross-validation results:
sns.set_palette(['black', 'red', 'grey'])
df_melt = cv_metrics_df.melt('k', var_name='cols', value_name='vals')
sns.lineplot(x='k', y='vals', hue='cols', data=df_melt);
```

The first line resets the seaborn color palette that we've been using for a consistent look. The next line prepares the DataFrame for plotting. In seaborn, plotting multiple columns against the same y-axis requires a call to the pandas melt() method. This method returns a new DataFrame reshaped into a long table with one row for each column. To learn about wide-form and long-form data, see https://seaborn.pydata.org/tutorial/data_structure.html.

With the new df_melt DataFrame, you can call seaborn's lineplot() method to get the plot in Figure 20-31. The top curve represents the average training score.

![](img/3b0a354c7b79ca72ad906e36596b24ff_652_0.png)

Figure 20-31: A comparison of the average training scores and cross-validation scores with the k value

If you expect to work extensively with pandas, consider learning its plotting syntax. For example, you can re-create Figure 20-31 with a single line: cv_metrics_df.plot.line(x='k'). The plots are less customizable than with seaborn or Matplotlib, but they’re more than suitable for data exploration. To learn more, visit https://pandas.pydata.org/docs/getting_started/intro_tutorials/04-plotting.html.

A model that is underfit will have both low training and low testing accuracy, whereas an overfit model will have a high training accuracy but a low testing accuracy. On the left side of Figure 20-31, where k = 1, the training set is perfectly accurate because the training data point is compared only to itself. The cv results, however, are less accurate. This indicates slight overfitting, which we would expect with a low value of k.

On the right side of the figure, where k is greater than 20, accuracy falls off for both curves. The model is trying to accommodate too many data points and is becoming underfit.

When k = 4, the cv score reaches its highest average accuracy, and the two curves begin to meet and run parallel to each other. In this case, values of k between 5 and 10 will only add computational burden without increasing the model accuracy.

If you change the random_state or the test_size parameters in the train_test_split() method and rerun the code, you’ll see variations in the choice of best k value. This is because the model starts out with such high accuracy that subtle stochastic effects can have a large relative impact with essentially no absolute impact.

## Optimizing Multiple Hyperparameters Using GridSearchCV

Running cross-validations can take time, so scikit-learn comes with a convenience class called GridSearchCV. It takes a dictionary of parameter names and values, cross-validates them, and reports the outcome. You can find the documentation at https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.GridSearchCV.html.

In a new cell, enter the following and then press SHIFT-ENTER:

```python
from sklearn.model_selection import GridSearchCV

params = {'n_neighbors': np.arange(1, 20),
          'weights': ['uniform', 'distance'],
          'p': [1, 2]}

grid = GridSearchCV(estimator=knn,
               param_grid=params,
               scoring='accuracy',
               verbose=1)

grid_results = grid.fit(X_train, y_train)
print(f"Best parameter values: {grid_results.best_params_}")
```

A dictionary named params holds the hyperparameter ranges. In this example, the k (n_neighbors) range is a NumPy array, and the weights and p parameters use lists.

The GridSearchCV class needs to know the DataFrame you're using (knn), the name of the parameters dictionary (params), what to score on (accuracy), and how much detail you want it to report. By passing it verbose=1, we suppressed most of the extravagant output.

After fitting the model, you can print the best_params_ attribute to see the results (Figure 20-32).

```
Fitting 5 folds for each of 76 candidates, totalling 380 fits
Best parameter values: {'n_neighbors': 4, 'p': 2, 'weights': 'uniform'}
```

Figure 20-32: Results of running GridSearchCV

Next, in a new cell, pass the best parameters identified by the grid search to the KNeighborsClassifier, fit the model, predict against the testing dataset, and evaluate the accuracy. This corresponds to the “retrained model” and “final evaluation” steps shown in Figure 20-29.

```python
knn = KNeighborsClassifier(n_neighbors=4, p=2, weights='uniform')
knn.fit(X_train, y_train)
predictions = knn.predict(X_test)

accuracy = accuracy_score(y_test, predictions)
print(f"Model accuracy = {accuracy}")
```

You should get the output shown in Figure 20-33.

```
KNeighborsClassifier(n_neighbors=4)
Model accuracy = 0.9761904761904762
```

Figure 20-33: Model accuracy after applying the optimized hyperparameters

You might notice that this score is worse than the one we got initially using k=5 (Figure 20-27). That’s because this initial run on a single train-test dataset was equivalent to a lucky roll of dice. The current model built with k=4 has been tested over multiple datasets and should, when used repeatedly, yield the same average accuracy as k=5 (see Figure 20-31) but with better computational efficiency.

Along these lines, we’ve used only 75 percent of the penguins dataset to train the model. How do we know that 80 percent wouldn’t produce better results? To find out, you could use a loop to run multiple combinations of the test_size and random_state parameters of the train_test_split() method and model each.

The need to test many parameter and dataset combinations, along with heavy memory use, renders the k-NN algorithm inappropriate for very large datasets. Otherwise, it has numerous benefits, including being simple to use, easy to understand, fast to train, versatile, and agnostic to assumptions about the underlying data distributions.

## TEST YOUR KNOWLEDGE

- 6. For a big picture overview of a dataset, call the:
  - a. seaborn relplot() method
  - b. pandas radviz() method
  - c. seaborn pairplot() method
  - d. seaborn jointplot() method

- 7. The k-NN algorithm is appropriate for:
  - a. Classification in high-dimensional datasets
  - b. Projects for which computer memory is at a premium
  - c. Classification in a noisy, low-dimensional dataset
  - d. All of the above

- 8. Using a very low k value with the k-NN algorithm can result in:
  - a. Excessive run times
  - b. An underfit model
  - c. An overfit model
  - d. A generalized model

- 9. In machine learning, a hyperparameter is:
  - a. A parameter chosen automatically by the algorithm
  - b. A parameter set at the top level of an algorithm
  - c. An adjustable parameter used to control the learning process
  - d. An overly excitable parameter

- 10. Cross-validation is used to:
  - a. Check the accuracy of a model against an independent test set
  - b. Find the best hyperparameters from an input range of hyperparameters
  - c. Check a dataset for duplicate samples
  - d. Gain insight on model underfitting and overfitting

## Summary

The Palmer penguins project provided a good overview of how pandas, seaborn, and scikit-learn work, how they work together, and what you can accomplish using them. At this point, though, you’ve barely glimpsed the enormity of these packages. To expand your knowledge, I recommend the official library documentation cited in the introduction to this chapter as well as the following books:

- Python for Data Analysis: Data Wrangling with Pandas, NumPy, and IPython, 2nd edition, by Wes McKinney (O’Reilly Media, 2018), is an indispensable guide by the creator of the pandas library.

- Python Data Science Handbook: Essential Tools for Working with Data, by Jake VanderPlas (O’Reilly Media, 2016), is a thorough reference for important Python data science tools, including pandas.

- Hands-on Machine Learning with Scikit-Learn, Keras, & TensorFlow: Concepts, Tools, and Techniques to Build Intelligent Systems, 2nd edition, by Aurélien Géron (O’Reilly Media, 2019), provides practical instruction for machine learning novices.

Although the penguins project covered a lot of ground, it didn’t address one of the most important forms of structured data used by scientists: time series data. In the next and final chapter, we’ll look at methods for incorporating dates and times in your programs and plots.

