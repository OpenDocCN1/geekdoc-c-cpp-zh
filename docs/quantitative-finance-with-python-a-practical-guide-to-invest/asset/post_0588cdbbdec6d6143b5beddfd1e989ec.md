
![](img/4b80eed2aec45e14a32c7bb728dac10f_506_0.png)

In addition to the analytical approach described in 17.2.4 for generating an efficient frontier, we can also generate an efficient frontier using simulation. In this approach, we simulate random weights for every individual asset, rescaling such that the portfolio are fully invested⁴, and compute the return and variance for each random portfolio. This results in the following scatter plot, where we can find points both on and inside the efficient frontier:

![](img/4b80eed2aec45e14a32c7bb728dac10f_506_1.png)

The random portfolios with the best risk/return characteristics would then define the efficient frontier in this methodology. As we can see in the above visualization, these two approaches lead to a similar and consistent efficient frontier.

## 17.2.6 Fully Invested Minimum Variance Portfolio

Another portfolio of interest is the fully-invested portfolio that has minimum variance. This is known as the **minimum variance portfolio**, and can be found analytically using the optimization techniques discussed in this text. In particular, the minimum variance portfolio is the solution to the following optimization problem:

```
min_w w^T C w (17.40)
s.t. w^T 1 = 1 (17.41)
```

If we omitted the constraint that the portfolio was fully invested, that is that the sum of the weights was equal to one, then we could simply set all weights equal to zero and achieve a portfolio with no variance. If we require the assets to be invested, however, the problem becomes more interesting. As the constraint in (17.40) is an equality constraint, we can use Lagrange Multipliers to find the necessary first-order condition for the minimum:

```
L = -w^T C w - lambda(w^T 1 - 1) (17.42)
∂L/∂w = 2Cw - lambda 1 = 0 (17.43)
∂L/∂lambda = w^T 1 - 1 = 0 (17.44)
```

It should also be noted that since the objective function is convex, and the constraint is linear, we know that the solution to the first-order condition above will be a unique global minimum. To find this, we can solve (17.43) and (17.44) for w and lambda, which yields the following optimal weights:

```
w = C^-1 1 / (1^T C^-1 1) (17.45)
```

This is a multi-dimensional, matrix based extension of the two asset case considered in (9.97). An important feature of the minimum variance portfolio is that it does not depend on expected returns for the underlying assets. We will see later that this is a useful feature. As we will see later in the chapter, the nature of estimation error in expected returns makes this a critical feature.

## 17.2.7 Mean-Variance Optimization with Inequality Constraints

As more realistic constraints are introduced into a mean-variance optimization framework, we will lose analytical tractability and instead will have to rely on iterative algorithms. When doing so, it is highly recommended that quants rely on pre-built optimization procedures instead of trying to create their own. Python, in particular has a robust set of optimization packages, as we have seen throughout the book. Most notably, the scipy and cvxpy libraries can be used to solve these types of optimization problems. Additionally, there are several professional, commercial optimizers that can be leveraged to solve more complex problems. IpOpt, in particular, is an interior point optimization algorithm that is robust and highly recommended if it is required to go beyond the scope of Python's built-in packages. In the next section, we detail some of the most common constraints that are applied when leveraging mean-variance techniques in practice.

## 17.2.8 Most Common Constraints

So far, the only constraints that we have seen utilized in a mean-variance optimization problem are fully invested constraints. In practice, however, realistic optimization problems require the inclusion of several additional constraints, some of which may be equality constraints and others that might be inequality constraints. The following list details some of the constraints that are most common to embed in a portfolio optimization problem:

- **Long Only Constraint**: For many institutions, short positions are either not allowed or significantly restricted. In these cases, such as mutual funds, they may only hold long positions resulting in \(w_i > 0\) constraints for each asset \(i\).
- **Maximum Book Size or Leverage Constraint**: When short positions are allowed, we may want to constrain how much total exposure we have by constraining the sum of the absolute value of our weights: \(\sum_i |w_i| \le B\) where \(B\) is the maximum allowable book size. Alternatively, we could relax our fully invested constraint and instead include a leverage constraint that measures the sum of the weights\(^4\), and compares it to a predefined threshold.
- **Market Exposure Constraint**: We may want to define acceptable ranges of overall market exposure. In some cases, we may want to have no market exposure, whereas in other cases we might have a given lower and upper bound.
- **Factor Exposure Constraint**: Similar to a market exposure constraint, we may also want to limit the amount of exposure we have to additional risk factors.
- **Tracking Error Constraint**: Instead of limiting a portfolio's overall level of volatility we may instead want to limit its relative volatility measured against a benchmark. This is referred to as tracking error and is a common task for fund managers.
- **Max Position Size Constraint**: Investors might want to limit how much weight they put in any individual asset. These limits may be based on the market capitalization of the underlying assets, and not wanting to own more than a certain amount of the equity, or may be based on a desire to not have a portfolio that is too concentrated.
- Turnover Constraint: To limit the amount the portfolio changes as we re-balance over time, and thus minimize transactions costs, we might want to include a constraint to minimize the deviation of the portfolio from its current weights. This type of constraint is known as a turnover constraint.
- Daily Volume Constraint: Investors might want to limit their trading in individual assets based on how much is traded on the asset over the ensuing period. This would look similar to a turnover constraint, however, would vary from asset to asset.

In the next few sections, we provide examples of how one might implement factor exposure, turnover and tracking error constraints, respectively.

## 17.2.9 Mean-Variance Optimization: Market or Factor Exposure Constraints

One frequently used constraint to include in an optimization would be to limit the \(\beta\) of our portfolio either to the overall market or to another risk factor, such as the size and value factors defined by Fama-French [74] [75]. To do this, we would begin by measuring the sensitivity of each asset in the optimization to the desired factor or market variable. We could then define a vector, \(\beta\), that holds the sensitivity, or beta of each asset to the factor. For a given set of weights, we know that the factor exposure for the portfolio would then simply be: \(\beta_p = w^T \beta\) where \(\beta_p\) is the beta of the portfolio to the risk factor.

Mathematically, this might lead to the following optimization problem if we consider the case where exposure to a factor must be within a given range:

```
min_w w^T C w (17.46)
s.t. w^T R = \hat{R} (17.47)
w^T 1 = 1 (17.48)
\beta_l \le w^T \hat{\beta} \le \beta_u (17.49)
```

where \(\beta_l\) is the minimum allowable beta, \(\beta_u\) is the maximum allowable beta and \(\hat{\beta}\) is a vector of market betas for each instrument in the optimization. Importantly, \(\hat{\beta}\) is assumed to be determined exogenously and is a constant within the optimization.

In this case we have considered the case where \(\beta\) within a range is suitable, meaning that we have formulated the new constraints as inequality constraints. We could, alternatively, choose to have zero exposure to a factor, in which case the inequality constraints above could be replaced by a single equality constraint.

## 17.2.10 Mean-Variance Optimization: Turnover Constraint

Another frequently used constraint is that of a turnover constraint. This type of constraint discourages the portfolio trading activity, and the transactions costs associated with it. A turnover constraint could be formulated in a few different ways. It could be added as an additional term to the objective function, which would discourage but not forbid turnover. Instead, we may choose to forbid turnover in excess of a certain
