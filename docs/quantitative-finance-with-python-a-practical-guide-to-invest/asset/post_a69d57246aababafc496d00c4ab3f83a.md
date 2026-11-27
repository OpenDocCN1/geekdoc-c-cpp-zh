
The Ho-Lee model is characterized by a single volatility parameter, \(\sigma\), which can be used to match certain points on the volatility surface. In addition, the time-varying \(\theta_t\) process will be utilized to match the current yield curve.

In addition to knowing the distribution of the short rate, the distribution of sums and integrals of the short rate will also be of direct relevance. Even more saliently, we will need to be able to model exponential functions of the sum or integral of the short rate. To see this, consider modeling a zero-coupon bond under a short rate model. The pricing equation for a zero-coupon bond can be expressed as:

\(Z(0, T) = exp \left( - \int_0^T r(s)ds \right)\) (13.43)

Consequently, to price a zero-coupon bond, or more realistically options on a zero-coupon bond, we will need to model this exponential term. It can be shown that if the distribution of the short rate is normal, then the distribution of a zero-coupon bond is log-normal. To see this, recall that the sum of normally distributed random variables is also normal. As integration is at heart a sum, we should expect integral of the short rate to be normal as if the short rate distribution is normal. This leaves us with something of the form \(Z(0, T) = e^x\) where \(x\) is normally distributed. Therefore, we can expect \(Z(0, T)\) to be log-normally distributed.

The main strengths of the Ho-Lee model are its simplicity and analytical tractability as well as its ability to match the yield curve. Additionally, as the distribution of the short rate is Gaussian, negative short rates are permitted within the model. Conversely, the single constant volatility parameter will restrict it from calibrating multiple points on the volatility surface. Further, empirical analysis tends to show that **interest rates show mean-reverting properties**. This has led other models, such as Vasicek and Hull-White to try to incorporate this mean-reversion into their SDEs as we will see next.

### 13.9.3 Vasicek

In chapter 8 we discussed Ornstein-Uhlenbeck processes and saw that they were first order mean-reverting processes. The Vasicek model [192] applies this set of mean-reverting dynamics to the short rate, as the following SDE specifies:

\(dr_t = \kappa(\theta - r_t)dt + \sigma dW_t\)

When we apply an OU process to the short rate, as we do in the Vasicek model, we have four underlying parameters which are described in the following table:

- \(r_0\): the initial value of the latent short rate
- \(\kappa\): speed of mean-reversion
- \(\theta\): level of mean-reversion
- \(\sigma\): constant volatility of the short rate

Notice that in this model \(\theta\) is a constant rather than time-varying function. As a result, this parameterization allows for only two parameters, \(r_0\) and \(\theta\) to match the yield curve, which we will generally not be able to do.

Recall from 8.1.7 that the SDE for an OU process has an analytical, closed form solution and can be shown to follow a Gaussian distribution. As we saw in the previous section, this means that the distribution of integrals of the short rate will also have a Gaussian distribution, and that zero-coupon bond prices will be log-normally distributed.

The main strengths of the Vasicek model are its simplicity and incorporation of mean-reverting dynamics. Mean-reverting dynamics are something that we observe empirically in rates, as evidenced by the traditional hump we see in yield curves, and are therefore an attractive feature. Like the Ho-Lee model, the Vasicek model permits negative rates due to the normal distribution of the short rate. This used to be viewed as a weakness of the model, however, the prevalence of negative rates in many economies has caused this to be rebranded as a strength. On the other hand, the Vasicek model cannot fit the current yield curve because of the constant level of mean-reversion, \(\theta\), which is a major drawback. Additionally, the Vasicek model has only a single volatility parameter, \(\sigma\), and as a result will also struggle to fit much of the at-the-money volatility surface.

### 13.9.4 Cox Ingersoll Ross

As detailed in chapter 8, the **CIR Model**, like the Vasicek model, assumes that the short rate follows a mean reverting process. Unlike the Vasicek model, however, there is a square root in the volatility term of the SDE. The dynamics of the CIR model for the short rate can be written as:

\(dr_t = \kappa(\theta - r_t)dt + \sigma\sqrt{r_t}dW_t\) (13.44)

We can see that the CIR model is very similar to the Vasicek model with the exception of the \(\sqrt{r_t}\) in the \(dW_t\) term. More generally, the \(dW_t\) term follows a CEV model with \(\beta = 0.5\). Importantly, the CIR model has the same set of model parameters and interpretation as described above, with a subtle difference in the interpretation of the \(\sigma\) parameter caused by the \(\sqrt{r_t}\) component. Also notice that the level of mean-reversion parameter, \(\theta\), is a constant as in the Vasicek model. This means that in this model we will not be able to match the entire yield curve.

The presence of the square root in the volatility term prevents the short rate process from going negative, which is a distinguishing feature of the model. This square root term also increases the computational complexity of the model and means that the underlying distribution of the short rate will no longer be normal. This leads to more involved pricing formulas both for the short rate, and also for the integrals and exponential terms we tend to encounter.

One desirable feature of the CIR model is its incorporation of a mean-reverting short rate process. At one point, another selling point for the CIR model was that it prevented the short rate process from becoming negative, however, as negative rates have become more common this has evolved and is now perceived as a weakness.

Additionally, the inability to fit the current yield curve is another significant drawback of the model. Finally, in spite of the added complexity caused by the square root, the CIR model still won’t capture much of the volatility.

### 13.9.5 Hull-White

The Hull-White model [100] [35] inherits the mean-reverting nature of the Vasicek model (and its underlying OU process). In the Hull-White model, however, instead of a single long term equilibrium rate \(\theta\), we use a time varying equilibrium rate, \(\theta_t\). This turns out to be a significant feature as it enables us to recover the current yield curve in the model, which was seen as a considerable weakness in the Vasicek model.

The dynamics for the Hull-White short rate model are:

\(dr_t = \kappa(\frac{\theta_t}{\kappa} - r_t)dt + \sigma dW_t\)

As in the Vasicek model, \(r_0\), \(\kappa\) and \(\sigma\) are still model (constant) parameters. Additionally, we now have a function, \(\theta_t\) to parameterize. This freedom is used to fit the Hull-White model to the entire currently observed yield curve. In particular, we can express the values of \(\theta_t\) required to match the yield curve as a function of discount factors, or zero-coupon bond prices, as shown [100]:

\(\theta_t = \frac{\partial F(0,t)}{\partial t} + \kappa F(0,t) + \frac{\sigma^2}{2\kappa}(1 - e^{-2\kappa t})\)
\(F(0,t) = -\frac{\partial Z(0,t)}{\partial t}\)

Intuitively, we can think of the time-varying drift, \(\theta_t\) as a function of the current forward rate, \(F(0,t)\) and its change.

Aside from this improved ability to match the curve, the Hull-White model inherits most of its properties from the Vasicek model. This includes a Gaussian distribution for the short rate and the possibility of negative rates. This leads the model to be analytically tractable with closed form solutions to zero-coupon bond prices. Inclusion of negative rates, ability to match the yield curve and incorporation of mean-reverting dynamics are all seen as attractive properties of the Hull-White model. Overall, this makes the Hull-White model an improvement over the other short rate models that we have seen. However, due to the single volatility parameter, \(\sigma\), it will still have trouble matching much of the at-the-money option surface. Additionally, the Hull-White model, like other one-factor short rate models, is known to lead to unrealistic correlations between traded rates. This can be overcome by creating multi-factor short rate models, which we explore later in this section.

### 13.9.6 Multi-Factor Short Rate Models

Among the biggest challenges associated with short rate models is modeling correlation of different traded rates, such as the correlation between movements of two different Libor or swap rates. In a single factor model, the short rate is driven by a
