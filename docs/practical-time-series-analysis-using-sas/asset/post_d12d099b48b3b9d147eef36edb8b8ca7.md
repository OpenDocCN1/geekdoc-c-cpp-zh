
## 7.5 ARIMA Models

All moving average representations of the exponential smoothing methods discussed in Section 5.6 are series in terms of past forecast errors. These representations are in the form

$$X_t = \sum_{i=0}^{\infty} \psi_i \epsilon_{t-i}, \quad \psi_0 = 1$$

but include only a finite number of terms in the summation, corresponding to the length of the observed time series. The term \(\epsilon_t\) is considered a series of independent, identically distributed remainder terms with a mean of 0. In the situation where only a finite number of terms, such as \(q\), are included in the sum, the model is denoted MA(q). This model is often written in the form

$$X_t = \theta_0 + \epsilon_t - \theta_1 \epsilon_{t-1} - ... - \theta_q \epsilon_{t-q}$$

where the parameter \(\theta_0\) is the mean value. The remainder term, the prediction error \(\epsilon_t\), can be considered as the unexpected part of the observation \(X_t\). This can be used in intuitive interpretations of the moving average models because past values of these remainder terms could easily affect future values of the time series.

Similar to autoregressive models, moving average models can be applied to a time series after a differencing. When a MA(1) model is fitted to the series of first-order differences, the resulting model has a clear interpretation. If the change from time \(t-2\) to time \(t-1\) was unexpectedly high (meaning that \(X_{t-1} - X_{t-2}\) was positive due to a positive error term \(\epsilon_{t-1}\)), then you expect that the difference \(X_t - X_{t-1}\) will be negative as predicted by the term \(-\theta_1 \epsilon_{t-1}\) (assuming \(\theta_1\) is positive). This is often the situation if the observed series is some type of activity that has to take place but for which the timing is not fixed. An agricultural example is the number of pigs that are slaughtered. This number might vary from month to month, but because every animal has to be slaughtered, a high number one month leaves fewer animals to be slaughtered next month.

It turns out that simple exponential smoothing can be expressed as a MA(1) model with parameter \(\theta_1 = 1 - \alpha\) for the series of first-order differences. This is because the expression

$$X_t - X_{t-1} = \epsilon_t - (1-\alpha)\epsilon_{t-1}$$

or equivalently

$$X_t = X_{t-1} + \epsilon_t - (1-\alpha)\epsilon_{t-1}$$

applied recursively becomes the expression

$$X_t = X_{t-2} + \epsilon_{t-1} - (1-\alpha)\epsilon_{t-2} + \epsilon_t - (1-\alpha)\epsilon_{t-1} = \epsilon_t + \alpha \epsilon_{t-1} - (1-\alpha)\epsilon_{t-2} + X_{t-2}$$

$$= ...$$

$$= X_1 + \epsilon_t + \sum_{i=2}^{t-1} \alpha \epsilon_i.$$

This expression is similar to the expansion obtained for simple exponential smoothing in Section 5.6.

Similarly, double exponential smoothing can be interpreted as a moving average model of order two applied to the series of second-order differences, which is the series of differences of the series of differences.

The class of moving average models can be combined with seasonal components to create more elaborate models with a wide range of applications for series that show seasonality. A model that is often applied to seasonal time series is the so-called Airline Model, which was famously applied to a time series of airline passengers by Box and Jenkins (1972). The Airline Model is often referred to in SAS documentation. It has a multiplicative form, including both a seasonal and an ordinary differencing, which is expressed as a polynomial in the backward shift operator. Remember that the backshift operator B is defined by

$B X_t = X_{t-1}$

$B^{12} X_t = X_{t-12}$

The model is really formulated as a model for the series with a multiplicative differencing structure

$Z_t = (1-B)(1-B^{12}) X_t = (1-B-B^{12}+B^{13}) X_t = X_t - X_{t-1} - X_{t-12} + X_{t-13}$

that is obtained by taking seasonal differences of first-order differences. The moving average part has basically the same form:

$Z_t = (1-\theta_1 B)(1-\theta_2 B^{12}) \varepsilon_t = (1-\theta_1 B - \theta_2 B^{12} + \theta_1 \theta_2 B^{13}) \varepsilon_t = \varepsilon_t - \theta_1 \varepsilon_{t-1} - \theta_2 \varepsilon_{t-12} + \theta_1 \theta_2 \varepsilon_{t-13}$

The model as a model for the original series $X_t$ is often written as:

$(1-B)(1-B^{12}) X_t = (1-\theta_1 B)(1-\theta_2 B^{12}) \varepsilon_t$

This clearly explains why the model is named a multiplicative seasonal moving average model. This model is applied in Chapter 9 to seasonal adjustments by more advanced methods.

A further generalization is the combination of autoregressive and moving average models that allows for very general autocorrelation structures. The basic form of these models is the ARMA(1,1) model:

$X_t = \theta_0 + \varphi_1 X_{t-1} + \varepsilon_t + \theta_1 \varepsilon_{t-1}$

The mean value in this notation is

$\mu = \frac{\theta_0}{1-\varphi_1}$

More terms can be added to both the autoregressive and the moving average part. More terms would lead to the general model denoted as ARMA(p,q). If a differencing is also applied, the class of models is denoted ARIMA(p,d,q), where d is the number of differences applied, usually d = 0 or d = 1. If seasonal factors are present, the model is denoted ARIMA(p,d,q) x ARIMA(P,D,Q), where we assume that the seasonal cycle is S periods. The airline model is written as ARIMA(0,1,1) x ARIMA(0,1,1). See Box and Jenkins (1972) and Brocklebank and Dickey (2003) for more information.

When forecasting a moving average series, the future error terms are unknown, and they are predicted as their expected value 0 while past forecast errors are assumed to be known. The forecasts in a MA(q) process therefore equal the mean value of the series for horizons l > q. The prediction variance in a MA(q) model increases to the upper limit

$$ \text{var} \left( X_t \right) = \text{var} \left( \epsilon_t \right) \left( 1 + \theta_1^2 + .. + \theta_q^2 \right) $$

and the confidence limits are stable, increasing to an upper limit and not exploding as in many of the applications in Chapter 5.

If the order of the moving average model is infinite, the forecasts are non-constant and the prediction variance is an increasing function of the forecast horizon:

$$ \text{var} \left( \hat{X}_{T+l} \right) = \text{var} \left( \epsilon_t \right) \left( 1 + \psi_1^2 + .. + \psi_l^2 \right) $$

This sum could converge to a finite limit. But in all models that include a trend or a difference operation, it tends to infinity. Often, the moving average representation of all exponential smoothing procedures also increases to infinity at a very fast rate.

## 7.6 Estimating Box-Jenkins ARIMA Models in SAS

The models proposed by Box and Jenkins (1972), the seasonal ARIMA models, are fully specified statistical models for which it is possible to establish the likelihood function and maximum likelihood estimation. Likelihood ratio testing is then performed using numerical methods because no explicit formulas for the estimators exist. In order to do this, the precise order of the various factors in the model (p, q, and so on) have to be known, so a model that includes many parameters is estimated. Afterward, the model can be simplified by applying statistical testing to determine the significance of the estimated parameters.

Another possibility is to identify a more specific model by looking at descriptive measures for the series. For this purpose, the estimated autocorrelation of the series is used in order to identify an ARMA model that in theory allows for a similar autocorrelation function. After the exact model is formulated, the parameters can be estimated. Afterward, the model fit has to be checked. This is done by looking at the autocorrelation function for the estimated residual process. This whole procedure is proposed by Box and Jenkins (1972) as a possible way to establish a proper statistical model for a time series.

In SAS, the whole Box and Jenkins setup is available in PROC ARIMA. (See Brocklebank and Dickey [2003] for a reference to this SAS procedure.) When using this method, you have to decide on model formulation or model fit, so you must add additional knowledge to the analysis. It is impossible to add this extra knowledge when you use only automatic methods because black box methods need no information at all, yet they try to do the best job possible. The drawback is that the method requires special skills of the analyst. For this reason, the methods are not widely applied.

The Box and Jenkins methodology as formulated in the 1970s had the advantage that it did not require much computer time, but today this point has lost its importance. Modern computers can estimate the parameters of many models and choose the best method in a second. You can use PROC AUTOREG to do this, as also described by Brocklebank and Dickey (2003). SAS also offers products with graphical user interfaces that provide easy access to the AUTOREG procedure and to the forecasting procedures described in this book. By SAS Version 8, a new procedure, PROC VARMAX, had been introduced that included possibilities for automatic model ARIMA fitting. This procedure (whose name derives from “Vector Autoregressive Moving Average models with eXogenous variables”) is mainly intended for applications to multivariate time series. It is applied in Section 7.9 and is briefly discussed in Brocklebank and Dickey (2003).
