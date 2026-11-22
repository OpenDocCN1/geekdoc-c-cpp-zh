
Solution. The results of employing the algorithm in Fig. 18.7 to obtain a solution are shown in Fig. 18.8. The error estimates, along with the true error (based on the fact that ln 2 = 0.6931472), are depicted in Fig. 18.9. Note that the estimated error and the true error are similar and that their agreement improves as the order increases. From these results, it can be concluded that the fifth-order version yields a good estimate and that higher-order terms do not significantly enhance the prediction.

This exercise also illustrates the importance of the positioning and ordering of the points. For example, up through the third-order estimate, the rate of improvement is slow because the points that are added (at x = 4, 6, and 5) are distant and on one side of the point in question at x = 2. The fourth-order estimate shows a somewhat greater improvement because the new point at x = 3 is closer to the unknown. However, the most dramatic decrease in the error is associated with the inclusion of the fifth-order term using the data point at x = 1.5. Not only is this point close to the unknown but it is also positioned on the opposite side from most of the other points. As a consequence, the error is reduced by almost an order of magnitude.

The significance of the position and sequence of the data can also be illustrated by using the same data to obtain an estimate for ln 2 but considering the points in a different sequence. Figure 18.9 shows results for the case of reversing the order of the original data, that is, x0 = 3.5, x1 = 2.5, x2 = 1.5, and so forth. Because the initial points for this case are closer to and spaced on either side of ln 2, the error decreases much more rapidly than for the original situation. By the second-order term, the error has been reduced to less than εs = 2%. Other combinations could be employed to obtain different rates of convergence.

## FIGURE 18.8 The output of a program, based on the algorithm from Fig. 18.7 to evaluate ln 2.

```
NUMBER OF POINTS? 8
X( 0 ), Y( 0 ) = ? 1, 0
X( 1 ), Y( 1 ) = ? 4,1.3862944
X( 2 ), Y( 2 ) = ? 6,1.7917594
X( 3 ), Y( 3 ) = ? 5,1.6094379
X( 4 ), Y( 4 ) = ? 3,1.0986123
X( 5 ), Y( 5 ) = ? 2,0.6931472
X( 6 ), Y( 6 ) = ? 7,1.9459101
X( 7 ), Y( 7 ) = ? 3.5,1.2527630
```

INTERPOLATION AT X = 2

| ORDER | F(X) | ERROR |
|---|---|---|
| 0 | 0.00000 | 0.462098 |
| 1 | 0.462098 | 0.103746 |
| 2 | 0.565844 | 0.062924 |
| 3 | 0.628769 | 0.046953 |
| 4 | 0.675722 | 0.021792 |
| 5 | 0.697514 | -0.003616 |
| 6 | 0.693898 | -0.000459 |
| 7 | 0.693439 | |

![](img/fc7b42e05f5134f23c6670046af93d32_521_0.png)

## FIGURE 18.9 Percent relative errors for the prediction of ln 2 as a function of the order of the interpolating polynomial.

The foregoing example illustrates the importance of the choice of base points. As should be intuitively obvious, the points should be centered around and as close as possible to the unknown. This observation is also supported by direct examination of the error equation [Eq. (18.17)]. If we assume that the finite divided difference does not vary markedly along the range of the data, the error is proportional to the product: $(x - x_0)(x - x_1) \cdots (x - x_n)$. Obviously, the closer the base points are to x, the smaller the magnitude of this product.

## 18.2 LAGRANGE INTERPOLATING POLYNOMIALS

The Lagrange interpolating polynomial is simply a reformulation of the Newton polynomial that avoids the computation of divided differences. It can be represented concisely as

```
$f_n(x) = \sum_{i=0}^{n} L_i(x) f(x_i)$ (18.20)
```

where

\( L_i(x) = \prod_{j=0, j \neq i}^n \frac{x - x_j}{x_i - x_j} \) (18.21)

where \(\Pi\) designates the "product of." For example, the linear version (\(n = 1\)) is

\( f_1(x) = \frac{x - x_1}{x_0 - x_1} f(x_0) + \frac{x - x_0}{x_1 - x_0} f(x_1) \) (18.22)

and the second-order version is

\( f_2(x) = \frac{(x - x_1)(x - x_2)}{(x_0 - x_1)(x_0 - x_2)} f(x_0) + \frac{(x - x_0)(x - x_2)}{(x_1 - x_0)(x_1 - x_2)} f(x_1) + \frac{(x - x_0)(x - x_1)}{(x_2 - x_0)(x_2 - x_1)} f(x_2) \) (18.23)

Equation (18.20) can be derived directly from Newton's polynomial (Box 18.1). However, the rationale underlying the Lagrange formulation can be grasped directly by realizing that each term \(L_i(x)\) will be 1 at \(x = x_i\) and 0 at all other sample points (Fig. 18.10). Thus, each product \(L_i(x)f(x_i)\) takes on the value of \(f(x_i)\) at the sample point \(x_i\). Consequently, the summation of all the products designated by Eq. (18.20) is the unique \(n\)th-order polynomial that passes exactly through all \(n + 1\) data points.

## EXAMPLE 18.6 Lagrange Interpolating Polynomials

Problem Statement. Use a Lagrange interpolating polynomial of the first and second order to evaluate \(\ln 2\) on the basis of the data given in Example 18.2:

- \(x_0 = 1 \quad f(x_0) = 0\)
- \(x_1 = 4 \quad f(x_1) = 1.386294\)
- \(x_2 = 6 \quad f(x_2) = 1.791760\)

Solution. The first-order polynomial [Eq. (18.22)] can be used to obtain the estimate at \(x = 2\).

\( f_1(2) = \frac{2 - 4}{1 - 4} 0 + \frac{2 - 1}{4 - 1} 1.386294 = 0.4620981 \)

In a similar fashion, the second-order polynomial is developed as [Eq. (18.23)]

\( f_2(2) = \frac{(2 - 4)(2 - 6)}{(1 - 4)(1 - 6)} 0 + \frac{(2 - 1)(2 - 6)}{(4 - 1)(4 - 6)} 1.386294 + \frac{(2 - 1)(2 - 4)}{(6 - 1)(6 - 4)} 1.791760 = 0.5658444 \)

As expected, both these results agree with those previously obtained using Newton's interpolating polynomial.

## Box 18.1 Derivation of the Lagrange Form Directly from Newton's Interpolating Polynomial

The Lagrange interpolating polynomial can be derived directly from Newton's formulation. We will do this for the first-order case only Eq. (18.2.). To derive the Lagrange form, we reformulate the divided differences. For example, the first divided difference,

f[x_1, x_0] = \frac{f(x_1) - f(x_0)}{x_1 - x_0} (B18.1.1)

can be reformulated as

f[x_1, x_0] = \frac{f(x_1)}{x_1 - x_0} + \frac{f(x_0)}{x_0 - x_1} (B18.1.2)

which is referred to as the symmetric form. Substituting Eq. (B18.1.2) into Eq. (18.2) yields

f(x) = f(x_0) + \frac{x - x_0}{x_1 - x_0}f(x_1) + \frac{x - x_0}{x_0 - x_1}f(x_0)

Finally, grouping similar terms and simplifying yields the Lagrange form,

f(x) = \frac{x - x_1}{x_0 - x_1}f(x_0) + \frac{x - x_0}{x_1 - x_0}f(x_1)

## FIGURE 18.10

A visual depiction of the rationale behind the Lagrange polynomial. This figure shows a second-order case. Each of the three terms in Eq. [ 18.23] passes through one of the data points and is zero of the other two. The summation of the three terms must, therefore, be the unique second-order polynomial f_2(x) that passes exactly through the three points.

![](img/fc7b42e05f5134f23c6670046af93d32_523_0.png)

```
FUNCTION Lagrange(x, y, n, xx)
  sum = 0
  DOFOR i = 0, n
    product = 1
    DOFOR j = 0, n
      IF i != j THEN
        product = product*(xx - xj)/(xi - xj)
      ENDIF
    END DO
    sum = sum + product
  END DO
  Lagrange = sum
END Lagrange
```

## FIGURE 18.11 Pseudocode to implement Lagrange interpolation. This algorithm is set up to compute a single nth-order prediction, where n + 1 is the number of data points.

Note that, as with Newton's method, the Lagrange version has an estimated error of [Eq. (18.17)]

```
R_n = f[x, x_n, x_{n-1}, ..., x_0] \prod_{i=0}^n (x - x_i)
```

Thus, if an additional point is available at x = x_{n+1}, an error estimate can be obtained. However, because the finite divided differences are not employed as part of the Lagrange algorithm, this is rarely done.

Equations (18.20) and (18.21) can be very simply programmed for implementation on a computer. Figure 18.11 shows pseudocode that can be employed for this purpose.

In summary, for cases where the order of the polynomial is unknown, the Newton method has advantages because of the insight it provides into the behavior of the different-order formulas. In addition, the error estimate represented by Eq. (18.18) can usually be integrated easily into the Newton computation because the estimate employs a finite difference (Example 18.5). Thus, for exploratory computations, Newton's method is often preferable.

When only one interpolation is to be performed, the Lagrange and Newton formulations require comparable computational effort. However, the Lagrange version is somewhat easier to program. Because it does not require computation and storage of divided differences, the Lagrange form is often used when the order of the polynomial is known a priori.

## EXAMPLE 18.7 Lagrange Interpolation Using the Computer

Problem Statement. We can use the algorithm from Fig. 18.11 to study a trend analysis problem associated with our now-familiar falling parachutist. Assume that we have
