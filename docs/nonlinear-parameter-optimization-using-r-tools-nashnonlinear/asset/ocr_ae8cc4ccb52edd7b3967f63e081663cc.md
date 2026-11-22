There are very few starts that actually fail to find one of the global minima of this function, and most of those are on a bound. As indicated, the program code labels the three optima as 1, 2, or 3 and puts a 0 on any other solution.

To find out which solution has been generated, if any, let us compute the Euclidean distance between our solution and one of the three known minima, which are labeled y1, y2, and y3. If the distance is less than 1e-6 from the relevant minima, we assign the appropriate code, otherwise it is left at 0.

```
dist2 <- function(va, vb) {
n1 <- length(va)
n2 <- length(vb)
if (n1 != n2)
stop("Mismatched vectors")
dd <- 0
for (i in 1:n1) {
dd <- dd + (va[i] - vb[i])^2
}
dd
}
y1 <- c(-pi, 12.275)
y2 <- c(pi, 2.275)
y3 <- c(-9.42478, 2.475)
lo <- c(-5, 0)
up <- c(15, 15)
npt <- 40
gridi <- (-(1:npt) - 1) * (up[1] - lo[1])/(npt - 1) + lo[1]
gridj <- ((1:npt) - 1) * (up[2] - lo[2])/(npt - 1) + lo[2]
pts <- expand.grid(gridj, grid2)
names(pts) <- c("x1", "x2")
run <- dist(pts[1])
```

We will not display the code to do all the tedious work.

```
## Non convergence from the following starts:
## (-3.84615, 0) (6.15385, 0) (6.53846, 0.576923, 0) 0.384615)
## (-6.15385, 0.384615) (6.53846, 0.384615) (5.76923,
## 0.769231) (6.15385, 0.153846, 0.769231)
## (-6.15385, 0.384615) (6.53846, 0.384615) (5.76923,
## 0.769231) (6.15385, 0.153846, 0.769231)
## (-5.76923, 1.53846) (6.15385, 1.53846) (5.76923, 1.92308) (6.53846,
## 1.15385)
## (-5.76923, 1.53846) (6.15385, 1.53846) (5.76923, 1.92308) (6.53846,
## 1.15385)
## (-5.76923, 2.30769) (5.76923, 2.69231) (-1.53846,
## 3.07692) (-1.15385, -1.53846, 3.46154)
## (-5.76923, 2.30769) (5.76923, 2.69231) (-1.53846,
## 3.07692) (-1.15385, -1.53846, 3.46154)
## (-2.769231, 3.84615) (-2.69231, 4.23077) (-2.30769,
## 4.23077) (-1.53846, 4.23077)
## (-2.30769, 4.61538) (-1.92308, 4.61538) (-1.92304,
## 4.61538) (-1.92308, 5)
## (-0.769231, 5.38462) (-0.769231, 5.76923) (-0.384615,
## 5.76923) (0, 5.76923)
## (-0.769231, 5.76923) (-0.769231, 6.15385) (0.384615,
## 6.15385) (-0.384615, 6.53846)
## (-5.76923, 6.53846) (0.384615, 7.30769) (5.76923,
## 7.69221) (7.69221, 8.07692)
## (-1.5385, 8.84615) (1.53846, 10) (-1.53845, 11.15389)
## (-6.15385, 11.5385)
## (-1.53846, 11.5385) (11.53846, 12.30769) (12.30769,
## 12.6923)
## (-0.384615, 13.0769) (6.15385, 13.0769) (5.76923,
## 13.4615) (6.15385, 13.4615)
## (6.15385, 13.8462) (6.15385, 14.2308) (0, 14.6154)
## (5.76923, 14.6154)
## (6.15385, 14.6154) (6.15385, 15)
```