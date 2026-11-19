additional time t. Here we have the following equation to work with since $q_p$ is zero:

\(\frac{\partial h_3[r]}{\partial t} = \frac{K(h^* - h_3[r])}{A}\)

The initial condition for this period is $h_3[t_2] = h_2[t_2]$. So we must evaluate the constant of integration very carefully.

Finally, we know that if the disturbance is positive, then the inlet flow increases and the tank level should rise. If there were no control, it would rise and stay at a new higher level. With control it should rise and then fall back to the control or design level. Tracking the change in level versus time we should see a sawtooth that looks like this:

![](bbox=[0.2, 0.31, 0.8, 0.62])

A) Find the expression for $h_2[t]$ by using DSolve. Evaluate the constant of integration using the initial condition that $h_2[t_1] = h^*$.

```
DSolve[{ \(\partial_t h_2[t] == \frac{q_p + K(h^* - h_2[t])}{A}\), h_2[t], t }]
```

B) Find the expression for $h_3[t]$ using DSolve. Evaluate the constant of integration using the initial condition that $h_3[t_2] = h_2[t_2]$.

```
DSolve[{ \(\partial_t h_3[t] == \frac{K(h^* - h_3[t])}{A}\), h_3[t], t }]
```

C) Create functions for $h_2[t]$ and $h_3[t]$ and given the following parameter values Plot $h_1[t]$, $h_2[t]$, and $h_3[t]$ consecutively in time.