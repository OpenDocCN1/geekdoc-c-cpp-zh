Just for a sanity check, let's print out the first ten rows in the DataFrame.

```
print (df.head(10))
print()
```

Here we calculate a couple of values from the column named price. Note that we get to use the column as part of the DataFrame object. It's great that you can do this with Python!

```
# calculate total value of diamonds
sum = df.price.sum()
print ("Total $ Value of Diamonds: ${0:.2f}".format( sum))

# calculate mean price of diamonds
mean = df.price.mean()
print ("Mean $ Value of Diamonds: ${0:.2f}".format(mean))
```

Now we run the built-in describe function to first describe and summarize the data about carat.

```
# summarize the data
describe = df.carat.describe()
print()
print (describe)
```

This next statement prints out a description for all the nonnumeric columns in our DataFrame: specifically, the cut, color, and clarity columns:

```
describe = df.describe(include='object')
print()
print (describe)
```

![](bbox=[0.17, 0.66, 0.24, 0.72])

To install MatPlotLib on your Raspberry Pi, type pip3 install matplotlib.

# Visualizing the data with MatPlotLib

Now we move to the data visualization of our data with MatPlotLib. In Book 4 we use MatPlotLib to draw some graphs related to the way our machine-learning program improved its accuracy during training. Now we use MatPlotLib to show some interesting things about our dataset.