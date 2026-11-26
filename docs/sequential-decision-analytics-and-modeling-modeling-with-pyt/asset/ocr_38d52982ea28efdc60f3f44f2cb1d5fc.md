+   c) Write out detailed pseudo-code that describes how to estimate the value function approximations for this problem over a finite horizon \(0, \dots, T\). Think of this as a programming exercise without the actual programming. It has to be detailed enough that you could hand it to a classmate in the course (and familiar with the material) who could then write the code.

+   d) Write out the policy using your expression for the approximate value function.

13.9 — Blood management - Part III: Lookahead policy - This time, we are going to assume that we have rolling forecasts of supplies and demands. Let \(f_{tt'}^R\) be the forecast of blood donations at time \(t'\) made using what we know at time \(t\). Let \(f_{t, D}^{urgent}\) and \(f_{t, D}^{elective}\) be the forecasts of new urgent and elective demands arriving at time \(t'\) given what we know at time \(t\). Assume that forecasts are provided exogenously (that is, we do not have to model how the forecasts evolve from \(t\) to \(t+1\)). You may use

```
\(\begin{aligned} f_t^R &= (f_{tt'}^R)_{t'=t+1}^T, \\ f_{t, D}^{urgent} &= (f_{t, D}^{urgent})_{t'=t+1}^T, \\ f_{t, D}^{elective} &= (f_{t, D}^{elective})_{t'=t+1}^T, \\ f_t &= (f_t^R, f_{t, D}^{urgent}, f_{t, D}^{elective}). \end\}\)
```

Let \(\sigma_{t-t}^R\) be the standard deviation of the error between the actual donations \(\hat{R}_{tt'}\), which we assume is known based on past performance. We assume that this is purely a function of how far into the future we are planning, given by \(t' - t\). Similarly let \(\sigma_{t-t}^{urgent}\) and \(\sigma_{t-t}^{elective}\) be the standard deviations of the errors in the forecasts of new urgent and elective demands.

+   a) Model the five elements of a sequential decision problem for this setting. You should be able to copy elements from one of the previous parts to this problem. Feel free to reference any equations by number you wish to re-use. The major change is the inclusion of the forecasts.

+   b) Write out a DLA policy using a deterministic lookahead with forecasts as point estimates of any future donates and demands.