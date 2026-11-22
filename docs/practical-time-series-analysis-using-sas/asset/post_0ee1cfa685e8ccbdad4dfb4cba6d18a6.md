
## Part 3: Forecasting

- Chapter 5: Exponential Smoothing of Nonseasonal Series ....................29
- Chapter 6: Forecasting by Exponential Smoothing of Seasonal Series ....................55
- Chapter 7: Exponential Smoothing versus Parameterized Models....................75

## Chapter 5: Exponential Smoothing of Nonseasonal Series

- 5.1 Simple Exponential Smoothing ....................................................................29
- 5.2 Double Exponential Smoothing ....................................................................30
- 5.3 Forecasting Danish Fertility by Exponential Smoothing....................................33
- 5.4 Forecast Errors ............................................................................................38
- 5.5 Forecast Errors for the Prediction of Danish Fertility......................................39
- 5.6 Moving Average Representations ....................................................................40
- 5.7 Calculating Confidence Limits for Forecasts....................................................42
- 5.8 Applying Confidence Limits for Forecasts ......................................................42
- 5.9 Confidence Limits for Forecasts of Danish Fertility ........................................43
- 5.10 Determining the Smoothing Constant ............................................................46
- 5.11 Estimating the Smoothing Parameter in PROC ESM........................................47
- 5.12 Holt Exponential Smoothing and the Damped-Trend Method ...........................49
- 5.13 Forecasting Fertility by the Damped-Trend Method in PROC ESM ...................50
- 5.14 Concluding Remarks on Exponential Smoothing for Forecasting ......................53

### 5.1 Simple Exponential Smoothing

When the only purpose of a time series analysis is to produce reliable forecasts based on the history of the series itself, it is often pointless to set up a full statistical model because simple intuitive techniques could often do the job equally well. When applying such methods, no knowledge of statistic or econometric theory is required and the investigator is not forced to make many decisions; only obvious considerations on whether seasonality or trends are present in the series are needed.

In this section, we consider a time series _X<sub>t</sub>_ observed for an equidistant time index t = 1, ..., T, and we assume that the only purpose is to construct forecasts \(\hat{X}_{T+i}\) of future values of the time series for forecasting horizons i = 1, 2, 3, ... In this and the following section, some theoretical background is presented. See Section 5.3 for the first application using a SAS procedure.

The technique of exponential smoothing is often applied to forecasting because the idea is simple and very intuitive. Moreover, the technique is easily extended to cover more complicated situations than might be expected at first glance. For this reason, exponential smoothing provides the forecaster with a suitable tool box for most practical forecasting problems. This method has a long history. For an early reference, see Brown (1962).

The idea underlying exponential smoothing is that the series varies around some smooth curve that might be considered as the true, however unobserved, level, which is varying over time. The actual observations apart from this true level consist of irregularities for each particular point in time. When the estimated level is denoted \(\overline{X}_t\), the basic formula for updating the level is

```
\(\overline{X}_t = (1-\alpha)\overline{X}_{t-1} + \alpha X_t\) ,
```

where \(\alpha\) is some smoothing constant \(0 < \alpha < 1\). In order to start the algorithm, the starting value \(\overline{X}_1\) is defined as \(\overline{X}_1 = X_1\). This method is named exponential smoothing because the smoothed series is defined as a weighted average of the observations with exponentially declining weights. The basic formula for this method is easily iterated to

```
\(\overline{X}_t = (1-\alpha)\big((1-\alpha)\overline{X}_{t-2} + \alpha X_{t-1}\big) + \alpha X_t = ....\)
\(= \sum_{j=0}^{t-2} \alpha(1-\alpha)^j X_{t-j} + (1-\alpha)^{t-1} X_1\),
```

Exponential smoothing defines the estimated true level \(\overline{X}_t\) at time t as a weighted average of the previous estimated value of the smoothed component \(\overline{X}_{t-1}\) and the present observed value of the series \(X_t\). The smaller the value of \(\alpha\), the smoother the plot of the estimated level \(\overline{X}_t\) becomes as the present value of the actual observed series is weighted by \(\alpha\). In the extreme situation \(\alpha = 0\), the estimated true value becomes a constant, and for \(\alpha = 1\), no smoothing is performed at all and \(\overline{X}_t = X_t\) for all of time \(t\).

Forecasting past the last observation \(X_T\) is simply performed by defining the prediction as

```
\(\hat{X}_{T+t} = \overline{X}_T\)
```

for all forecasting horizons \(t\). This produces a constant prediction of all future values which, because no external information is included in the forecasting algorithm, could be the best possible forecast.

In many practical situations, forecasting by simple exponential smoothing looks just like forecasting along vertical lines drawn by hand, by eyeballing the latest part of the observation period. For this reason, the calculations above seem superfluous and their only justifications are their objectivity and suitability for forecasting. The method requires refinements, as described in the following sections, in situations with trending or seasonal behavior. It turns out that these refinements are easily derived using alternative formulations of the basic formula of exponential smoothing.

### 5.2 Double Exponential Smoothing

When the series varies along a linear trend, you must modify the procedure. If the basic formula for exponential smoothing is applied to a time series that is an exact linear function, a straight line \(X_t = a + bt\), this original linear function is not established. Instead, the smoothing results in data points along a linear function defined by

```
\(\overline{X}_t = a - b\frac{1-\alpha}{\alpha} + bt\)
```

which forms a straight line parallel to the original line.

This is true because the smoothed series \(\bar{X}_t\) that is defined by this formula meets the difference equation for the smoothed series

\(\bar{X}_t = (1-\alpha)\bar{X}_{t-1} + \alpha X_t.\)

Plugging in the original linear function \(X_t = a + bt\) gives

\((1-\alpha)\left(a - b\frac{1-\alpha}{\alpha} + b(t-1)\right) + \alpha(a+bt) = (1-\alpha)\left(a + bt - \frac{b}{\alpha}\right) + \alpha(a+bt)\)

\(= a - b\frac{1-\alpha}{\alpha} + bt.\)

The smoothed series is seen to form a line parallel to the line formed by the observations with a vertical distance given by

\(b\frac{1-\alpha}{\alpha}\)

which depends only on the slope b and the smoothing constant \(\alpha\). For b > 0, this line is placed below the line formed by the observations with the indicated vertical distance. A correct fit should of course include a shift of this line in order to match the line formed by the observations. This is achieved by iterating the idea of exponential smoothing, introducing the doubled smoothed series \(\bar{\bar{X}}_t\) defined by

\(\bar{\bar{X}}_t = (1-\alpha)\bar{\bar{X}}_{t-1} + \alpha\bar{X}_t.\)

Using the same smoothing constant \(\alpha\). In this way, the smoothed series is smoothed once more, resulting in the double smoothed series \(\bar{\bar{X}}_t\). If the original observations (and thereby also the smoothed values) form straight lines, the double smoothed series \(\bar{\bar{X}}_t\) again forms a straight line parallel to and below the two other lines (still for b > 0), with the same vertical distance

\(b\frac{1-\alpha}{\alpha}\)

to the line of the single smoothed series \(\bar{X}_t\). This means that this vertical distance could be calculated as the difference

\((\bar{X}_t - \bar{\bar{X}}_t)\)

between the single and the double smoothed series.
