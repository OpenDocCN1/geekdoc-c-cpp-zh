![](bbox=[0.14, 0.11, 0.85, 0.32])

![](bbox=[0.14, 0.32, 0.85, 0.35])

![](bbox=[0.14, 0.38, 0.85, 0.59])

![](bbox=[0.14, 0.59, 0.85, 0.62])

> Figure 4.2 (a)–(f) Canny edges of images (a)–(f) in Fig. 4.1 when using a Gaussian smoother of standard deviation 2 pixels and removing the weaker edges.

# 4.1 Hough Transform Using Polar Equation of Lines

Given a set of points:

```
```
 p = {p_i : i = 1, ..., N},    (4.7)
```
```

where p_i = (x_i, y_i), we would like to find the lines hidden among the points.

Treating the image space as the Cartesian coordinate system with the origin at the image center, the polar equation of a line in the image space can be written as

```
```
\rho = x \cos \theta + y \sin \theta.     (4.8)
```
```

Parameter \rho shows the distance of the line to the origin, and parameter \theta shows the angle between the normal to the line and the x-axis.

Steps involved in line detection by the Hough transform using the polar equation of lines are as follows. A represents an accumulator array, D is the diameter of the image, R = D/2, n represents the number of points that are within a small distance tolerance dr of the line with parameters (\rho, \theta), n_min is the minimum number of points required on a detected line, and d\rho and d\theta represent distances between adjacent entries in the accumulator array in \rho and \theta directions, respectively. Parameters \rho, d\rho, dr, and R are in pixels