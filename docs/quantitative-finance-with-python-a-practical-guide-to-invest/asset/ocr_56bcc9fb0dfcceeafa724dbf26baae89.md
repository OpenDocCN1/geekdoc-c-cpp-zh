Said differently, the term $\frac{\partial \sigma}{\partial S}$ is itself dependent on the asset price and time meaning that the hedging portfolio that we created in (2.70) is dynamic. This is a fundamental distinction from the first chapter when we built hedging portfolios that are static and don't need to be modified over time. Here, rather than this static hedging argument we have a dynamic hedging portfolio that can be used to replicate the option by trading the underlying continuously, and in doing so removing the instantaneous risk at all time steps. The reader might also note that we are assuming we are able to hedge continuously, meaning we would need to be able to trade continuously to adjust our hedge, and also that there are no transactions costs as we implement or modify our hedge.

As we explore later in the text, the Black-Scholes PDE tells us some important things about the underlying dynamics of options valuations. In particular, for delta-hedged portfolios, it implies a fundamental relationship between $\frac{\partial^2 C}{\partial S^2}$, called gamma in the industry, and $\frac{\partial C}{\partial t}$, which is referred to as theta. This relationship, the interpretation of the Black-Scholes PDE, and numerical methods for solving PDEs are discussed in more detail in chapters 11 and 10, respectively.

Most of the PDEs that occur in finance cannot be solved analytically, and instead we need to resort to numerical methods. The Black-Scholes model, however, is an exception, as the repeated use of the change of variables technique enables us to obtain the celebrated Black-Scholes formula from the PDE in (2.76).

# 2.7.3 General Formulation: Feynman-Kac Formula

In the previous section, we detailed how to use a hedging and replication argument in order to take a specific SDE and convert it into a PDE. This PDE, as we saw, then defines the evolution of different contingent claims in the context of the stochastic model. It turns out, that the Feynman-Kac formula [113] can be used to establish a more general link between the expectation of a contingent claim and a corresponding partial differential equation.

To see this, let's again consider the generic SDE formulation in (2.34), that is:

```
$dS_t = \mu(S_t, t)dt + \sigma(S_t, t)dW_t$ (2.77)
```

Further, let's assume that there is a contingent claim or derivative structure that we are interested in modeling, whose discounted payoff can be written as:

```
$u(s, t) = \mathbb{E}_{S_t=s} \left[ e^{-\int_t^T b(s, \tau) d\tau} V(S_T) \right]$ (2.78)
```

where $b(s, \tau)$ is the discounting process and $V(S_T)$ is the payoff function for the derivative. Importantly, we assume that the payoff is only a function of the terminal price of the asset, as is the case for European style options. Additionally, while we have flexibility in how the payoff $V(S_T)$ is defined, we assume that it is known. For example, in the case of a European call, it would be $(S - K)^+$.