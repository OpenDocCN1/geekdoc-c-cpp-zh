
![](img/a42cb4a0b97f32a3e3e0c3f2e94e4795_254_0.png)

Figure 7.3 Power option payoff approximated by payoff of a portfolio of five standard call options, based on the optimal control variate weights

control variates: Figure 7.3 plots the payoff of the power option and the payoff of a portfolio of the standard options, where the portfolio weights are given by the (estimated) optimal control variate weights \(\beta_N\). Clearly, whenever a target payoff can be closely approximated by a portfolio of control variate payoffs, the portfolio and the target will be closely correlated, and the portfolio will be an effective control variate. Conversely, as Figure 7.3 illustrates, the regression (7.57) will converge for the portfolio payoff to optimally (in a probability-weighted least squares sense) approximate the target payoff.

## 7.7 Pricing instruments with early exercise features

At each point in time at which an option permits early exercise, the value of the option is given by the greater of the early exercise price and the continuation value (i.e. the value of not exercising early and instead holding on to the option). When using binomial lattice models (Chapter 3) or finite difference schemes (Chapter 5), one can price the option by backward induction, and thus the continuation value is known whenever the early decision needs to be evaluated. When simulating a Monte Carlo path, the continuation value is not known — herein lies the difficulty of pricing American and Bermudan options by Monte Carlo methods. However, in high-dimensional problems — be it due to a large number of underlying assets or due to the nature of the stochastic model — Monte Carlo simulation remains the primary numerical method.

Also, as we will see below, once we are able to determine (an approximation for) the continuation value, we are in a position to also price path dependent options with early exercise features (including barrier options, Asian options and lookback options) in a generic manner that is straightforward to implement.

### 7.7.1 The regression-based algorithm

The most common approach to approximate the continuation value is to estimate it by regression on a set of basis functions of state variables on a Monte Carlo path. Methods of this type have been proposed by a number of authors, including Carrière (1996), Tsitsiklis and van Roy (1999) and Longstaff and Schwartz (2001). Given a Monte Carlo path, for each time point where early exercise is permitted we can look ahead and see what the value of holding on to the option would be – at the last early exercise time prior to maturity this is simply the discounted payoff at maturity on that path. However, at the time the option holder must make a decision whether or not to exercise early, only information on the path up to that point in time is available, summarised by a set of state variables.23 Thus we need a function that predicts the continuation value based on the realisation of the state variables. It is obtained by choosing a set of basis functions of the state variables, simulating a set of Monte Carlo paths (the training paths), and on these paths performing a linear regression of the realised discounted value of holding on to the option regressed on the values of the basis functions at the time of potential early exercise. Once the coefficients of this regression have been determined and we thus have a function which maps the values of the state variables at the time of potential early exercise to a (predicted) continuation value, this continuation value can be compared to the early exercise payoff in order to decide whether to exercise or not. This early exercise strategy is then used on a fresh (i.e. independent) set of Monte Carlo paths to yield an estimate for the option value.

As the early exercise strategy only uses information that would be available to the option holder at the time of exercise, it can be no better than the best possible (i.e. optimal) strategy based on available information. In other words, the approximation of the continuation value by regression on state variables results in a suboptimal exercise strategy, and the Monte Carlo estimator — in the absence of any other bias — will converge to a lower bound on the value of the option. The quality of the lower bound depends on how well the regression on the chosen set of basis functions approximates the conditional expectation of the discounted value of not exercising the option early — thus a better set of basis functions yields a higher option value. One should note that Longstaff and Schwartz (2001) use the same set of paths to conduct the regression and the calculation of the Monte Carlo estimator for the option value. In this case one can no longer make a definitive statement about the direction of the bias, though in practice it appears that the estimator is typically still biased low.

When reliable error bounds are required, it is better to ensure that the regression-based method described here converges to a lower bound: The correct value of an option with the possibility of early exercise can be written in terms of expectations under a risk-neutral measure

```
sup_\tau E[h_\tau(X_\tau)] \tag{7.67}
```

where X_\tau is the set of state variable at time \tau, h_\tau(X_\tau) is the discounted payoff resulting from exercise at time \tau, and \tau is a stopping time. If the decision to exercise at time \tau is based on a continuation value function estimated by regression on an independent (i.e. separate) set of training paths, \tau is a stopping time and the Monte Carlo estimator converges to E[h_\tau(X_\tau)] with

```
E[h_\tau(X_\tau)] \leq sup_\tau E[h_\tau(X_\tau)] \tag{7.68}
```

One could then make use of a dual formulation (established by Haugh and Kogan (2004) and Rogers (2002)) of the pricing problem to obtain an upper bound, given by

```
sup_\tau E[h_\tau(X_\tau)] \leq inf_M E[max_{k=1,...,m} (h_{t_k}(X_{t_k}) - M_{t_k})] \tag{7.69}
```

where the infimum is taken over martingales M under the risk-neutral measure, with initial value 0. The t_k, k = 1, ..., m, are the possible exercise times.

For M_t \equiv 0 \forall t, the expectation on the right-hand side of (7.69) corresponds to early exercise with perfect foresight, which is clearly an upper bound for the value of the option. However, this is not a very good upper bound, and the quality of the upper bound hinges on a good choice of the martingale M. One attractive, computationally tractable choice of M has been proposed by Belomestny, Bender and Schoenmakers (2009).

Many practical applications restrict themselves to the lower-bound, regression-based method, and this is the approach we will take here. Consider a set of financial variables X_i, i = 1, ..., N, observed at times T_k, k = 0, ..., K. Furthermore, denote by T_{k(j)}, 0 \leq k(j) \leq K the j-th time of potential exercise of an option (i.e. the option holder does not necessarily have the right of early exercise at all times T_k). For each early exercise time T_{k(j)}, 0 \leq k(j) < K, we will approximate the continuation value by a linear combination of n basis functions,

```
\( V(T_{K(j)}) = \sum_{\ell=1}^n c_{\ell j} \psi_{\ell j} \quad (7.70) \)

\( \psi_{\ell j} := \psi_{\ell} \left( \begin{matrix} T_{K(j)} \\ \{X_i(T_k)\} \end{matrix} \right) \quad \ell = 1, \dots, n \)
```

which is to say that the \(\psi_{\ell j}\) can, in general, be functions of time and the entire history of observed financial variables until time \(T_{K(j)}\). Following Longstaff and Schwartz (2001), the algorithm to estimate \(c_{\ell j}\) for each \(T_{K(j)}\) proceeds like this:

- **Step 1:** Generate **npaths** simulated Monte Carlo paths of the financial variables \(X_k\) observed at times \(T_k\). (These paths will be used to estimate the \(c_{\ell j}\) and then discarded.)

- **Step 2:** Initialise a vector \(y\) of length **npaths** with the option payoff at time \(T_K\) on each path, discounted to the last time point \(T_{K(j)} < T_K\) of potential early exercise. Set the "current" time \(t = T_{K(j)}\). The initial value of the index \(j\) is \(J\) (i.e. we will be proceeding by backward induction).

- **Step 3:** Calculate a vector \(e\) of length **npaths**, containing the payoff on each path if the option is exercised at time \(t\).

- **Step 4:** Determine the \(c_{\ell j}\) for all \(\ell = 1, \dots, n\) and the current \(j\) by least squares fit, i.e. choose the \(c_{\ell j}\) to minimise

```
\(\sum_{h=1}^{\text{npaths}} \left( y_h - V^{(h)}(T_{K(j)}) \right)^2 \quad (7.71)\)
```

where \(V^{(h)}(T_{K(j)})\) is given by (7.70) calculated using the realisations of \(X_i(T_k)\) on the \(h\)-th path.

- **Step 5:** Using the thus determined \(c_{\ell j}\), set each \(y_h\) to \(\max(e_h, V^{(h)}(T_{K(j)}))\) discounted to time \(T_{K(j-1)}\).

- **Step 6:** If \(T_{K(j)}\) is the earliest time of potential early exercise, stop. Otherwise, set \(j = j - 1\) and \(t = T_{K(j)}\), and go to Step 3.

Longstaff and Schwartz (2001) suggest that in the objective function (7.71), one may want to omit those paths for which \(e_h\) at the "current" time \(t\) is zero.

### 7.7.2 Implementation

As noted in the previous section, in order to guarantee that the Monte Carlo price for an option with early exercise features can be interpreted as a lower bound on the true price (as opposed to having uncertainty about the direction of the bias), it is recommended to conduct the procedure in two independent steps. First, the multivariate regression approximating the early exercise boundary is carried out on a set of simulated asset price paths (call these the _training paths_). The Monte Carlo price is then calculated by applying
