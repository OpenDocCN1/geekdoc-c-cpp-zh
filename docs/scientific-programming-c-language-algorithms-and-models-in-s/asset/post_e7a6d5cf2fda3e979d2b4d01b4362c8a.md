
parameters finding for which values of \( A \) and \( B \) the \( \chi^2 \) increases by 1 with respect to its minimum value. Compare these error estimates with the ones obtained with equations (8.7).

## 8.1.2 Interpolation with Lagrange polynomials

When we do not have a model describing the functional form of the data or we need to estimate the value of a mathematical function in points where its value is difficult to obtain, we interpolate it by means of polynomials. In this case, the interpolation problem consists in estimating the values of a given function \( f(x) \), given its values in a finite set of points \( \{x_i\} \), where \( i = 1, ..., n \), approximating it with another function \( L \).

The interpolating function \( L \) approximating the function \( f \) in the best way, depends, apart from the variable \( x \), on one or more parameters to be determined according to the specific interpolation method. We indicate them by \( \vec{a} \). \( L \), then, is a function of both \( x \) and \( \vec{a} \): \( L = L(x, \vec{a}) \). Obviously, we need to have that

\( L(x, \vec{a}) \simeq f(x) , \quad (8.8) \)

at least inside the interval \( [x_{min}, x_{max}] \), where \( x_{min} \) and \( x_{max} \) are, respectively, the minimum and maximum of the set \( \{x_i\} \). To find an interpolating function \( L(x, \vec{a}) \) adequately representing the unknown function \( f(x) \), we can proceed in the following way. First of all, we require the interpolating function \( L \) to be identically equal to \( f \) in the set of points \( \{x_i\} \equiv (x_1, x_2, ..., x_n) \) for which the value of \( f \) is known:

\( L(x_i, \vec{a}) \equiv f(x_i) , \quad \forall i = 1, ..., n. \quad (8.9) \)

We can always choose the function \( L(x) \) to be a linear combination of other functions \( \phi_i(x) \):

\( L(x, \vec{a}) \equiv \sum_{i=1}^n a_i \phi_i(x) , \quad (8.10) \)

where the coefficients \( a_i \) are determined by imposing the condition (8.9). The functions \( \phi_i \), unknown for the time being, can be chosen arbitrarily as long as they satisfy the condition (8.8). Thanks to this dose of arbitrariness, we can always require that

\(\phi_i(x_j) \equiv \delta_{ij}, \qquad (8.11)\)

where \(\delta_{ij}\), called the Kronecker symbol, is defined by the relation

\(\delta_{ij} = \begin{cases} 0 & \text{if } i \neq j, \\ 1 & \text{if } i = j. \end{cases}\)

The equation (8.11) fixes in this way the coefficients \(a_i\),

\(f(x_j) = L(x_j, \vec{a}) = \sum_{i=1}^n a_i \phi_i(x_j) = \sum_{i=1}^n a_i \delta_{ij} = a_j.\)

Again, thanks to the arbitrariness with which the functions \(\phi_i\) are defined, we can choose the following polynomials for them

\(\phi_i(x) \equiv \alpha \prod_{j \neq i} (x - x_j). \qquad (8.12)\)

This choice automatically satisfies the condition (8.11). Indeed, for each point \(x_j \neq x_i\) the value of the function \(\phi_i(x_j)\) is zero because at least one factor of the product is zero. Instead, for \(i = j\), we have

\(\phi_i(x_i) = \alpha \prod_{j \neq i} (x_i - x_j) \equiv 1 \Rightarrow \alpha = \prod_{j \neq i} \frac{1}{(x_i - x_j)}. \qquad (8.13)\)

By substituting (8.13) in (8.12) we have

\(\phi_i(x) = \prod_{j \neq i} \frac{x - x_j}{x_i - x_j}.\)

In this way we have determined all the necessary parameters to build the interpolating polynomial \(L(x, \vec{a})\), called the *Lagrange polynomial*. By substituting the expressions of \(a_i\) and \(\phi_i\) in (8.10) we obtain the explicit expression of the Lagrange polynomial of degree \(n-1\) approximating the function \(f(x)\) in the best way:

\(L_{n-1}(x, \vec{a}) = \sum_{i=1}^n f(x_i) \prod_{j \neq i} \frac{x - x_j}{x_i - x_j}. \qquad (8.14)\)

In the case \(n=2\) the interpolation is said to be linear because geometrically the polynomial represents the straight line passing through the two points, in the Cartesian plane, where the function \(f(x)\) is known. Indeed, the Lagrange polynomial of degree 1 is

\(L_1(x) = f(x_1) \frac{x-x_2}{x_1-x_2} + f(x_2) \frac{x-x_1}{x_2-x_1}.\)

We can easily check whether all required conditions are verified, and whether the formula corresponds to the straight line passing through the points \((x_1, f(x_1))\) and \((x_2, f(x_2))\).

Generally, the term interpolation is used when the point \(x\) where the function \(f(x)\) is to be evaluated belongs to the interval \([x_{min}, x_{max}]\), otherwise we talk about *extrapolation*.

In those cases, it is very important to know how to evaluate the maximum possible error we are making. It can be proven [Bachvalov (1977)] that, in the case of the Lagrange polynomials, the maximum error \(\Delta_n\), called *remainder*, due to the approximation of \(f(x)\) with \(L_{n-1}(x)\) is given by

\(\Delta_n = |f(x) - L_{n-1}(x)| \le \sup_{\xi \in [x_{min}, x_{max}]} \left| f^{(n)}(\xi) \frac{\Pi_{j=1}^n (x-x_j)}{n!} \right|, \quad (8.15)\)

where \(f^{(n)}(\xi)\) represents the \(n\)th derivative of \(f\) with respect to \(x\) computed in the point \(\xi\). Despite the fact that in many cases \(f\) is unknown, this formula is very useful. It tells us that the error diminishes like \(1/n!\) if the derivatives are limited. It also tells us that the error is zero in the points where the function is known (of course, only in those cases in which they are known with infinite precision). We can hope that the derivatives of the function to be interpolated are limited if we can consider it to be sufficiently regular. This latter remark makes us understand that not all functions lend themselves to be approximated by a polynomial.

It is extremely easy to write a C-function computing the Lagrange polynomial of a generic degree. The Listing 8.2 shows a function returning the value of \(L_{n-1}(x)\). It takes four input parameters: \(x\) (represented by the variable y), \(n\), a vector containing the coordinates \(x_i\) and one containing the values of the function \(f(x)\) to be interpolated computed in the points \(x_i\). Note the double cycle to compute the summation of the products. The variable P storing the current value of the product is initialized to 1 at each iteration, while S, a sum, is initialized to 0 outside the cycle.

```
double Lagrange(double y, int n, double *x, double *f) {
    double P, S = 0.;
    int i, j;
    for (i = 0; i < n; i++) {
        P = 1.;
        for (j = 0; j < n; j++) {
            if (j != i) {
                P *= (y - x[j]) / (x[i] - x[j]);
            }
        }
        S += P * f[i];
    }
    return S;
}
```

Listing 8.2 A function computing the interpolating Lagrange polynomial.

## Hands on 8.2 - Interpolation errors

![](img/570d1241c963f2cc16893c13be889b10_246_0.png)

Write a program comparing the values of a known function \(f(x)\) with the Lagrange polynomial \(L_{n-1}\) of degree \(n-1\) approximating it. Compute the difference \(R(x) = |f(x) - L_{n-1}(x)|\) while varying \(x\) and \(n\) and make plots of such a difference as a function of \(x\) and as a function of \(n\). Study how \(R(x)\) changes as a function of \(x\) and \(n\) (remember the error behaves like \(1/n!\)). For example, consider a regular function like \(\sqrt{x}\), \(x \in (0, 5)\), for \(1 \le n \le 5\). Observe what happens outside the interval \((0, 5)\). Next, consider other functions, such as a trigonometric one, in the same interval. Estimate the maximum errors using the relation (8.15). Compare this estimate to the numerical result.

## Hands on 8.3 - Interpolating experimental data

![](img/570d1241c963f2cc16893c13be889b10_246_1.png)

Bioassays are systems for toxicological assays to measure the action of certain substances based on the effect they have on living organisms. For example, the toxicity of some pesticides in marine waters is measured by determining the percentage \(p\) of anomalous larvae in bioassays of the embryos of certain bivalve shellfish (such as the *Mytilus Galloprovincialis*). Bioassays are calibrated by exposing \(N\) of them to a known solution of pesticides prepared in the laboratory, with a variable ratio of substance \(T_i\), \(i = 1, \dots, N\),
