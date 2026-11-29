
length are not useful in an application, the minimum length parameter can be set according to ensure that line segments shorter than the required length are not detected. If all lines are to be detected in an image, this parameter should be set to 2.

### Algorithm 4.6 Line detection by curve fitting

This algorithm finds lines in one edge contour.

- 1. If n < n_min, exit. The contour is too short to contain a line.
- 2. Fit a RaG curve to points along the contour according to Eq. (4.23).
- 3. Find curvature κ(u) at u = 0, ..., n − 1.
- 4. Let u1 = 0.
- 5. Starting from u = u1, if κ(u) > ε let u1 = u + 1 and go to Step 5. Otherwise, increase u by 1 and calculate total bending B(u1, u) until either B(u1, u) > ε or u = n − 1. If B(u1, u) > ε, let u2 = u − 1, and declare a line segment with endpoints p(u1) and p(u2). Then, let u1 = u and go to Step 5. If u = n − 1, declare the portion of the curve between parameters u1 and u = n − 1 the last line segment.
- 6. Among the detected line segments identify those with lengths equal to or greater than n_min pixels and report them as the line segments in the edge contour.

The line detection results of Algorithm 4.6 on the edge images in Fig. 4.2 when letting σ = 5 pixels, n_min = 50 pixels, and bending tolerances ε = 5° are shown in Fig. 4.10.

The performance measures of Algorithm 4.6 for the results depicted in Fig. 4.10 are given in Table 4.6. While the TPR measure of Algorithm 4.6 is only slightly higher than that of Algorithm 4.5, the FPR measure is considerably lower than that of Algorithm 4.5. This shows that the lines detected by Algorithm 4.6 are more likely to represent true lines than lines detected by Algorithm 4.5. Moreover, we see that the lines detected by Algorithm 4.6 are generally more accurately positioned and directed and are longer than the lines detected by Algorithm 4.5.

The performance measures of Algorithm 4.6 are stable under varying levels of noise. This can be attributed to the curve-fitting process that reduces digital noise among pixels along edge contours. This is a unique ability of line detection by curve fitting when compared to other line detection methods.

The computational complexity of Algorithm 4.6 is a linear function of the number of edge pixels in an image as the curve fitting and curvature calculations are a linear function of pixels along a contour. This algorithm is slower than Algorithms 4.1 and 4.2, and while it is slower than Algorithms 4.3 and 4.5 when noise level is low, it is faster than Algorithms 4.3 and 4.5 when noise level is high. The clustering-based Algorithm 4.4 is the fastest of all algorithms discussed so far.

![](img/0903b744ebe6a3b6d2870cd9c53b3abc_114_0.png)

(a)
(b)
(c)
(d)
(e)
(f)

Figure 4.10 (a)–(f) Lines detected by Algorithm 4.6 in the edge images in Fig. 4.2 when letting $\sigma = 5$ pixels, $n_{\min} = 50$ pixels, and $\epsilon = 5^{\circ}$. Correctly detected lines are shown in green, while incorrectly detected lines are shown in red.

Table 4.6 Performance measures of Algorithm 4.6 when detecting lines in Fig. 4.10a–f using parameters $n_{\min} = 50$ pixels and $\epsilon = 5^{\circ}$.

| Figure 4.10 | TME | TPR | FPR | ADE | APE | ALL |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| (a) | 0.61 | 1.0 | 0.0 | 0.45 | 0.92 | 285 |
| (b) | 0.53 | 0.94 | 0.17 | 0.72 | 0.97 | 233 |
| (c) | 0.54 | 1.0 | 0.19 | 0.77 | 1.04 | 213 |
| (d) | 0.60 | 0.81 | 0.19 | 0.33 | 0.93 | 269 |
| (e) | 0.45 | 0.75 | 0.37 | 0.42 | 1.00 | 269 |
| (f) | 0.48 | 0.75 | 0.14 | 0.46 | 0.99 | 285 |

TME, computation time in seconds; TPR, true positive rate; FPR, false positive rate; ADE, average directional error; APE, average positional error; and ALL, average line length.

## 4.7 Line Detection by Region Subdivision

Region subdivision-based methods find line segments within small regions and then combine the segments into longer ones. The first such method was described by Roberts [14]. Gradient magnitudes in an image are calculated and pixels with gradient magnitudes below a threshold value are marked as the background. From among the nonbackground pixels, a dominant gradient direction is calculated within each 4 × 4 window, and adjacent windows with dominant directions within π/8 are merged to create larger regions. Then, a line is fitted to each region by the least-squares method and the endpoints of the segment falling inside the region are determined. Finally, line segments with similar parameters that have sufficiently close endpoints are connected to create longer lines.

Burns et al. [23] described a region subdivision method that first marks pixels with gradient magnitudes below a threshold value as the background. Then, it forms regions from among nonbackground pixels by connecting adjacent pixels that have similar gradient directions. Next, a plane is fitted to the coordinates and intensities of pixels in a region and the intersection of that plane with a horizontal plane at a height equal to the average intensity of pixels in the region is determined. Finally, the projection of the line obtained from the intersection of the planes to the image plane is determined and used as the line representing the region.

### Algorithm 4.7 Line detection by region subdivision

- 1. Smooth image I with a Gaussian of standard deviation σ pixels to obtain image Ĩ.
- 2. Find the gradient magnitude and gradient direction of Ĩ at each pixel to create gradient magnitude image G_m and gradient direction image G_d.
- 3. Set gradient magnitudes below g in G_m to 0. These pixels represent the background.
- 4. Find connected regions from among nonbackground pixels. Remove regions containing fewer than n_min pixels by setting their gradient magnitudes in G_m to 0.
- 5. For each connected region remaining in G_m:
  - 5.1. Create histogram H of gradient directions weighted by gradient magnitudes, smooth H to obtain H̃, and find peaks of H̃.
  - 5.2. For each obtained peak θ_m:
    - 5.2.1. Find pixels in the region with gradient direction θ_m ± dθ, and if n_min or more pixels are found, fit a line to them by weighted least squares using gradient magnitudes at the pixels as the weights.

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
