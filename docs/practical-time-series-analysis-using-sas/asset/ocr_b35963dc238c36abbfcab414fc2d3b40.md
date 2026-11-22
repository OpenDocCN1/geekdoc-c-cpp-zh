# 5.7 Calculating Confidence Limits for Forecasts

The expression of the forecast error for forecasting with horizon $l$ using simple exponential smoothing in Section 5.4 could be used to derive confidence limits for the forecast function. The variance is:

$var\left(X_{T+l} - \hat{X}_{T+l}\right) = var\left(\epsilon_t\right)\left(1+(1-l)\alpha^2\right)$

The confidence limits are then calculated as the square root of this variance times a quantile in the Student's t-distribution or in the standard normal distribution, that is, 1.96 for the commonly applied 95% confidence level. The confidence limits are seen to grow like the square root function of the forecasting horizon. The underlying assumptions for these results are discussed in Section 5.8.

Similarly, it can be seen from the representation for double exponential smoothing in Section 5.2 that the forecast error for forecasting $l$ periods ahead is

$X_{T+l} - \hat{X}_{T+l} = X_T + \epsilon_{T+l} + 2\alpha\epsilon_{T+l-1} + (2\alpha + \alpha^2)\epsilon_{T+l-2} + ... + (2\alpha + (i-2)\alpha^2)\epsilon_{T+1}$

meaning that the forecasting variance for double exponential smoothing equals

$var\left(X_{T+l} - \hat{X}_{T+l}\right) = var\left(\epsilon_t\right)\left(1 + 4\alpha^2 + (2\alpha + \alpha^2)^2 + ... + (2\alpha + (i-2)\alpha^2)^2\right)$

Considered as a function with the forecasting horizon $l$, this is, in fact, a polynomial of degree three. The confidence limits that are derived using the square root of this variance are then broadening more than linear. This implies that forecast limits in practice are unrealistically broad even for rather short forecasting horizons.

The main conclusion is that the forecast limits broaden at a fast rate and when methods including a trend are applied, this broadening is at a very fast rate. If forecasting using a method that allows for a trend is applied to series without a significant trend, the forecast limits are especially unrealistic. A forecasting method without a trend might be preferable for such a series. An alternative conclusion could be that the broad confidence limits in the long run indicate that long-term forecasting is not precise even if the short-term forecasts are reliable.

Another way to obtain confidence limits for the forecasting function is to reconsider the setup in a linear regression framework. Simple exponential smoothing corresponds to the estimation of a mean parameter by a weighted average of the observed series. Similarly, double exponential smoothing corresponds to a weighted regression in a regression model with the time index as the independent variable. This is made evident by looking at the autoregressive expansion. (See Section 7.1.) By applying standard regression results, forecast limits could be obtained in this way. This regression approach relies on model assumptions that are different from the model assumptions using the moving average expansion, so the resulting confidence limits are different. It turns out that forecast limits based on the regression approach do not have the tendency of quickly broadening as do confidence limits based on the moving average representation. But even if this is what you want, it might be unrealistic for particular series, and narrow confidence limits could of course be misleading. For a discussion of these considerations, see Brown (1962) and Montgomery and Johnson (1976).

# 5.8 Applying Confidence Limits for Forecasts

The calculation of confidence limits in Section 5.7 relies upon statistical assumptions that are familiar to everyone with a basic knowledge of, say, regression analysis. In short, the forecast errors should be independent, they should have the same variance, and, in order to specify the confidence level appropriately, they should be normally distributed. In practice, all these assumptions are often doubtful.