# Box 18.1 Derivation of the Lagrange Form Directly from Newton's Interpolating Polynomial

The Lagrange interpolating polynomial can be derived directly from Newton's formulation. We will do this for the first-order case only Eq. (18.2.). To derive the Lagrange form, we reformulate the divided differences. For example, the first divided difference,

f[x_1, x_0] = \frac{f(x_1) - f(x_0)}{x_1 - x_0} (B18.1.1)

can be reformulated as

f[x_1, x_0] = \frac{f(x_1)}{x_1 - x_0} + \frac{f(x_0)}{x_0 - x_1} (B18.1.2)

which is referred to as the symmetric form. Substituting Eq. (B18.1.2) into Eq. (18.2) yields

f(x) = f(x_0) + \frac{x - x_0}{x_1 - x_0}f(x_1) + \frac{x - x_0}{x_0 - x_1}f(x_0)

Finally, grouping similar terms and simplifying yields the Lagrange form,

f(x) = \frac{x - x_1}{x_0 - x_1}f(x_0) + \frac{x - x_0}{x_1 - x_0}f(x_1)

# FIGURE 18.10

A visual depiction of the rationale behind the Lagrange polynomial. This figure shows a second-order case. Each of the three terms in Eq. [ 18.23] passes through one of the data points and is zero of the other two. The summation of the three terms must, therefore, be the unique second-order polynomial f_2(x) that passes exactly through the three points.

![](bbox=[0.45, 0.5, 0.8, 0.92])