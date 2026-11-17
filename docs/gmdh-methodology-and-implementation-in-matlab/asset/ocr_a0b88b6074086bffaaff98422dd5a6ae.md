expressed by the series functions of Volterra which is the discrete analogous of the polynomial of Kolmogorov-Gabor, as we can see in Eq. (2.5):

```
$$y = a + \sum_{i=1}^m b_i x_i + \sum_{i=1}^m \sum_{j=1}^m c_{ij} x_i x_j + \sum_{i=1}^m \sum_{j=1}^m \sum_{k=1}^m d_{ijk} x_i x_j x_k + \cdots,$$ (2.5)
```

where $\{x_1, x_2, x_3, ...\}$ are inputs, $\{a, b, c, ...\}$ are polynomials coefficients and $y$ is the node output.

The columns of input matrix can be independent changeable; functional forms or terms of finite differences, moreover, can be used in other nonlinear reference functions. The methods still allow simultaneously finding the model structure and the output system dependence as a function of the most important inputs system values.

# 2.1. General Description of the GMDH Algorithm

In this section, the basic GMDH algorithm implementation will be described. The following procedure is used for a given set of $n$ observations of the $m$ independent variables $\{x_1, x_2, ..., x_m\}$ and their associated matrix of dependent values $\{y_1, y_2, ..., y_n\}$ [4].

+   - Subdivide the data into two subsets: one for training and other for testing.

+   - Compute the regression polynomial using Eq. (2.6), for each pair of input variables $x_i$ and $x_j$ and the associated output $y$ of the training set which best fits the dependent observations $y$ in the training set. From the observations, $m(m-1)/2$ regression polynomials will be computed from the observations

```
$$y = A + Bx_i + Cx_j + Dx_i^2 + Ex_j^2 + Fx_ix_j.$$ (2.6)
```

+   - Evaluate the polynomial for all $n$ observations for each regression. Store these $n$ new observations into a new matrix $Z$. The other columns of $Z$ are computed in a similar manner. The $Z$ matrix can be interpreted as new improved variables that have better predictability than those of the original generation $x_1, x_2, ..., x_m$.