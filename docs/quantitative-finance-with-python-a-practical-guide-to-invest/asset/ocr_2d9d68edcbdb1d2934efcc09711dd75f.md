```
\(\Phi(u) = e^{iu(\log(S_0) + (r - q + \omega)t)} \frac{\phi(-i\Psi_{VG}(u), t, \frac{1}{\nu}, \kappa, \theta, \lambda)}{\phi(-i\Psi_{VG}(-i), t, \frac{1}{\nu}, \kappa, \theta, \lambda)^{iu}} \quad (8.45)\)
\(\phi(u) = A(t, u)e^{B(t, u)g(0)} \quad (8.46)\)
\(A(t, u) = \frac{\exp(\frac{\kappa^2 \theta t}{\lambda})}{(\cosh(\frac{\gamma t}{2}) + \frac{\kappa}{\gamma}\sinh(\frac{\gamma t}{2}))^{\frac{2\theta}{\lambda^2}}} \quad (8.47)\)
\(B(t, u) = \frac{2iu}{\kappa + \gamma \coth(\frac{\gamma t}{2})} \quad (8.48)\)
\(\gamma = \sqrt{\kappa^2 - 2\lambda^2 iu} \quad (8.49)\)
\(\Psi_{VG}(u) = -\frac{1}{\nu} \log \left( 1 - i\theta \nu u + \frac{\sigma^2 \nu u^2}{2} \right) \quad (8.50)\)
```

where \(\Phi(u)\) is the characteristic function for the VGSA model evaluated at \(u\). Additionally, \(\Psi_{VG}(u)\) is the characteristic function of the Variance Gamma model and \(\phi\) is the characteristic function of the integral of the CIR process \(y(t)\). We will soon see how to leverage these characteristic functions to solve European option pricing problems.

# 8.3.6 Comments on Jump Processes

In this section we detailed a handful of relevant jump diffusion models that are commonly used in markets to explain volatility surface behavior. As we saw, jump processes are of particular use when trying to model extreme volatility skews of very short dated options. In these cases, we observe unreasonable levels of implied volatility that are required to match market prices. At heart, this is because forming continuous paths that travel sufficiently far to make the out-of-the-money options payoff in a short time requires massive levels of volatility. An alternative and perhaps better explanation is that the level of volatility is actually significantly lower and more reasonable, but that there is some positive probability of a jump occurring in the price process due to earnings, news, default, or other factors. Allowing jumps in a logical solution to this problem, and, in fact, a better fit of shorter dated skews are a strength of most jump-diffusion models.

The main drawbacks to working with jump models are the additional complexity required, and also the lack of intuitive, and potentially mean-reverting volatility processes. That is one reason that some models, such as SVJ and SVJJ have attempted to combine the desirable features of jump processes, with the mean-reverting stochastic volatility nature of Heston.

When working with jump diffusion models, we will find that the Fourier Transform techniques detailed in chapter 9 are particularly relevant. Fundamentally this is because closed-form solutions to these types of models are not available, and the PDF's of the model tend to be intractable. Fortunately, however, the characteristic function for many such jump process is known in closed-form and thus can easily be input into the FFT techniques we explore.