
## Algorithm 5.1b Finding the translational difference between two point sets by clustering

- 1. Initialize all entries of 2-D histogram T of dimensions (2d + 1) × (2d + 1) to 0. Also, let t = 0.
- 2. Select a point randomly from p and a point randomly from P, and denote them by (x, y) and (X, Y), respectively.
- 3. Determine t_x and t_y from Eqs (5.9) and (5.10) and, if −d ≤ t_x < d and −d ≤ t_y < d, increment T[t_x + d, t_y + d] by 1. Otherwise, go to Step 2.
- 4. Increment t by 1 and if t < t_m, go to Step 2. Otherwise, if the location of the histogram peak is (t_1, t_2), return t_x = t_1 − d and t_y = t_2 − d as the translation of the test point set after it is rotated by θ determined by Algorithm 5.1a with respect to the reference point set.

If there are m points in p and n points in P and if about half of the points in p appear in P, on average, every other point selected in p will exist in P. If a point is selected in p that has a correspondence in P, to select the homologous point in P, it requires on average testing of n points in P. Therefore, on average, 2n points must be tested before finding a single homologous point pair. To obtain a peak that is formed from m/4 points in p, overall mn/2 iterations will be needed. This shows that we must let t_m = mn/2 in Algorithm 5.1b.

Using the point sets shown by (a) and (b) in Fig. 5.2 and the rotational differences shown by the two peaks in Fig. 5.2c, two histograms are obtained as shown in (a) and (b) in Fig. 5.3. A clear peak is obtained at (4, −2) in (a) for using θ = 30°, while no clear peak is observed in (b) when using θ = 210°. Therefore, θ = 30° is taken as the rotation and (4, −2) is taken as the translation of the test point set with respect to the reference point set. Overlaying of the points using the obtained translation and rotation parameters is shown in Fig. 5.3c.

![](img/0903b744ebe6a3b6d2870cd9c53b3abc_153_0.png)

Figure 5.3 The translation histograms when using (a) θ = 30° and (b) θ = 210°. Higher counts are shown brighter. (c) Rigid transformation of points in p (shown in green) using the obtained translation and rotation parameters and points in P (shown in red).

More accurate parameters can be determined by least squares or a robust estimator discussed in Section 5.7.

Point pattern matching by clustering is most effective when the point sets are shifted with respect to each other or are related by a rigid transformation. When the point sets are related by the similarity transformation, determination of the scale difference between the point sets becomes a challenge because the scale is usually a small floating point number that can assume any value, and coming up with a proper histogram to quantize scale is not obvious. For point sets related by similarity, affine, or projective transformations, a more suitable approach for determining the unknown parameters of the transformation model is RANSAC [2], discussed next.

### 5.2.2 Parameter Estimation by RANSAC

In the RANSAC paradigm, all parameters of a transformation are determined simultaneously. The process consists of a hypothesis step and a verification step. In the hypothesis step, an appropriate number of points from each set is selected and the points are assumed to correspond. Then, from the corresponding points the parameters of the transformation model are determined. In the verification step, the number of other points in the two sets that also correspond with the obtained transformation are determined and if the number is sufficiently high, the hypothesized transformation is considered correct. Otherwise, the hypothesis and verification steps are repeated until either a transformation is found that is supported by a sufficiently large number of points in the two sets or the maximum number of iterations is reached.

If the point sets are related by a similarity transformation, a pair of points is selected from each set. Denoting the points selected from set **p** by **p1** and **p2** and the points selected from set **P** by **P1** and **P2**, first, the scale of set **P** with respect to the scale of set **p** is determined from s = |P1P2| / |p1p2|. Rotation θ of **P** with respect to **p** is determined from the angle of lines P1P2 with the X-axis minus the angle of line p1p2 with the x-axis. Knowing the scale and rotation parameters, the translation of **P** with respect to **p** is determined from

t_x = X − s[x cos(θ) − y sin(θ)], (5.22)
t_y = Y − s[x sin(θ) + y cos(θ)]. (5.23)

If the point pairs selected randomly from the point sets truly correspond, the parameters s, θ, t_x, and t_y obtained from them map many points in **p** to the homologous points in **P**. Therefore, for each point (x, y) in **p**, the coordinates of the homologous point (X, Y) in **P** are determined using Eqs (5.6) and (5.7), and if (X, Y) falls sufficiently close to a point with coordinates (X, Y) in **P**, point (x, y) is considered corresponding to point (X, Y). If a sufficiently large number of homologous points is obtained, parameters s, θ, t_x, and t_y are considered parameters of the similarity transformation model relating the coordinates of points in **p** to the coordinates of homologous points in **P**.

Two points are considered sufficiently close if they are within a few to several pixels of each other depending on noise level among the points. If the points are very accurately positioned, the distance tolerance can be as small as 1 or 2 pixels. If there is noise among detected points, a distance tolerance of up to several pixels may be allowed to find homologous points in the point sets.

If half of the points in **p** appear in **P** and RANSAC must find 50% of the homologous points, it implies that correspondence must be obtained for 25% of points in **p**. Therefore, if **p** contains 32 points, there is a need to find 8 homologous points before stopping the algorithm.

An algorithm that finds the parameters of a similarity transformation to relate the coordinates of homologous points in the point sets in (5.1) is described as follows. Parameter δ shows the maximum distance between a point in set **p** after it is transformed with the hypothesized transformation and a point in set **P** to consider them homologous points. Parameter t shows the number of hypotheses generated thus far, tm shows the maximum number of hypotheses that can be afforded to find the transformation parameters, q shows the number of homologous points found thus far, and u = q/m is the fraction of points in **p** that should fall within the required distance tolerance δ of points in **P** to declare success in estimation of the transformation parameters.

## Algorithm 5.2 Finding homologous points in point sets related by the similarity transformation by RANSAC

- 1. Let t = 0 and q = 0.
- 2. Select a pair of points from **p** and denote them by **p1** and **p2**. Also, select a pair of points from **P** and denote them by **P1** and **P2**.
- 3. Find s = |**P2 − P1**| / |**p2 − p1**| and let θ be the angle **P1P2** makes with the X-axis minus the angle **p1p2** makes with the x-axis. Then, using the midpoints of **p1p2** and **P1P2** as homologous points, find t_x and t_y from Eqs (5.22) and (5.23).
- 4. For i = 1, ..., m:
    - 1. Using coordinates of point **p**i as (x, y) in Eqs (5.2) and (5.3), find the coordinates of the transformed point and denote it by (X̂, Ŷ).
    - 2. For j = 1, ..., n, find the distance of point **P**j = (Xj, Yj) to point (X̂, Ŷ) and denote the distance by dj. Let di = min_{j=1..n} {dj}.
    - 3. If di < δ, increment q by 1, and if q/m ≥ u, return s, θ, t_x, t_y as the parameters of the transformation.
- 5. Increment t by 1 and if t < tm, let q = 0 and go to Step 2. Otherwise, report failure.

If half of the points in p are present in P, the probability that when a point is selected in p it appears in P is 1/2, and the probability that when a point randomly selected in P corresponds to the point in p is 1/n. Therefore, the probability that when a point is randomly selected in each set they correspond is w = 1/(2n), and the probability that when two points are randomly selected from each set the points correspond is w^2. Therefore, the probability that one or both of the two points in a selection do not correspond is 1 - w^2, and the probability that after selecting r pairs of points from each point set none of the pairs correspond is (1 - w^2)^r. This shows that the probability p that after randomly selecting r point pairs from the point sets at least one of the pairs correspond is p = 1 - (1 - w^2)^r, from which we find

r = log(1 - p) / log(1 - w^2), (5.24)
= log(1 - p) / log(1 - 1/(2n)^2). (5.25)

r is the number of times point pairs must be randomly selected from the point sets so that with probability p at least one of the selected pairs correspond. For example, when n = 50, the number of point pairs that must be selected to ensure that with probability p = 0.99 at least one of the selected pairs correspond is r = 46,049. This is a very large number of iterations considering that the point sets are relatively small.

Using the point sets depicted in Fig. 5.4a and b, each containing 50 points, and letting p = 0.99, and δ = 4 pixels, RANSAC found the parameters of the similarity transformation to be s = 0.75, θ = 330.46°, t_x = 0.80 pixels, and t_y = -1.24 pixels for mapping points in p to the space of P. Running the program again, parameters s = 0.77, θ = 32.83°, t_x = 2.77 pixels, and t_y = -2.16 pixels are obtained. Running the program one more time, parameters s = 0.73, θ = 331.04°, t_x = 1.62 pixels, and t_y = -1.63 pixels are obtained. Mapping points in p to the space of P using the transformation parameters obtained in the three cases, the results depicted in Fig. 5.4c-e are obtained. Due to the random nature of selected points, different results are obtained by RANSAC with δ = 4 pixels and u = 0.25.

Because the noise level among the points and the percent of overlap between the point sets are unknown, it may not be possible to select appropriate values for parameters δ and u. Decreasing the distance tolerance δ to 3 pixels, the parameters of the transformation are found to be s = 0.74, θ = 330.28°, t_x = -1.0 pixels, and t_y = -1.92 pixels, resulting in the mapping shown in Fig. 5.4d. Increasing δ to 6 pixels finds parameters that do not satisfactorily map points in p to points in P.

The transformation parameters determined by RANSAC are not optimal. If we do not halt RANSAC after finding an acceptable transformation
