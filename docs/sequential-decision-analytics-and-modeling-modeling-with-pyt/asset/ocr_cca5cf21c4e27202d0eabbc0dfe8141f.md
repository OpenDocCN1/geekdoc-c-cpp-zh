# 14.2.4 Transition function

The transition equation for the number of enrolled patients is given by

```
\( R_{t+1} = x_t^{trial}(R_t + x_t^{enroll}). \quad (14.1) \)
```

We update the probability the drug is a success by counting the number of successes and failures using

```
\(\begin{aligned} \alpha_{t+1} &= \alpha_t + \hat{X}_{t+1}, \\ \beta_{t+1} &= \beta_t + (\hat{R}_{t+1} - \hat{X}_{t+1}). \end{aligned} \quad (14.2) \quad (14.3) \)
```

Finally, we update our estimate of the number of patients who enroll in the trial by smoothing the current estimate \(\bar{\lambda}_t^{response}\) with the latest ratio of the number who enrolled during week \(t+1\), \(\hat{R}_{t+1}\), and the number who are currently signed up, \(R_t + x_t^{enroll}\).

```
\(\bar{\lambda}_{t+1}^{response} = (1 - \eta)\bar{\lambda}_t^{response} + \eta \frac{\hat{R}_{t+1}}{R_t + x_t^{enroll}}. \quad (14.4) \)
```

Equations (14.1) - (14.4) make up the transition function that we represent generically using

```
\( S_{t+1} = S^M(S_t, x_t, W_{t+1}). \)
```

# 14.2.5 Objective function

We have to consider the following costs:

+   - \(c^{enroll}\) = The cost of maintaining a patient in the trial per time period.
+   - \(c^{trial}\) = The ongoing administrative overhead costs of keeping the trial going (this stops when we stop testing).
+   - \(p^{success}\) = (The large) revenue gained if we stop and declare success, which typically means selling the patent to a manufacturer.

The profit (contribution) in a time period would then be given by

```
\( C(S_t, x_t) = (1 - x_t^{trial})x_t p^{success} - x_t^{trial}(c^{trial} + c^{enroll}x_t^{enroll}). \quad (14.5) \)
```