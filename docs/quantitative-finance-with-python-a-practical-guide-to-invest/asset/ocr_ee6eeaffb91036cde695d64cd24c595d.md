# 3.4.7 State Space Models

A defining feature of the models we have introduced in this section is that the underlying process is assumed to be directly observable. In practice, however, the process may not be directly observed. Instead it might be observed in measurement error, through some filter. More advanced time series models rely on state space representations to incorporate this potential observation error. These techniques are not covered in detail in this text, however, to see the concepts consider the following generic state space representation of a time series process:

```
x_{t+1} = A_t x_t + B_t u_t \quad (3.52)
y_t = C_t x_t + D_t u_t \quad (3.53)
```

where \( y_t \) is the process that we observe, and \( x_t \) is the true, latent process, that is often referred to as the state process. Importantly, we allow some transformation to be done to this state process, represented in this equation by \( C_t \), prior to our ability to observe it. We also allow for transformations with the latent process, \( x_t \), with the matrix \( A_t \).

Kalman filters are a common example of a state space model that allows for measurement error in the observed series. For more information on estimation of Kalman filters within the context of quant finance problems, as well as other filtering techniques, readers are encouraged to consult [95].

# 3.4.8 How are Time Series Models used in practice?

Time series models occur naturally in quant finance problems as the data we are inherently working with are time series in nature. Time series models, for example, are commonly applied in the development of quantitative strategies. Most commonly, this is done by applying time series techniques to uncover a dependency between past and future returns. Perhaps we are able to uncover some momentum or mean-reversion in an underlying time series. Alternatively, perhaps we can extend these concepts to multiple assets and analyze how one assets prior returns impact another assets future returns. This type of cross-asset autocorrelation model is introduced in chapter 20. In another context, economists use time series analysis to try to forecast economic quantities, such as inflation, employment and GDP trends, and may use this to make predictions about changes in the macroeconomic climate or business cycle.

Later in the text, in chapter 18 we will also explore analogous time series models applied to realized volatility estimates. In this context, the use of a time series model can help us incorporate the commonly observed mean-reverting tendency of volatility and help us forecast volatility. These volatility forecasts can then be leveraged by volatility traders in creating trades. Alternatively, risk managers may use these volatility estimates to help quantify risk for their portfolio. Additionally, portfolio managers may use this estimated volatility in order to size their positions, both in absolute and relative terms.