Even if you choose to use Matplotlib instead of the seaborn wrapper, you can still import seaborn and use its themes to improve the visual appearance of your plots. For examples, see https://python-graph-gallery.com/106-seaborn-style -on-matplotlib-plot and https://seaborn.pydata.org/generated/seaborn.set_theme.html#highlight-themes.

# The pandas Plotting API

The pandas library discussed in the previous chapter has its own plotting API. pandas.plot() (https://pandas.pydata.org/pandas-docs/stable/user_guide/visualization.html). This API has emerged as a de facto standard for creating 2D charts because it can use Matplotlib and many other libraries as its plotting backend. This makes it possible to learn one set of plotting commands using pandas and then apply them with a wide range of libraries for static or interactive plots.

Plotting in pandas is arguably the easiest way to create visualizations using Python. It's especially good at quick “throwaway” plots for data exploration. Let's take a look:

```
```python
import pandas as pd

female_ht_vs_wt = {'height': [137, 152, 168, 183, 198, 213],
                       'weight': [31.2, 42.5, 58.8, 72.3, 85.5, 108.3]}
df = pd.DataFrame(female_ht_vs_wt)
df.plot(kind='scatter', x='weight', y='height')
df.plot.bar(weight='height');
```
```

![](bbox=[0.23, 0.52, 0.6, 0.71])

![](bbox=[0.23, 0.72, 0.6, 0.91])