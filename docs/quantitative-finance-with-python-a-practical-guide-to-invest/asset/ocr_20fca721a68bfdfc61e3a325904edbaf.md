where in the second line we are changing our probability measure from \(\phi(x)\) to \(\phi_g(x)\) and in the last step we are writing our payoff as an expectation against this probability measure \(\phi_g(x)\).

Therefore, we can compute our estimator in a different probability measure, \(g(X)\), and apply an adjusted payoff function \(F(X)\frac{\phi(X)}{\phi_g(X)}\). That leaves us with the following importance sampling estimator:

```
\(\tilde{\theta} = \frac{1}{N} \sum_{i=1}^N F(X_i) \frac{\phi(X_i)}{\phi_g(X_i)}\) (10.47)
```

where the ratio \(\frac{\phi(X_i)}{\phi_g(X_i)}\) can be thought of as the term that adjusts the probabilities back to the original measure.

# Common Random Numbers:

The final variance reduction technique that we cover is the use of common random numbers. The idea behind common random numbers [95] is to reuse the same random numbers instead of creating new samples for different parts of related calculations. If done properly, doing so reduces a source of noise in the underlying calculations, leading to smaller sampling errors. The canonical example of common random numbers is for calculation of Greeks\(^{12}\). In the context of a simulation algorithm, Greeks are traditionally computed via finite differences. As an example, to calculate \(\Delta\) via finite differences we would use the following formula:

```
\(\Delta = \frac{P(S + \Delta S, \vec{p}) - P(S - \Delta S, \vec{p})}{2\Delta S}\) (10.48)
```

where \(\Delta S\) is the shift amount, \(P(S, \vec{p})\) is the option price as a function of the asset price, \(S\), and \(\vec{p}\) is a vector of model parameters. Similar finite difference equations could be obtain for other first and second-order Greeks. More information on finite differences, including the derivation of the above first-order central difference calculation, is presented in 10.3.3.

Importantly, when using finite differences a derivative is calculated by evaluating the function at a set of nearby points with slightly modified parameters. In the case of delta, these evaluations are of the option price at two different levels of the current asset price, namely \(S + \Delta S\) and \(S - \Delta S\). In this context we assume that the option pricing function, \(P(S + \vec{p})\) is estimated via a simulation algorithm, that is via a set of generated paths. A natural question then is whether we should use the same set of paths when computing \(P(S + \Delta S, \vec{p})\) and \(P(S - \Delta S, \vec{p})\). The Common Random Numbers technique suggests that we should indeed use the same random samples for each calculation, as it will reduce the variance in our estimate of delta. In contrast, if we were to generate new samples for \(P(S + \Delta S, \vec{p})\) and \(P(S - \Delta S, \vec{p})\), part of the difference would be due to differences in the random samples and part would be due to the legitimate change in option value as the asset price changes. If we can neutralize the first source of deviation, we obtain a more precise estimate of the sensitivity.