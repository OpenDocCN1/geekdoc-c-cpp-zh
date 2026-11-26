![](bbox=[0.18, 0.18, 0.78, 0.32])

Figure 17.3. Linear interpolation between two points is the path on a straight line (left). For seven points, linear interpolation is shown at the upper right, and some sort of smoother interpolation is shown at the lower right. What is most objectionable about using linear interpolation are the discontinuous changes (sudden jerks) at the joints between the linear segments.

# 17.1.1 Bézier Curves

Linear interpolation traces out a path, which is a straight line, between two points, p0 and p1. This is as simple as it gets. See the left illustration in Figure 17.3. Given these points, the following function describes a linearly interpolated point p(t), where t is the curve parameter, and t ∈ [0, 1]:

```
p(t) = p0 + t(p1 - p0) = (1 - t)p0 + tp1. (17.1)
```

The parameter t controls where on the line the point p(t) will land; p(0) = p0, p(1) = p1, and 0 < t < 1 gives us a point on the straight line between p0 and p1. So, if we would like to move the camera from p0 to p1 linearly in 20 steps during one second, then we would use ti = i/(20 - 1), where i is the frame number (starting from 0 and ending at 19).

When you are interpolating between only two points, linear interpolation may suffice, but for more points on a path, it often does not. For example, when several points are interpolated, the sudden changes at the points (also called joints) that connect two segments become unacceptable. This is shown at the right of Figure 17.3.

To solve this, we take the approach of linear interpolation one step further, and linearly interpolate repeatedly. By doing this, we arrive at the geometrical construction of the Bézier (pronounced beh-zeh-eh) curve. As a historical note, the Bézier curves were developed independently by Paul de Casteljau and Pierre Bézier for use in the French car industry. They are called Bézier curves because Bézier was able to make his research publicly available before de Casteljau, even though de Casteljau wrote his technical report before Bézier [458].

First, to be able to repeat the interpolation, we have to add more points. For example, three points, a, b, and c, called the control points, could be used. Say we want to find p(1/3), that is, the point on the curve for t = 1/3. We compute two new points d and e by linear interpolation from a & b and b & c using t = 1/3. See Figure 17.4. Finally, we compute f by linear interpolation from d and e again using