types of linear regression, simple linear regression (SLR) and multiple linear regression (MLR). The simple MLR model takes the form:

y = Xb + e,

where

y = \begin{pmatrix} y_1 \\ y_2 \\ \vdots \\ y_n \end{pmatrix}, X = \begin{pmatrix} 1 & x_{11} & \dots & x_{1p} \\ 1 & x_{21} & \dots & x_{2p} \\ \vdots & \vdots & \ddots & \vdots \\ 1 & x_{n1} & \dots & x_{np} \end{pmatrix}, b = \begin{pmatrix} b_0 \\ b_1 \\ \vdots \\ b_n \end{pmatrix}, e = \begin{pmatrix} e_1 \\ e_2 \\ \vdots \\ e_n \end{pmatrix},

where Y is the dependent variable, x is the independent variable, b0 is the intercept, b is the slope, and e is the error term. This section will be concerned with a SLR model of the form:

y = f(x) = b0 + b1x, (15.1)

where the observed data satisfies the equations:

yi = b0 + b1xi + ei, (15.2)

Figure 15.1(a) shows a typical computed regression line, the observed data points (blue +), the predicted responses (black +) and the residuals. The basic idea is to minimize the sum of the squares of the residuals (SSR):

SSR = \sum_{i=1}^n e_i^2 = \sum_{i=1}^n (y_i - f(x_i))^2 ,

which is known as the method of ordinary least squares (OLS). The coefficient of determination, or R2 value, is a goodness-of-fit statistic for regression analysis. Usually, larger values of R2 indicate goodness-of-fit, however, there are many caveats, see [6] and [12], for example. There are two fantastic libraries for regression in Python, scikit-learn is widely used in machine learning and data science:

https://scikit-learn.org/stable/,

and covers regression, classification, clustering, dimensionality reduction, model selection and preprocessing, for example. For more in-depth analysis, the library statsmodels is a powerful package for estimation of statistical models, performing statistical tests, data exploration, and more:

https://www.statsmodels.org/stable/index.html.

Example 15.1.1. The file CO2_GDP_USA_Data.csv lists the data for the USA from 2000 to 2020, for carbon dioxide emissions per capita, column labelled “co2 per capita (metric tons)”, and gross domestic product per capita, column labelled “gdp per