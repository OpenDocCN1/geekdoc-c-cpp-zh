are either controlled or measured, and they have one or more output responses. Commonly, we focus on one response. The mathematical model has adjustable parameters, and based on a set of values, we use the model to compute predictions to compare to the measured output response. By minimizing a fit criterion, typically the sum of squares of the differences between the model predictions and the response data, the model parameters are optimized. This is sometimes referred to as *model calibration*.

To describe the situation analytically, the model can be expressed as

```
y = f(x_1, ..., x_m, \beta_1, ..., \beta_k) (8.20)
```

where

y: response variable
x: input variable j
\(\beta_i\): model parameter l

For the purposes of fitting, models can be categorized as nonlinear or linear in their parameters. The latter can be described further by

```
y = \beta_0 + \beta_1 f_1(x_j, j=1,...,m) + \beta_2 f_2(x_j, j=1,...,m) + ... + \beta_k f_k(x_j, j=1,...,m) (8.21)
```

The first parameter, \(\beta_0\), is an intercept, and it is not always present. The linear form gives rise to the method of model fitting called *linear regression*, which is an efficient, one-time-through calculation. Methods for linear regression are built into Excel via the Data Analysis tools.

A very common linear model is one where the \(f_i\)’s in Equation 8.21 are a single independent variable, x, where \(f_i(x) = x^i\) for \(i = 0, 1, ..., k\). That is, the model is a simple polynomial in x.

```
y = \beta_0 + \beta_1 x + \beta_2 x^2 + ... + \beta_k x^k (8.22)
```

This is commonly called *polynomial regression*.

Another widely used linear model is one where the \(f_i\)’s in Equation 8.21 are where there are multiple independent variables, \(x_i\), where \(f(x) = x_i\) for \(i = 0, 1, ..., k\). That is, the model is,

```
y = \beta_0 + \beta_1 x_1 + \beta_2 x_2 + ... + \beta_k x_k (8.23)
```

This is commonly called *multiple regression*.

Finally, methods for nonlinear regression are based on minimization via iterative techniques. We can accomplish this with Excel using the Solver, as we will illustrate later in this section.