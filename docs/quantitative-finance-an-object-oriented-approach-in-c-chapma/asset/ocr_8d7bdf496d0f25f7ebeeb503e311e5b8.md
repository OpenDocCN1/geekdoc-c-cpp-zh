the maturity of the European option.$^{13}$ Suppose that the asset $X$ pays a fixed dividend of $\delta_x$ at time $t < \tau < T$. Then the call option becomes

```
$$(X(t) - \delta_x e^{-r(T-t)})N(h_1) - Ke^{-r(T-t)}N(h_2) \quad (4.40)$$
```

with

```
$$h_{1,2} = \frac{\ln \frac{X(t) - \delta_x e^{-r(T-t)}}{K} + r(T - t) \pm \frac{1}{2} \int_t^T \sigma_x^2(s)ds}{\sqrt{\int_t^T \sigma_x^2(s)ds}} \quad (4.41)$$
```

If one instead makes the modelling assumption that $X$ pays a *proportional* dividend of $\delta_x$ some time $\tau$ between $t$ and $T$, i.e. the amount paid as a dividend will be $\delta_x X(\tau)$, then the present value of this dividend is $\delta_x X(t)$ (regardless of $\tau$), and the call option formula becomes

```
$$(1 - \delta_x)X(t)N(h_1) - Ke^{-r(T-t)}N(h_2) \quad (4.42)$$
```

with

```
$$h_{1,2} = \frac{\ln \frac{(1-\delta_x)X(t)}{K} + r(T - t) \pm \int_t^T \sigma_x^2(s)ds}{\sqrt{\int_t^T \sigma_x^2(s)ds}} \quad (4.43)$$
```

# ### 4.2.3 Time-varying interest rates and dividend yields

Theorem 4.7 is easily extended to deterministically time-varying interest rates and dividend yields. First of all, one should note that the distinction between interest rates and dividend yields is purely semantic in the context of the present model: E.g. when using Theorem 4.7 to price a call option on foreign currency, we set the dividend yield of $X$ to the foreign interest rate and the dividend yield of $Y$ to the domestic interest rate. The exchange rate $X(t)$ gives the value in domestic currency at time $t$ of a position in one unit of foreign currency, and foreign currency generates income at the foreign rate of interest, while the “strike” $Y$ is paid in domestic currency, a position in which generates income at the domestic rate of interest. Making the domestic and foreign continuously compounded spot interest rates $r$ and $\bar{r}$ deterministically time-varying, one unit of domestic currency invested at time $t$ accumulates to

```
$$\exp \left\{ \int_t^T r(s)ds \right\}$$
```

at $T$, while the value in domestic currency at time $T$ of one unit of foreign currency invested at time $t$ is

```
$$X(T) \exp \left\{ \int_t^T \bar{r}(s)ds \right\}$$
```