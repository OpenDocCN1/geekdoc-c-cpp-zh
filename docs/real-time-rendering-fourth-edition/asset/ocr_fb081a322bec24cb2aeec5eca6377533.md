![](bbox=[0.15, 0.1, 0.85, 0.3])

Figure 22.14. Translation and change of base of the ray origin.

This manipulation can be thought of geometrically as translating the triangle to the origin and transforming it to a unit triangle in y and z with the ray direction aligned with x. This is illustrated in Figure 22.14. If M = (-d | p1 - p0 | p2 - p0) is the matrix in Equation 22.13, then the solution is found by multiplying Equation 22.13 with M^-1.

Denoting e1 = p1 - p0, e2 = p2 - p0, and s = o - p0, the solution to Equation 22.13 is obtained by using Cramer's rule:

```
\(\begin{pmatrix} t \\ u \\ v \end{pmatrix} = \frac{1}{\det(-d, e_1, e_2)} \begin{pmatrix} \det(s, e_1, e_2) \\ \det(-d, s, e_2) \\ \det(-d, e_1, s) \end{pmatrix} . \quad (22.14)\)
```

From linear algebra, we know that det(a, b, c) = [a b c] = -(a x c) . b = -(c x b) . a. Equation 22.14 can therefore be rewritten as

```
\(\begin{pmatrix} t \\ u \\ v \end{pmatrix} = \frac{1}{(d \times e_2) \cdot e_1} \begin{pmatrix} (s \times e_1) \cdot e_2 \\ (d \times e_2) \cdot s \\ q \cdot e_1 \end{pmatrix} = \frac{1}{q \cdot e_1} \begin{pmatrix} r \cdot e_2 \\ q \cdot s \\ r \cdot d \end{pmatrix} , \quad (22.15)\)
```

where q = d x e2 and r = s x e1. These factors can be used to speed up the computations.

If you can afford some extra storage, this test can be reformulated in order to reduce the number of computations. Equation 22.15 can be rewritten as

```
\(\begin{pmatrix} t \\ u \\ v \end{pmatrix} = \frac{1}{(d \times e_2) \cdot e_1} \begin{pmatrix} (s \times e_1) \cdot e_2 \\ (s \times e_1) \cdot d \end{pmatrix}\)
\(= \frac{1}{-(e_1 \times e_2) \cdot d} \begin{pmatrix} (e_1 \times e_2) \cdot s \\ (s \times d) \cdot e_2 \\ -(s \times d) \cdot e_1 \end{pmatrix} = \frac{1}{-n \cdot d} \begin{pmatrix} n \cdot s \\ m \cdot e_2 \\ -m \cdot e_1 \end{pmatrix} , \quad (22.16)\)
```