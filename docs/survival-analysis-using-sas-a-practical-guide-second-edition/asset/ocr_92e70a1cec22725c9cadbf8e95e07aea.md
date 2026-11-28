# LOG SURVIVAL AND SMOOTHED HAZARD PLOTS

PROC LIFETEST produces two other plots that give useful information about the shape of the hazard function, the log-survival (LS) plot and the log-log survival (LLS) plot. In this section, we'll see how these plots help determine whether the hazard function can be accurately described by certain parametric models discussed in Chapter 2. We'll also see how to get smoothed estimates of the hazard function with ungrouped data.

Suppose we specify PLOTS=(S, LS, LLS) in the PROC LIFETEST statement. The S gives us the now-familiar survivor curve. LS produces a plot of \(-\log \hat{S}(t)\) versus \(t\). To explain how this plot is useful, we need a little background. From equation (2.6), one can readily see that

```
-log S(t) = \int_0^t h(u)du
```

Because of this relationship, the log survivor function is commonly referred to as the *cumulative hazard function*, frequently denoted by \(\Lambda(t)\). Now, if \(h(t)\) is a constant with a value of \(\lambda\) (which implies an exponential distribution for event times), then the cumulative hazard function is just \(\Lambda(t) = \lambda t\). This result implies that a plot of \(-\log \hat{S}(t)\) versus \(t\) should yield a straight line with an origin at 0. Moreover, an examination of the log-survival plot can tell us whether the hazard is constant, increasing, or decreasing with time.

Output 3.19 displays the LS plot for the myelomatosis data. Instead of a straight line, the graph appears to increase at a decreasing rate. This fact suggests that the hazard is *not* constant but rather declines with time. If the plot had curved upward rather than downward, it would suggest that the hazard was *increasing* with time. Of course, because the sample size is quite small, caution is advisable in drawing any conclusions. A formal test, such as the one described in the next chapter, might not show a significant decrease in the hazard.