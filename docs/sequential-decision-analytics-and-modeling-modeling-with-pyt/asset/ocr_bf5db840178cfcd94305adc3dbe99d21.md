Assume for simplicity that the price process evolves as follows:

\(p_{t+1} = \left\{ \begin{array}{ll} p_t - 1 & \text{with probability 0.2,} \\ p_t & \text{with probability 0.6,} \\ p_t + 1 & \text{with probability 0.1.} \end{array} \right.\)

+   a) Rewrite the five elements of the model that you originally provided in Exercise 3.15, part (a). Note that instead of looking for \(x_t\), you are now looking for \(x_t(p_t)\). This means that instead of looking for a scalar, we are now looking for a function.

+   b) We are going to start by representing \(x_t(p_t)\) as a lookup table function, which means that we are going to discretize \(p_t\) into a set of discrete prices (0, 1, 2, ..., 50). Without doing any coding, describe the steps of the method you would use to estimate the function \(x_t(p_t)\) (your description has to be careful enough that someone could write code from it). Compare the complexity of this problem to the basic model.

+   c) Repeat (b), but instead of a lookup table for \(x_t(p_t)\), approximate the functional form for the policy using

\(x_t(p_t|\theta) = \theta_0 + \theta_1 p_t + \theta_2 \ln p_t + \theta_3 \exp \{ \theta_4 p_t \}.\)

Again describe the steps of an adaptive algorithm to find \(\theta\).

# Programming questions

These exercises use the Python module *AdaptiveMarketPlanning*.¹

3.15 — A major industrial gas company, which converts air to liquefied oxygen and nitrogen, has to sign contracts for natural gas for the production of electricity. The contracts provide a quantity of gas for the upcoming month, signed a month in advance. Let \(W_{t+1}\) be the demand for electricity, in mega-watt-hours) for month \(t+1\), and let \(x_t\) be the quantity of gas, decided at the beginning of month \(t\), to be purchased in month \(t+1\) (we could have indexed this \(x_{t+1}\)). Assume that we purchase gas (normally measured in units of millions of btus) at a price of $20 per equivalent megawatt-hour (mwh), and sell