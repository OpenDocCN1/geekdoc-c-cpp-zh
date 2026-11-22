The GridSearchCV class needs to know the DataFrame you're using (knn), the name of the parameters dictionary (params), what to score on (accuracy), and how much detail you want it to report. By passing it verbose=1, we suppressed most of the extravagant output.

After fitting the model, you can print the best_params_ attribute to see the results (Figure 20-32).

```
Fitting 5 folds for each of 76 candidates, totalling 380 fits
Best parameter values: {'n_neighbors': 4, 'p': 2, 'weights': 'uniform'}
```

Figure 20-32: Results of running GridSearchCV

Next, in a new cell, pass the best parameters identified by the grid search to the KNeighborsClassifier, fit the model, predict against the testing dataset, and evaluate the accuracy. This corresponds to the “retrained model” and “final evaluation” steps shown in Figure 20-29.

```
knn = KNeighborsClassifier(n_neighbors=4, p=2, weights='uniform')
knn.fit(X_train, y_train)
predictions=knn.predict(X_test)

accuracy = accuracy_score(y_test, predictions)
print("Model accuracy = (accuracy)")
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