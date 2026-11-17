```
BarChart[data, ChartElementFunction -> "GlassRectangle"]
```

![](bbox=[0.156, 0.13, 0.5, 0.29])

Other useful statistical visualization commands include PairedBarChart, Histogram and BoxWhiskerChart. Charts include interactive elements, like tooltips, which give more information when the pointer hovers over chart elements.

```
boxData = RandomInteger[{0, 4}, {4, 5}];
BoxWhiskerChart[boxData]
```

![](bbox=[0.156, 0.45, 0.52, 0.6])

Clear is used to remove all variable and function definitions from this chapter.

```
Clear[probs, myFun, points, data, list1, list2, myData, myModel, boxData]
```

# Conclusion

Mathematica can be used for a wide range of statistical work, from analysis of datasets to probability and expectation computation of distributions. The statistical functionality is quite extensive, so this chapter is only a quick introduction to help users get familiar with some of the most common statistics commands. Other resources, like the documentation, the Wolfram Demonstrations Project and Wolfram Training courses, are recommended for those who want to gain a deeper understanding of using Mathematica for statistics work.