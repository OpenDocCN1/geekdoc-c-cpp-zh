or, equivalently,

$X_t = \bar{X}_{t-1} + \varepsilon_t .$

Then, it is obtained from the basic formula for exponential smoothing that

$$\bar{X}_{t-1} = (1-\alpha)\bar{X}_{t-2} + \alpha X_{t-1} = (1-\alpha)\bar{X}_{t-2} + \alpha(\bar{X}_{t-2} + \varepsilon_{t-1})$$\n$$= \bar{X}_{t-2} + \alpha \varepsilon_{t-1}$$

and then

$X_t = \bar{X}_{t-2} + \varepsilon_t + \alpha \varepsilon_{t-1} .$

Applying this recursively leads to the expression

$X_t = X_1 + \varepsilon_t + \sum_{i=2}^{t-1} \alpha \varepsilon_i .$

An obvious application of this formula is the following expression for the forecast error when forecasting for horizon $l$:

$X_{T+l} - \hat{X}_{T+l} = \alpha \varepsilon_{T+l} + .. + \alpha \varepsilon_{T+l-1} + \varepsilon_{T+l}$

For double exponential smoothing, similar formulas exist; however, they are more complicated. The result is

$$X_t = X_1 + \varepsilon_t + 2\alpha \varepsilon_{t-1} + (2\alpha + \alpha^2)\varepsilon_{t-2} + .. + (2\alpha + (t-2)\alpha^2)\varepsilon_2$$\n$$= \varepsilon_t + \sum_{j=1}^{t-2} (2\alpha + (j-1)\alpha^2)\varepsilon_{t-j} .$$

In the theory of time series, the class of moving average models is defined as

$X_t = \theta_0 + \varepsilon_t - \theta_1 \varepsilon_{t-1} - .. - \theta_q \varepsilon_{t-q}$

for series of independently identical distributed error terms $\varepsilon_t$, which have mean 0 and variance $\sigma^2$. This model is denoted MA(q). Although the representations of the formulas for smoothing the time series do not lead to a finite number of error terms, the application of exponential smoothing forecasting methods can be seen as a kind of fitting a moving average model of high order. This idea is pursued further in Chapter 7, which also includes empirical analyses by special SAS procedures.