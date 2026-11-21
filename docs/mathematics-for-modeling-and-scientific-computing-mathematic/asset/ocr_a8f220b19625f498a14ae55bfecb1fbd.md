We can go slightly further by choosing $\epsilon$ so as to cancel the diffusion term. As a consequence, we cancel the terms of order 1 in the consistency analysis. The resulting scheme is written as

$$ \frac{\bar{u}_j^{n+1} - \bar{u}_j^n}{\Delta t} = - \frac{c}{2h}(\bar{u}_{j+1}^n - \bar{u}_{j-1}^n) + \frac{\Delta t}{2} (\frac{c}{h})^2 (\bar{u}_{j+1}^n - 2\bar{u}_j^n + \bar{u}_{j-1}^n). $$

This is the Lax-Wendroff scheme [LAX 60]. Accordingly, it is consistent of order 2 in time and space.

We compare these different schemes, given the following details:

+   - the simulation is conducted over the interval [0, 2], with periodic conditions;
+   - the velocity is constant, c = 1.37;
+   - the time and space steps are constant, and related by the condition c\(\Delta t\) = 0.9h.

We conduct a first simulation with the initial data (see Figure 3.11)

$u_{\text{init}}(x) = 10 \exp(-100|x - 1|^2).$ [3.26]

We recall that the exact solution is known and is expressed as $u_{\text{init}}(x - ct)$.

![](bbox=[0.25, 0.53, 0.75, 0.8])

Figure 3.12 shows the solution obtained with scheme [3.20]. The solution respects neither the positivity nor the upper bound of the exact solution, with