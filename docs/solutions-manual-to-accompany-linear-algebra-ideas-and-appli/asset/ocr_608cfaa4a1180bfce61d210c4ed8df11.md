where \(\pm 1\) terms in the third column all have the same sign while the sign of the \(\pm \frac{1}{3}\) term is independent of the sign of the \(\pm 1\) terms.

# Householder Matrices

At the beginning of this section we noted that in \(\mathbb{R}^2\) reflection about the x axis, parallel to the y axis, is described by multiplication by the orthogonal matrix \(M\) from formula (6.57). We may in fact reflect parallel to any vector \(P\) in \(\mathbb{R}^n\), about the hyperplane \(\mathcal{W} = P^\perp\) of all vectors perpendicular to \(P\). In \(\mathbb{R}^2\) or \(\mathbb{R}^3\), the reflection \(X'\) of a given vector \(X\) is defined by:

+   1. \(X\) and \(X'\) lie on the opposite side of \(\mathcal{W}\).
+   2. \(X - X'\) is parallel to \(P\).
+   3. The distance from \(X'\) to \(\mathcal{W}\) equals the distance from \(X\) to \(\mathcal{W}\).

(See Figure 6.20.) It is possible to define reflections in any dimension. Let \(P \in \mathbb{R}^n\). From Theorem 6.9 on page 324, every \(X \in \mathbb{R}^n\) may be written as

```
X = X_1 + X_2
```

where \(X_1 = \text{Proj}_P(X)\) lies in the line through \(P\) and \(X_2 = \text{Orth}_P(X)\) belongs to \(\mathcal{W} = P^\perp\).

From Figure 6.21 and formula (6.15) on page 319, the reflection of \(X\) about \(\mathcal{W}\) is

```
X' = -X_1 + X_2
= -\text{Proj}_P(X) + \text{Orth}_P(X)
= -\frac{X \cdot P}{P \cdot P}P + \left(X - \frac{X \cdot P}{P \cdot P}P\right)
= X - 2P \frac{P \cdot X}{P \cdot P}
```

![](bbox=[0.35, 0.685, 0.65, 0.88])

**FIGURE 6.20** Reflection in \(\mathbb{R}^3\).