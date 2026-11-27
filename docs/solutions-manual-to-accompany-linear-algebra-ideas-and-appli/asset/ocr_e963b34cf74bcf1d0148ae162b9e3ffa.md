Coordinates are also important in studying vector spaces other than \(\mathbb{R}^n\). Recall that \(\mathcal{P}_n\) is the space of all polynomial functions

```
p(x) = a_0 + a_1 x + \dots + a_n x^n
```

where the \(a_j\) are scalars. From the results of Section 2.2, the polynomials \(\{1, x, x^2, \dots, x^n\}\) form an ordered basis for \(\mathcal{P}_n\) (the standard basis for \(\mathcal{P}_n\)). According to Definition 3.10, the coordinate vector for the polynomial \(p(x)\) in the standard basis is, then,

```
[a_0, a_1, \dots, a_n]^t
```

Thus, for example, the coordinate vector for \(p(x) = 2 - 3x + x^3\) relative to the standard basis for \(\mathcal{P}_3\) is \([2, -3, 0, 1]^t\). We can, of course, use other bases for this space as well, as the next example shows.

**EXAMPLE 3.18** Let \(B = \{1, (x - 1), (x - 1)^2\}\) form an ordered basis for \(\mathcal{P}_2\). (a) What polynomial has \(B\) coordinate vector \([1, 2, 3]^t\)? (b) What is the \(B\) coordinate vector of \(p(x) = 3 - 2x + 5x^2\)?

Solution. The answer to (a) is simple:

```
p(x) = 1 + 2(x - 1) + 3(x - 1)^2
= 2 - 4x + 3x^2
```

For (b) we need to write \(p(x)\) as a linear combination of the basis elements. Since \(x = (x - 1) + 1\),

```
3 - 2x + 5x^2 = 3 - 2(x - 1) + 1] + 5[(x - 1) + 1]^2
= 3 - 2(x - 1) - 2 + 5[(x - 1)^2 + 2(x - 1) + 1]
= 6 + 8(x - 1) + 5(x - 1)^2
```

Hence, the \(B\) coordinate vector of \(p(x)\) is \([6, 8, 5]^t\).

In studying vector spaces other than \(\mathbb{R}^n\), we use the point and coordinate transformations rather than the point and coordinate matrices. For an ordered basis \(B\) of \(\mathbb{R}^n\), the point transformation is, by definition, the transformation \(T_{P_B}\) defined by multiplication by the point matrix \(P_B\), and the coordinate transformation is, by definition, the transformation \(T_{C_B}\) obtained by multiplication by the coordinate matrix \(C_B\). In order to avoid having subscripts on subscripts, we will usually denote these operators by \(T_P^B\) and \(T_C^B\), respectively. We define generalizations of these operators as follows: