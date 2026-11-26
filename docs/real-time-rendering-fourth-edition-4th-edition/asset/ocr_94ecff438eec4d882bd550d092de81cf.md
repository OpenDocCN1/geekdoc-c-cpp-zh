(i.e., are on the curve). It is also true that the curve is tangent to the vector p1 − p0 at t = 0, and to pn − pn−1 at t = 1. Another useful property is that instead of computing points on a Bézier curve, and then rotating the curve, the control points can first be rotated, and then the points on the curve can be computed. There are usually fewer control points than generated points on the curve, so it is more efficient to transform the control points first.

As an example on how the Bernstein version of the Bézier curve works, assume that n = 2, i.e., a quadratic curve. Equation 17.4 is then

```
p(t) = B_0^2 p_0 + B_1^2 p_1 + B_2^2 p_2
= \binom{2}{0} \ell^0 (1-t)^2 p_0 + \binom{2}{1} t^1 (1-t)^1 p_1 + \binom{2}{2} t^2 (1-t)^0 p_2
= (1-t)^2 p_0 + 2t(1-t) p_1 + t^2 p_2, (17.7)
```

which is the same as Equation 17.2. Note that the blending functions above, (1 − t)^2, 2t(1 − t), and t^2, are the functions displayed in the middle of Figure 17.7. In the same manner, a cubic curve is simplified into

```
p(t) = (1-t)^3 p_0 + 3t(1-t)^2 p_1 + 3t^2(1-t) p_2 + t^3 p_3. (17.8)
```

This equation can be rewritten in matrix form as

```
p(t) = \begin{pmatrix} 1 & t & t^2 & t^3 \end{pmatrix} \begin{pmatrix} 1 & 0 & 0 & 0 \\ -3 & 3 & 0 & 0 \\ 3 & -6 & 3 & 0 \\ -1 & 3 & -3 & 1 \end{pmatrix} \begin{pmatrix} p_0 \\ p_1 \\ p_2 \\ p_3 \end{pmatrix}, (17.9)
```

which is sometimes useful when doing mathematical simplifications.

By collecting terms of the form t^k in Equation 17.4, it can be seen that every Bézier curve can be written in the following form, called the _power form_, where the c_i are points that fall out by collecting terms:

```
p(t) = \sum_{i=0}^n t^i c_i. (17.10)
```

It is straightforward to differentiate Equation 17.4, in order to get the derivative of the Bézier curve. The result, after reorganizing and collecting terms, is shown below [458]:

```
\frac{d}{dt} p(t) = n \sum_{i=0}^{n-1} B_i^{n-1}(t) (p_{i+1} - p_i). (17.11)
```

The derivative is, in fact, also a Bézier curve, but with one degree lower than p(t).