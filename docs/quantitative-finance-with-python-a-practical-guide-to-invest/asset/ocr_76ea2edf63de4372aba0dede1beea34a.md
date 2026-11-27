The Merton model discussed here only incorporates a single type of debt. More recently, work has been done to try to account for more complex debt structures with different subordination levels. Additionally, research has been done to incorporate an uncertain default barrier into the model [163] as it is hard to pinpoint a single point that the firm's leadership will walk away. As we introduce an uncertain default barrier we will need to integrate over many possible default barriers, with some probabilistic model of the likelihood of each.

# 14.11.2 Hirsa-Madan Approach

Another approach to connecting equity and credit via equity volatility surfaces was proposed by Hirsa and Madan [96]. In this approach, we consider an augmented call and put payoff function that considers both the default and no default cases:

```
C(S_0, K, T) = (1-p)e^{-rT}\mathbb{E}[(S-K)^+] \qquad (14.54)
P(S_0, K, T) = (1-p)e^{-rT}\mathbb{E}[(K-S)^+] + pKe^{-rT} \qquad (14.55)
```

where $p$ is the default probability between trade initiation and expiry of the option and it is assumed that the value of the equity goes to zero in the event of default. In the no-default case, we are left with are familiar risk-neutral expectation that we can calculate by specifying a set of dynamics for the underlying stock. In the default case, we assume that the call price is worthless, whereas the put has significant value because the equity is worth zero.

In this augmented option pricing setup, the parameter $p$ then becomes another parameter to which we can calibrate our volatility surface. For example, we might postulate that the underlying dynamics follow a Variance Gamma model, or another model of our choice. In the case of the Variance Gamma model we would now have four parameters: $\vec{p} = \{\sigma, \theta, \nu, p\}$. Calibration of this augmented model can then be done using the techniques developed in chapter 9.

# 14.12 MORTGAGE BACKED SECURITIES

Mortgage backed securities (MBS) represent a large fraction of credit, and fixed income markets as a whole. MBS products are collateralized by an underlying pool of mortgages. As cashflows come in as homeowners make their mortgage payments, they are then distributed to MBS holders. The products traded in the MBS space may package these cashflows in many different ways. They range from simpler bond like structures, where the received mortgage payments are re-paid to investors in the form of principal, to more complex structures. Tranches are often created, as we saw earlier in the chapter on CDOs, making certain investors exposed to the first losses and giving other investors a buffer. This means that the holders of various MBS products have different claims on the underlying cashflows of the underlying mortgages. Unlike the previous CDOs that we have covered, however, we need to track more than just the losses. For example, we need to define how excess payments (often referred to as prepayments or curtailments) are distributed. Additionally, we need to define which