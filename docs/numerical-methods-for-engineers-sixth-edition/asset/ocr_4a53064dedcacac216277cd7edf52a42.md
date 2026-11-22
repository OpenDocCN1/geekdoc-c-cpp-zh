![](bbox=[0.26, 0.06, 0.86, 0.45])

# FIGURE 4.7 Graphical depiction of first-order error propagation.

or

\(\Delta f(\tilde{x}) \cong |f'(\tilde{x})| \Delta \tilde{x}\) (4.25)

where \(\Delta f(\tilde{x}) = |f(x) - f(\tilde{x})|\) represents an estimate of the error of the function and \(\Delta \tilde{x} = |x - \tilde{x}|\) represents an estimate of the error of x. Equation (4.25) provides the capability to approximate the error in f(x) given the derivative of a function and an estimate of the error in the independent variable. Figure 4.7 is a graphical illustration of the operation.

# EXAMPLE 4.5 Error Propagation in a Function of a Single Variable

Problem Statement. Given a value of \(\tilde{x} = 2.5\) with an error of \(\Delta \tilde{x} = 0.01\), estimate the resulting error in the function, \(f(x) = x^2\).

Solution. Using Eq. (4.25),

```
\(\Delta f(\tilde{x}) \cong (2)(2.5)^1(0.01) = 0.1875\)
```

Because \(f(2.5) = 15.625\), we predict that

```
\(f(2.5) = 15.625 \pm 0.1875\)
```

or that the true value lies between 15.4375 and 15.8125. In fact, if x were actually 2.49, the function could be evaluated as 15.4382, and if x were 2.51, it would be 15.8132. For this case, the first-order error analysis provides a fairly close estimate of the true error.