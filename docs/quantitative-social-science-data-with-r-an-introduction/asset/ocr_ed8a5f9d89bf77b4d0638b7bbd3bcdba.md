Our expectations are clearly borne out by the histogram: respondents who greatly favoured the wall predominantly have the warmest feelings towards Trump and vice versa.

Fighting ISIS. The last histogram we will create compares respondents’ opinions on sending US troops to fight ISIS and their feelings towards Trump.

```
nes2 <- subset(nes, !is.na(trump) & !is.na(isis))
p6 <- ggplot(data=nes2) +
  geom_histogram(mapping=aes(trump, fill=isis), binwidth=10)
```

```
x11()
p6
```

![](bbox=[0.25, 0.34, 0.75, 0.63])

This histogram provides a mixed picture of the relationship between sending troops to fight ISIS and feelings towards Trump. We see the first bar has the most respondents who greatly opposed sending troops, but the first bar also has the most respondents who greatly favoured sending troops. If we stopped the analysis here, we would not have a way of sorting out whether views on fighting ISIS mattered for explaining respondents’ feelings towards Trump.

As mentioned at the beginning of this section, researchers normally would not put eight individual histograms into a manuscript. If we wanted to include eight histograms, we would instead combine them into larger graphs.

So, let’s combine the histograms into two graphs that contain four histograms each. To do so, we will use the grid.arrange() function from the gridExtra library.

```
library(gridExtra)
x11()
grid.arrange(p1, p2, p3, p4, ncol=2, nrow=2)
```