
### 7.5 TRADEOFF BETWEEN REALISTIC ASSUMPTIONS AND PARSIMONY IN MODELS

One prevailing theme throughout the model validation process is that as models become more complex they become harder to validate. In many cases, knowing that they are right will be no small task as the true answer is unknown. On the flip side, models that are simple and easily verified often add minimal value as they can be easily replicated. This presents an overarching tradeoff that quants face when choosing between models. If a simple model is chosen, it is less likely to make realistic assumptions about the market. It is also less likely to be valuable to have an internal implementation of the model. Conversely, bringing in a more complex model which makes more realistic assumptions about the world requires more overhead. Part of this overhead is the additional effort to validate and prove its effectiveness. These models are also more likely to have more parameters and be more prone to overfitting and will generally be harder to calibrate to a set of market data. Given this, it is advisable to lean toward simple parsimonious models and add only the level of complexity warranted by the particular application.

![](img/4b80eed2aec45e14a32c7bb728dac10f_190_0.png)

## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## II

Options Modeling

![](img/4b80eed2aec45e14a32c7bb728dac10f_192_0.png)

## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## Stochastic Models

In this chapter we explore the most common stochastic models that are used in quant finance applications. We begin by reviewing the simplest class of models including the Black-Scholes model/Geometric Brownian Motion and the Bachelier/Normal model. These models are ubiquitous in quant finance in spite of their simplicity and serve as quoting conventions in many markets. We then turn our attention to different approaches to modeling volatility skew, starting with stochastic volatility, then proceeding to jump-diffusion models before finally turning to local volatility models. The goal of this chapter is to orient the reader to the features and limitations of these models and to highlight how to work with the models in practice.

As a note to the reader, in this chapter, as we introduce new models we often introduce the characteristic functions associated with the model. Characteristic functions will turn out to be a key building block for efficient pricing via FFT, as we explore in chapter 9. More background on characteristic functions and their importance in solving pricing problems is provided in that chapter as well.

### 8.1 SIMPLE MODELS

#### 8.1.1 Black-Scholes Model

Perhaps the most famous and commonly used stochastic model in finance is the so-called Black-Scholes model. In this model, we assume that an asset price follows the dynamics below:

```
$dS_t = rS_t dt + \sigma S_t dW$
```

These dynamics are often referred to as Geometric Brownian motion, and it can be shown that specifying this model is equivalent to assuming that prices are log-normally distributed, and that returns are subsequently normally distributed. The model is characterized by a single parameter, \(\sigma\) which defines the volatility of the asset.

Importantly, volatility in the model is a function of the current asset price, and the \(\sigma\) parameter is interpreted as a relative or percentage volatility. As the price process increases, so will the magnitude of the \(dW\) term. That is, the volatility of the price of the underlying asset depends on the level of the underlying asset. The volatility of the return of the underlying asset, \(\frac{dS_t}{S_t}\), however, is constant. This is a defining feature of the Black-Scholes model.

This model is perhaps still the most fundamental model in all of quant finance, and quants will find themselves constantly working with these dynamics. Even in the case where more complex models are used, these models are generally translated back to a Black-Scholes model in order to gain intuition and present results to market participants. Consequently, both technical and conceptual mastery of this model is of paramount importance for readers aspiring to be quants.

Under Black-Scholes dynamics, European option prices can be shown to have closed form solutions that are commonly known as the Black-Scholes formula.

```
\(C_0 = \Phi(d_1)S_0 - \Phi(d_2)Ke^{-rT}\) (8.2)
\(P_0 = \Phi(-d_2)Ke^{-rT} - \Phi(-d_1)S_0\) (8.3)
```

Here, \(S_0\) is the current asset price, \(K\) is the strike, \(r\) is risk-free rate and \(T\) is the option expiry time. Further, \(\Phi\) is the CDF of the standard normal distribution \(d_1\) and \(d_2\) are defined as:

```
\(d_1 = \frac{1}{\sigma\sqrt{T}} \left( \ln \frac{S_0}{K} + \left( r + \frac{\sigma^2}{2} \right) T \right),\)
\(d_2 = d_1 - \sigma\sqrt{T}\) (8.4)
```

There are multiple ways to derive the Black-Scholes formula from the underlying dynamics. Perhaps the simplest approach is to leverage our knowledge of the distribution of asset prices and log returns in the model to calculate the appropriate integrals from first principles. To see this, recall that the price of a call option can be written as:

```
\(C_0 = \exp(-rT) \int_K^\infty (S - K)^+ \phi(S_T) dS_T\) (8.5)
```

As the payoff is equal to 0 when \(S < K\) we can replace the integral bounds and remove the max function in the payoff and then separate into two terms:

```
\(C_0 = \exp(-rT) \left[ \int_K^\infty S \phi(S_T) dS_T - K \int_K^\infty \phi(S_T) dS_T \right]\) (8.6)
```

The second term is closely related to the CDF of \(S_T\). Further, given the dynamics we specified, we know that \(S_T\) is log-normally distributed. Therefore \(\log(S_T)\) is normally distributed. We can use this fact to perform a change of variables to re-write the second term as an evaluation of the CDF of a standard normal distribution.

For the first term, we can use a similar change of variables and we will see that the problem becomes that of \(\mathbb{E} \left[ \exp(\log(S_T)) \right]\), where again \(\log(S_T)\) is distributed normally. Therefore, this integral is equivalent to calculating the moment-generating function of a normal distribution, which has a known solution<sup>1</sup>. Performing the appropriate change of variables and re-arranging leads to the so-called Black-Scholes formula in equation (8.2).

### 8.1.2 Black-Scholes Model in Practice: Are Equity Returns Log-Normally Distributed?

While the Black-Scholes model has some theoretical appealing properties, such as its analytical tractability and intuitive motivating replication argument, it is natural to question whether asset prices in practice are actually log-normally distributed. In this example we see how this assumptions holds up in the context of a popular equity market, the S&P 500. In the following chart, we show a QQ plot of log returns of the S&P 500 to that of the normal distribution, as is implied by the Black-Scholes model:

![](img/4b80eed2aec45e14a32c7bb728dac10f_195_0.png)

In this chart we can clearly see that equity returns do not appear to be normally distributed. Instead we observe much fatter tails in the empirical distribution of equity returns than in the normal distribution. Thus, this is an argument against leveraging the Black-Scholes model, and instead working to build a model that can incorporate this feature of fatter tails. In fact, we will see in many stochastic volatility and jump process models that we will be better able to calibrate the kurtosis in the distribution, leading to much more realistic dynamics.

### 8.1.3 Implied Volatility Surfaces in Practice: Equity Options

In the previous section we performed a test of the Black-Scholes model against actual movements in the underlying asset, for the S&P. Said differently, we compared a potential distribution for modeling options prices in the risk-neutral measure, to movements in the physical measure, where risk preferences are introduced. As such, deviations in distributions could theoretically be explained by differing risk preferences in the measure. Therefore, in this section we look to make a more apples to apples comparison. That is, we compare the theoretical Black-Scholes model to a set of observed option prices for the S&P. If the Black-Scholes model were to properly
