The seaborn strip plot posts the actual data points rather than summarizing them, as in the box plot. Let's examine bill length measurements in both species and genders. In a new cell, enter the following code and then press SHIFT-ENTER:

```
```python
# Plot bill length by species by gender:
strip = sns.stripplot(data=df,
                     x='bill_length_mm',
                     y='gender',
                     hue='species',
                     dodge=True)
```
```

The dodge argument shifts points for each species to reduce overlap, making the plot easier to read (Figure 20-19).

![](bbox=[0.3, 0.31, 0.68, 0.52])

Figure 20-19: A strip plot of penguin bill length by species by gender

Based on the plot, we can see that the Adélie penguins have markedly shorter bills than the other two species. Gender differences are less distinct, though female penguins of all species tend to have shorter bills, on average.

# Combining Views Using jointplot

Another potentially characteristic feature of the penguins is the vertical thickness of the bill, referred to as its depth. You can see in Figure 20-2 that Gentooos have narrow, pointed bills, whereas the other two species have more bulbous bills. Although there are numerous ways to compare these graphically, let's try out a joint plot using a kernel density estimation (KDE).

A KDE plot is a method for visualizing a distribution of observations in a dataset, much like a histogram. But whereas a histogram approximates the underlying probability density of the data by counting observations in discrete bins, a KDE plot smooths the observations using a Gaussian kernel, producing a continuous density estimate. This results in a less cluttered and more interpretable plot when drawing multiple distributions. The jointplot() method lets you plot two variables using bivariate and univariate KDE graphs.