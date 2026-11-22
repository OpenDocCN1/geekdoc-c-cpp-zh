To activate a subplot, you can use its index. In this example, we plot on the second subplot in the first row, producing Figure 19-20:

```
In [34]: fig, axs = plt.subplots(2, 2)
...: axs[0, 1].plot([1, 2, 3]);
```

![](bbox=[0.25, 0.17, 0.75, 0.4])

Figure 19-20: Plotting using subplot index [0, 1]

Alternatively, you can name and store the subplots individually by using tuple unpacking for multiple Axes. Each row of subplots will need to be in its own tuple. You can then select a subplot using a name, versus a less-readable index. The following code reproduces Figure 19-20:

```
In [35]: fig, ((ax1, ax2), (ax3, ax4)) = plt.subplots(2, 2)
...: ax2.plot([1, 2, 3]);
```

Finally, the subplots() method takes additional keywords, including figure keywords, that let you do things like share an axis among plots, adjust the figure size and layout, and so on (Figure 19-21):

```
In [36]: fig, axs = plt.subplots(ncols=2,
... nrows=2,
... sharex=True,
... sharey=True,
... figsize=(6, 4),
... tight_layout=True)
```

For more on these keywords, see the method's documentation at https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.subplots.html.