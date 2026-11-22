# Branin function contour plot

![](bbox=[0.21, 0.115, 0.75, 0.435])

The solid circles are the three global minima

# Figure 15.2

We can draw a contour plot of the function and see what is going on (Figure 15.2).

```
xx <- branin(pnta)
zz <- as.numeric(xx)
xx <- matrix(xx, nrow = 40, ncol = 40)
contour(xgrid, ygrid, zy, nlevels = 25)
points(y1[1], y1[2], pch = 19, cex = 2)
points(y2[1], y2[2], pch = 19, cex = 2)
points(y3[1], y3[2], pch = 19, cex = 2)
title(main = "Branin function contour plot")
title(sub = "The solid circles are the three global minima")
```