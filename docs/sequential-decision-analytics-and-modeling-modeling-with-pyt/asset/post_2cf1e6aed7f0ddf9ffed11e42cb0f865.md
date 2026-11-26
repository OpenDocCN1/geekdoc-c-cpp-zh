
"Chapter2_asset_selling_policy"^2 which provides parameters to be used by the python module.

- a) Simulate the policy for 200 time periods using the parameters:

```
\theta^{min} = 6,
\theta^{max} = 13,
T = 20.
```

- b) Perform a search for the best value of \theta^{min} and \theta^{max} by fixing \theta^{max} = 13, and then searching in increments of 1 for the best \theta^{min}. Then fix on that value of \theta^{min} and perform a similar search for \theta^{max} (enforce the constraint that \theta^{max} = \theta^{min} + 2).

### 2.9 — Consider a policy that understands that the price of the asset might be rising, which means that static buy-sell limits might not be effective. Assume that we forecast the price for time t + 1 using the fitted time series model

```
\bar{p}_t = 0.7p_t + 0.2p_{t-1} + 0.1p_{t-2}.
```

We are going to use \bar{p}_t as a forecast of p_{t+1} given what we know at time t.

- a) What is the state variable for this problem? If prices are discretized to the nearest 0.1, and prices are assumed to range between 0 and 100, what is the size of the state space?

- b) Assume we introduce the policy

```
X^{time-series}(S_t|\theta^{low}) = \begin{cases} 1 & \text{if } p_t < \bar{p}_t - \theta \text{ or } p_t > \bar{p}_t + \theta, \\ 1 & \text{if } t = T, \\ 0 & \text{otherwise.} \end{cases}
```

In this version of the policy, we are looking for sudden deviations from the expected price. Plot the graph of the objective function (contribution) vs. \theta. Comment on your plot. Note that while the state space is quite large, there is no change in the complexity of finding the best policy in this class.

(Hint: You would need to change the state variable, change the high-low policy, and create an outer loop over different values of \(\theta\) in the module DriverScript. You are encouraged to play around with your code and choose your own ranges of values. Include how long it took you to run your code with your choice of values.)

### 2.10 — (Continuing from Exercise 2.9) Imagine that our stock follows a seasonal pattern, suggesting that our buy-sell signals should be time-dependent. This means that we need to replace \(\theta\) with \(\theta_t\). Discuss how this would complicate our policy search process.

### 2.11 — (Continuing from Exercise 2.9) We might next feel that our buy-sell signal should depend on the price. For example, if prices are higher, we might feel that we look for a larger deviation from \(\tilde{p}_t\) in Equation (2.29) than if the prices were smaller. This means that we would replace the constant vector \(\theta\) with a function \(\theta(\tilde{p}_t)\).

- a) Describe a lookup table representation of \(\theta(\tilde{p}_t)\), and draw a graph depicting how you think this function might look. This would require discretizing \(\tilde{p}_t\) into, say, 10 ranges. How does this complicate the problem of searching for policies?

- b) Suggest a parametric form for \(\theta(\tilde{p}_t)\) that captures your intuition that \(\theta\) should be larger if \(\tilde{p}_t\) is larger? What parameters do you now have to search over?

## 3 Adaptive Market Planning

### 3.1 Narrative

There is a broad class of problems that involve allocating some resource to meet an uncertain (and sometimes unobservable) demand. Examples include:

- Stocking a perishable inventory (e.g. fresh fish) to meet a demand where leftover inventory cannot be held for the future.
- Stocking parts for high-technology manufacturing (e.g. jet engines) where we need to order parts to meet known demand, but where the parts may not meet required specifications and have to be discarded. So, we may need to order eight parts to meet the demand of five because several of the parts may not meet required engineering specifications.
- We have to allocate time to complete a task (such as driving to work, or allocating time to complete a project).
- We have to allocate annual budgets for activities such as marketing. Left-over funds are returned to the company.

The simplest problem involves making these decisions to meet an uncertain demand with a known distribution, but the most common applications involve distributions that are unknown and need to be learned. There may be other information such as the availability of forecasts of the demand, as well as dynamic information such as the market price for the fresh fish (which may be known or unknown before the resource decision is made).

This problem has been widely studied since the 1950's, originally known as the “single period inventory problem” but currently is primarily identified as the “newsvendor problem.” It is widely used as the canonical problem in optimization under uncertainty.

The newsvendor problem is typically formulated as

```
\(\max_x \mathbb{E}F(x, W) = \mathbb{E}(p\min\{x, W\} - cx), \quad (3.1)\)
```

where \(x\) is your decision variable that determines the amount of resource to meet the demand, and where \(W\) is the uncertain demand for the resource. We assume that we “purchase” our resource at a unit cost of \(c\), and we sell the smaller of \(x\) and \(W\) at a price \(p\) (which we assume is greater than \(c\)). The objective function given in Equation (3.1) is called the *asymptotic* form of the newsvendor problem.

If \(W\) was deterministic (and if \(p > c\)), then the solution is easily verified to be \(x = W\). Now imagine that \(W\) is a random variable with probability distribution \(f^W(w)\) (\(W\) may be discrete or continuous). Let \(F^W(w) = Prob(W \le w)\) be the cumulative distribution of \(W\). If \(W\) is continuous, and if we could compute \(F(x) = \mathbb{E}F(x, W)\), then the optimal solution \(x^*\) would satisfy

```
\(\frac{dF(x)}{dx}\bigg|_{x=x^*} = 0.\)
```

Now consider what is known as the *stochastic gradient*, where we take the derivative of \(F(x, W)\) assuming we know \(W\), which is given by

```
\(\frac{dF(x, W)}{dx} = \begin{cases} p - c & x \le W, \\ -c & x > W. \end{cases} \quad (3.2)\)
```

This is a gradient (that is, a derivative) of \(F(x, W)\) given the random variable \(W\), which is “stochastic” because it depends on the random variable $W$ which is revealed only after we choose $x$. This is the reason that $dF(x, W)/dx$ in Equation (3.2) is called a “stochastic gradient.” Taking expectations of both sides of (3.2) gives

```
\mathbb{E} \frac{dF(x, W)}{dx} = (p - c)Prob[x \le W] - cProb[x > W]
= (p - c)(1 - F^W(x)) - cF^W(x)
= (p - c) - pF^W(x)
= 0 \quad \text{for } x = x^*.
```

We can now solve for $F^W(x^*)$ giving

```
F^W(x^*) = \frac{p - c}{p}.
```

Thus, as $c$ decreases to 0, we want to place an amount $x^*$ that will satisfy demand with probability 1. As $c$ approaches $p$, then the optimal order quantity will satisfy demand with a probability approaching 0.

This means that we compute $(p - c)/p$, which is a number between 0 and 1, and then find the quantity $x^*$ that corresponds to the order quantity where the probability that the random demand is less than $x^*$ is equal to $(p - c)/p$.

We have just seen two situations where we can find the order quantity exactly: when we know $W$ in advance (we might call this the perfect forecast); or when we know the distribution of $W$. This result has been known since the 1950’s, sparking a number of papers for estimating the distribution of $W$ from observed data, handling the situation where we cannot observe $W$ directly when $x < W$ (that is, we only observe sales, rather than demand, a situation known as “censored demands”).

We are going to tackle the problem where the demand distribution is unknown. Our approach will be to use a sequential search algorithm given by

```
x^{n+1} = \max \left\{ 0, x^n + \alpha_n \left. \frac{dF(x, W^{n+1})}{dx} \right|_{x=x^n} \right\}, \quad (3.3)
```

where $\alpha_n$ is known as a *stepsize*. Our challenge will be to choose $\alpha_n$ at each iteration.

### 3.2 Basic model

#### 3.2.1 State variables

The state variable captures the information we have at time \( n \) that we need, along with the policy and the exogenous information, to compute the state at time \( n+1 \). For our search procedure in Equation (3.3), our state variable is given by

```
\( S^n = (x^n). \)
```

#### 3.2.2 Decision variables

The trick with this problem is recognizing the decision variable. It is tempting to think that \( x^n \) is the decision, but in the context of this algorithm, the real decision is the stepsize \( \alpha_n \). As with all of our sequential decision problems, the decision (that is, the stepsize) is determined by what is typically referred to as a stepsize rule, but is sometimes called a stepsize policy that we denote by \( \alpha^\pi(S^n) \).

Normally we introduce policies later, but to help with the understanding the model, we are going to start with a basic stepsize policy called a harmonic stepsize rule given by

```
\( \alpha^{harmonic}(S^n|\theta^{step}) = \frac{\theta^{step}}{\theta^{step} + n - 1}. \)
```

This is a simple deterministic stepsize rule, which means that we know in advance the stepsize \( \alpha_n \) once we know \( n \). Below we introduce a more interesting stochastic stepsize policy that requires a richer state variable.

We are also going to let \( X^\pi(S^n) \) be the value of \( x^n \) determined by stepsize policy \( \alpha^\pi(S^n) \).

#### 3.2.3 Exogenous information

The exogenous information is the random demand \( W^{n+1} \) for the resource (product, time or money) that we are trying to meet with our supply of product \( x^n \). We may assume that we observe \( W^{n+1} \) directly, or we may just observe whether \( x^n \le W^{n+1} \), or \( x^n > W^{n+1} \).
