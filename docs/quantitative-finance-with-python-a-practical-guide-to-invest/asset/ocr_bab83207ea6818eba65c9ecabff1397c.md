forward rate is a martingale and then will employ Girsanov's theorem to calculate the drift terms of the additional forward rates. The LMM setup is generic enough to support various underlying SDEs in (13.45). Having said that, we must choose a set of dynamics such that the problem is tractable as a unified model. In the following sections, we provide an overview for how a Libor Market Model would be implemented in the case of log-normal and SABR dynamics, respectively. All of the details and practicalities of LMM implementations are beyond the scope of this book, instead the goal here is to provide a foundation and some intuition. Interested readers should consult [164] for more details.

# 13.10.2 Log-Normal Libor Market Model

Specifying log-normal dynamics leads to the following dynamics in LMM:

$$dF_t^i = \mu_i(t)dt + \sigma_t^i F_t^i dW_i(t)$$ (13.46)

where each forward rate would have a separate volatility, $\sigma_t^i$. When working with a log-normal LMM a set of $\sigma_t^i$'s need to be specified for each forward rate. Additionally, the correlations between each forward rate will also need to be specified:

$$\rho_{i,j} = Cov(dW^i(t), dW^j(t))$$ (13.47)

In practice, we will need to fit these parameters to a set of market data, as we saw in the calibration section of 9.

This choice of dynamics has many attractive properties, most notably analytical tractability. Additionally, use of a log-normal LMM will lead to Black's formula in (13.26) for pricing caplets & floorlets. Conversely, although a log-normal implementation will be useful for modeling the at-the-money volatility surface, it will not enable us to recover realistic market skews which will prevent us from fitting the entire volatility cube. To do this, a stochastic volatility model, such as SABR, can be used.

# 13.10.3 SABR Libor Market Model

The market standard for modeling the interest rate volatility cube is a Libor Market Model where each underlying forward rate is governed by a SABR model. In comparison to the log-normal LMM mentioned in the previous section, the advantage of SABR underlying dynamics is in their ability to match volatility smiles for the underlying Libor rates. In order to use SABR in the context of a unified Libor Market Model, we not only need to be able to solve one-dimensional SABR problems, we also need to be able to connect the SABR processes for the different forwards.

Fortunately, Rebonato and others [164] have created an enhanced SABR model that does just this: it connects the individual SABR models of the underlying forwards into a multi-dimensional model for all underlying rates. The SABR/LMM model is defined by the following SDE's: