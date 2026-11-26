So, we need to consider a global error, whose order of magnitude is given by the product of the local error and the number of steps needed to reach the desired (fixed) time. Therefore the global error decreases with \(\Delta t\) as \(\Delta t^2 \cdot \Delta t^{-1} = \Delta t\). So, the Euler method is of the first order in \(\Delta t\). This, together with some other reasons we discuss next, is why it is considered an awful integration method).

# ## Hands on 9.1 - The harmonic oscillator with the Euler method

![](bbox=[0.1, 0.31, 0.25, 0.36])

Integrate the equations of the harmonic oscillator with the Euler method. Vary \(\Delta t\), for some fixed initial conditions and fixed physical parameters. Analyze how the resulting trajectory depends on the value of \(\Delta t\). This dependency can also be studied as a function of \(\omega_0\). Verify how the system energy varies with time, by analyzing the ratio

```
\(\frac{\Delta E(\Delta t)}{E(0)} \equiv \frac{E(\Delta t)(t) - E(0)}{E(0)} .\)
```

For \(\Delta t \longrightarrow 0\) this difference should be linear in \(\Delta t\) at a fixed time instance \(t\). Check whether this is the case. Even if we mathematically derive the answer to these questions in the following sections, try to answer them now. Another interesting quantity is the parametric plot of \(x(t)\) as a function of \(v(t)\). What should be the shape of this plot? Instead, what shape does it have when integrating with the Euler method?

Note, as it is clear from Figure 9.2, that this is an asymmetric method. Indeed, it treats the starting point \(t_n\) and the ending point \(t_{n+1}\) in a different way. In order to compute the terms of order \(\Delta t\), we approximate the velocity and the acceleration with their value at time \(t_n\), and use these to bring the system to time \(t_{n+1}\). Moreover, as we shall see throughout the following pages, its solution is unstable.

A small change leads to the Euler-Cromer method (often this change is even due to a programming error, because of updating a variable too soon: spend a few moments pondering this statement, and try to be sure you really got its meaning):

```
\(\left\{\begin{array}{ l } v_{n+1} = v_n + \phi_n \Delta t \, \\ x_{n+1} = x_n + v_{n+1} \Delta t \, \end{array}\right.\)
```

where we substituted \(v_n\) by \(v_{n+1}\) on the right hand side of the equation for \(x_{n+1}\). We first calculate the new velocity and then compute the increment