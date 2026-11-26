![](bbox=[0.1, 0.09, 0.89, 0.4])

Figure 17.12. Hermite interpolation. A curve is defined by two points, p0 and p1, and a tangent, m0 and m1, at each point.

of the tangents give different results: longer tangents have a greater impact on the overall shape.

Cubic Hermite interpolation is used to render the hair in the Na'lu demo [1274]. See Figure 17.27. A coarse control hair is used for animation and collision detection, tangents are computed, and cubic curves are tessellated and rendered.

# 17.1.5 Kochanek–Bartels Curves

When interpolating between more than two points, you can connect several Hermite curves. However, when doing this, there are degrees of freedom in selecting the shared tangents that provide different characteristics. Here, we will present one way to compute such tangents, called Kochanek-Bartels curves. Assume that we have n points, p0 ... pn-1, which should be interpolated with n - 1 Hermite curves. We assume that m0 is a tangent at p0 and mn-1 is a tangent at pn-1 at the "inner" tangents, m1 ... mn-2. A tangent at pi can be computed as a combination of the two chords [917]: pi - pi-1, and pi+1 - pi, as shown at the left in Figure 17.13.

First, a tension parameter, a, is introduced that modifies the length of the tangent vector. This controls how sharp the curve is going to be at the joint. The tangent is computed as

```
m_i = \frac{1-a}{2} ((p_i - p_{i-1}) + (p_{i+1} - p_i)). (17.19)
```

The top row at the right in Figure 17.13 shows different tension parameters. The default value is a = 0; higher values give sharper bends (if a > 1, there will be a