You can read more about the get_dummies() and groupby() methods at https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.get_dummies.html and https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.groupby.html, respectively.

# Getting the Big Picture with pairplot

Because visualizations are so effective for understanding data, seaborn provides the pairplot() method for plotting pairwise relationships in a dataset. This method creates a grid of axes where each variable shares the y-axis across a single row and the x-axis across a single column. This lets you quickly spot patterns in the data.

To make a pairplot, in a new cell, enter the following code and then press SHIFT+ENTER:

```
sns.pairplot(df, hue='species', markers=['o', '*', 'd']);
```

The arguments here are the name of the DataFrame, the column used to color the plots, and the marker types. You can find a list of marker types at https://matplotlib.org/stable/api/markers_api.html.

Because the dataset contains only four numeric columns, the pairplot (Figure 20-16) is very accessible and easy to consume.

![](bbox=[0.25, 0.45, 0.85, 0.9])

Figure 20-16: The pairplot for the penguins dataset