from the Beer and Hot Wings Case Study in Section 1.8. With the vertical line at 25 ounces, we can see that about 30% of the males and nearly 70% of the females have consumed 25 or fewer ounces of beer.

# R Note:

The command plot.ecdf plots the empirical cumulative distribution function.

```
x <- c(3, 6, 16, 15, 17, 19, 24)
plot.ecdf(x)
x <- rnorm(25) # random sample of size 25 from N(0,1)
plot.ecdf(x, xlim = c(-4, 4)) # adjust x range
curve(pnorm(x), col = "blue", add = TRUE) # impose normal cdf
abline(v = 25, col = "red") # add vertical line
```

For the Beer and Hot Wings Case Study, we first create vectors that hold the data for the men and women separately.

```
beerM <- subset(Beerwings, select = Beer, subset = Gender == "M",
drop = T)
beerF <- subset(Beerwings, select = Beer, subset = Gender == "F",
drop = T)
```

The subset command creates a new vector from the data set Beerwings by selecting the column Beer and extracting those rows corresponding to the males (subset=Gender=="M") or females (subset=Gender=="F"). The drop=T argument ensures that we have a vector object (as opposed to a data frame).

```
plot.ecdf(beerM, xlab = "ounces")
plot.ecdf(beerF, col = "blue", pch = 2, add = TRUE)
abline(v = 25, lty = 2)
legend(c(5, .8), legend = c("Males", "Females"),
col = c("black", "blue"), pch = c(19, 2))
```

In the last plot.ecdf command above, the pch=2 changes the plotting character while the add=TRUE adds this plot to the existing plot.

# 2.6 SCATTER PLOTS

In the Beer and Hot Wings Case Study in Section 1.8, one question that the student asked was whether there was a relationship between the number of hot wings eaten and the amount of beer consumed. A way to visualize the relationship between two numeric variables is with a scatter plot (see Figure 2.13).

Each point in the scatter plot represents a single observation—that is, a single person who took part in the study. From the graph, we note that there is a positive,