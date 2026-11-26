![](bbox=[0.335, 0.185, 0.705, 0.305])

Figure 17.4. Repeated linear interpolation gives a Bézier curve. This curve is defined by three control points, a, b, and c. Assuming we want to find the point on the curve for the parameter t = 1/3, we first linearly interpolate between a and b to get d. Next, e is interpolated from b and c. The final point, p(1/3) = f is found by interpolating between d and e.

t = 1/3. We define p(t) = f. Using this technique, we get the following relationship:

```
p(t) = (1 - t)d + te
= (1 - t)[(1 - t)a + tb] + t[(1 - t)b + tc]
= (1 - t)^2a + 2(1 - t)tb + t^2c,
(17.2)
```

which is a parabola since the maximum degree of t is two. In fact, given n + 1 control points, it turns out that the degree of the curve is n. This means that more control points gives more degrees of freedom for the curve. A first degree curve is a straight line (called linear), a second degree curve is called a quadratic, a third degree curve is called a cubic, a fourth degree curve is called a quartic, and so on.

This kind of repeated or recursive linear interpolation is often referred to as the de Casteljau algorithm [458, 777]. An example of what this looks like when using five control points is shown in Figure 17.5. To generalize, instead of using points a-f, as in this example, the following notation is used. The control points are denoted p_i, so in the example, p_0 = a, p_1 = b, and p_2 = c. Then, after linear interpolation has been applied k times, intermediate control points p_i^k are obtained. In our example,

![](bbox=[0.33, 0.665, 0.705, 0.77])

Figure 17.5. Repeated linear interpolation from five points gives a fourth degree (quartic) Bézier curve. The curve is inside the convex hull (green region) of the control points, marked by black dots. Also, at the first point, the curve is tangent to the line between the first and second point. The same also holds for the other end of the curve.