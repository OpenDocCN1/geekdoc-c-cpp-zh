$E = \sum_{i=1}^{n} e_i / n$ (2)

where e_i is the relative distance between the original point and the estimated point.

![](bbox=[0.33, 0.17, 0.66, 0.35])

Fig. 4.The original points and estimated points for a circle with a set of center and radius.

# 2.4 Merge nonlinear segments to clusters

Since a circle may be partially occluded, it may consist of several nonlinear segments. For nonlinear segments belong to a circle, it is better to group them into a cluster. The above circle fitting process should be done for nonlinear segments of a cluster.For example, the two nonlinear segments in Fig. 5(a) are of the same circle. If they are considered as two individual circular arcs,we will have two sets of centers and radii. Both of their fitting errors will be large and they will not be identified as circular arcs.

![](bbox=[0.15, 0.56, 0.85, 0.77])

Fig. 5.Fitting errors: (a) two individual segments and (b) merge two fittings.

However, if these two nonlinear segments are merged, the merged fitting errorcan be reduced enough to classify the merged segment as a circular arc.Fig. 5(b) shows an example of reducing fitting error by merging two nonlinear segments.Therefore, for