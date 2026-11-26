The transition function for the forecasts evolves according to

\(\bar{c}_{\ell+1,k\ell} = \bar{c}_{\ell k\ell} + \hat{\delta c}_{\ell+1,k\ell}.\) (6.2)

Finally, we update the physical state \(N_t\) using

\(N_{t+1} = \{j | x_{t,N_t,j} = 1\}.\) (6.3)

In other words, if we are at node \(i = N_t\) and we make the decision \(x_{tj} = 1\) (which requires that we be at node \(i\), since otherwise \(x_{tij} = 0\)), then \(N_{t+1} = j\).

The updating of \(\hat{c}_{t+1}\), Equation (6.2) for the forecasts \(\bar{c}_{t+1}\) and Equation (6.3) for our physical state \(R_t\), make up our transition function

\(S_{t+1} = S^M(S_t, X^\pi(S_t), W_{t+1}).\)

# ## 6.2.5 Objective function

We now write our objective function as

\(\min_\pi \mathbb{E} \left\{ \sum_{t=0}^T \sum_{(i,j) \in \mathcal{N}} \hat{c}_{t+1,i,j} X^\pi(S_t) | S_0 \right\}.\) (6.4)

Note that our policy \(X^\pi(S_t)\) makes the choice of the next link we move to given what we know at time \(t\), captured by \(S_t\).

# ## 6.3 Modeling uncertainty

In practice, the dynamic updating of costs (and forecasts) come from real systems, which means they are data driven. When this is the case, we do not use a mathematical model of the link costs. The alternative is to have a mathematical model of the random information \(W^{t+1}\).

If we wish to run simulations, then we face the challenge of modeling the realization of the costs captured by \(\hat{c}_t\), as well as the sequence of forecasts. Considerable care has to be given to this model. First, the change in an estimate of \(\bar{c}_t\), which we represent by \(\hat{\delta c}_{t+1}\), has to be drawn from a distribution with mean 0. In addition, the realizations \(\hat{c}_{t+1}\) have to be drawn from a distribution with mean \(\bar{c}_t\).

We do not want to minimize the challenge of creating a realistic stochastic model. Changes in link costs arise from different sources, from