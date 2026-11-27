An important feature of stationary asset price processes is that they imply a mean- reverting component. This is of direct interest to market participants, as it means that divergences from a trend or baseline are likely to revert. Many quantitative signals are based on these types of dislocations correcting as we will explore throughout the text. For example, in chapter 20, we explore common approaches to quant trading, including those based on mean-reversion signals.

Conversely, if data is non-stationary, as it is in a random walk, as we will soon see, then it is commonplace to difference the data. The difference, then, is often stationary. This is the case in a random walk, which is non-stationary, but when differenced is stationary, as it is a simple white noise process. These building blocks are explored further in the next section. In practice, we often observe that an asset's price process is non-stationary. This implies a lack of mean-reversion in the asset prices, and is in line with the EMH. In these cases, we then difference the data, and work with the return process, which is usually found to be stationary.

# 3.4.3 White Noise & Random Walks

The simplest building block in time series models is a white noise process, \(\epsilon_t\), which is a sequence of independent, identically distributed random variables of the form:

```
\(\epsilon_t \sim \phi(0, \sigma^2)\)
```

This white noise term is analogous to the increments in a Brownian Motion that we introduced in the last chapter, and, in fact, Gaussian White Noise is equivalent to Brownian Motion. Additionally, in a time series context, we often work with discrete rather than continuous processes, and, as a result, we work with discrete white noise terms instead of their continuous Brownian increment counterparts. More generally, a white noise term does not have to be Gaussian, but can instead emanate from another distribution.

It can easily be shown that a white noise process is stationary, as it has a constant mean equal to zero, constant, finite, variance and zero autocorrelation between successive increments by nature of the i.i.d. assumption. That is:

```
\(\mathbb{E}[\epsilon_t] = 0\) (3.27)

\(\text{var}(\epsilon_t) = \sigma^2\) (3.28)

\(\text{cov}(\epsilon_t, \epsilon_s) = 0\) (3.29)
```

If we then aggregate these successive white noise terms, we obtain the well-known random walk which can be written as:

```
\(Z_t = \sum_{i=1}^N \epsilon_t\) (3.30)
```