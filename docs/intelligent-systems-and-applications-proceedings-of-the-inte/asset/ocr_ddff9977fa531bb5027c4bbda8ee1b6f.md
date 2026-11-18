extend the technique of multi-objective optimization in [3] to solve the particular problem of asset allocation in stock investment.

Among the multi-objective approaches that have been studied, NSGA-II proposed by Deb et al. [4] is a well-known fast and effective algorithm. In a nutshell, this method employs the so-called non-dominated sorting and crowding distance to produce satisfying solutions for multi-objectives. Non-dominated sorting is used to find the non-dominated solutions for the Pareto-optimal front. The crowding distance is used to select more significant solution from the Pareto-optimal front. For the instance of portfolio optimization, Hoklie and Zuhal [5] used Markowitz's method [11] and the two objectives of return and risk to solve the problem of multi-objective portfolio construction. They employed the GA to search for the optimal weights of the assets, which provides us with some insight to the setting of the parameters for the GA. Nonetheless, their method is not a multi-objective optimization approach in the typical sense.

On the other hand, Li and Xu [10] proposed a more sensible multi-objective portfolio selection model using fuzzy returns and quantified the return, risk, and liquidity of a portfolio to select the candidate solutions. The problem of Li and Xu's study is the dataset they used covers only four years of stock data. Consequently it is difficult to conduct convincing statistical validation for the effectiveness of their model in the highly time-varying environment often seen in the financial market.

In this study, we propose a GA methodology that extends [3], along with some modifications to make it more suitable for solving the problem of asset allocation in finance. We will compare our method with the benchmark and the canonical Markowitz model. We also employ stock datasets of twenty years of time in order to offer more evidence for the effectiveness of our approach. Before presenting our proposed method, we provide a brief description for the Markowitz model for asset allocation in the next subsection.

# 3 Markowitz's Model

The method Markowitz proposed [11] provides the investment decision for asset allocation by the expected return and risk as follows. Assume p is a portfolio. Then its return and risk can be defined by Rp and \(\sigma_p^2\) shown below:

```
\(\sigma_p^2 = \sum_{j=1}^n \sum_{k=1}^n W_j W_k \sigma_{jk}.\) (1)

\(R_p = \sum W_j R_j,\) (2)

\(\sum_{j=1}^n W_j = 1, 0 \le W_j \le 1,\)
```

where Wj is the weight of stock j, Wk is the weight of another stock k, \(\sigma_{jk}\) is the covariance between stocks j and k, n is number of stocks in the portfolio p, Rj is the expected return of stock j in p, Rp is the expected return of p, and \(\sigma_p^2\) is the expected risk of p. The model would like to find a portfolio from a set of candidates to maximize the return and minimize the risk. That is, it would do the following: