
![](img/bffdecfaf53fc21ac40176e9d3f5c4c8_747_0.png)

Figure 17.10. This figure shows from left to right $C^0$, $G^1$, and $C^1$ continuity between two cubic Bézier curves (four control points each). The top row shows the control points, and the bottom row the curves, with 10 sample points for the left curve, and 20 for the right. The following time-point pairs are used for this example: $(0.0, \mathbf{q}_0)$, $(1.0, \mathbf{q}_3)$, and $(3.0, \mathbf{r}_3)$. With $C^0$ continuity, there is a sudden jerk at the join (where $\mathbf{q}_3 = \mathbf{r}_0$). This is improved with $G^1$ by making the tangents at the join parallel (and equal in length). Though, since $3.0 - 1.0 \neq 1.0 - 0.0$, this does not give $C^1$ continuity. This can be seen at the join where there is a sudden acceleration of the sample points. To achieve $C^1$, the right tangent at the join has to be twice as long as the left tangent.

$t_1 = 1.0$, and $t_2 = 3.0$. See Figure 17.10 for notation. From the previous section we know that a Bézier curve is defined for $t \in [0, 1]$, so this works out fine for the first curve segment defined by the $\mathbf{q}_i$'s, since the time at $\mathbf{q}_0$ is 0.0, and the time at $\mathbf{q}_3$ is 1.0. But what happens when $1.0 < t \le 3.0$? The answer is simple: We must use the second curve segment, and then translate and scale the parameter interval from $[t_1, t_2]$ to $[0, 1]$. This is done using the formula below:

```
\( t' = \frac{t - t_1}{t_2 - t_1} \. \) (17.14)
```

Hence, it is the $t'$ that is fed into the Bézier curve segment defined by the $\mathbf{r}_i$'s. This is simple to generalize to stitching several Bézier curves together.

A better way to join the curves is to use the fact that at the first control point of a Bézier curve the tangent is parallel to $\mathbf{q}_1 - \mathbf{q}_0$ (Section 17.1.1). Similarly, at the last control point the cubic curve is tangent to $\mathbf{q}_3 - \mathbf{q}_2$. This behavior can be seen in Figure 17.5. So, to make the two curves join tangentially at the joint, the tangent for the first and the second curve should be parallel there. Put more formally, the following should hold:

```
\( (\mathbf{r}_1 - \mathbf{r}_0) = c(\mathbf{q}_3 - \mathbf{q}_2) \text{ for } c > 0. \) (17.15)
```

This simply means that the incoming tangent, $\mathbf{q}_3 - \mathbf{q}_2$, at the joint should have the same direction as the outgoing tangent, $\mathbf{r}_1 - \mathbf{r}_0$.

It is possible to achieve even better continuity than that, using in Equation 17.15 the $c$ defined by Equation 17.16 [458]:

```
\( c = \frac{t_2 - t_1}{t_4 - t_3}. \) (17.16)
```

This is also shown in Figure 17.10. If we instead set $t_2 = 2.0$, then $c = 1.0$, so when the time intervals on each curve segment are equal, then the incoming and outgoing tangent vectors should be identical. However, this does not work when $t_2 = 3.0$. The curves will look identical, but the speed at which $p(t)$ moves on the composite curve will not be smooth. The constant $c$ in Equation 17.16 takes care of this.

Some advantages of using piecewise curves are that lower-degree curves can be used, and that the resulting curves will go through a set of points. In the example above, a degree of three, i.e., a cubic, was used for each of the two curve segments. Cubic curves are often used for this, as those are the lowest-degree curves that can describe an S-shaped curve, called an inflection. The resulting curve $p(t)$ interpolates, i.e., goes through, the points $\mathbf{q}_0$, $\mathbf{q}_3 = \mathbf{r}_0$, and $\mathbf{r}_3$.

At this point, two important continuity measures have been introduced by example. A slightly more mathematical presentation of the continuity concept for curves follows. For curves in general, we use the $C^n$ notation to differentiate between different kinds of continuity at the joints. This means that all the $n$th first derivatives should be continuous and nonzero all over the curve. Continuity of $C^0$ means that the segment should join at the same point, so linear interpolation fulfills this condition. This was the case for the first example in this section. Continuity of $C^1$ means that if we derive once at any point on the curve (including joints), the result should also be continuous. This was the case for the third example in this section, where Equation 17.16 was used.

There is also a measure that is denoted $G^n$. Let us look at $G^1$ (geometrical) continuity as an example. For this, the tangent vectors from the curve segments that meet at a joint should be parallel and have the same direction, but nothing about the lengths is assumed. In other words, $G^1$ is a weaker continuity than $C^1$, and a curve that is $C^1$ is always $G^1$ except when the velocities of two curves go to zero at the point where the curves join and they have different tangents just before the join. The concept of geometrical continuity can be extended to higher dimensions. The middle illustration in Figure 17.10 shows $G^1$-continuity.

![](img/bffdecfaf53fc21ac40176e9d3f5c4c8_749_0.png)

Figure 17.11. Blending functions for Hermite cubic interpolation. Note the asymmetry of the blending functions for the tangents. Negating the blending function $t^3 - t^2$ and $\mathbf{m}_1$ in Equation 17.17 would give a symmetrical look.

### 17.1.4 Cubic Hermite Interpolation

Bézier curves are good for describing the theory behind the construction of smooth curves, but are sometimes not predictable to work with. In this section, we will present cubic Hermite interpolation, and these curves tend to be simpler to control. The reason is that instead of giving four control points to describe a cubic Bézier curve, the cubic Hermite curve is defined by starting and ending points, $\mathbf{p}_0$ and $\mathbf{p}_1$, and starting and ending tangents, $\mathbf{m}_0$ and $\mathbf{m}_1$. The Hermite interpolant, $\mathbf{p}(t)$, where $t \in [0, 1]$, is:

```
\mathbf{p}(t) = (2t^3 - 3t^2 + 1)\mathbf{p}_0 + (t^3 - 2t^2 + t)\mathbf{m}_0 + (t^3 - t^2)\mathbf{m}_1 + (-2t^3 + 3t^2)\mathbf{p}_1. \quad (17.17)
```

We also call $\mathbf{p}(t)$ a Hermite curve segment or a cubic spline segment. This is a cubic interpolant, since $t^3$ is the highest exponent in the blending functions in the above formula. The following holds for this curve:

```
\mathbf{p}(0) = \mathbf{p}_0, \quad \mathbf{p}(1) = \mathbf{p}_1, \quad \frac{\partial \mathbf{p}}{\partial t}(0) = \mathbf{m}_0, \quad \frac{\partial \mathbf{p}}{\partial t}(1) = \mathbf{m}_1. \quad (17.18)
```

This means that the Hermite curve interpolates $\mathbf{p}_0$ and $\mathbf{p}_1$, and the tangents at these points are $\mathbf{m}_0$ and $\mathbf{m}_1$. The blending functions in Equation 17.17 are shown in Figure 17.11, and they can be derived from Equations 17.4 and 17.18. Some examples of cubic Hermite interpolation can be seen in Figure 17.12. All these examples interpolate the same points, but have different tangents. Note also that different lengths of the tangents give different results; longer tangents have a greater impact on the overall shape.

![](img/bffdecfaf53fc21ac40176e9d3f5c4c8_750_0.png)

Figure 17.12. Hermite interpolation. A curve is defined by two points, $\mathbf{p}_0$ and $\mathbf{p}_1$, and a tangent, $\mathbf{m}_0$ and $\mathbf{m}_1$, at each point.

Cubic Hermite interpolation is used to render the hair in the Nalu demo [1274]. See Figure 17.2. A coarse control hair is used for animation and collision detection, tangents are computed, and cubic curves are tessellated and rendered.

### 17.1.5 Kochanek-Bartels Curves

When interpolating between more than two points, you can connect several Hermite curves. However, when doing this, there are degrees of freedom in selecting the shared tangents that provide different characteristics. Here, we will present one way to compute such tangents, called Kochanek-Bartels curves. Assume that we have $n$ points, $\mathbf{p}_0, \dots, \mathbf{p}_{n-1}$, which should be interpolated with $n - 1$ Hermite curve segments. We assume that there is only one tangent at each point, and we start to look at the "inner" tangents, $\mathbf{m}_1, \dots, \mathbf{m}_{n-2}$. A tangent at $\mathbf{p}_i$ can be computed as a combination of the two chords [917]: $\mathbf{p}_i - \mathbf{p}_{i-1}$, and $\mathbf{p}_{i+1} - \mathbf{p}_i$, as shown at the left in Figure 17.13.

First, a tension parameter, $a$, is introduced that modifies the length of the tangent vector. This controls how sharp the curve is going to be at the joint. The tangent is computed as

```
\mathbf{m}_i = \frac{1-a}{2} ((\mathbf{p}_i - \mathbf{p}_{i-1}) + (\mathbf{p}_{i+1} - \mathbf{p}_i)). (17.19)
```

The top row at the right in Figure 17.13 shows different tension parameters. The default value is $a = 0$; higher values give sharper bends (if $a > 1$, there will be a
