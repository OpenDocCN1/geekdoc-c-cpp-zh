then normalizing them so that

![](bbox=[0.43, 0.14, 0.61, 0.2])

Let \(\bar{Z}^n\) be the resulting \(k\)-dimensional vector. Now compute the sampling point using

![](bbox=[0.43, 0.26, 0.61, 0.28])

Note that in one dimension, we would have \(\bar{Z}^n = \pm \rho\).

An excitation policy - Here we again generate a \(k\)-dimensional perturbation vector \(Z^n\), where each element has mean 0 and variance 1, and then set

![](bbox=[0.43, 0.39, 0.61, 0.41])

While the optimum-deviation policy forces \(x^n\) to be a distance \(\rho\) from the optimum \(\bar{x}^n\), an excitation policy simply introduces a random perturbation with mean 0, which means the most likely point to sample is the optimum of \(\bar{f}^n(x|\theta^n)\).

We suggest that the optimum-deviation policy is better suited for offline, final-reward objectives, while the excitation policy is better when we are in an online setting optimizing cumulative reward.

# 7.7 What did we learn?

+   - We review the four classes of policies.

+   - We use all the applications introduced in the previous six chapters to contrast the different styles of state variables, and to illustrate each of the four classes of policies.

+   - We also describe final reward and cumulative reward objectives. Final reward objectives arise when we are making observations in an experimental setting (in the lab or the field), where we only care about the performance of the final design. Cumulative reward objectives are used when we are learning while doing.