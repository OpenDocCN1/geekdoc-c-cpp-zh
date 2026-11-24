Run your program. The result is shown in Figure 2-1. Now, how is that for ease in plotting? pandas and Matplotlib go hand in hand.

![](bbox=[0.25, 0.15, 0.68, 0.42])

Remember that diamond clarity is measured by how obvious the inclusions are in the diamond, from best (FL, flawless) to worst (I3, level-3 inclusions): FL, IF, VVS1, VVS2, VS1, VS2, SI1, SI2, I1, I2, I3. Note that we had no flawless diamonds in our diamond database.

One comment about the value order and the column order. The plot is presenting the values in the order in which they appear in the dataset. The first record has clarity SI2, the next has clarity SI1, and then VS1, and so on. You can see this if you execute this code:

```
for i in range(20):
    print(df.iloc[i].clarity)
```

You could sort the data by the clarity column, but then you'd get alphabetical order of the names because that column isn't numeric and the clarity names aren't alphabetical in terms of value. Probably the real solution is to process the data to convert the clarity values into numeric values. This is an example of how data preprocessing can be harder than the analysis.

You might be tempted to make a statement that the largest diamonds are rated as I1. However, remember that you have no idea how this data was collected, so you can't draw such general conclusions. All you can say is that “in this dataset, the clarity I1 has the largest diamonds.”