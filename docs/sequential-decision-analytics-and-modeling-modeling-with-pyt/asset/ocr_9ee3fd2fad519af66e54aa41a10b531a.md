where we still assume that the random noise \(\varepsilon_t\) is independent (and identically distributed) over time. We are also going to assume for the moment that we know the coefficients \(\eta = (\eta_0, \eta_1, \eta_2)\).

This price model requires a subtle change in our model, specifically the state variable. We are going to replace our old transition equation for prices, (2.2), with our new time series model given in (2.18). To compute \(p_{t+1}\), it is no longer enough to know \(p_t\), we now also need to know \(p_{t-1}\) and \(p_{t-2}\). Our state variable would now be given by

\(S_t = (R_t, p_t, p_{t-1}, p_{t-2}).\)

For the policies we have considered above, this does not complicate our model very much. Later, we are going to introduce policies where the additional variables represent a major complication.

# 2.6.2 Time series price process with learning

Now assume that our time series price process is given by

\(p_{t+1} = \bar{\eta}_0 p_t + \bar{\eta}_1 p_{t-1} + \varepsilon_{t+1},\) (2.19)

where \(\varepsilon \sim N(0, 4^2)\) and where \(\bar{\eta}_t = (\bar{\eta}_{t0}, \bar{\eta}_{t1})\) is our *estimate* of \(\eta\) given what we know at time \(t\) (in the previous section, we assumed \(\theta\) was known).

There are simple formulas that govern the updating of \(\bar{\eta}_t\) to \(\bar{\eta}_{t+1}\) given our estimates \(\bar{\eta}_t\) and the observation of the next price \(p_{t+1}\).

We first let

\(\bar{p}_t(p_t|\bar{\eta}_t) = \bar{\eta}_{t0}p_t + \bar{\eta}_{t1}p_{t-1}\)

be our estimate of \(p_{t+1}\) given what we know at time \(t\). The error in this estimate is given by

\(\hat{\varepsilon}_{t+1} = \bar{p}(p_t|\bar{\eta}_t) - p_{t+1}.\) (2.20)

Now let the vector \(\phi_t\) be the vector of explanatory variables in our price process which is given by

\(\phi_t = \begin{pmatrix} p_t \\ p_{t-1} \end{pmatrix}.\)