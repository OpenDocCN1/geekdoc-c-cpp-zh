![](bbox=[0.04, 0.05, 0.26, 0.65])

first-order interpolating polynomial. It provides a means to predict intermediate values (that is, to interpolate) between given values u1 and u2 at the nodes.

Figure 31.3 shows the shape function along with the corresponding interpolation functions. Notice that the sum of the interpolation functions is equivalent to one.

In addition, the fact that we are dealing with linear equations facilitates operations such as differentiation and integration. Such manipulations will be important in later sections. The derivative of Eq. (31.2) is

```
\frac{du}{dx} = \frac{dN_1}{dx} u_1 + \frac{dN_2}{dx} u_2 (31.5)
```

According to Eqs. (31.3) and (31.4), the derivatives of the N's can be calculated as

```
\frac{dN_1}{dx} = - \frac{1}{x_2 - x_1} \quad \frac{dN_2}{dx} = \frac{1}{x_2 - x_1} (31.6)
```

and, therefore, the derivative of u is

```
\frac{du}{dx} = \frac{1}{x_2 - x_1} (-u_1 + u_2) (31.7)
```

In other words, it is a divided difference representing the slope of the straight line connecting the nodes.

The integral can be expressed as

```
\int_{x_1}^{x_2} u \, dx = \int_{x_1}^{x_2} N_1 u_1 + N_2 u_2 \, dx
```

Each term on the right-hand side is merely the integral of a right triangle with base x2 - x1 and height u. That is,

```
\int_{x_1}^{x_2} N u \, dx = \frac{1}{2} (x_2 - x_1) u
```

Thus, the entire integral is

```
\int_{x_1}^{x_2} u \, dx = \frac{u_1 + u_2}{2} (x_2 - x_1) (31.8)
```

In other words, it is simply the trapezoidal rule.

# Obtaining on Optimal Fit of the Function to the Solution.

Once the interpolation function is chosen, the equation governing the behavior of the element must be developed. This equation represents a fit of the function to the solution of the underlying differential equation. Several methods are available for this purpose. Among the most common are the direct approach, the method of weighted residuals, and the variational approach. The outcome of all of these methods is analogous to curve fitting. However, instead of fitting functions to data, these methods specify relationships between the unknowns in Eq. (31.2) that satisfy the underlying PDE in an optimal fashion.