- Newton's algorithm for solving \(\Phi(x) = 0\), starting from a first iteration “near” \(\bar{x}\), converges to \(\bar{x}\).

For Figure 1.7, we have taken \(\lambda = 10\), \(\gamma = 3\) and \(a = 0.04\). The initial position is \(x_0 = 0.51\). The eigenvalues of the system linearized on \((1/2, 0)\) are \(-12.8497\) and \(2.8497\), which confirms linearized instability. The position at the final time is \(x(T) = 0.95327\), which coincides with the equilibrium position provided by Newton's method. The eigenvalues of the system linearized at that point are \(-5 \pm 35.5899 i\), which confirms linearized stability. In practice, we can observe a diversity of situations when we modify the value of the parameter \(a\) and the initial values.

![](bbox=[0.205, 0.325, 0.795, 0.605])

# **Figure 1.7.** *Single particle model: convergence towards a state of equilibrium*

Finally, we perform simulations for a dense situation, with a large number of particles: here with \(a = 0.004\), we choose \(N = 500\). We define an initial value as a small perturbation of the solution, for example

```
\(\displaystyle x_i(0) = \frac{i}{N+1} + \frac{1}{1000} \exp \left( - \frac{i/(N+1) - 1/2}{0.003} \right).\)
```

We consider \(\gamma = 1/2\) and \(\lambda = 1\) (low damping). Figure 1.8 shows the initial perturbation and its evolution in time. We observe the effect of damping, which levels out maximums, as well as a wave propagation phenomenon: the initial bump separates into two parts of equal size that propagate in opposite directions, one towards the left and the other towards the right, producing a behavior close to that of a solution to the wave equation (with damping) (see section 3.3).