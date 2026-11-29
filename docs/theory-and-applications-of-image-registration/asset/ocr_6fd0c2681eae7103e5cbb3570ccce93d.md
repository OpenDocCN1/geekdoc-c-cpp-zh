Steps of an algorithm following the line detection method of Burns et al. [23] are given in Algorithm 4.7. $I$ is the provided intensity image and $\sigma$ is the standard deviation of the Gaussian filter used to smooth the image. Parameter $g$ is the gradient magnitude threshold value below which image pixels are considered a part of the background. $H$ is an array with 360/($d\theta$) entries representing the histogram of gradient directions of a region with bins of size $d\theta$ degrees. $n_{min}$ is the minimum required length of a detected line.

As parameter $\sigma$ is increased, noise among the edge directions is reduced. As $\sigma$ is reduced, the gradient directions become more localized, reproducing more noise. Inaccuracies in gradient directions due to digital noise cause some pixels belonging to a line to be assigned to regions for different lines. The histogram of gradient directions in Step 5.1 is appropriately smoothed to avoid detection of noisy peaks. In the following experiments, a 1-D Gaussian of standard deviation 1 is used to smooth the gradient direction histogram $H$.

In Step 5.2.1, if gradient direction peak $\theta$ is between $45^\circ$ and $135^\circ$ or between $225^\circ$ and $315^\circ$, since gradient direction is normal to the line to be detected, the slope of the line is expected to fall between $-1$ and $1$. In that case, line $y = mx + b$ is fitted to the pixels in the connected region with gradient directions between $\theta - d\theta$ and $\theta + d\theta$. Assuming pixels $\{(x_i, y_i) : i = 0, \dots, n-1\}$ belong to the region under consideration, the parameters of the line fitting to pixels in the region by the least-squares method will be

```
m = $\frac{\sum_{i=0}^{n-1} x_i y_i - \frac{1}{n}\sum_{i=0}^{n-1} x_i \sum_{i=0}^{n-1} y_i}{\sum_{i=0}^{n-1} x_i^2 - \frac{1}{n}(\sum_{i=0}^{n-1} x_i)^2}$,  (4.36)
```

```
$b = \frac{1}{n}\sum_{i=0}^{n-1} y_i - \frac{m}{n}\sum_{i=0}^{n-1} x_i$,  (4.37)
```

The endpoints of a computed line are determined by first identifying pixels with the smallest and largest $x$ coordinates within the region and then computing the $y$ coordinates of the endpoints by substituting the $x$ coordinates into $y = mx + b$ and solving for $y$.

When gradient direction peak $\theta$ is found to be between $-45^\circ\ (315^\circ)$ and $45^\circ$, or between $135^\circ$ and $225^\circ$, the slope of the line to be detected will be either less than $-1$ or greater than $1$. In that case, the $x$ and $y$ coordinates of the points are switched, the equations of the lines are determined, and the endpoints of the lines are determined as described earlier. Finally, the $x$ and $y$ coordinates of the endpoints are switched back to obtain the line segments in the original image. Computation in this manner avoids working with very large positive and negative numbers when calculating the $m$ and $b$ parameters for vertical or nearly vertical lines.

Note that the weighted least squares line fitting step in the algorithm replaces the step in the method of Burns et al. [23] that fits a plane to pixel intensities