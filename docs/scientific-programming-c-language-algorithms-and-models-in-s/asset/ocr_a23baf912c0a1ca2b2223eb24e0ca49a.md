parameters finding for which values of \( A \) and \( B \) the \( \chi^2 \) increases by 1 with respect to its minimum value. Compare these error estimates with the ones obtained with equations (8.7).

# ## 8.1.2 Interpolation with Lagrange polynomials

When we do not have a model describing the functional form of the data or we need to estimate the value of a mathematical function in points where its value is difficult to obtain, we interpolate it by means of polynomials. In this case, the interpolation problem consists in estimating the values of a given function \( f(x) \), given its values in a finite set of points \( \{x_i\} \), where \( i = 1, ..., n \), approximating it with another function \( L \).

The interpolating function \( L \) approximating the function \( f \) in the best way, depends, apart from the variable \( x \), on one or more parameters to be determined according to the specific interpolation method. We indicate them by \( \vec{a} \). \( L \), then, is a function of both \( x \) and \( \vec{a} \): \( L = L(x, \vec{a}) \). Obviously, we need to have that

```
\( L(x, \vec{a}) \simeq f(x) , \quad (8.8) \)
```

at least inside the interval \( [x_{min}, x_{max}] \), where \( x_{min} \) and \( x_{max} \) are, respectively, the minimum and maximum of the set \( \{x_i\} \). To find an interpolating function \( L(x, \vec{a}) \) adequately representing the unknown function \( f(x) \), we can proceed in the following way. First of all, we require the interpolating function \( L \) to be identically equal to \( f \) in the set of points \( \{x_i\} \equiv (x_1, x_2, ..., x_n) \) for which the value of \( f \) is known:

```
\( L(x_i, \vec{a}) \equiv f(x_i) , \quad \forall i = 1, ..., n. \quad (8.9) \)
```

We can always chose the function \( L(x) \) to be a linear combination of other functions \( \phi_i(x) \):

```
\( L(x, \vec{a}) \equiv \sum_{i=1}^n a_i \phi_i(x) , \quad (8.10) \)
```

where the coefficients \( a_i \) are determined by imposing the condition (8.9). The functions \( \phi_i \), unknown for the time being, can be chosen arbitrarily as long as they satisfy the condition (8.8). Thanks to this dose of arbitrariness, we can always require that