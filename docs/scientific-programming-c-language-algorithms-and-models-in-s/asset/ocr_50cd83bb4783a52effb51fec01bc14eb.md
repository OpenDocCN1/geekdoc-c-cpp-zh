are interested in the limit in which this increment tends to 0, i.e., $\Delta t \longrightarrow 0$. Starting at a given time $t_0$ (which we usually set equal to zero) we compute the solution of (9.5) at the times: $t_1 = t_0 + \Delta t, t_2 = t_1 + \Delta t = t_0 + 2\Delta t, ... t_n = t_{n-1} + \Delta t = t_0 + n\Delta t.$

To simplify the notation, we also define

```
\begin{cases}
x_n \equiv x(t_n) . \\
v_n \equiv v(t_n) , \\
\varphi_n \equiv \phi(t_n) ,
\end{cases}
(9.6)
```

and, as we mentioned before, we want to study the regime in which $\Delta t \longrightarrow 0$, but is still finite. Let us elaborate on the operational interpretation of $\Delta t \longrightarrow 0$ in this procedure. In Chapter 8 we already discussed two fundamental aspects.

+   - When varying $\Delta t$, the amount of which our results (i.e., what we measure, such as, $x(t)$ or $v(t)$ at a given time $t$) change should not be larger than a given value. We can compare the trajectories in phase space for various values of $\Delta t$, and verify that they do not vary too much.
+   - The quantities that are conserved in the continuous limit and that are time-dependent in our numerical integration instead should not change more, at the time $\bar{t}$, than by a maximum preset quantity. In case of the energy, for example, we want the quantity $(E(\bar{t}) - E(0))/E(0)$ to be smaller than a predetermined quantity (for example, of no more than 0.01, meaning that at time $\bar{t}$ the energy has not changed of more than one percent).

Another fundamental notation we need to define in a more precise way is the stability of the system. At the same time we need to establish how we can verify the stability during the integration process. By stability we mean that if we make a small error when computing the system phase space trajectory, the error reduces with time instead of being amplified, thus closing in onto the correct trajectory (or at least not moving away from it). This is important since computer always commit small (rounding) errors when operating on non-integer numbers. Indeed, as all numbers are represented with a finite number of bits (see the discussion in Chapter 1), non-integer numbers are necessarily rounded.

# 9.2.1 Euler and Euler-Cromer: convergence and stability

We start by expanding the two equations (9.5) as a Taylor series. Since it will be useful when writing more accurate and efficient algorithms, we keep