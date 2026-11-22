
## EXAMPLE 17.9 Gauss-Newton Method

Problem Statement. Fit the function \( f(x; a_0, a_1) = a_0(1 - e^{-a_1 x}) \) to the data:

| x | 0.25 | 0.75 | 1.25 | 1.75 | 2.25 |
|---|---|---|---|---|---|
| y | 0.28 | 0.57 | 0.68 | 0.74 | 0.79 |

Use initial guesses of \( a_0 = 1.0 \) and \( a_1 = 1.0 \) for the parameters. Note that for these guesses, the initial sum of the squares of the residuals is 0.0248.

Solution. The partial derivatives of the function with respect to the parameters are

\[
\frac{\partial f}{\partial a_0} = 1 - e^{-a_1 x} \tag{E17.9.1}
\]

and

\[
\frac{\partial f}{\partial a_1} = a_0 x e^{-a_1 x} \tag{E17.9.2}
\]

Equations (E17.9.1) and (E17.9.2) can be used to evaluate the matrix

\[
[Z_0] = \begin{bmatrix} 0.2212 & 0.1947 \\ 0.5276 & 0.3543 \\ 0.7135 & 0.3581 \\ 0.8262 & 0.3041 \\ 0.8946 & 0.2371 \end{bmatrix}
\]

This matrix multiplied by its transpose results in

\[
[Z_0]^T [Z_0] = \begin{bmatrix} 2.3193 & 0.9489 \\ 0.9489 & 0.4404 \end{bmatrix}
\]

which in turn can be inverted to yield

\[
([Z_0]^T [Z_0])^{-1} = \begin{bmatrix} 3.6397 & -7.8421 \\ -7.8421 & 19.1678 \end{bmatrix}
\]

The vector \(\{D\}\) consists of the differences between the measurements and the model predictions.

\[
\{D\} = \begin{bmatrix} 0.28 - 0.2212 \\ 0.57 - 0.5276 \\ 0.68 - 0.7135 \\ 0.74 - 0.8262 \\ 0.79 - 0.8946 \end{bmatrix} = \begin{bmatrix} 0.0588 \\ 0.0424 \\ -0.0335 \\ -0.0862 \\ -0.1046 \end{bmatrix}
\]

It is multiplied by \([Z_0]^T\) to give

\[
[Z_0]^T \{D\} = \begin{bmatrix} -0.1533 \\ -0.0365 \end{bmatrix}
\]

The vector \(\{\Delta A\}\) is then calculated by solving Eq. (17.35) for

\[
\Delta A = \begin{bmatrix} -0.2714 \\ 0.5019 \end{bmatrix}
\]

which can be added to the initial parameter guesses to yield

\[
\begin{Bmatrix} a_0 \\ a_1 \end{Bmatrix} = \begin{Bmatrix} 1.0 \\ 1.0 \end{Bmatrix} + \begin{Bmatrix} -0.2714 \\ 0.5019 \end{Bmatrix} = \begin{Bmatrix} 0.7286 \\ 1.5019 \end{Bmatrix}
\]

Thus, the improved estimates of the parameters are \(a_0 = 0.7286\) and \(a_1 = 1.5019\). The new parameters result in a sum of the squares of the residuals equal to 0.0242. Equation (17.36) can be used to compute \(\epsilon_0\) and \(\epsilon_1\) equal to 37 and 33 percent, respectively. The computation would then be repeated until these values fall below the prescribed stopping criterion. The final result is \(a_0 = 0.79186\) and \(a_1 = 1.6751\). These coefficients give a sum of the squares of the residuals of 0.000662.

A potential problem with the Gauss-Newton method as developed to this point is that the partial derivatives of the function may be difficult to evaluate. Consequently, many computer programs use difference equations to approximate the partial derivatives. One method is

\[
\frac{\partial f_i}{\partial a_k} \cong \frac{f(x_i; a_0, \dots, a_k + \delta a_k, \dots, a_m) - f(x_i; a_0, \dots, a_k, \dots, a_m)}{\delta a_k} \tag{17.37}
\]

where \(\delta = a\) small fractional perturbation.

The Gauss-Newton method has a number of other possible shortcomings:

- 1. It may converge slowly.
- 2. It may oscillate widely, that is, continually change directions.
- 3. It may not converge at all.

Modifications of the method (Booth and Peterson, 1958; Hartley, 1961) have been developed to remedy the shortcomings.

In addition, although there are several approaches expressly designed for regression, a more general approach is to use nonlinear optimization routines as described in Part Four. To do this, a guess for the parameters is made, and the sum of the squares of the residuals is computed. For example, for Eq. (17.31) it would be computed as

\[
S_r = \sum_{i=1}^n \{y_i - a_0(1 - e^{-a_1 x_i})\}^2 \tag{17.38}
\]

Then, the parameters would be adjusted systematically to minimize \(S_r\) using search techniques of the type described previously in Chap. 14. We will illustrate how this is done when we describe software applications at the end of Chap. 19.

## PROBLEMS

### 17.1 Given the data

| | | | | |
|---|---|---|---|---|
| 0.90 | 1.42 | 1.30 | 1.55 | 1.63 |
| 1.32 | 1.35 | 1.47 | 1.95 | 1.66 |
| 1.96 | 1.47 | 1.92 | 1.35 | 1.05 |
| 1.85 | 1.74 | 1.65 | 1.78 | 1.71 |
| 2.29 | 1.82 | 2.06 | 2.14 | 1.27 |

### 17.2 Given the data

| | | | | | | |
|---|---|---|---|---|---|---|---|
| 28.65 | 26.55 | 26.65 | 27.65 | 27.35 | 28.35 | 26.85 |
| 28.65 | 29.65 | 27.85 | 27.05 | 28.25 | 28.85 | 26.75 |
| 27.65 | 28.45 | 28.65 | 28.45 | 31.65 | 26.35 | 27.75 |
| 29.25 | 27.65 | 28.65 | 27.65 | 28.55 | 27.65 | 27.25 |

Determine (a) the mean, (b) the standard deviation, (c) the variance, (d) the coefficient of variation, and (e) the 95% confidence interval for the mean. (f) Construct a histogram using a range from 0.6 to 2.4 with intervals of 0.2.

Determine (a) the mean, (b) the standard deviation, (c) the variance, (d) the coefficient of variation, and (e) the 90% confidence interval for the mean. (f) Construct a histogram. Use a range from 26 to 32 with increments of 0.5. (g) Assuming that the distribution is normal and that your estimate of the standard deviation is valid, compute the range (that is, the lower and the upper values) that encompasses 68% of the readings. Determine whether this is a valid estimate for the data in this problem.

| x | 0.75 | 2 | 3 | 4 | 6 | 8 | 8.5 |
|---|---|---|---|---|---|---|---|
| y | 1.2 | 1.95 | 2 | 2.4 | 2.4 | 2.7 | 2.6 |

### 17.3 Use least-squares regression to fit a straight line to

| x | 0 | 2 | 4 | 6 | 9 | 11 | 12 | 15 | 17 | 19 |
|---|---|---|---|---|---|---|---|---|---|---|
| y | 5 | 6 | 7 | 6 | 9 | 8 | 7 | 10 | 12 | 12 |

Along with the slope and intercept, compute the standard error of the estimate and the correlation coefficient. Plot the data and the regression line. Then repeat the problem, but regress x versus y—that is, switch the variables. Interpret your results.

### 17.4 Use least-squares regression to fit a straight line to

| x | 6 | 7 | 11 | 15 | 17 | 21 | 23 | 29 | 39 | 37 |
|---|---|---|---|---|---|---|---|---|---|---|
| y | 29 | 21 | 29 | 14 | 21 | 15 | 7 | 7 | 13 | 0 |

Along with the slope and the intercept, compute the standard error of the estimate and the correlation coefficient. Plot the data and the regression line. If someone made an additional measurement of x = 10, y = 10, would you suspect, based on a visual assessment and the standard error, that the measurement was valid or faulty? Justify your conclusion.

### 17.5 Using the same approach as was employed to derive Eqs. (17.15) and (17.16), derive the least-squares fit of the following model:

$y = a_1 x + e$

That is, determine the slope that results in the least-squares fit for a straight line with a zero intercept. Fit the following data with this model and display the result graphically:

| x | 2 | 4 | 6 | 7 | 10 | 11 | 14 | 17 | 20 |
|---|---|---|---|---|---|---|---|---|---|
| y | 1 | 2 | 5 | 2 | 8 | 7 | 6 | 9 | 12 |

### 17.6 Use least-squares regression to fit a straight line to

| x | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|
| y | 1 | 1.5 | 2 | 3 | 4 | 5 | 8 | 10 | 13 |

- (a) Along with the slope and intercept, compute the standard error of the estimate and the correlation coefficient. Plot the data and the straight line. Assess the fit.

- (b) Recompute (a), but use polynomial regression to fit a parabola to the data. Compare the results with those of (a).

### 17.7 Fit the following data with (a) a saturation-growth-rate model, (b) a power equation, and (c) a parabola. In each case, plot the data and the equation.

### 17.8 Fit the following data with the power model (y = ax^b). Use the resulting power equation to predict y at x = 9;

| x | 2.5 | 3.5 | 5 | 6 | 7.5 | 10 | 12.5 | 15 | 17.5 | 20 |
|---|---|---|---|---|---|---|---|---|---|---|
| y | 13 | 11 | 8.5 | 8.2 | 7 | 6.2 | 5.2 | 4.8 | 4.6 | 4.3 |

### 17.9 Fit an exponential model to

| x | 0.4 | 0.8 | 1.2 | 1.6 | 2 | 2.3 |
|---|---|---|---|---|---|---|
| y | 800 | 975 | 1500 | 1950 | 2900 | 3600 |

Plot the data and equation on both standard and semi-logarithmic graph paper.

### 17.10 Rather than using the base-e exponential model (Eq. 17.22), a common alternative is to use a base-10 model,

$y = \alpha_1 10^{\beta_1 x}$

When used for curve fitting, this equation yields identical results to the base-e version, but the value of the exponent parameter ($\beta_1$) will differ from that estimated with Eq. 17.22 ($\beta_1$). Use the base-10 version to solve Prob. 17.9. In addition, develop a formulation to relate $\beta_1$ to $\beta_2$.

### 17.11 Beyond the examples in Fig. 17.10, there are other models that can be linearized using transformations. For example,

$y = \alpha_2 x e^{\beta_2 x}$

Linearize this model and use it to estimate $\alpha_2$ and $\beta_2$ based on the following data. Develop a plot of your fit along with the data.

| x | 0.1 | 0.2 | 0.4 | 0.6 | 0.9 | 1.3 | 1.5 | 1.7 | 1.8 |
|---|---|---|---|---|---|---|---|---|---|
| y | 0.75 | 1.25 | 1.45 | 1.25 | 0.85 | 0.55 | 0.35 | 0.28 | 0.18 |

### 17.12 An investigator has reported the data tabulated below for an experiment to determine the growth rate of bacteria k (per d), as a function of oxygen concentration c (mg/L). It is known that such data can be modeled by the following equation:

$k = \frac{k_{max} c^2}{c_s + c^2}$

where $c_s$ and \(k_{max}\) are parameters. Use a transformation to linearize this equation. Then use linear regression to estimate $c_s$ and \(k_{max}\), and predict the growth rate at c = 2 mg/L.

| c | 0.5 | 0.8 | 1.5 | 2.5 | 4 |
|---|---|---|---|---|---|
| k | 1.1 | 2.4 | 5.3 | 7.6 | 8.9 |
