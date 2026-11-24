```
f, ax = plt.subplots(figsize=(10, 8))
corr = df.corr()
print (corr)
#grayscale
cmap = sns.cubehelix_palette(50, hue=0.05, rot=0, light=0.95, dark=0.05,
    as_cmap=True)
sns.heatmap(corr, mask=np.zeros_like(corr, dtype=bool),
    cmap=cmap,
    square=True, ax=ax)
pit.show()
```

Run the example Python program Plot_Heat.py to find out whether you have seaborn on your Raspberry Pi. If you don't have seaborn, you'll get an import error from Python. If seaborn is not present, type the following command:

```
sudo apt-get install python3-seaborn
```

Run the program and feast on some real data visualization, as shown in Figure 2-4.

![](bbox=[0.25, 0.46, 0.68, 0.76])

FIGURE 2-4: Correlation heat chart.

The first thing to note is that the darker the color, the higher the correlation between the two variables. The diagonal stripe from the top left to the top bottom shows that carat correlates 100 percent with carat. No surprise there. The x, y, and z variables correlate with each other, which says that as the diamonds in the database increase in one dimension, they increase in the other two dimensions as well.