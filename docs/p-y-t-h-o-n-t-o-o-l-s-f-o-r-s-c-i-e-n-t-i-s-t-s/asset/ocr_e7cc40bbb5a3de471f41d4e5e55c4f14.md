The heatmap confirms and quantifies correlations that we noted in the pairplot (Figure 20-16). Flipper length and body mass are the most closely correlated, followed by flipper length and bill length.

For more on the .corr() method and seaborn heatmap, visit https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.corr.html and https://seaborn.pydata.org/generated/seaborn.heatmap.html.

+   **TEST YOUR KNOWLEDGE**
+   
+   1. Which of the following are advantages of pandas series or DataFrames over NumPy arrays?
+      a. Ability to use heterogeneous data types
+      b. Ability to use either numbers or labels as indexes
+      c. Ability to load Python dictionaries
+      d. Ease of use with tabular data
+   
+   2. True or False: Reindexing is required after renaming columns in a DataFrame.
+   
+   3. Convert the following dictionary into a DataFrame and rename the last column to 'whales':
+      animals = {'canines': ['husky', 'poodle', 'bulldog'],
+      'felines': ['Siamese', 'Persian', 'Maine Coon'],
+      'cetaceans': ['humpback', 'sperm', 'right']}
+   
+   4. Display the first row of the animals DataFrame from the previous question.
+   
+   5. Flip the rows and columns in the animals DataFrame (hint: look up the pan-
+   das transpose() method).

# Predicting Penguin Species Using k-Nearest Neighbors

The goal of this project is to develop a model that classifies penguins based on the Palmer Archipelago dataset. Our data exploration has revealed that four morphological features (bill length and depth, flipper length, and body mass) form separate but overlapping clusters in numerous plots. This implies that a machine learning classification algorithm should be able to handle the problem.

It's always best to start simple, and if you do a little research, you'll find that k-Nearest Neighbors (k-NN) is one of the most basic, beginner-friendly, yet important classification algorithms in machine learning. It uses distance measures to intuitively find the k nearest neighbors to a new, unknown data point and then uses those neighbors to make a prediction.