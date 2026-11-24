```
def ikeda(X) :
    x, y = X
    xn = A + B*x*np.cos(x**2 + y**2) - B*y*np.sin(x**2 + y**2)
    yn = B*x*np.sin(x**2 + y**2) + B*y*np.cos(x**2 + y**2)
    return (xn, yn)
```

The animation begins with a fixed point of period one. This moves and jumps to another stable fixed point of period one (hysteresis cycle). There is then period doubling and undoubling in and out of chaos.

# 14.3 The ODE is defined by the function:

```
def xdot(X,t) :
    x , y = X[0] , X[1]
    dxdt , dydt = y , kappa - 0.6 * y - np.sin(x)
    return [dxdt , dydt]
```

See Figure 13.5, ramp \(\kappa\) up and down.

14.4 A chaotic orbit is observed. You have to take a very small step size.

# CHAPTER 15

15.1 Between 1982–2000, the gradient of the linear regression curve was positive, indicating that the carbon dioxide emissions per capita were increasing with gross domestic product per capita.

15.2 Steady state after 11 iterations is \([p_1, p_2, p_3] = [0.62 \quad 0.33 \quad 0.07]\).

15.3 F statistic is 3.295, the p-value is 0.0188 < 0.05, meaning there is a statistically significant difference (we reject H0). We have strong statistical evidence that the treatment has an effect on NO levels, there is a significant difference in mean concentrations due to drug treatments (we accept H1).

15.4 On average, the gambler would expect to lose half of the bankroll after 1850 spins.

# 21.3 SECTION 3 SOLUTIONS

Full solutions to the Exercises in Section 3 may be found here:

https://drstephenlynch.github.io/webpages/Solutions_Section_3.html.