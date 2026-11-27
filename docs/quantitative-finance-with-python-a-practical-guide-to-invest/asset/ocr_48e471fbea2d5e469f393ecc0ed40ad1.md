It can easily shown by analyzing the properties of stationarity in 3.4.2 that a random-walk is a non-stationary process:

```
E[Z_t] = 0 (3.31)
var(Z_t) = Nσ² (3.32)
```

Notably, we can see that variance in a random walk increases with time, or the number of periods, N. This means that a random walk is a non-stationary process. Conceptually, random walks arise natural in time series analysis from the efficient market hypothesis, as it is line with the idea that current prices reflect all available information. In particular, we often assume that the price process for an asset follows a random walk, in which case the return process would be defined by white noise, and as a result will be unpredictable. As such, random walks are a staple for quant models. They are also, however, characterized by an inability to explain future price movements making them useful models in many contexts, but less useful for generating quantitatively oriented strategies. Instead, many quant strategies rely on autocorrelation in the paths of asset prices and returns, if it can be found. In the next section, we introduce these types of mean-reverting models.

# 3.4.4 Autoregressive Processes & Unit Root Tests

Autoregressive (AR) processes are another important tool for time series analysis, and differ from a random walk in that they allow for momentum or mean-reversion in the return process for an asset, a notable deviation from a random walk. AR processes, Y_t are a linear combination of a white noise term, ε_t and past values of itself (i.e. Y_{t-1}). An AR process can incorporate an arbitrary number of lags, but in its simplest for can be written as:

```
Y_t = φY_{t-1} + ε_t (3.33)
```

where ε_t is a white noise process and Y_t is the AR process. This process in (3.33) is known as an AR(1) process.

More generally, an AR(n) process can be constructed by including lagged terms up to n, as in the following equation:

```
Y_t = Σ_{i=1}^N φ_i Y_{t-i} + ε_t (3.34)
```

Returning to an AR(1) process, it should be highlighted that if φ = 1, then the process simplifies to a random walk. Thus, we know that the process is non-stationary when φ = 1. It turns out, however, that if φ < 1, then the process is stationary, making it a useful process in our modeling efforts.

To see this, let's start by computing the expectation for our AR(1) process as defined in (3.33). This expectation can be written as: