
### 2.2.3 Complete Markets

Another pivotal concept in the pursuit of valuing complex derivative securities is that of a complete vs. incomplete market [157]. In a complete market, any contingent claim, regardless of complexity can be replicated. This ability to replicate these contingent claims will be central to our modeling efforts, and therefore this is an important distinction. An incomplete market, by contrast is one in which not every claim can be replicated. In this case, valuation of claims that we cannot replicate will be more complex, and will not be able to be done using the standard risk-neutral valuation framework that we develop.

### 2.2.4 Risk Neutral Valuation Equation

The first fundamental theorem of asset pricing [157] states that there is no arbitrage if and only if there exists a risk-neutral measure. In this risk-neutral measure, valuations of all replicable securities can be computed by discounting prices at the risk-free rate. This means that, in this case, asset prices can be written as:

$$S_0 = \tilde{\mathbb{E}} \left[ e^{-\int_0^T r_u du} S_T \right] \tag{2.1}$$

for a given risk-neutral measure \(\tilde{\mathbb{P}}\) and an interest rate process \(r\). Under this measure, \(\tilde{\mathbb{P}}\), the current stock price reflects the discounted risk-neutral expectation of all future cashflows.

Similarly, the price today, \(p_0\), of a contingent claim with payoff \(V(S_T)\) can be written as:

$$p_0 = \mathbb{E} \left[ e^{\int_0^T -r dr dt} V(S_T) \right] \tag{2.2}$$

In the case of a constant interest rate, this equation simplifies to:

$$p_0 = e^{-rT} \mathbb{E}[V(S_T)] \tag{2.3}$$

This risk-neutral valuation formula, built on replication and hedging arguments, will be one of the key pillars in our derivative modeling efforts, and as such, will be used frequently throughout the text.

### 2.2.5 Risk Neutral Discounting, Risk Premia & Stochastic Discount Factors

The use of risk-neutral discounting, and the corresponding risk-neutral measure is a noteworthy part of our framework that is worth emphasizing. As we can see from equation (2.2), discounting in a risk-neutral context is done via a deterministic function, which can easily be obtained from the current interest rate curve. Importantly, these discount factors are not state dependent, or stochastic. They are also based on the assumption that investors are risk-neutral. Said differently, they are built independently of investors varying risk preferences. This brings a great deal of convenience and simplicity to the risk-neutral valuation framework. If we were forced to incorporate investor risk preferences into our model, it would result in a different, more complex discount or drift term, that would vary not only from state to state, but also potentially from investor to investor. We would also then need to model the correlation structure between our stochastic discount factors, and the underlying asset that our derivative is based on.

In the next chapter, we transition to the physical measure where the assumption of risk-neutrality no longer holds. Instead, we will then have to incorporate investor preferences. Further, these investor preferences may be different from investor to investor, which will manifest itself in different utility functions. A share of Apple stock, for example, may provide one investor with more utility than another, if the payoffs for Apple are high in a particular state that the first investor values greatly. The amount of utility for a given security will be dependent on how risk averse they are which gives rise to the concept of a risk premia. Risk premia is a foundational concept in quantitative finance, and refers to the fact that investors may earn a premia for bearing risks that others are averse from. In this context, the discount factors that we compute will themselves be stochastic, and be functions of state and risk preferences. The fact that we are able to obviate these challenges associated with risk premia and risk preferences in the context of derivatives valuation is a fundamental point, and one that the reader is encouraged to think through.

## 2.3 BINOMIAL TREES

### 2.3.1 Discrete vs. Continuous Time Models

The study of stochastic processes is broken into discrete and continuous models. Continuous models rely on the same tools that we rely on in ordinary calculus problem, albeit updated to handle the stochastic nature of the processes we are working with. They assume that asset prices themselves are continuous processes, that can be traded and move instantaneously, rather than at set, discrete increments. In a discrete model, conversely, we might assume that prices move every d days, or every m minutes, but importantly the movements would be finite.

Of course, in practice markets actually trade more in alignment with discrete time models. Yet, in spite of this, quants have a tendency to gravitate toward continuous time models, and more work has been done building continuous models that closely resemble market dynamics. A significant reason for this is that, as quants, we have a more robust toolset for solving continuous problems (calculus) relative to discrete time problems (tree methods). Thus, working in a continuous time model is more mathematically convenient. This is analogous to calculus itself, where the assumption of the infinitesimal limit may likewise be unrealistic, however, it still provides a useful framework and accurate approximation for solving the problem of interest even as we relax the relevant assumptions. Nonetheless, in this section we detail the canonical discrete time tool for modeling a stochastic process, a binomial tree. We then move on to continuous stochastic processes, which are the focus of the remainder of the text.

### 2.3.2 Scaled Random Walk

Let's begin by building our first building block for stochastic calculus, a discrete random walk. A random walk is a stochastic process that is a martingale, meaning its expected future value is equal to the current value of the process. A random walk can be motivated by considering the example of flipping a fair coin with equal probability of heads and tails. Let's assume there is a process that moves up one if a head occurs and back one if a tail occurs. Mathematically, we can write this as:

$$X_t = \begin{cases} 1 & \text{if heads} \\ -1 & \text{if tails} \end{cases} \tag{2.4}$$

where since we are tossing a fair coin, p, the probability of a head is 0.5, as is the probability of tails, 1 − p. We further assume that each increment, Xi is independent. Readers may notice that this sequence of random variables, Xi, each follow a Bernoulli distribution. However, unlike the case considered in the supplementary materials, when the distribution took on 0 or 1 values, we now consider the case of ±1.

To construct a random walk, we can sum these independent Bernoulli increments, that is:

$$W_n = \sum_{i=1}^n X_i \tag{2.5}$$

Using the expected value and variance formulas presented in the supplementary materials, we can compute the mean and variance of the random walk process, W_n that we have created:

$$\mathbb{E}[W_n] = 0 \tag{2.6}$$
$$\text{var}(W_n) = \sum_{i=1}^n \text{var}(X_i) \tag{2.7}$$
$$= n \left( \mathbb{E}[X_i^2] \right) \tag{2.8}$$
$$= n \tag{2.9}$$

where in (2.7) we are using the independence property to eliminate the covariance terms. In the next line, we are using the definition of variance of the random variable Xi and, as we have shown, the mean is equal to zero, this term can be eliminated as well. Finally, in the last line, we use the fact that var(Xi) = (p)(1)^2 + (1-p)(-1)^2 = 1.

An unappealing feature of the random walk that we just created was that the variance is a function of the number of steps in our grid. In reality, this isn't a desirable quality, instead we will want it to be proportional to the length of time in our interval. For example, a path that spans one-year should intuitively have more variance than one that spans one-week, however, a path with 100 steps in a year should have the same variance as one with 500 steps that also spans a year.

To overcome this, let's create a grid that incorporates the timeframe that we are looking to model. Consider the grid defined by k, the number of total coin flips, or
