
types of linear regression, simple linear regression (SLR) and multiple linear regression (MLR). The MLR model takes the form:

y = Xb + e,

where

y = \begin{pmatrix} y_1 \\ y_2 \\ \vdots \\ y_n \end{pmatrix}, X = \begin{pmatrix} 1 & x_{11} & \dots & x_{1p} \\ 1 & x_{21} & \dots & x_{2p} \\ \vdots & \vdots & \ddots & \vdots \\ 1 & x_{n1} & \dots & x_{np} \end{pmatrix}, b = \begin{pmatrix} b_0 \\ b_1 \\ \vdots \\ b_n \end{pmatrix}, e = \begin{pmatrix} e_1 \\ e_2 \\ \vdots \\ e_n \end{pmatrix},

where y is the dependent variable, x is the independent variable, b0 is the intercept, b is the slope, and e is the error term. This section will be concerned with an SLR model of the form:

y = f(x) = b0 + b1x, (15.1)

where the observed data satisfies the equations:

yi = b0 + b1xi + ei, (15.2)

Figure 15.1(a) shows a typical computed regression line, the observed data points (blue +), the predicted responses (black +) and the residuals. The basic idea is to minimize the sum of the squares of the residuals (SSR):

SSR = \sum_{i=1}^n e_i^2 = \sum_{i=1}^n (y_i - f(x_i))^2 ,

which is known as the method of ordinary least squares (OLS). The coefficient of determination, or R² value, is a goodness-of-fit statistic for regression analysis. Usually, larger values of R² indicate goodness-of-fit, however, there are many caveats, see [6] and [12], for example. There are two fantastic libraries for regression in Python, scikit-learn is widely used in machine learning and data science:

https://scikit-learn.org/stable/,

and covers regression, classification, clustering, dimensionality reduction, model selection and preprocessing, for example. For more in-depth analysis, the library statsmodels is a powerful package for estimation of statistical models, performing statistical tests, data exploration, and more:

https://www.statsmodels.org/stable/index.html.

Example 15.1.1. The file CO2_GDP_USA_Data.csv lists the data for the USA from 2000 to 2020, for carbon dioxide emissions per capita, column labelled “co2 per capita (metric tons)”, and gross domestic product per capita, column labelled “gdp per

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_225_0.png)

Figure 15.1. (a) Simple linear regression. (b) Simple linear regression for carbon dioxide emissions per capita, and gross domestic product per capita, for USA, in the years 2000 to 2020. In this case, the gradient \(b_1 = -0.00022269\), the \(y\)-intercept is 29.567819, the mean squared error is 0.6 and the \(R^2\) score is 0.86.

capita (USD).” Use Python to perform a linear regression analysis and plot the line of best fit for the data. Print out the results of OLS regression from the statsmodels library.

### Solution.

Program_15a.py uses the sklearn and the statsmodels libraries to produce Figures 15.1(b) and 15.2. The results are the same that would be produced using the statistics packages Minitab, R and SPSS, for example.

```
# Program_15a.py: Simple Linear Regression.
import matplotlib.pyplot as plt
import numpy as np
from sklearn import linear_model
from sklearn.metrics import mean_squared_error, r2_score
import pandas as pd
import statsmodels.api as sm
import seaborn as sns
sns.set()
data=pd.read_csv('CO2_GDP_USA_Data.csv')
data.head()
plt.rcParams["font.size"] = "20"
y = np.array(data['co2 per capita (metric tons)'])
x = np.array(data['gdp per capita (USD)']).reshape(-1, 1)
plt.scatter(x, y, marker = "+", color = "blue")
plt.ylabel("CO2 Emissions Per Capita (Tons)")
plt.xlabel("GDP Per Capita (USD)")
regr = linear_model.LinearRegression()
```

| | | | | | | | |
|---|---|---|---|---|---|---|---|---|
| Dep. Variable: | y | | R-squared (uncentered): | 0.924 | | | |
| Model: | OLS | | Adj. R-squared (uncentered): | 0.920 | | | |
| Method: | Least Squares | | F-statistic: | 243.7 | | | |
| Date: | Sun, 17 Apr 2022 | | Prob (F-statistic): | 1.15e-12 | | | |
| Time: | 08:05:32 | | Log-Likelihood: | -6410.0 | | | |
| No. Observations: | 21 | | AIC: | 130.1 | | | |
| Df Residuals: | 20 | | BIC: | 131.1 | | | |
| Df Model: | 1 | | | | | | |
| Covariance Type: | nonrobust | | | | | | |
| | coef | std err | t | P>|t| | [0.025, 0.975] | | |
| x1 | 0.0004 | 2.25e-05 | 15.611 | 0.000 | 0.000 | 0.000 | | |
| Omnibus: | 3.054 | | Durbin-Watson: | 0.030 | | | |
| Prob(Omnibus): | 0.217 | | Jarque-Bera (JB): | 1.289 | | | |
| Skew: | -0.113 | | Prob(JB): | 0.525 | | | |
| Kurtosis: | 1.808 | | Cond. No. | 1.00 | | | |

Warnings:
[1] Standard Errors assume that the covariance matrix of the errors is correctly specified.

Figure 15.2 OLS regression results from Program_15a.py. The details of the results can be investigated by reading the notes from the statsmodels URL.

```
reg.fit(x , y)
y_pred = reg.predict(x)
print("Gradient: \n", reg.coef_)
print("y-Intercept: \n", reg.intercept_)
print("MSE: %.2f"% mean_squared_error(y , y_pred))
print("R2 Score: %.2f"% r2_score(y , y_pred))
plt.plot(x , y_pred , color = "red")
plt.show()
sm.add_constant(x)
results = sm.OLS(y , x).fit()
print(results.summary())
```

### Statistical Tests used in Figure 15.2

- **Omnibus test:** Detects any of a broad range of departures from a specific null hypothesis.
- **Skew:** The degree of asymmetry observed in a probability distribution.
- **Kurtosis:** The degree to which data clusters in the tails or the peak of a frequency distribution.
- **Durbin-Watson:** The autocorrelation in the residuals.
- **Jarque-Bera:** A goodness-of-fit test to check whether the data have the kurtosis and skewness close to a normal distribution.

## 15.2 MARKOV CHAINS

A Markov chain is a stochastic process that describes a sequence of possible events where the probability of the next event is only dependent on the current event, and not how it got there. Future and past events are independent, and only conditional on the present event. Markov chains are extremely useful in data science and have a wide range of applications in ranking of websites in search engines, natural language processing (NLP) algorithms, marketing, financial stock price movement, Brownian motion in physics, information theory and computer performance evaluation, to name but a few. Readers are directed to [11], which covers stochastic stability, and [13] for more theory and applications. Readers may also be interested in hidden Markov chain models [5], where one may predict a sequence of unknown (hidden) events from a set of observed events. This section is restricted to discrete-time stochastic processes. A Markov chain can be represented by a directed graph, an example is illustrated in Figure 15.3, and a corresponding state transition matrix, T say, is listed as equation (15.3), in this case. The ijth element of T represents the conditional probability of the chain in state j given that it was in state i in the previous time interval. In general, a discrete-time Markov chain is a sequence of random variables X1, X2 ..., Xn, giving a transition probability:

```
P (Xn+1 = x | X1 = x1, X2 = x2, ..., Xn = xn) = P (Xn+1 = x | Xn = xn) ,
```

where the conditional probabilities are well defined, and P (X1 = x1, ... Xn = xn) > 0. To describe a Markov chain, an initial state distribution and transition probabilities

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_227_0.png)

Figure 15.3 (a) Markov chain directed graph, where circles represent workout events and the directed edges are probability transitions. (b) Convergence of the probability vector to the steady state vector; π = [0.17, 0.4, 0.3, 0.15], after five iterations, where pi are probabilities.

Table 15.1 Exercise logs from the last 60 workout sessions.

| Set | Cycle | Gym | Run | Swim | Total |
|---|---|---|---|---|---|
| Cycle | 2 | 4 | 1 | 3 | 10 |
| Gym | 1 | 5 | 8 | 1 | 15 |
| Run | 5 | 9 | 3 | 1 | 18 |
| Swim | 3 | 6 | 2 | 6 | 17 |
| Totals | 11 | 24 | 14 | 11 | 60 |

are required. Future states are computed using recursion, and can be used to calculate a stationary distribution, thus

```
v_{i+1} = v_i \times T,
```

where $v_i$ is a probability vector on the $i$th iterate, so, given an initial probability distribution, $v_0$ say:

```
v_1 = v_0 T, v_2 = v_1 T = (v_0 T) T = v_0 T^2, ..., v_n = v_0 T^n.
```

The stationary distribution, usually referred to as $\pi$, is defined by

```
\pi = \lim_{n \to \infty} v_0 T^n.
```

### Definition 15.2.1.

A Markov chain is called regular if all powers of the transition matrix $T$ have only positive non-zero elements. All regular Markov chains converge over time [17].

### Example 15.2.1.

An individual keeps a log of their workout transitions, cycling, going to the gym, running and swimming. Table 15.1 displays the results from the last 60 workouts. Plot a directed graph to represent the Markov chain, write down the transition matrix. Given that the starting probability vector is $v_0 = [0.25, 0.25, 0.25, 0.25]$, determine the steady state, and plot a graph showing convergence to the steady state.

### Solution.

From Table 15.1, the transition probabilities are easily calculated and displayed in Table 15.2. The corresponding transition matrix is given as an equation (15.3). Figure 15.3(a) shows the Markov chain diagram for the workout model of an individual who regularly cycles, goes to the gym runs and swims. Program\_15b.py is used to plot Figure 15.3(b) and also lists the probability vectors $v_0$ to $v_5$, where the system has reached a steady state. The probability vector $\pi$ is called the steady state vector of the Markov chain, and indicates the probabilities of being in the various states as time gets large.
