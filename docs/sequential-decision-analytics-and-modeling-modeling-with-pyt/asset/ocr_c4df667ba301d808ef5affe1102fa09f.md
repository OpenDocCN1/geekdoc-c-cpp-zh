We index each iteration of prescribing a medication by \( n \), starting at 0, which refers to the time before we have run any experiments. Assume that we always observe a patient for a fixed period of time (say, a month). If we try a drug \( x \) on a patient, we make a noisy observation of the true value \( \mu_x \) of the patient’s response to a medication. Assume we make a choice of drug \( x^n \) using what we know after \( n \) trials, after which we observe the outcome of the \( n+1^{st} \) trial, which we denote \( W^{n+1} \) (this is the reduction in the A1C level). This can be written

\( W^{n+1} = \mu_x + \epsilon^{n+1} \).

Remember that we do not know \( \mu_x \); this is a random variable, where \( \bar{\mu}_x^n \) is our current estimate of the mean of \( \mu_x \).

# 4.2.1 State variables

Our state variable is our belief about the random variable \( \mu_x \) which is the true effect of each drug on a particular patient after \( n \) trials. \( S^0 \) is the initial state, which we write as

\( S^0 = (\bar{\mu}_x^0, \bar{\sigma}_x^0)_{x \in \mathcal{X}} \),

where we also include in \( S^0 \) the assumption of normality, which remains through all the experiments. After \( n \) experiments, the state is

\( S^n = (\bar{\mu}_x^n, \bar{\sigma}_x^n)_{x \in \mathcal{X}} \),

where we no longer include the normality assumption because it is captured in our initial state (the distribution is static, so by convention we do not include it in the dynamic state variable).

Later, we are going to find it useful to work with the *precision* of our belief, which is given by

\( \beta_x^n = \frac{1}{(\bar{\sigma}_x^n)^2} \).

We can then write our state variable as

\( S^n = (\bar{\mu}_x^n, \beta_x^n)_{x \in \mathcal{X}} \).

We are using what is known as a *Bayesian belief model*. In this model, we treat the unknown value of a drug, \( \mu_x \), as a random variable with initial prior distribution given by \( S^0 \). After \( n \) experiments with different drugs, we obtain the *posterior distribution* of belief \( S^n \).