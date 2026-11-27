Additionally the inability to fit the current yield curve is another significant drawback of the model. Finally, in spite of the added complexity caused by the square root, the CIR model still won’t capture much of the volatility.

# 13.9.5 Hull-White

The Hull-White model [100] [35] inherits the mean-reverting nature of the Vasicek model (and its underlying OU process). In the Hull-White model, however, instead of a single long term equilibrium rate \(\theta\), we use a time varying equilibrium rate, \(\theta_t\). This turns out to be a significant feature as it enables us to recover the current yield curve in the model, which was seen as a considerable weakness in the Vasicek model.

The dynamics for the Hull-White short rate model are:

```
\(dr_t = \kappa(\frac{\theta_t}{\kappa} - r_t)dt + \sigma dW_t\)
```

As in the Vasicek model, \(r_0\), \(\kappa\) and \(\sigma\) are still model (constant) parameters. Additionally, we now have a function, \(\theta_t\) to parameterize. This freedom is used to fit the Hull-White model to the entire currently observed yield curve. In particular, we can express the values of \(\theta_t\) required to match the yield curve as a function of discount factors, or zero-coupon bond prices, as shown [100]:

```
\(\theta_t = \frac{\partial F(0,t)}{\partial t} + \kappa F(0,t) + \frac{\sigma^2}{2\kappa}(1 - e^{-2\kappa t})\)
\(F(0,t) = -\frac{\partial Z(0,t)}{\partial t}\)
```

Intuitively, we can think of the time-varying drift, \(\theta_t\) as a function of the current forward rate, \(F(0,t)\) and its change.

Aside from this improved ability to match the curve, the Hull-White model inherits most of its properties from the Vasicek model. This includes a Gaussian distribution for the short rate and the possibility of negative rates. This leads the model to be analytically tractable with closed from solutions to zero-coupon bond prices. Inclusion of negative rates, ability to match the yield curve and incorporation of mean-reverting dynamics are all seen as attractive properties of the Hull-White model. Overall, this makes the Hull-White model an improvement over the other short rate models that we have seen. However, due to the single volatility parameter, \(\sigma\), it will still have trouble matching much of the at-the-money option surface. Additionally, the Hull-White model, like other one-factor short rate models, is known to lead to unrealistic correlations between traded rates. This can be overcome by creating multi-factor short rate models, which we explore later in this section.

# 13.9.6 Multi-Factor Short Rate Models

Among the biggest challenges associated with short rate models is modeling correlation of different traded rates, such as the correlation between movements of two different Libor or swap rates. In a single factor model, the short rate is driven by a