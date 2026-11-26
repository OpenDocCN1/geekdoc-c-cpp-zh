design as \(x^{\pi, N}(\omega|\theta)\), where \(\omega\) captures everything we used to perform the training given by \((S_0(\omega), W_1(\omega), \dots, W_T(\omega))\).

We then need to evaluate our design \(x^{\pi, N}(\omega|\theta)\) using the testing data captured in \(\widehat{W}\). Let \(\psi\) be a sample realization of \(\widehat{W}\), and just as we assumed that we have a sample system \(\Theta\) for \(\omega\), let's assume we create a set of sample outcomes of \(\widehat{W}\) given by \(\Psi = \{\psi^1, \dots, \psi^L\}\). Keep in mind that \(\widehat{W}\) represents any simulated information that we need to evaluate our design \(x^{\pi, N}\). It may be a set of random variables (patient attributes, weather, market conditions), and it may very represent information that evolves over time. In other words... anything.

Now we would write the estimate of the performance of the policy in a final reward setting as

```
\(\overline{F}^{\pi}(\theta) = \frac{1}{K} \frac{1}{L} \sum_{k=1}^K \sum_{\ell=1}^L F(x^{\pi, N}(\omega^k), \widehat{W}(\psi^\ell)). \quad (7.24)\)
```

# ## 7.4.4 Bringing them together

Equation (7.20) illustrates an online, or cumulative reward, objective function where we have to maximize total performance during the learning process. Equation (7.22) illustrates the offline, or final reward, objective function where we have to search for the best design that will work best on average after we fix the design. What is important at the moment is that both problems involve solving

```
\(\max_\theta F^\pi(\theta), \quad (7.25)\)
```

where \(F^\pi(\theta)\) is an unknown function which we can sample in a noisy way.

We can expand the objective in (7.25) to include a search over different classes of policies. Let \(\mathcal{F}\) represent the set of all possible types of policies, including the major classes (PFAs, CFAs, VFAs and DLAs), as well as different functions within each of these classes. Then let \(\Theta^f\) be the set of all possible parameter vectors \(\theta\) that correspond to whatever policy class \(f \in \mathcal{F}\) that we have chosen. In this case, we can write our optimization problem as

```
\(\max_{\pi=(f \in \mathcal{F}, \theta \in \Theta^f)} F^\pi(\theta). \quad (7.26)\)
```