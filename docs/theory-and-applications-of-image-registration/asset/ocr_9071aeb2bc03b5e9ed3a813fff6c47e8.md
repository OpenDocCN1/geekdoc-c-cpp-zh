and parameters $\theta$ and $d\theta$ are in degrees. Parameter $\theta$ varies between $0^\circ$ and $180^\circ$. No distinction is made between lines with directions $\theta$ and $\theta + \pi$ as no information about intensity gradient directions at the points is used.

# **Algorithm 4.1** Line detection by the Hough transform using the polar equation of lines

+   1. Initialize entries of array $A[R/\rho, 180/\theta]$ to 0.
+   2. For $\rho = 0$ to $R - 1$ by $d\rho$ and $\theta = 0$ to $180 - 1$ by $d\theta$:
+       2.1. Let $n = 0$.
+       2.2. For $k = 0, \dots, N - 1$:
+           2.2.1. Calculate $d = (x_k - x_i) \cos \theta + (y_k - y_i) \sin \theta - \rho$.
+           2.2.2. If $|d| \leq dr$, increment $n$ by 1.
+       2.3. Save $n$ in $A[\rho/d\rho, \theta/d\theta]$.
+   3. Find local peaks in array $A$ that are greater than or equal to $n_{min}$. If $(p_i, \theta_i)$ are the indices of a peak, the parameters of the line forming it are $(\rho, d\rho, \theta, d\theta)$ and the count at the peak shows the number of points in the $xy$ space that belong to the line. To determine the points that have contributed to peak $(p_i, \theta_i)$, for $k = 0, \dots, N - 1$ calculate distance $d_k = (x_k - x_i) \cos (\rho/d\theta) + (y_k - y_i) \sin (\theta/d\theta) - \rho/d\rho$ and if $|d_k| \leq dr$ add $(x_k, y_k)$ to the list of points belonging to the line.

To find possible line segments within a detected line, identify connected segments that contain $n_{min}$ or more points and fit a line to points within each segment by the least-squares method.

Note that Algorithm 4.1 does not use gradient directions at the points. It only uses the coordinates of the points to find the lines. As a result, the detected lines will not be directed. We will later add directions to the detected lines by examining the intensity gradient direction at the center of each line segment. Rather than drawing a sinusoid in the accumulator array for each point in the $xy$ space, for each accumulator array entry, the number of points that produce sinusoids passing through the entry is found. An accumulator array is selected small enough to produce clear peaks but large enough not to merge peaks belonging to nearby parallel lines.

The location of a peak within the accumulator array can be determined more accurately by fitting biquadratic function

```
$F(\rho, \theta) = a\rho^2 + b\rho^2 + c\rho\theta + d\theta + e\rho + f$ (4.9)
```

to the $\rho$ and $\theta$ values corresponding to the indices of the $3 \times 3$ entries centered at the peak together with values at the entries, and finding parameters $a - f$ of the function by the least-squares method. Knowing the coefficients of function $F$, the location of the analytic peak can be determined by finding the partial