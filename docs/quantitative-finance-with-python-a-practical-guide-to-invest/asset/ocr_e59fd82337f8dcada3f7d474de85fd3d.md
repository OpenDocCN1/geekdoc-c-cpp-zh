In this chart we can see the data is scattered and doesn't fit perfectly to the regression line. We can also see, however, that as the regression line moved up or down on the y-axis, the line moves further away from the center of the data. Similarly, we can see the same phenomenon as we increase or decrease or decrease the slope of the regression line.

# 3.3.3 Multivariate Linear Regression

Of course, in practice we usually want to be able to rely on multiple explanatory variables to aid in our forecast of the dependent variable, Y. Along those lines, (3.4) can be generalized to include N explanatory variables using the following formula:

```
$$Y = \alpha + \sum_{i=1}^{N} \beta_i X^i + \epsilon$$ (3.7)
```

where as before \(\alpha\) is the intercept of the regression and \(\beta_i\) is now the coefficient with respect to explanatory variable \(i\). It should be noted that we now have \(N\) \(\beta\)’s to estimate in our regression model in addition to the intercept, \(\alpha\). It can often be more convenient to express (3.7) in matrix form, which can be done via the following equivalent equation:

```
$$Y = X\beta + \epsilon$$ (3.8)
```

where \(\beta\) is now an \((N+1) \times 1\) vector of the following form:

```
$$\beta = \begin{pmatrix} \alpha \\ \beta_1 \\ \vdots \\ \beta_N \end{pmatrix}$$ (3.9)
```

It should be emphasized that the vector \(\beta\) now incorporates the intercept as well as the standard regression \(\beta\)’s. Similarly, as \(\beta\) has now been updated to incorporate the intercept, \(X\) will need to be updated such that it is the following \(M \times (N+1)\) matrix:

```
$$X = \begin{pmatrix} 1 & x_{1,1} & \dots & x_{1,N} \\ 1 & x_{2,1} & \dots & x_{2,N} \\ 1 & x_{i,1} & \dots & x_{i,N} \\ \vdots & \vdots & \ddots & \vdots \\ 1 & x_{N,1} & \dots & x_{N,N} \end{pmatrix}$$ (3.10)
```

where \(M\) is the number of observations of the dependent and explanatory variables. This means that \(X\beta\) is a \(M \times 1\) dimensioned vector matching the dimensions