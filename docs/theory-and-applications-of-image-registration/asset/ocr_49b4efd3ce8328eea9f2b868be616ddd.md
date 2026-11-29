![](bbox=[0.133, 0.111, 0.35, 0.278])

![](bbox=[0.383, 0.111, 0.6, 0.278])

![](bbox=[0.633, 0.111, 0.85, 0.278])

![](bbox=[0.133, 0.289, 0.35, 0.456])

![](bbox=[0.383, 0.289, 0.6, 0.456])

![](bbox=[0.633, 0.289, 0.85, 0.456])

Figure 4.7 (a)-(f) Lines detected in the images in Fig. 4.2 by Algorithm 4.5 when letting n_min = 50 pixels and dt = 2 pixels. Correctly detected lines are shown in green while incorrectly detected lines are shown in red.

# **Algorithm 4.5** Line detection by contour tracing

This algorithm finds lines in one edge contour.

+   1. Let *start* = 0 and *end* = 1.
+   2. If *end* ≥ n − 1, fit a line to the pixels from *start* to *end* by the least-squares method and go to Step 7. Otherwise, continue.
+   3. Fit a line to the sequence of pixels from *start* to *end* by the least-squares method.
+   4. Find the maximum distance d_max of pixels along the contour from *start* to *end* to the line.
+   5. If d_max ≤ d, increment *end* by 1 and go to Step 2. Otherwise, break the contour at *end* − 1, fit a line to the points from *start* to *end* − 1 by the least-squares method, and if the length of the line is equal to or greater than n_min, keep it; otherwise, discard it.
+   6. If *end* ≥ n − 1 exit program. Otherwise, let *start* = *end*, *end* = *start* + 1, and go to Step 2.
+   7. If the length of the line is equal to or greater than n_min, keep it; otherwise, discard it.