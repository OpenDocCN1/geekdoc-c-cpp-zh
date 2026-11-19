

![](img/569f825c09fd7a09537e25a7bcf35cf2_826_0.png)

In general, the height of the disturbance is $q_p$ and its width is $t_2 - t_1$. The question now becomes one of how to do the integrations during and after the disturbance.

## Integration through and beyond the disturbance

We must now integrate the equation below from $t_1$ to t:

```
\(\partial_t h_2[t] = \frac{q_p + K(h^* - h_2[t])}{A}\)
```

The initial condition is that $h_2[t_1] = h^*$ and we should integrate to t less than t2, so we integrate to t. When this is done we have an expression for $h_2[t]$ during the course of the disturbance. We must next integrate after the disturbance is complete, that is from $t_2$ out to any additional time t. Here we have the following equation to work with since $q_p$ is zero:

\(\frac{\partial h_3[r]}{\partial t} = \frac{K(h^* - h_3[r])}{A}\)

The initial condition for this period is $h_3[t_2] = h_2[t_2]$. So we must evaluate the constant of integration very carefully.

Finally, we know that if the disturbance is positive, then the inlet flow increases and the tank level should rise. If there were no control, it would rise and stay at a new higher level. With control it should rise and then fall back to the control or design level. Tracking the change in level versus time we should see a sawtooth that looks like this:

![](img/569f825c09fd7a09537e25a7bcf35cf2_827_0.png)

- A) Find the expression for $h_2[t]$ by using DSolve. Evaluate the constant of integration using the initial condition that $h_2[t_1] = h^*$.

```
DSolve[{ \(\partial_t h_2[t] == \frac{q_p + K(h^* - h_2[t])}{A}\), h_2[t], t }]
```

- B) Find the expression for $h_3[t]$ using DSolve. Evaluate the constant of integration using the initial condition that $h_3[t_2] = h_2[t_2]$.

```
DSolve[{ \(\partial_t h_3[t] == \frac{K(h^* - h_3[t])}{A}\), h_3[t], t }]
```

- C) Create functions for $h_2[t]$ and $h_3[t]$ and given the following parameter values Plot $h_1[t]$, $h_2[t]$, and $h_3[t]$ consecutively in time.

```
hd = 50;
K = 5;
A = 10;
qp = 10;
t1 = 5;
t2 = 10;
tmax=30;
```

Find the general solutions for the levels in the tank in the three time domains of 0 < t < t1, t1 <= t < t2, t2 <= t:

```
DSolve[{h1'[t] == 0, h1[0] == h*}, h1[t], t]
```

```
{{h1[t] -> h*}}
```

```
Clear[h2, qp, h*, K, A, t1, t2]
```

```
DSolve[{h2'[t] == (qp + K (h* - h2[t]))/A}, h2[t], t]
```

```
{{
 h2[t] -> e^(-K t/A) C[1] + (qp + K h*)/K
}}
```

Evaluate the constant of integration at the initial condition h2[t1] = h*, using Solve:

```
Solve[h* == e^(-K t1/A) C[1] + (qp + K h*)/K, C[1]]
```

```
{{
 C[1] -> - (e^(K t1/A) qp) / K
}}
```

Define the constant, C1, then replace it and simplify:

```
C1 = - (e^(K t1/A) qp) / K;
```

```
Collect[Simplify[e^(-K t/A) C[1] + (qp + K h*)/K], qp]
```

Now define a function for h2[t] to use in parts B and C:

```
h2[t_]:=h* + (1/K - e^(K(-t+t1)/A)/K) q_p
```

Find the general solution to the differential equation defining the rate of change in the level of the tank after t = t2:

```
Clear[h*, h3]
```

```
DSolve[{h3'[t] == - (K (h* - h3[t])) / A}, h3[t], t]
```

```
{{h3[t] -> e^(-K t/A) C[1] + h*}}
```

The initial condition in this case is given as h3[t2] = h2[t2]. We find this by substituting h2[t2] into the initial condition equation and evaluating C again:

```
h2[t2]
```

```
(1/K - e^(K(t1-t2)/A)/K) q_p + h*
```

```
Solve[h2[t2] == h* + e^(-K t2/A) C[1], C[1]]
```

```
{{C[1] -> - (K t2 / (e^(K t2/A) A) * (-1 + e^(K(t1-t2)/A)) * q_p) / K}}
```

Replacing the expression for C into that derived for h3[t], we find the expression for h3[t]:

Simplify[h^* + e^(-K t/A) ( (K t2/(e^(K t2/A) A)) (-1 + e^(K(t1-t2)/A)) q_p / K )]

h^* - (e^(K(-t+t2)/A) (-1 + e^(K(t1-t2)/A)) q_p) / K

Anticipating the need for this function, we define it:

```
h3[t_]:=h^* - (e^(K(-t+t2)/A) (-1 + e^(K(t1-t2)/A)) q_p) / K
```

The code that follows works with the three functions we have derived for the three intervals of time dependent behavior. After specifying the three functions, we list the parameter values. Each has a semi-colon at the end in order to prevent its value from being echoed back to the monitor. Note that t1 and t2 are constants that must be specified.

The first plot is made with the following command:

```
Plot[{h1[t], h2[t], h3[t]}, {t, 0, 50}];
```

The syntax involves specifying the functions to be plotted first and the time interval over which they should be plotted next. The details show that the functions are implemented as a set included within the curly brackets { } as is the time range. The disadvantage of this approach is that each function is plotted over the whole time range, even though they each only apply to separate intervals of time. To overcome this problem, we use the code that follows.

These have the following format:

```
pl1 = Plot[h1[t], {t, 0, t1}, PlotStyle -> Hue[0.3]];
pl2 = Plot[h2[t], {t, t1, t2}, PlotStyle -> Hue[0.6]];
pl3 = Plot[h3[t], {t, t2, tf}, PlotStyle -> Hue[0.9]];
```

The command structure is nearly the same as that used before with some differences. We include only one function in each command, in this case h1[t]. Then we specify the interval we want to plot this function over, for h1[t] it is from t = 0 to t = t1. For h2[t] we set the interval to be from t1 to t2 and for h3[t] from t2 to tf. We can distinguish between the three by setting PlotStyle to different Hue levels. Hue can have a value between 0 and 1. We use different values for the three different plots. Finally, we call each of the plots, pl1, pl2, and pl3, in the Show command. This makes one plot from the three separate plots and we have no overlapping of the functions.

```
h1[t_]:=h*
h2[t_]:=h* + (1/K - e^(K(-t+t1)/A)) qp
h3[t_]:=h* - (e^(K(-t+t2)/A) (-1 + e^(K(t1-t2)/A)) / A) qp
```

```
h* = 50;
K = 5;
A = 10;
qp = 10;
t1 = 5;
t2 = 10;
tmax = 20;
```

```
Plot[{h1[r], h2[r], h3[r]}, {t, 0, 50}]
pl1 = Plot[h1[r], {r, 0, t1}, PlotStyle -> Hue[0.3]];
pl2 = Plot[h2[r], {r, t1, t2}, PlotStyle -> Hue[0.6]];
pl3 = Plot[h3[r], {r, t2, tmax}, PlotStyle -> Hue[0.9]];
Show[pl3, pl2, pl1, PlotRange->{{0, 20}, {48, 52}},
AxesLabel-> {t, "h[t]"}]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_832_0.png)

![](img/569f825c09fd7a09537e25a7bcf35cf2_832_1.png)

This gives us piecewise continuity before, during, and after the perturbation in the flow.

## Proportional, integral, and differential control

Proportional, integral, and differential, or PID control can be combined to provide a system with even more stability. What we have done up until now has been proportional control, meaning that the control function was a linear or proportional to the difference between the actual level and the setpoint level:

K (h* - h[t])

but we can also include integral and differential control as follows:

K_P (h* - h[t]) - K_I \int_0^t (h* - h[\tau]) d\tau - K_D \partial_t (h* - h[t])

Note the use of the integral of the difference between the set point and the actual level and the derivative of the difference. We may wonder what this does when we use the whole of the expression in a differential equation expressing level. As in the case of purely proportional control, this PID function will be used to modify the computed exit flow, q_o, expressed as the product of some set point flow rate multiplied by the PID function.

\frac{q_o}{A} \left( K_P(h* - h[t]) - K_I \int_0^t (h* - h[\tau]) d\tau - K_D(h* - h[t]) \right)

Assume we have a system that has an initial level of 100 units. The inlet flow rate is fixed at 1 in arbitrary units. The goal is to bring the level down to 20 units and to hold it there. The valve controlling exit flow is set to provide 5 arbitrary units of exit flow and there is no provision for adjusting this setting. The following code shows us what happens:

```
q_f = 1;
q_o = 5;
A = 1;
Kp = .01;
Ki = 0.005;
Kd = 0.1;
h* = 20;
tmax = 30;
```

```
a = NDSolve[{∂_t h[t] == (q_f - q_o)/A, h[0] == 100}, h[t], {t, 0, tmax}]
Plot[Evaluate[h[t] /. a], {t, 0, tmax}, PlotRange -> All,
Epilog -> Line[{(0, h*), (tmax, h*)}]]
